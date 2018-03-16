In this tutorial we will use **Docker-CE** (Community Edition) to deploy and run **Skosmos** and **Jena-Fuseki** web applications as standalone services, with the help of Docker containers on any development environment.

Containers are complete already built and ready to go applications with all needed dependencies, based on images (Tomcat, PHP, postgres...) which are ready to be pulled and started. Yes, just like the same we already do with **code repositories** through GitHub, can also be done with **containers repositories** through [Docker-Hub](https://hub.docker.com/explore/).

For those uncomfortable with this already famous technology, please have at least a glance at the [Docker official documentation](https://docs.docker.com/get-started/) and the [Docker labs tutorials](https://github.com/docker/labs/tree/master).


# Prerequisites

## Docker install

You need to first install Docker-engine (e.g. the linux deamon) to be able to pull Docker images and run Docker containers. The installation steps will depend upon your development host OS. 

For all this tutorial we are using a [Ubuntu 16.04 LTS](https://www.ubuntu.com/desktop/developers) OS, so we choose and follow the instructions from the documentation on [Docker CE for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/). 

There are many ways of installing Docker-engine (using the repository, from a package or using the convenience script), so make your choices of your host's OS + install method, and read carefully all the steps before proceeding.


## Docker-compose install

[Docker Compose](https://docs.docker.com/compose/overview/) is a tool for defining and running multi-container Docker applications. With Compose, you use a YAML file to configure your application’s services. Then, with a single command, you create and start all the services from your configuration. To learn more about all the features of Compose, see the [list of features](https://docs.docker.com/compose/compose-file/).

So to install Compose, simply follow the two line commands as explained on this [documentation](https://docs.docker.com/compose/install/#install-compose).

# Skosmos in Docker

## Install dependencies

You need to first clone the Skosmos-Docker version from kinow's [github repository](https://github.com/kinow/Skosmos/tree/add-docker). Once cloned, go inside this cloned directory and proceed as following.


### Generate the php dependencies for Skosmos

* Skosmos requires a number of PHP libraries, which are installed using Composer. First you need to download Composer, unless you have it on your system already

`wget https://getcomposer.org/composer.phar`

* Install the dependencies like this (assuming you downloaded composer.phar as above)

`php composer.phar install --no-dev`


BTW, instead of using the previous two commands for this step, you could already start playing with the **[Composer](https://store.docker.com/images/composer)** Docker container. So be sure to be inside the directory of cloned Skosmos git repository, and execute the following docker commamd for Composer.

`docker run --rm --interactive --tty \
   --volume $PWD:/app \
   composer install --ignore-platform-reqs --no-scripts`


### _Bind-mount_ the Skosmos project

In fact, inside the cloned project can be found two files : _Dockerfile_ and _docker-compose.yml_. This last one is a docker-compose file defining running two containers or services named _fuseki_ and _web_. Those are based on two images : _stain/jena-fuseki_ (for Jena-Fuseki) and a built one (web, for Skosmos. BTW, better to rename web by skosmos...), respectively. This last image has to be built because we need to manually add some minimal php extensions and modules (gettext, mod_rewrite) so that Skosmos works properly. To do that, we have the other file _Dockerfile_ which indeed states all we need, including php:7.0-apache image.

Now all this said, all you need to know is we need to [_bind-mount_](https://docs.docker.com/storage/bind-mounts/) the Skosmos web app (e.g. the Skosmos directory created by the previous cloned Skosmos repository) inside this web container. This is done thanks to the lines 13-14 in the _docker-compose.yml_ file.

  `volumes:`

  `- .:/var/www/html`

Important: You need to understand that the `.:` means that we are telling Docker to inject the content of our **current ** directory, e.g. it refers to the absolute path of working directory we cloned for Skosmos.

## Update the configuration file

By default, the Skosmos configuration file included with the project points to a remote SPARQL endpoint. When using the provided Docker and docker-compose setup you will probably want to change the configuration file to point to the `skosmos-fuseki` container.

As your code now resides virtually in the `skosmos` container, in order to access the `skosmos-fuseki` container you cannot use `http://localhost:3030` as endpoint, but instead should use `http://fuseki:3030` or a similar URL matching your `docker-compose.yml` settings.

# Skosmos start

## Running containers 

The most easy and delightfull part of Docker is the powerful of Docker-engine's API commands. All you need to start it all is one command to execute (of course being inside our Skosmos directory): `docker-compose up`  

This command will pull/build images and start all apps inside two containers, and a lot of Docker logs will be scrolled on your screen, that's all right only containers' info about their lifecycle procecessing. 

So to be able to access Skosmos, it should be running in your browser at this [URL](http://localhost:8000/).

Please note that the provided setup will configure Skosmos with three locales: English, Finnish, and Swedish, as these are the languages in the config.inc.dist shipped with the code. Feel free to edit this before you create the containers to match your needs.

### Running just Apache Jena Fuseki container

If you already have Skosmos running but would like to run the container for just Apache Jena Fuseki, have a look at the [official documentation](https://hub.docker.com/r/stain/jena-fuseki/) of the image we use.

There is also good documentation there for binding volumes to have the Fuseki container. Without doing that, you will get a fresh container every time you build it.

### Running just Skosmos

Alternatively, if you already have a running instance of Apache Jena Fuseki, and would like to run just the Skosmos container, you can try the following:

```shell
docker build -t skosmos .
docker run -i -t -p 8000:80 -v "$(pwd)":/var/www/html skosmos
```

## Adding some data to Skosmos

To be able, to see some vocabularies on your Skosmos home page, execute those following commands once the environment has been created : 

1. first, create a TDB in Jena-Fuseki server

  `curl -I -u admin:admin -XPOST --data "dbName=skosmos&dbType=tdb" -G http://localhost:3030/$/datasets/`

1. then, to load example vocabulary

  `curl -I -X POST -H Content-Type:text/turtle -T vocabularies.ttl -G http://localhost:3030/skosmos/data`

Please note that you may want to change the volume settings for your Fuseki container if you would like to have your data to be persisted after the container is stopped. Read the [Fuseki Docker](https://hub.docker.com/r/stain/jena-fuseki/) documentation for ways of doing that.

Enjoy !

