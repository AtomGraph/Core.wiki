This document describes the use of HTTP for accessing, updating, creating and deleting resources from servers that expose their resources as Linked Data [[Linked Data](#ref-linked-data)].

# 1 Terminology

* **Client**, **Server**, **Request**, **Response**, **Content negotiation**, **Variant**, **Entity**, **Request-URI** as defined by [[HTTP](#ref-http)]
* **Resource** as defined by both [[RDF](#ref-rdf-sem)] and [[HTTP](#ref-http)]
* **Description** of resource and **Dataset** as defined by [[SPARQL](#ref-sparql)]
* **Service** as defined by [[SPARQLDESC](#ref-sparql-desc)]
* **RDF media type** as defined by [[MEDIATYPES](#ref-media-types)]

_Context resource_ is a resource identified by Request-URI and contained in the dataset of the server. It may be non-existent, in case the dataset contains no resource identified by Request-URI.

_External resource_ is a resource that is contained in the dataset of the server but is defined by external authority, i.e. the host component of its URI reference is not equal to the host of the server. External resource will never be identified by Request-URI, i.e. the classes of context resources and external resources are disjoint on a given server. However, external resources on one server may be context resources on another server.

_RDF representation_ is a representation of resource serialized using one of RDF media types.

# 2 HTTP method definitions

This section overrides standard HTTP method semantics with minimal Linked Data semantics based on the RDF data model. Servers MUST conform to the HTTP specification [[HTTP](#ref-http)] and use its semantics and method definitions, unless otherwise specified in this section.

Server MUST have only one dataset (but one dataset MAY have multiple servers). At least one RDF media type MUST be supported by the server.

## 2.1 GET

2.1.1 If context resource exists, server MUST return RDF representation of context resource description, using content negotiation to select the most appropriate one, and **200 OK** status code.

2.1.2 If there are multiple matching variants of the representation, server MUST return **text/turtle** representation.

2.1.3 The RDF representation MAY include relative URIs, which MUST be resolved against Request-URI as base URI.

2.1.4 If the context resource does not exist (its description is empty), server MUST return **404 Not Found** response.

## 2.2 POST

2.2.1 If context resource exists, server MUST append the RDF entity included with the request to the dataset by performing merge operation [[RDF](#ref-rdf)] and return **200 OK** response.

2.2.2 If the entity included with the request does not use one of the supported RDF media types, server MUST return **406 Not Acceptable** response.

2.2.3 If the entity included with the request is invalid in respect to its RDF media type, server MUST return **400 Bad Request** response.

2.2.4 The RDF entity included with the request MUST NOT include relative URIs. Request-URI has no significance in the merge operation. Clients can operate on operate on URIs relative to the Request-URI, but need to resolve them before the request.

2.2.5 The request RDF entity MAY include external RDF resources that will not be accessible by subsequent requests to the server. If such resources are not connected to any internal resources in the request entity, the server MAY choose to ignore them by excluding their descriptions from the request entity before performing the merge.

2.2.5 If the context resource does not exist (its description is empty), server MUST return **404 Not Found** response.

## 2.3 PUT

2.3.1 If the context resource exists, server MUST replace its description (by removing the current description from the dataset and appending the RDF entity included with the request to the dataset by performing merge operation [[RDF](#ref-rdf)]) and return **200 OK** response.

2.3.2 If the context resource does not exist, server MUST append the RDF entity included with the request to the dataset by performing merge operation [RDF] and return **201 Created** response.

2.3.3 If the entity included with the request does not use one of the supported RDF media types, server MUST return **406 Not Acceptable** response.

2.3.4 If the entity included with the request is invalid in respect to its RDF media type, server MUST return **400 Bad Request** response.

2.3.5 The RDF entity included with the request MUST NOT include relative URIs. Request-URI has no significance in the merge operation. Clients can operate on operate on URIs relative to the Request-URI, but need to resolve them before the request.

2.6.6 The request RDF entity MAY include external RDF resources that will not be accessible by subsequent requests to the server. If such resources are not connected to any internal resources in the request entity, the server MAY choose to ignore them by excluding their descriptions from the RDF request entity before performing the merge.

## 2.4 DELETE

2.4.1 If context resource exists, server MUST remove its description from the dataset and return **204 No Content** response.

2.4.2 If context resource does not exist, server MUST return **404 Not Found** response.

## 2.5 PATCH

2.5.1 SPARQL Update `INSERT`/`DELETE`

# 3 SPARQL service

3.1 If server's dataset has SPARQL service capability, server SHOULD provide SPARQL endpoint access to its dataset conforming to SPARQL Protocol [[SPARQLPROT](#ref-sparql-protocol)].

3.2 If server's dataset has SPARQL service capability, the default RDF description of context resource SHOULD be produced using `DESCRIBE` SPARQL query.

# 4 Client 

If the Linked Data server provides SPARQL service, resource templates MAY be used by the client to override default RDF representations of resources sent by the server and/or construct virtual resources on-the-fly.

In principle, servers could also use resource templates, or clients implementing resource templates could function as servers, but this should be avoided as it violates the stateless server constraint [[REST](#ref-rest)].

## Resource templates

_Resource template_ is a combination of templates of both components that define Linked Data resource:
* URI reference, in the form of URI templates [[URITEMP](#ref-uri-templates)]
* RDF description, in the form of SPARQL query templates [[SPIN](#ref-spin)]

Resource templates allow configuration of RDF descriptions for a class of resources by linking a class of SPARQL queries that generate the descriptions to a class of URI references that identify the resources.

URI templates are relative, and thus independent of the host of the server (or context path on which the server is deployed). URI templates are matched against the relative request URI, which is obtained by relativizing Request-URI against the base URI of the server. The query string _is_ included, as it is significant in resource identification.

SPIN template calls (instances of the template class) can have arguments. At execution time, the query will already have the variables declared in the argument descriptors pre-assigned with the arguments in the template call. `?this` variable has a special meaning (following the convention of SPIN): it always represents the context resource, and its value is always bound to the absolute Request-URI.

Resource templates SHOULD be defined in an ontology using OWL class restrictions [[OWL](#ref-owl)], Linked Data API vocabulary [[LDA](#ref-linked-data-api)], and SPIN vocabulary [[SPIN](#ref-spin)]. The following example defines a catch-all class of Linked Data resources on the server, as it defines a URI template matching all Request-URIs, and will result in the default `DESCRIBE` description of the resource:
```
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix lda: <http://purl.org/linked-data/api/vocab#> .
@prefix sp: <http://spinrdf.org/sp#> .
@prefix spin: <http://spinrdf.org/spin#> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .

:Resource a owl:Class ;
    rdfs:subClassOf foaf:Document ,
	[ a owl:Restriction ;
		owl:onProperty lda:uriTemplate ;
		owl:hasValue "/{path: .*}"
	] ;
    spin:constraint [ a :DescribeTemplate ] .

:DescribeTemplate a spin:Template ;
    spin:body [ a sp:Describe ;
        sp:text """DESCRIBE ?this"""^^xsd:string ] .
```

## Processing model

# References

<dl>
  <dt><a id="ref-http">[HTTP]</a></dt>
  <dd><a href="http://www.w3.org/Protocols/rfc2616/rfc2616.html">Hypertext Transfer Protocol -- HTTP/1.1</a></dd>
  <dt><a id="ref-linked-data">[LINKEDDATA]</a></dt>
  <dd><a href="http://www.w3.org/DesignIssues/LinkedData.html">Linked Data</a></dd>
  <dt><a id="ref-linked-data-api">[LDA]</a></dt>
  <dd><a href="https://code.google.com/p/linked-data-api/wiki/API_Vocabulary">Vocabulary & Configuration</a></dd>
  <dt><a id="ref-media-types">[MEDIATYPES]</a></dt>
  <dd><a href="http://www.w3.org/2008/01/rdf-media-types">Media Types Issues for Text RDF Formats</a></dd>
  <dt><a id="ref-owl">[OWL]</a></dt>
  <dd><a href="http://www.w3.org/TR/2004/REC-owl-features-20040210/">OWL Web Ontology Language
Overview</a></dd>
  <dt><a id="ref-rdf">[RDF]</dt>
  <dd><a href="http://www.w3.org/TR/rdf-mt/">RDF Semantics</a></dd>
  <dt><a id="ref-rest">[REST]</dt>
  <dd><a href="http://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm">Architectural Styles and
the Design of Network-based Software Architectures</a></dd>
  <dt><a id="ref-sparql">[SPARQL]</a></dt>
  <dd><a href="http://www.w3.org/TR/sparql11-query/">SPARQL 1.1 Query Language</a></dd>
  <dt><a id="ref-sparql-desc">[SPARQLDESC]</a></dt>
  <dd><a href="http://www.w3.org/TR/sparql11-service-description/">SPARQL 1.1 Service Description</a></dd>
  <dt><a id="ref-sparql-protocol">[SPARQLPROT]</a></dt>
  <dd><a href="http://www.w3.org/TR/rdf-sparql-protocol/">SPARQL Protocol for RDF</a></dd>
  <dt><a id="ref-spin">[SPIN]</a></dt>
  <dd><a href="http://spinrdf.org/spin.html">SPIN - Modeling Vocabulary</a></dd>
  <dt><a id="ref-uri-templates">[URITEMP]</a></dt>
  <dd><a href="http://docs.oracle.com/cd/E19798-01/821-1841/ginpw/index.html">The @Path Annotation and URI Path Templates</a></dd>
</dl>