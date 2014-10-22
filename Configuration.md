Graphity Server is configured in [web.xml](../blob/master/src/main/webapp/WEB-INF/web.xml) (usually located at `/src/main/webapp/WEB-INF`) using `<context-param>`, for example:

        <context-param>
            <param-name>http://www.w3.org/ns/sparql-service-description#endpoint</param-name>
            <param-value>http://graphity.dydra.com/graphity/server/sparql</param-value>
        </context-param>

All context parameters can be [overridden in the servlet container](http://tomcat.apache.org/tomcat-7.0-doc/config/context.html#Defining_a_context) by using `<Context>` descriptor:

        <Context antiJARLocking="true" path="/graphity-server">
            <Parameter name="http://www.w3.org/ns/sparql-service-description#endpoint" value="http://graphity.dydra.com/graphity/server/sparql" override="false"/>
        </Context>


Currently supported parameters
------------------------------

<dl>
  <dt><samp>http://www.w3.org/ns/sparql-service-description#endpoint</samp></dt>
  <dd>SPARQL endpoint the server is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <samp><a href="http://localhost:8080/sparql">http://localhost:8080/sparql</a></samp></dd>
  <dt><samp>http://graphity.org/gs#graphStore</samp></dt>
  <dd>Graph Store the server is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <samp><a href="http://localhost:8080/service">http://localhost:8080/service</a></samp></dd>
  <dt><samp>http://jena.hpl.hp.com/Service#queryAuthUser</samp></dt>
  <dd>Username for authentication against the SPARQL endpoint/graph store (so far only HTTP Basic authentication is supported)</dd>
  <dt><samp>http://jena.hpl.hp.com/Service#queryAuthPwd</samp></dt>
  <dd>Password for authentication against the SPARQL endpoint/graph store (so far only HTTP Basic authentication is supported)</dd>
  <dt><samp>http://graphity.org/gs#preemptiveAuth</samp></dt>
  <dd>If set to <samp>true</samp>, preemptive HTTP Basic authentication for SPARQL endpoint and Graph Store is enabled. In this mode, credentials are included in the request even without challenge</dd>
  <dt><samp>http://graphity.org/gs#cacheControl</samp></dt>
  <dd>Value of <samp>Cache-Control</samp> response header for all responses</dd>
  <dt><samp>http://graphity.org/gs#resultLimit</samp></dt>
  <dd><samp>LIMIT</samp> value Graphity sets on <samp>SELECT</samp> queries executed against the local SPARQL endpoint, in order to limit the number of results</dd>
</dl>