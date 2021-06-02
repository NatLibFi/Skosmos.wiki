
# Model-View-Controller

The Skosmos codebase follows the [Model-View-Controller software design pattern](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller). The **Model** module is responsible for managing the data; it handles the Skosmos configuration, the connections to SPARQL endpoints, and the representation of data in a structure that is easy to handle by the View module. The **View** module consists of templates that generate HTML code for browsers and other web clients. The **Controller** module ties together the Model and View; it reacts to user actions, queries the Model for data, passes the data to the View for rendering and returns the result to the user.

- diagram

## Model

The central class in the Model module is called **Model**. It represents global application state. 

The abstract class **DataObject** is the superclass of many classes. It functions as a wrapper around an EasyRdf\Resource object, which represents an RDF resource (for example a vocabulary in the configuration file, or a concept in a SKOS vocabulary). The View module never works directly on EasyRdf\Resource objects; instead, the templates access methods in the DataObject classes.

- configuration
- request

### SPARQL submodule
### Resolver submodule

## View

The View module consists of Twig templates for generating HTML pages. The main template that generates the page structure is called `light.twig`

## Controller

The Controller module consists of three classes: the abstract base class **Controller** and its subclasses **WebController** and **RestController**, which handle the HTML web user interface and the REST API, respectively. The Controller classes contain methods that correspond to specific user actions.

# Entry point scripts

The scripts `index.php` and `rest.php` function as entry points into the PHP application code. `index.php` is used to bootstrap the HTML user interface (using WebController) while `rest.php` bootstraps the REST API (using RestController). These scripts map URL patterns to corresponding controller methods and execute them.

A `.htaccess` file (for Apache) is used to rewrite URLs to these entry point scripts.

# Static resources (CSS, images, JavaScript)


# Translation files