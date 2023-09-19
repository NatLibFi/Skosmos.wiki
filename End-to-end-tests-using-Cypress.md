# Introduction

[Cypress](https://www.cypress.io/) is used for end-to-end (both frontend and backend) testing of Skosmos 3.x, which is currently being developed on the skosmos-3 branch.

# Installation

You need to have a recent version of Node.js installed. Then install the npm dependencies. By default, this includes the development dependencies, which includes Cypress.

    npm install

# Starting up Skosmos and Fuseki containers

Before you run Cypress tests, you need to ensure that Skosmos and Fuseki containers are running. See [[Unit and integration tests]] for details on starting up the containers.

# Running Cypress tests

To run all tests from the console, run:

    npx cypress run

# Developing tests using the Cypress UI

    npx cypress open
