AtomGraph Core is a [Maven Web application](http://maven.apache.org/guides/mini/guide-webapp.html).
It requires [Java 1.7](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (due to the improvements in the [Locale](http://docs.oracle.com/javase/7/docs/api/java/util/Locale.html) class).

To install AtomGraph Core:
* for a stable version
  * find [the latest one on Maven](http://mvnrepository.com/artifact/com.atomgraph/core/)
* for a `SNAPSHOT` version
  * checkout the source code
  * build it as `jar` using Maven
* include a dependency in your Java project:

        <dependencies>
            <dependency>
                <groupId>com.atomgraph</groupId>
                <artifactId>core</artifactId>
                <version>2.0.0</version>
            </dependency>
        </dependencies>

Third-part Maven dependencies are discovered automatically from `pom.xml`.