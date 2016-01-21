In this tutorial we will install Skosmos on a fresh Ubuntu 14.04 Server machine. The goal is to get Skosmos 1.4 running together with a Jena Fuseki 2.3.0 triple store on the same machine and serving two example vocabularies: STW Thesaurus and UNESCO Thesaurus.

A fresh Ubuntu 14.04.03 Server (amd64) virtual machine was created for this purpose, with up to date system packages. None of the package sets (LAMP server etc) were installed during the OS install. Instead we will install the necessary packages in the steps below.

# Install Jena Fuseki and vocabularies

## Install Java 8

First we will need a Java 8 environment (JRE is enough for Fuseki but you can also use a JDK). This is a bit tricky since neither OpenJDK 8 nor Oracle Java 8 are available (as of 2016-01-21) in the main Ubuntu 14.04 repositories. There are PPAs for both though. We will install OpenJDK 8 from the [openjdk-r](https://launchpad.net/~openjdk-r/+archive/ubuntu/ppa) repository.

```sh
$ sudo apt-add-repository ppa:openjdk-r/ppa
$ sudo apt-get update
$ sudo apt-get install openjdk-8-jre
```

This will install a bunch of packages and take a while. Verify that Java is installed by running `java -version`. It should return information about the Java environment. Check that it's Java 8 i.e. version 1.8.0. 

## Install Fuseki

## Load data

## Make Fuseki start automatically at boot

# Install Skosmos and its requirements

## Install Apache and PHP

## Install Skosmos

## Configure Skosmos

# Optimizing performance

## Measure response time

## Install APC

## Install Varnish

# Conclusion
