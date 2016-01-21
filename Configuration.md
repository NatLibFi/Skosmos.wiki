# Introduction

Skosmos is configured using two files:

  * config.inc sets some general parameters
  * vocabularies.ttl is used to configure the vocabularies shown in Skosmos

# config.inc

You can start by copying config.inc.dist to config.inc: `cp config.inc.dist config.inc`


| Setting | Description |
| ----- | --------- | ----------- |
| VOCABULARIES_FILE | Filename of the vocabulary configuration file eg. 'vocabularies.ttl' | 
| HTTP_TIMEOUT | External HTTP request timeout in seconds. Defaults to 5 seconds. | 
| $LANGUAGES | A PHP array that defines the interface languages available and the corresponding locales |

If you are running behind a reverse proxy you will probably need to [set the base URL](https://github.com/NatLibFi/Skosmos/wiki/ReverseProxy).

# vocabularies.ttl

This is a Turtle file listing all the vocabularies and containing a small SKOS classification that defines the categories shown on the front page of ONKI Light. See [[Vocabularies]] for details.

# about.inc

This file, found under the `view` directory, can be used to set the text shown on the About page. It is interpreted as a Twig template.

# footer.inc

This file, found under the `view` directory, is intended for adding JavaScript tracking code (e.g. Google Analytics or Piwik) for all HTML pages. It is interpreted as a Twig template.

# left.inc and right.inc

These files, under the `view` directory, can be used to add additional boxes on the front page. They are interpreted as Twig templates. See `left.inc.dist` for an example.

# custom-favicon.ico

If you put a favicon with this filename in the root folder of the Skosmos install, it will be used instead of the default Skosmos favicon. (Skosmos 1.4+)