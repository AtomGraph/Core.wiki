This document describes the use of HTTP for accessing, updating, creating and deleting resources from servers that expose their resources as Linked Data [[Linked Data](#ref-linked-data)].

# 1 Terminology

* **Server** as defined by [[HTTP](#ref-http)]
* **Request** as defined by [[HTTP](#ref-http)]
* **Content negotiation** as defined by [[HTTP](#ref-http)]
* **RDF media type** as defined by [[Media types](#ref-media-types)]
* **Request-URI** as defined by [[HTTP](#ref-http)]
* **Resource** as defined by both [[RDF](#ref-rdf-sem)] and [[HTTP](#ref-http)]
* **Description** of resource as defined by [[SPARQL](#ref-sparql)], often result of `DESCRIBE` query
* **Dataset** as defined by [[SPARQL](#ref-sparql)]
* **Service** as defined by [[SPARQLDESC](#ref-sparql-desc)]

_Context resource_ is a resource identified by Request-URI and contained in the dataset of the server. It may be non-existent, in case the dataset contains no resource identified by Request-URI.

_Internal resource_ is a resource that is defined by the authority of the server, i.e. the host component of its URI reference is equal to the host of the server. _External resource_ is a resource that is contained in the dataset of the server but is defined by external authority, i.e. the host component of its URI reference is not equal to the host of the server. External resource will never be identified by Request-URI.

_RDF representation_ is representation of resource serialized using one of RDF media types.

# 2 HTTP operations

Server MUST have only one RDF dataset. At least one RDF media type MUST be supported by the server.

## 2.1 GET

2.1.1 If context resource exists, server MUST return RDF representation of context resource description, using content negotiation to select the most appropriate one, and **200 OK** status code.

2.1.2 If there are multiple matching variants of the representation, server MUST return **text/turtle** representation.

2.1.3 If the context resource does not exist (its description is empty), server MUST return **404 Not Found** response.

## 2.2 POST

2.2.1 If context resource exists, server MUST append the RDF entity included with the request to the dataset by performing merge operation [RDF] and return **200 OK** response. Request-URI has no significance in this operation.

2.2.2 If the entity included with the request does not use one of the supported RDF media types, server MUST return **406 Not Acceptable** response.

2.2.3 If the entity included with the request is invalid in respect to its RDF media type, server MUST return **400 Bad Request** response.

2.2.4 The request RDF entity may include external RDF resources that will not be accessible by subsequent requests to the server. If such resources are not connected to any internal resources in the request entity, the server MAY choose to ignore them by excluding their descriptions from the request entity before performing the merge.

2.2.5 If the context resource does not exist (its description is empty), server MUST return **404 Not Found** response.

## 2.3 PUT

2.3.1 

## 2.4 DELETE

## 2.5 PATCH

# 3 Resource templates

# References

<dl>
  <dt><a id="ref-rdf">[RDF]</dt>
  <dd>aa</dd>
  <dt><a id="ref-sparql">[SPARQL]</a></dt>
  <dd>bb</dd>
  <dt><a id="ref-http">[HTTP]</a></dt>
  <dd><a href="http://www.w3.org/Protocols/rfc2616/rfc2616.html">http://www.w3.org/Protocols/rfc2616/rfc2616.html</a></dd>
  <dt><a id="ref-sparql-desc">[SPARQLDESC]</a></dt>
  <dd><a href="http://www.w3.org/TR/sparql11-service-description/">http://www.w3.org/TR/sparql11-service-description/</a></dd>
</dl>