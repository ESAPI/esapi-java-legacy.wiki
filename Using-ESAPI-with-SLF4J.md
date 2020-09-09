# Using ESAPI with SLF4J

As of ESAPI 2.2.0.0, ESAPI has supported, although some minor bugs may have kept it from being trivially usable.

This wiki page describes 2 configurations:
* SLF4J using Logback
* SLF4J using Log4J 2.x

The remainder of this page assumes you will be using ESAPI 2.2.1.1 and that you already know how to use and configure ESAPI.

## Configuring ESAPI to use SLF4J
Download [esapi-2.2.1.1-configuration.jar](https://github.com/ESAPI/esapi-java-legacy/releases/download/esapi-2.2.1.1/esapi-2.2.1.1-configuration.jar) and unjar the file to extract the ESAPI.properties file.

Place the ESAPI.properties file in a place where it will be picked up by ESAPI. Set the ESAPI property as follows to use SLF4J for logging:
`ESAPI.Logger=org.owasp.esapi.logging.slf4j.Slf4JLogFactory`


## SLF4J using Logback
This section is under development; until then see [GitHub issue #569](https://github.com/ESAPI/esapi-java-legacy/issues/569) for details.

## SLF4J using Log4J 2.x