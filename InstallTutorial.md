In this tutorial we will install Skosmos on a fresh Ubuntu 14.04 Server machine. The goal is to get Skosmos 1.4 running together with a Jena Fuseki 2.3.0 triple store on the same machine and serving two example vocabularies: STW Thesaurus and UNESCO Thesaurus.

A fresh Ubuntu 14.04.03 Server (amd64) virtual machine was created for this purpose, with up to date system packages. None of the package sets (LAMP server etc) were installed during the OS install. Instead we will install the necessary packages in the steps below.

# Install Jena Fuseki and vocabularies

## Install Java 8

First we will need a Java 8 environment:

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
