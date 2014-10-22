Graphity Server is configured in [web.xml](../blob/master/src/main/webapp/WEB-INF/web.xml) (usually located at `/src/main/webapp/WEB-INF`) using `<context-param>`, for example:

        <context-param>
            <param-name>http://www.w3.org/ns/sparql-service-description#endpoint</param-name>
            <param-value>http://graphity.dydra.com/graphity/server/sparql</param-value>
        </context-param>

Currently supported parameters
------------------------------

<dl>
  <dt><code>http://www.w3.org/ns/sparql-service-description#endpoint</code></dt>
  <dd>SPARQL endpoint the server is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <code><a href="http://localhost:8080/sparql">http://localhost:8080/sparql</a></code></dd>
  <dt><code>http://graphity.org/gs#graphStore</code></dt>
  <dd>Graph Store the server is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <code><a href="http://localhost:8080/service">http://localhost:8080/service</a></code></dd>
  <dt><code>http://jena.hpl.hp.com/Service#queryAuthUser</code></dt>
  <dd>Username for authentication against the SPARQL endpoint/graph store (so far only HTTP Basic authentication is supported)</dd>
  <dt><code>http://jena.hpl.hp.com/Service#queryAuthPwd</code></dt>
  <dd>Password for authentication against the SPARQL endpoint/graph store (so far only HTTP Basic authentication is supported)</dd>
  <dt><code>http://graphity.org/gs#preemptiveAuth</code></dt>
  <dd>If set to <samp>true</samp>, preemptive HTTP Basic authentication for SPARQL endpoint and Graph Store is enabled. In this mode, credentials are included in the request even without challenge</dd>
  <dt><code>http://graphity.org/gs#cacheControl</code></dt>
  <dd>Value of <code>Cache-Control</code> response header for all responses</dd>
  <dt><code>http://graphity.org/gs#resultLimit</code></dt>
  <dd><code>LIMIT</code> value Graphity sets on <code>SELECT</code> queries executed against the local SPARQL endpoint, in order to limit the number of results</dd>
</dl>

<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>http://www.w3.org/ns/sparql-service-description#endpoint</code></td>
      <td>SPARQL endpoint the server is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <code><a href="http://localhost:8080/sparql">http://localhost:8080/sparql</a></code>.</td>
    </tr>
    <tr>
      <td><code>http://graphity.org/gs#graphStore</code></td>
      <td>Graph Store the server is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <code><a href="http://localhost:8080/service">http://localhost:8080/service</a></code>.</td>
    </tr>
    <tr>
      <td><code>http://jena.hpl.hp.com/Service#queryAuthUser</code></td>
      <td>Username for authentication against the SPARQL endpoint (so far only HTTP Basic authentication is supported)</td>
    </tr>
    <tr>
      <td><code>http://jena.hpl.hp.com/Service#queryAuthPwd</code></td>
      <td>Password for authentication against the SPARQL endpoint (so far only HTTP Basic authentication is supported)</td>
    </tr>
    <tr>
      <td><code>http://graphity.org/gs#preemptiveAuth</code></td>
      <td>If set to <samp>true</samp>, preemptive HTTP Basic authentication for SPARQL endpoint and Graph Store is enabled. In this mode, credentials are included in the request even without challenge.</td>
    </tr>
    <tr>
      <td><code>http://graphity.org/gs#cacheControl</code></td>
      <td>Value of <code>Cache-Control</code> response header for all responses.</td>
    </tr>
    <tr>
      <td><code>http://graphity.org/gs#resultLimit</code></td>
      <td><code>LIMIT</code> value Graphity sets on <code>SELECT</code> queries executed against the local SPARQL endpoint, in order to limit the number of results</td>
    </tr>
  </tbody>
</table>