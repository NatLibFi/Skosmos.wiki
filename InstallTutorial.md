In this tutorial we will install Skosmos on a Ubuntu Server machine. The goal is to get Skosmos 3.x running together with an Apache Jena Fuseki triple store on the same machine and serving two example vocabularies that are available as SKOS files: [STW Thesaurus](http://zbw.eu/stw/) and [UNESCO Thesaurus](http://skos.um.es/unescothes/).

*Note*: If you would prefer to use Docker instead of a native install of Apache and PHP with Skosmos, see [[Install Skosmos with Fuseki in Docker]].

# SSH access to virtual host

You can skip this if you're not using a VirtualBox (or similar) VM environment. For convenience (e.g. copy/paste working in a terminal window) the SSH server package was installed on the virtual machine:

```sh
$ sudo apt install openssh-server
```

Since the VM uses NAT networking by default, a port forwarding rule needs to be added to the VirtualBox settings (Network -> Port Forwarding...). The rule is: Name="ssh", Protocol="TCP", Host Port="2222", Guest Port="22", other fields can be left blank. Confirm with OK. This can be done also while the VM is running.

After these operations I can ssh in to the virtual machine from my host using `ssh -p 2222 localhost`.

# Install Apache Jena Fuseki

The following installation is also bundled in [an inofficial Debian package](https://github.com/gbv/fuseki.deb).

## Install Java

First we will need a Java environment (JRE is enough for Fuseki but you can also use a JDK).

```sh
$ sudo apt update
$ sudo apt install default-jre-headless
```

This will install a bunch of packages and take a while. Verify that Java is installed by running `java -version`. It should return information about the Java environment. Make sure that the Java version is recent enough for Jena Fuseki. Jena 5 requires Java 17 or later; you can check the current requirements on the [Apache Jena download page](https://jena.apache.org/download/).

## Install Fuseki

Fuseki is distributed in a tar.gz archive containing everything. We will download a recent version (below we use 5.6.0, which was the newest release on 2025-12-10) from apache.org to the user home directory and unpack it under `/opt`. We will also create a symbolic link (simply called `/opt/fuseki`) to the current version, which will make it easier to upgrade Fuseki in the future by simply changing the symlink to point to the new version.

```sh
$ cd ~
$ wget https://dlcdn.apache.org/jena/binaries/apache-jena-fuseki-5.6.0.tar.gz
$ cd /opt
$ sudo tar xzf ~/apache-jena-fuseki-*.tar.gz
$ sudo ln -s apache-jena-fuseki-* fuseki
```
Now check that Fuseki starts up:

```sh
$ cd /opt/fuseki/
$ ./fuseki-server --help
$ ./fuseki-server --version
```

If everything works right, these commands should give information about supported command line options and version information.

## Create a Fuseki system user

We want to run Fuseki as a non-root user for better security, so we create a system user called `fuseki`.

```sh
$ sudo adduser --system --home /opt/fuseki --no-create-home fuseki
```

## Create directories for Fuseki configuration and databases

The default Fuseki file system layout is mainly aimed at standalone installs. However, for a server install, following the Filesystem Hierarchy Standard (FHS) layout makes sense as it makes e.g. system backups easier. So we will split the Fuseki files into separate system directories so that we get a layout that at least mostly resembles FHS:

* Fuseki code (the server distribution) goes into `/opt/fuseki`, as above (actually a symlink)
* databases go under `/var/lib/fuseki`
* configuration files go under `/etc/fuseki`

This needs a bit of manual setting up but it's worth the effort in the long run.

```sh
# create the database directories
$ cd /var/lib
$ sudo mkdir -p fuseki/{backups,databases,system,system_files}
$ sudo chown -R fuseki fuseki

# create the configuration directories
$ cd /etc
$ sudo mkdir fuseki
$ sudo chown fuseki fuseki

# create symlinks within the configuration directory where Fuseki expects them
$ cd /etc/fuseki
$ sudo ln -s /var/lib/fuseki/* .
```

## Make Fuseki start automatically at boot

We want to have Fuseki always running. To do so, we will need to create and configure a systemd script.

### Create the systemd script

To make Fuseki use the above directories, we will create a file `/etc/systemd/system/fuseki.service` with this content:

```
[Unit]
Description=Fuseki
[Service]
Environment=FUSEKI_HOME=/opt/fuseki
Environment=FUSEKI_BASE=/etc/fuseki
Environment=JVM_ARGS=-Xmx4G
User=fuseki
ExecStart=/opt/fuseki/fuseki-server
Restart=on-failure
RestartSec=15
[Install]
WantedBy=multi-user.target
```

The `JVM_ARGS` line with `-Xmx` parameter sets the maximum amount of memory to consume in the Java Virtual Machine and eventually, Fuseki. This depends on the amount of data you have, how you load it, and what else the server is doing, but generally, giving Fuseki around half the available RAM seems to be a good starting point. Here we have set it to 4GB.

### Check that Fuseki starts up using the systemd script

Now we test that we can start Fuseki using the above systemd script and configuration.

```sh
$ sudo systemctl start fuseki
```

If everything worked fine, we can see that the Fuseki was started and is active (running) by running the command `sudo systemctl status fuseki`. If there are problems, you should check the systemd log for the fuseki service using the command `sudo journalctl -u fuseki`, or run `sudo journalctl -xe` for more general details.

### Add Fuseki as a system service

With the systemd script working, we can enable running Fuseki as a system service using the following command:

```sh
$ sudo systemctl enable fuseki
```

This hooks up the necessary symlinks. To make sure, you can verify that it works by rebooting the machine and checking that the Fuseki process exists after booting, for example using the command `sudo systemctl status fuseki`, or alternatively `ps ax|grep fuseki` which should list the Java process of Fuseki.

# Create and load vocabularies database

## Create and configure a database and text index

There are two ways of creating the Fuseki database: using the web interface, or from the command line.

### A. Creating the dataset using the Fuseki web interface

We can open a browser on http://localhost:3030/ to access the Fuseki web user interface. 

**Note** that if you are running Fuseki within a VirtualBox VM and want to use the browser from the host machine, a port forwarding rule needs to be added to the VirtualBox settings (Network -> Port Forwarding...). The rule is: Name="fuseki", Protocol="TCP", Host Port="3030", Guest Port="3030", other fields can be left blank. Confirm with OK. This can be done also while the VM is running. You _may_ also need to tell Fuseki to allow management operations (e.g. creating datasets) for non-localhost access by changing the line `/$/** = localhostFilter` to `/$/** = anon` in the security configuration `/etc/fuseki/shiro.ini` and restarting Fuseki (`sudo systemctl restart fuseki`). Note that this is potentially dangerous if you open up Fuseki URLs to the world, since anyone will then be able to manage your datasets!

Use the user interface to create a dataset with these options:

* name: `skosmos`
* type: `persistent (TDB2)`

This creates Jena TDB2 database under the directory `/var/lib/fuseki/databases/skosmos` and its configuration file `/etc/fuseki/configuration/skosmos.ttl`.

*Note** If you get a "Forbidden" error when trying to create the dataset, you will probably have to edit `shiro.ini`; see note above.

### B. Creating the dataset from the command line

Fuseki2 has an [administration protocol](https://jena.apache.org/documentation/fuseki2/fuseki-server-protocol.html) that we can use to create the dataset using e.g. the `curl` command line tool:

```sh
curl --data "dbName=skosmos&dbType=tdb2" http://localhost:3030/$/datasets
```

If you get no error, the operation was successful. To verify, you can check that the directory `/var/lib/fuseki/databases/skosmos/` exists.

## Creating a text index

The newly created dataset doesn't have a text index. Before we load any data, we should create a text index.

First we need to shut down Fuseki temporarily:

```sh
$ sudo service fuseki stop
```

Then we edit the database configuration file `/etc/fuseki/configuration/skosmos.ttl` to look like this:

```
@prefix :      <http://base/#> .
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix tdb2:  <http://jena.apache.org/2016/tdb#> .
@prefix ja:    <http://jena.hpl.hp.com/2005/11/Assembler#> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
@prefix fuseki: <http://jena.apache.org/fuseki#> .
@prefix text:  <http://jena.apache.org/text#> .
@prefix skos:  <http://www.w3.org/2004/02/skos/core#> .

ja:DatasetTxnMem  rdfs:subClassOf  ja:RDFDataset .
ja:MemoryDataset  rdfs:subClassOf  ja:RDFDataset .
ja:RDFDatasetOne  rdfs:subClassOf  ja:RDFDataset .
ja:RDFDatasetSink  rdfs:subClassOf  ja:RDFDataset .
ja:RDFDatasetZero  rdfs:subClassOf  ja:RDFDataset .

tdb2:DatasetTDB  rdfs:subClassOf  ja:RDFDataset .
tdb2:DatasetTDB2  rdfs:subClassOf  ja:RDFDataset .

tdb2:GraphTDB  rdfs:subClassOf  ja:Model .
tdb2:GraphTDB2  rdfs:subClassOf  ja:Model .

<http://jena.hpl.hp.com/2008/tdb#DatasetTDB>
    rdfs:subClassOf  ja:RDFDataset .

<http://jena.hpl.hp.com/2008/tdb#GraphTDB>
    rdfs:subClassOf  ja:Model .

text:TextDataset
    rdfs:subClassOf  ja:RDFDataset .

:service_tdb_all  a               fuseki:Service ;
    rdfs:label                    "TDB2+text skosmos" ;
    fuseki:dataset                :text_dataset ;
    fuseki:name                   "skosmos" ;
    fuseki:serviceQuery           "query" , "" , "sparql" ;
    fuseki:serviceReadGraphStore  "get" ;
    fuseki:serviceReadQuads       "" ;
    fuseki:serviceReadWriteGraphStore "data" ;
    fuseki:serviceReadWriteQuads  "" ;
    fuseki:serviceUpdate          "" , "update" ;
    fuseki:serviceUpload          "upload" .

:text_dataset a text:TextDataset ;
    text:dataset :tdb_dataset_readwrite ;
    text:index :index_lucene . 

:tdb_dataset_readwrite
    a tdb2:DatasetTDB2 ;
    # tdb2:unionDefaultGraph true ;
    tdb2:location  "/etc/fuseki/databases/skosmos" .

:index_lucene a text:TextIndexLucene ;
    text:directory <file:/etc/fuseki/databases/skosmos/text> ;
    text:entityMap :entity_map ;
    text:storeValues true .

# Text index configuration for Skosmos
:entity_map a text:EntityMap ;
    text:entityField      "uri" ;
    text:graphField       "graph" ;
    text:defaultField     "pref" ;
    text:uidField         "uid" ;
    text:langField        "lang" ;
    text:map (
         # skos:prefLabel
         [ text:field "pref" ;
           text:predicate skos:prefLabel ;
           text:analyzer [ a text:LowerCaseKeywordAnalyzer ]
         ]
         # skos:altLabel
         [ text:field "alt" ;
           text:predicate skos:altLabel ;
           text:analyzer [ a text:LowerCaseKeywordAnalyzer ]
         ]
         # skos:hiddenLabel
         [ text:field "hidden" ;
           text:predicate skos:hiddenLabel ;
           text:analyzer [ a text:LowerCaseKeywordAnalyzer ]
         ]
         # skos:notation
         [ text:field "notation" ;
           text:predicate skos:notation ;
           text:analyzer [ a text:LowerCaseKeywordAnalyzer ]
         ]
     ) . 
```

Now start Fuseki again:

```sh
$ sudo service fuseki start
```

If everything went well this will create a jena-text Lucene index under `/var/lib/fuseki/databases/skosmos/text` i.e. as a subdirectory of the TDB database to which it is linked.

## Load data

With the database and text index now ready, we can load the vocabulary data. Again this can be done either using the Fuseki web interface, or via the command line.

First we need to download the example datasets, i.e. [STW Thesaurus](https://zbw.eu/stw/version/latest/download/stw.ttl.zip) and [UNESCO Thesaurus](https://skos.um.es/unescothes/unescothes.ttl) (these links are to Turtle downloads though Fuseki accepts also other RDF syntaxes). The STW Thesaurus additionally needs to be uncompressed: `unzip stw.ttl.zip` - you may need to install the `unzip` tool first using the command `sudo apt install unzip` .

### A. Loading data using the Fuseki web interface

Go to the Fuseki web interface again, open the "datasets" tab and click on "add data".

* For STW Thesaurus, enter the graph name `http://zbw.eu/stw/`, select the file `stw.ttl` and click on "upload now".
* For UNESCO Thesaurus, enter the graph name `http://skos.um.es/unescothes/`, select the file `unescothes.ttl` and click on "upload now".

The graph names may be arbitrary URIs (here we use the URI namespaces as graph names) but they must match the Skosmos configuration later on.

To be sure that the uploads went well, you can open the "info" tab and click on "count triples in all graphs". It should show that the default graph is empty (0 triples) and the two other graphs should have around 120,000 and 75,000 triples, respectively.

### B. Loading data using the command line 

Instead of the web interface, we can use the command line tool `curl` to load data. Then you can load the data like this:

```sh
curl -X PUT -H "Content-Type: text/turtle" --data-binary "@stw.ttl" --url-query "graph=http://zbw.eu/stw/" http://localhost:3030/skosmos/data
curl -X PUT -H "Content-Type: text/turtle" --data-binary "@unescothes.ttl" --url-query "graph=http://skos.um.es/unescothes/" http://localhost:3030/skosmos/data
```

These commands should show a simple JSON structure with the number of triples loaded to indicate that the operations were succesful. You can verify by checking the size of the database:  the command `du -sh /var/lib/fuseki/databases/skosmos/` should show that the database is about 100 MB.

Congratulations, now your database is ready!

# Install Skosmos and its requirements

## Install Apache and PHP
Start by installing Apache and PHP. Here we use the default PHP version provided by the distribution (PHP 8.3 for Ubuntu 24.04). Also `unzip` is needed for installing Composer dependencies and `npm` (with NodeJS) is needed for installing front-end dependencies. We use the `--no-install-recommends` flag to keep things minimal and avoid installing unnecessary dependencies such as compilers.

```sh
$ sudo apt install --no-install-recommends apache2 libapache2-mod-php php php-xml php-intl php-mbstring php-curl unzip npm
```
After this you should verify that Apache is running by pointing your web browser at http://localhost/. It should show the Apache default page. If not, one should be able to start it with `sudo service apache2 start` and to set it to start at boot with `sudo systemctl enable apache2`. 

**Note**: In case you are using Windows Subsystem for Linux (WSL), you may get `Protocol not available: AH00076: Failed to enable APR_TCP_DEFER_ACCEPT` warning that may render http://localhost/ non-functional. To fix this warning, prepend `/etc/apache2/apache2.conf` with `AcceptFilter http none` and restart Apache.
 
**Note**: if you are running Apache within a VirtualBox VM and want to use the browser from the host machine, a port forwarding rule needs to be added to the VirtualBox settings (Network -> Port Forwarding...). The rule is: Name="apache", Protocol="TCP", Host Port="8000", Guest Port="80", other fields can be left blank. Confirm with OK. This can be done also while the VM is running. Then you can open http://localhost:8000/ from the browser on the host machine.

Before continuing, set (if not already set) the timezone declaration for PHP: Edit `/etc/php/8.3/apache2/conf.d/timezone.ini` and add a line like `date.timezone=$YOUR_TIMEZONE` e.g., `date.timezone="Europe/Helsinki"` to the file and save it. Then restart the apache server for this setting to take effect (`sudo service apache2 restart`).

## Configure Apache for Skosmos

Then you'll need to allow setting options in directory-specific `.htaccess` files by editing the apache configuration file in '/etc/apache2/sites-enabled/000-default.conf'. Inside that file, you will find the <VirtualHost *:80> block on line 1. Inside that block, add the following block:

```
        <Directory /var/www/html>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride All
                Order allow,deny
                allow from all
        </Directory>
```

You should also enable the Apache modules `mod_rewrite` and `mod_expires` since Skosmos requires those to work.

```sh
$ sudo a2enmod rewrite
$ sudo a2enmod expires
```

After these changes you can restart Apache and the installation should be ready for running Skosmos.

```sh
$ sudo service apache2 restart
```

## Install Skosmos

Start by cloning the Skosmos repository to a directory on the machine. We will create the directory `/srv/Skosmos` for this purpose, owned by a regular (non-root) user; in the below command, `whoami` is used so that the directory will end up in the ownership of the non-root user performing the operation.

```sh
$ cd /srv
$ sudo mkdir Skosmos
$ sudo chown `whoami` Skosmos
```

To be able to clone Skosmos we'll also need to install the git client:

```sh
$ sudo apt install git
```

Then we can clone the Skosmos codebase from GitHub into `/srv/Skosmos`. We will use the maintenance branch for the latest 3.x release; the branch may contain bug fixes that were added after the release was made.

```sh
$ git clone -b v3.2-maintenance https://github.com/NatLibFi/Skosmos.git /srv/Skosmos
```

After git has finished cloning the repository enter it and download and install Composer for managing the library dependencies.

```sh
$ cd /srv/Skosmos/
$ curl -sS https://getcomposer.org/installer | php
```

After you have downloaded and installed Composer you can simply install the PHP dependencies required to run Skosmos. If you wish to to do some software development with your Skosmos installation you should omit the `--no-dev` part. Then you'll be able to run the unit tests and update the gettext translations. Please note that composer.phar is not recommended to be run using root/super user privileges.

```sh
$ php composer.phar install --no-dev
```

Then install the front-end dependencies. Here the `--omit=dev` flag is used to avoid installing development-only dependencies such as Cypress:

```sh
$ npm install --omit=dev
```

**Note** There may be warnings about "Unsupported engine" for the Cypress package; it requires a newer NodeJS version than what was provided in the system package. But since we're not installing Cypress, this warning can be ignored.

To make Skosmos accessible via Apache, we will add a symlink under `/var/www/html` pointing to the directory `/srv/Skosmos` where it was installed:
```sh
$ sudo ln -s /srv/Skosmos /var/www/html/Skosmos
```

## Configure Skosmos

After installing the dependencies you need to configure the Skosmos installation. You can start by copying the default configuration files and using those as a basis for building your own configuration file.
```sh
$ cp config.ttl.dist config.ttl
```

Let's start by enabling the fuseki text index we created earlier.
```sh
$ nano config.ttl
```
We'll make the following changes to the configuration:
1. Set the default SPARQL endpoint to the local Fuseki and the `skosmos` dataset
2. Set the default SPARQL dialect to "JenaText" to use the jena-text index
3. Add German translation to the UI languages

Please note that the Turtle notation requires using `;` instead of `.` whenever the shorthand syntax for predicate lists is used as per [Turtle specification](https://www.w3.org/TR/turtle/#predicate-lists) (provided that the triple not the last one for the common subject).
```
Add triple
:config skosmos:sparqlEndpoint <http://localhost:3030/skosmos/sparql> .
and comment out the other skosmos:sparqlEndpoint declarations for :config.

```

```
Switch the following triple
:config skosmos:sparqlDialect "Generic" .
into
:config skosmos:sparqlDialect "JenaText" .
```

```
// interface languages available, and the corresponding system locales (you may remove Finnish and Swedish)
:config skosmos:languages (
    [ rdfs:label "en" ; rdf:value "en_GB.utf8" ]
    [ rdfs:label "de" ; rdf:value "de_DE.utf8" ]
  ) .
```

Next we will add vocabulary definitions and configurations for STW and UNESCO Thesaurus so that so Skosmos knows to look for the vocabularies from our Fuseki SPARQL endpoint. Add these blocks of code after the `#Skosmos vocabularies` line in the config.ttl file.

```
:unesco a skosmos:Vocabulary, void:Dataset ;
    dc:title "UNESCO Thesaurus"@en ;
    skosmos:shortName "UNESCO";
    dc:subject :cat_general ;
    void:uriSpace "http://skos.um.es/unescothes/";
    skosmos:language "en", "es", "fr", "ru";
    skosmos:defaultLanguage "en";
    skosmos:showTopConcepts true ;
    skosmos:fullAlphabeticalIndex true ;
    skosmos:groupClass isothes:ConceptGroup ;
    void:sparqlEndpoint <http://localhost:3030/skosmos/sparql> ;
    skosmos:sparqlGraph <http://skos.um.es/unescothes/> .
 
:stw a skosmos:Vocabulary, void:Dataset ;
    dc:title "STW Thesaurus for Economics"@en ;
    skosmos:shortName "STW";
    dc:subject :cat_general ;
    void:uriSpace "http://zbw.eu/stw/";
    skosmos:language "en", "de";
    skosmos:defaultLanguage "de";
    void:sparqlEndpoint <http://localhost:3030/skosmos/sparql> ;
    skosmos:sparqlGraph <http://zbw.eu/stw/> .
```

You can remove the `ysa` and `yso` example vocabulary definitions, even though they should point to a separate SPARQL endpoint and work out-of-the-box.

Now you should be able to see the STW and Unescothes on the Skosmos front page. Point your browser to http://localhost/Skosmos/ (or http://localhost:8000/Skosmos/ from the host machine) and verify that you can see and open the vocabulary front pages. Replace localhost with your server ip if you're not doing this locally. 

# Optimizing performance

Now that basic Skosmos functionality is working, we can try to make it faster. But first we need to benchmark how well it performs so that we know that we are making progress.

## Measure response time

To measure response time, we will use the simple Apache benchmark tool `ab`, which needs to be installed first:
```
$ sudo apt install apache2-utils
```

Best practice would be to run the benchmarking tool from another machine, but since we are only interested in relative performance, and `ab` is very lightweight, we can also just run it from the same machine.

For simplicity's sake we will just measure two operations: 1) how long it takes to generate a web page for a single concept - we'll pick the concept "Culture" from the UNESCO Thesaurus - and 2) how long it takes to generate (via the REST API) the alphabetical index shown on the front page of the STW Thesaurus. These commands will load those pages 100 times:

```sh
$ ab -n 100 'http://localhost/Skosmos/unesco/en/page/C00926'
$ ab -n 100 'http://localhost/Skosmos/rest/v1/stw/index/A?lang=en&limit=250'
```

`ab` will report many figures, but let's just concentrate on the "Requests per second" value. On my example virtual machine, after running this several times and noting the largest numbers, they stabilize around 18 and 25, respectively. Not too bad, but could be improved!

## Install APCu

The first optimization step is to install the APCu cache for PHP. Skosmos uses APCu for caching the vocabulary configuration file since the Turtle parsing can be quite slow when you have many vocabularies in your configuration file. APCu is also used for caching queries made to external resources other than the Fuseki instance. This alone can considerably speed up your Skosmos page load times.

```sh
$ sudo apt install php-apcu
$ sudo service apache2 restart
```

Now we can measure the performance again using `ab`. On my machine, the requests per second increased to about 25 and 28, i.e. about 10% faster, not bad for just installing an additional package. With a larger number of vocabularies (and thus a larger `config.ttl` file), the improvement would have been even larger.

# Conclusion

In this tutorial we walked through installing Fuseki and Skosmos on an Ubuntu 20.04 server and also optimized its performance. After having set up a basic Skosmos installation this way, we could [add more vocabularies](https://github.com/NatLibFi/Skosmos/wiki/Vocabularies), [configure the text index](https://github.com/NatLibFi/Skosmos/wiki/TextAnalysisConfiguration) to fine tune search behavior, or [configure Skosmos](https://github.com/NatLibFi/Skosmos/wiki/Configuration) to behave differently or look different.


***
[Apache Jena](http://jena.apache.org/) and associated module names are trademarks of the [Apache Software Foundation](http://apache.org/).