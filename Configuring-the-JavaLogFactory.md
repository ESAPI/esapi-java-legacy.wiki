h2. Java 8 Configuration
To configure the JavaLogFactory for ESAPI configure the java.util.logging.LogManager instance within the jvm by specifying 

`-Djava.util.logging.config.file=path/to/configuration.properties`

An Application Restart may be required for changes to take effect.

Refer to the [java LogManager Documentation](https://docs.oracle.com/javase/8/docs/api/java/util/logging/LogManager.html) for more information on how to customize and configure Java Logging for the application.

References: [Github Issue #839](https://github.com/ESAPI/esapi-java-legacy/issues/839)