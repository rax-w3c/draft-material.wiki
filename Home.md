Welcome to the draft-material wiki! Link the pages you create from here.

# 1. Introduction

## 1.1 Purpose of the page

This page lists use cases and technologies to implement them for working with XML, RDF and JSON. Currently there is a strong focus on working with XML and RDF, but this may change in the future.

## 1.2 Structure of the page

There are two main sub sections: use cases and technology solutions. Both are sub divided further. In the use case section, there are sub types of use cases. In the technology solutions section, there are solutions grouped under certain aspects, like: is a proposed extension of the RDF technology stack or XML technology stack; is a best practice; is a tool; etc.
The aim of this structure is to detect gaps that may benefit from further standardization, best practice description or tool development. 

# 2. Use Cases

## 2.1 Data Enrichment in Digital Publishing

Owner: Christian, Quentin, Rob

What:

XML, JSON & Linked Data Challenge:

## 2.2 Data in Public Administration
Owner: Gerard

What:

XML, JSON & Linked Data Challenge:

## 2.3 Mapping of XML Dictionary Data into RDF
Owner: Timea

What:

XML, JSON & Linked Data Challenge:

## 2.4 Mapping of XML Book Content (z-bible) into RDF
Owner: Bernát

What:

XML, JSON & Linked Data Challenge:

## 2.5 Mapping of XML EAD into RDF
Owner: Gerard

What: 

XML, JSON & Linked Data Challenge:

## 2.6 Enrichment in Localization and Translation
Owner: Phil

What:

XML, JSON & Linked Data Challenge:


# 3. Solutions

## 3.1 Best Practices

### 3.2 a) Conversion from XML to RDF on the Schema Level, without Round Tripping

Owner: Timea

What:

Example:

### 3.2 b) Conversion from XML to RDF on the Schema Level, without Round Tripping
Owner: Jean-Pierre Evan

What:

Example:

### 3.3 Preparing RDF/XML for Conversion with XSLT

Owner: Martynas

What: 

Example: 



Collection of known solutions & ideas
=========
XML to RDF:
* Paper: http://archive.xmlprague.cz/2016/files/xmlprague-2016-proceedings.pdf#page=133
* Krextor: https://github.com/EIS-Bonn/krextor Paper: http://ceur-ws.org/Vol-449/ShortPaper2.pdf

RDF to XML:
* an approach could be to use SPARQL and XML templates

Round trip:
* XSParql specification:  it combines XQuery and SPARQL - https://hal.inria.fr/hal-01150623/document
* XSPARQL (http://xsparql.deri.org/) does a similar job but it's IMHO more suited for queries over XML or RDF or both at the same time, rather than transforming whole RDF graphs or whole XML documents.

Other ideas:
* Maestro edition of TopBraid Composer
* MarkLogic 