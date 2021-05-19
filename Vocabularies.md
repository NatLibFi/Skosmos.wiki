How to publish a new vocabulary with Skosmos, or update an existing one

# Introduction

Vocabularies are managed in the RDF store accessed by Skosmos via SPARQL. The available vocabularies are configured in the `config.ttl` file (in Skosmos 1.x, the file was named `vocabularies.ttl`).

# Managing vocabulary data

## Providing vocabularies as SKOS

The vocabulary needs to be expressed using SKOS in order to publish it via Skosmos. It is recommended that you preprocess your vocabularies using the [Skosify](https://github.com/NatLibFi/Skosify) tool. This will ensure, e.g., that the `broader/narrower` relations work in both directions and `related` relationships are symmetric. Also Skosify will report and try to correct lots of potential problems in SKOS vocabularies. It may also be used to convert non-SKOS RDF data into SKOS. See the [Skosify wiki](https://github.com/NatLibFi/Skosify/wiki) for details.

See the [[Data model]] page for more information about what is and isn't supported by Skosmos.

## Putting vocabularies into the RDF store

How to get your vocabulary into the RDF store depends on the store you use. Many RDF stores nowadays support the SPARQL HTTP Graph Store protocol. If you use Jena Fuseki, you can use the [SPARQL over HTTP](https://jena.apache.org/documentation/fuseki2/soh.html) tools such as `s-put` that come with the Fuseki distribution.

Example of adding a vocabulary into a specific named graph in Fuseki via s-put:

`s-put http://localhost:3030/ds http://example/my-vocabulary vocabulary.ttl`

# Vocabulary configuration: config.ttl

The vocabularies to show in Skosmos are configured in the file \`config.ttl\` which is an RDF file in Turtle syntax. You can copy the \`config.ttl.dist\` file as your starting point, as it contains many examples of vocabularies.

Each vocabulary is expressed as a skosmos:Vocabulary instance (subclass of void:Dataset). The localname of the instance determines the vocabulary identifier used within Skosmos (e.g. as part of URLs). The vocabulary instance may have the following properties:

Property | Required? | Description
-------- | --------- | --------------------------------------------------
dc:title | required | Title of vocabulary (in different languages)
dc:subject | required | Category of vocabulary (see below)
void:uriSpace | required | The URI namespace for vocabulary objects.
skosmos:language | required | Language(s) that the vocabulary supports.
skosmos:defaultLanguage | optional | Default language of the vocabulary. If the vocabulary supports multiple languages, this property is required.
void:sparqlEndpoint | required | URI of the SPARQL endpoint containing this vocabulary
skosmos:shortName | optional | Short name for the vocabulary, to display in the UI when there's not enough room for the full name. If not set, the vocabulary id (derived from the localname of the URI) will be used. (New in 0.5, language codes added in 0.6)
skosmos:sparqlGraph | optional | Named graph within SPARQL endpoint containing the data for this vocabulary. If not specified, the default graph is used.
void:dataDump | optional | URL (actually, an IRI) where the vocabulary data will be downloaded (to be shown as a link on the vocabulary home page). As of Skosmos 0.7, you can specify both Turtle and RDF/XML download URLs as separate values; Skosmos will recognize the file extension from the URL (.ttl and .rdf) and show appropriate links. As of Skosmos 2.2, MARCXML is supported. In case of multilingual vocabularies, you may set the following triples `dc:format "application/marcxml+xml" ; dc:language "$rdflangtag" .` about the data dump IRI so that Skosmos knows to serve the correct monolingual MARC file for each language.
skosmos:mainConceptScheme | optional | URI of the main skos:ConceptScheme instance of this vocabulary. Should be specified if the vocabulary contains multiple skos:ConceptScheme instances.
skosmos:showAlphabeticalIndex | optional | Set to false if you want to hide the alphabetical index tab from the sidebar.
skosmos:fullAlphabeticalIndex | optional | If the vocabulary is relatively small (eg. 100 concepts) you can show the alphabetical index with all the concepts instead of showing only the concepts of one letter at a time.
skosmos:showTopConcepts | optional | Set to true if you want to enable the Hierarchy tab showing top-level concepts on the vocabulary home page.
skosmos:groupClass | optional | Class of resources to display as concept groups. Typical values are skos:Collection or isothes:ConceptGroup.
skosmos:arrayClass | optional | Class of resources to display as arrays (subdivisions) of sibling concepts. Typical values are skos:Collection or isothes:ThesaurusArray.
skosmos:loadExternalResources | optional | Set to false if you do not want Skosmos to query the mapping concept URIs for labels if they haven't been found at the configured SPARQL endpoint. (New in 0.7)
skosmos:explicitLanguageTags | optional | set to true if you want Skosmos to always show language tags next to concept labels, even if they are in the current UI language. (New in 0.7)
skosmos:hasMultiLingualProperty | optional | Property to be displayed with all language labels available. Typical values are skos:scopeNote and skos:definition. (New in 1.2)
skosmos:showChangeList | optional | If the vocabulary concepts include timestamps (dc:created) you can choose to display the newest concept listing as a tab in the sidebar. (New in 1.4)
skosmos:feedbackRecipient | optional | If you want to direct the vocabulary specific feedback to an another e-mail adress enter it here. The default feedback recipient will also get a copy even if this has been set.
skosmos:showStatistics | optional | Set to false if you don't want Skosmos to show concept and label counts on the vocabulary home page - for large vocabularies they can be slow. (New in 1.5)
skosmos:searchByNotation | optional | When set to true the scope of the search includes skos:notation codess in this vocabulary. N.B. The values of the notation property should be indexed in jena text if the global SPARQL dialect is set as "JenaText" (New in 2.4)
skosmos:showNotation | optional | Set to false if you don't want Skosmos to show notation codes (skos:notation). This can be useful if the concept labels include the notations. (New in 1.7)
skosmos:sortByNotation | optional | When set to true, sort the concepts by their notation codes instead of their labels. Default is false.
skosmos:showDeprecated | optional | Set to true if you want deprecated concepts to be shown in alphabetical listing, hierarchical tree and full-text search results. See [the data model page](https://github.com/NatLibFi/Skosmos/wiki/Data-Model#deprecated-concepts) for more information. (New in 1.10)
skosmos:showPropertyInSearch | optional | Enables you to configure additional concept properties to be shown on the search results page e.g. skos:note, skos:broadMatch etc.
skosmos:useParamPlugin | optional | Enables you to activate a separately configured [plugin](https://github.com/NatLibFi/Skosmos/wiki/Plugins#parameterized-plugins) (New in 2.5)
skosmos:propertyOrder | optional | Set the order of properties on the concept and search result pages. See [[Setting the property order]] for details. (New in 2.7)
skosmos:usePlugin | optional | Activates a [plugin](https://github.com/NatLibFi/Skosmos/wiki/Plugins#vocabulary-specific-plugins) for the vocabulary
skosmos:fallbackLanguages | optional | Enables you to configure the order of languages used as a fallback when no label is found for a concept in the desired content language. The order is expressed as an ordered collection where the highest priority comes first e.g. ( "en" "fr" "de" ). (New in 2.0)
skosmos:marcSourceCode | optional | Enables you to set the MARC source code(s) for each language e.g. "yso/fin"@fi or "ysa" (New in 2.2)
skosmos:alphabeticalListQualifier | optional | Enables you to prepend preferred labels in alphabetical listing with qualifier values determined by the qualifier, e.g., skos:notation or skos:broader. Useful in classification systems. Note that qualifiers with single values are supported as you will get duplicate rows otherwise. (New in 2.4)


In addition to vocabularies, the `config.ttl` file also contains a classification for the vocabularies expressed as SKOS. The categorization is used to group the vocabularies shown in the front page. Currently, only a flat list of categories is supported. Each category should be a skos:Concept and should have a `skos:prefLabel` property in all the UI languages configued for Skosmos.