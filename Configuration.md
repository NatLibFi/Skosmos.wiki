# Introduction

Skosmos is configured using two files:

  * config.inc sets some general parameters
  * vocabularies.ttl is used to configure the vocabularies shown in Skosmos

From version 2.0, both files have been merged to config.ttl (see [upgrade instructions](Upgrading#from-skosmos-1-to-20))

# config.inc

You can start by copying config.inc.dist to config.inc: `cp config.inc.dist config.inc`


| Setting / Description | Default value if not set |
| ----- | --------- |
| **VOCABULARIES_FILE** | 'vocabularies.ttl' |
| Filename of the vocabulary configuration file eg. 'vocabularies.ttl' |
| **HTTP_TIMEOUT** | 5 |
| External HTTP request timeout in seconds. Defaults to 5 seconds. |
| **SPARQL_TIMEOUT** | 20 |
| SPARQL request timeout in seconds. Defaults to 20 seconds. New in Skosmos 1.7. |
| **$LANGUAGES** | array('en' => 'en_GB.utf8' ) |
| A PHP array that defines the interface languages available and the corresponding locales |
| **TEMPLATE_CACHE** | '/tmp/skosmos-template-cache/' |
| Defines a location where twig caches it's rendered templates. 
| **DEFAULT_ENDPOINT** | "http://localhost:3030/ds/sparql/" |
| Default SPARQL endpoint address. A local Fuseki server is usually on "http://localhost:3030/ds/sparql/". |
| **DEFAULT_SEARCH_LIMIT** | 100 |
| How many items (maximum) to retrieve in search methods by default. This is used for the lazy loading of the search results page for Skosmos versions up to 1.6. Removed in Skosmos 1.7, see issue #524 |
| **SEARCH_RESULTS_SIZE** | 20 |
| How many results (maximum) to load at a time on the search results page. This is used for the lazy loading of the search results page. New in Skosmos 1.7. |
| **DEFAULT_TRANSITIVE_LIMIT** | 1000 |
| How many items (maximum) to retrieve in transitive property queries. Defaults to 1000. | 
| **DEFAULT_SPARQL_DIALECT** | "Generic" | 
| Default SPARQL-query extension, or "Generic" for plain SPARQL 1.1. Set to "JenaText" instead if you use Fuseki with the Apache Jena text index. |
| **FEEDBACK_ADDRESS** | null |
| Default email address where the feedback form sends the messages. |
| **FEEDBACK_ENVELOPE_SENDER** | null |
| Email address to set as the envelope sender for the feedback messages. |
| **LOG_CAUGHT_EXCEPTIONS** | false |
| Whether or not to log caught exceptions to the PHP error_log (usually Apache error.log). |
| **LOG_BROWSER_CONSOLE** | false |
| Whether to log SPARQL queries to the browser JavaScript console. New in v1.9 |
| **LOG_FILE_NAME** | null |
| Full path to file where to log SPARQL queries. New in v1.9 |
| **SERVICE_NAME** | 'Skosmos' |
| Customize the service name displayed in the page titles. |
| **CUSTOM_CSS** | null |
| Customize the Skosmos CSS by adding a path to your own stylesheet here. eg. 'resource/css/custom.css' |
| **UI_LANGUAGE_DROPDOWN** | false |
| Whether to display the UI language selection as a dropdown. This can be useful if you have more than 3 user interface languages. |
| **UI_HONEYPOT_ENABLED** | true |
| Whether to include a more advanced honeypot in the feedback form, should help with spam bots. Can be disabled by setting to false in case of problems. |
| **UI_HONEYPOT_TIME** | 5 |
| Customize the minimum time that needs to pass before the feedback form is submitted. Default value of 5 seconds should be fast enough for real users. |
| **SPARQL_COLLATION_ENABLED** | false | 
| Use Jena 3.4.0+ collation support to ensure that alphabetical index is in natural sort order for the language. New in Skosmos 1.10 |

If you are running behind a reverse proxy you will probably need to [set the base URL](https://github.com/NatLibFi/Skosmos/wiki/ReverseProxy).

# vocabularies.ttl

This is a Turtle file listing all the vocabularies and containing a small SKOS classification that defines the categories shown on the front page of Skosmos. See [[Vocabularies]] for details.

# about.inc

This file, found under the `view` directory, can be used to set the text shown on the About page. It is interpreted as a Twig template.

# footer.inc

This file, found under the `view` directory, is intended for adding JavaScript tracking code (e.g. Google Analytics or Piwik) for all HTML pages. It is interpreted as a Twig template.

# left.inc and right.inc

These files, under the `view` directory, can be used to add additional boxes on the front page. They are interpreted as Twig templates. See `left.inc.dist` for an example.

# custom-favicon.ico

If you put a favicon with this filename in the root folder of the Skosmos install, it will be used instead of the default Skosmos favicon. (Skosmos 1.4+)