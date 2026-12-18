Version history
===============

Running 5.0.0
----------------------
more to come :)


Running 4.6.1-SNAPSHOT - 2027-XX-XX
----------------------
more to come :)


Release 4.6.0 - 2026/12/18
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-450-to-460)

* [ElasticSearch] Fix typos in the messages of the connectors (URL)
* [OIDC] The response uri given to `OIDCClient` must be absolute (clear error instead of a NullPointerException of oauth2-oidc-sdk 11.39+)
* [ElasticSearch] An error closing the client of the REST connectors at stop is reported (it was lost)
* Update libs
  - influxdb-client-java 7.5.0 -> 8.0.0, with OkHttp 5 as vertigo-s3-connector : `okhttp-jvm` and `logging-interceptor` 5.5.1 are dependencies of vertigo-influxdb-connector, the OkHttp 4 of influxdb-client-java is excluded (a project using both connectors has one OkHttp)
  - jackson-datatype-jsr310 2.23.0 -> 2.23.1
  - jsch 2.28.8 -> 2.28.9
  - minio 8.5.17 -> 8.6.0 (CVE-2025-59952), with OkHttp 5 : `okhttp-jvm` 5.5.1 is a dependency of vertigo-s3-connector (the jar of `okhttp` 5 is empty for Maven, its classes are in `okhttp-jvm`)
  - mongodb-driver-sync 5.15.0 -> 5.17.0
  - neo4j / neo4j-bolt 5.26.34 -> 5.26.35
  - **neo4j-java-driver 5.28.15 -> 6.5.0 (the `Driver` given by `Neo4JConnector` : `Session.readTransaction` / `writeTransaction` are removed, replaced by `executeRead` / `executeWrite`)**
  - oauth2-oidc-sdk 11.39 -> 11.39.1
  - opensaml-saml-impl 5.2.3 -> 5.3.0


Release 4.5.0 - 2026/11/24
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-441-to-450)

* [ElasticSearch] `EmbeddedElasticSearchServer` (Testcontainers) : default image elasticsearch 9.4.3 -> 9.4.9, the latest 9.4 server image (same minor as the elasticsearch-java client)
* [SAML2] BouncyCastle forced to 1.87 (opensaml 5.2.3, the latest, brings 1.84) : a single BC version with the jsch connector (an application using both got bcprov 1.84 with bcpkix 1.87) and the CVE fixes of BC 1.85+
* [SAML2] Fix `saml.ip.metadata` : the IdP signing certificate was never found in the metadata (searched with the SP role), every SAML login failed ; a metadata without signing certificate now fails at startup
* [SAML2] Fix `nextMetadataFile` of `saml.ip.metadata` : its signing certificate was searched with the entityID of the first metadata file, not found when it is another IdP
* [SAML2] Fix `nextCertFile` of `saml.ip.metadata` : read as a file like `metadataFile` and `nextMetadataFile` (the value was parsed as the certificate content)
* [OIDC] Fix a logout before any login with `dontFailAtStartup` and a provider not reachable at startup : NullPointerException, now the same error as the login (authentication currently unavailable)
* [SAML2] New params of the SAML response checks : `clockSkewSeconds` (180), `checkAudience` (true), `checkDestination` (true), `checkInResponseTo` (false)
* **[SAML2] `cryptAssertion` (true by default) is now applied by the SAML response checks** : an IdP that does not encrypt the assertions needs `cryptAssertion=false`, the login fails otherwise with an error naming this param
* [SAML2] `saml.ip.metadata` : all the signing certificates of the IdP metadata are trusted (key rollover : the IdP publishes the current and the next ones, as with `nextCertFile`) ; a metadata file of several entities (federation) uses its only IdP, and fails at startup with none or several
* [SAML2] Params checked at startup, with a clear message : `clockSkewSeconds` from 0 to 600s, `externalUrl` absolute (`http(s)://...`) without final `/` (an empty value is no `externalUrl`)
* [SAML2] Certificate and key files read without a BOM nor the blank lines around the PEM content (a BOM failed with `Illegal base64 character`)
* Update libs
  - elasticsearch / elasticsearch-rest-high-level-client / x-pack-transport 7.17.28 -> 7.17.29 (ES 7.17 connector)
  - elasticsearch-java 9.4.3 -> 9.4.10 (kept on 9.4 : a client is only guaranteed with a server of the same major and a greater or equal minor, a 9.5 client would require ES 9.5+ servers)
  - jackson-datatype-jsr310 2.22.0 -> 2.23.0
  - bcpkix-jdk18on / bcprov-jdk18on 1.84 -> 1.87
  - jsch 0.2.26 -> 2.28.8 (same com.github.mwiede library, new numbering)
  - mongodb-driver-sync 5.8.0 -> 5.15.0
  - msal4j 1.25.0 -> 1.26.1
  - neo4j / neo4j-bolt 5.26.28 -> 5.26.34
  - neo4j-java-driver 5.28.14 -> 5.28.15
  - oauth2-oidc-sdk 11.37.2 -> 11.39
  - opensaml-saml-impl 5.1.4 -> 5.2.3
  - woodstox-core 7.2.1 -> 7.3.0


Release 4.4.1 - 2026/08/28
----------------------
* [HttpClient] Add mTLS support (client authentication) : `keyStoreUrl`, `keyStorePassword`, `keyStoreKeyAlias`, `keyStoreForceAlias`
* [HttpClient] Add `tlsProtocols` and `tlsCipherSuites` params (`;` separated) to restrict the TLS negotiation
* [HttpClient] Enforce a minimum TLS version (TLSv1.2) on every client, whatever its configuration
* [HttpClient] SSLContext is now obtained with "TLS" instead of "TLSv1.2", which excluded TLS 1.3


Release 4.4.0 - 2026/07/09
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-432-to-440)

* [OIDC] Add proxy support
* [OIDC] Add interfaces for extensibility
* [ElasticSearch] Add connector ES 9
* [ElasticSearch] Add embedded elasticSearch as testContainer (ES9 can't run embedded as simpler as ES7)
* [ElasticSearch] Rename ES7 connector package to `elasticsearch_7_17` for clarity
* [Redis] Add username parameter for ACL authentication support
* [Redis] Deprecated RedisSingleConnector no longer supports Sentinel configuration (use withJedisSentineled instead)
* New libs
  - testcontainers-elasticsearch 1.21.4 (for ES 9 connector)
* Update libs
  - neo4j 5.26.7 -> 5.26.28
  - neo4j-bolt 5.26.7 -> 5.26.28
  - neo4j.driver 5.26.3 -> 5.28.14
  - elasticsearch-java 7.17.28 -> 9.4.3
  - influxdb-client-java 7.3.0 -> 7.5.0
  - bcpkix-jdk18on 1.81 -> 1.84
  - bcprov-jdk18on 1.80 -> 1.84
  - woodstox-core 7.1.1 -> 7.2.1
  - spring-context 6.2.8 -> 6.2.19
  - javalin 6.6.0 -> 6.7.0
  - jetty 11.0.25 -> 11.0.26
  - msal4j 1.21.0 -> 1.25.0
  - jakarta.mail 2.0.1 -> 2.0.2
  - mongodb-driver-sync 5.5.1 -> 5.8.0
  - oauth2-oidc-sdk 11.25 -> 11.37.2
  - jedis 5.2.0 -> 7.5.3

Release 4.3.2 - 2025/07/10
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-431-to-432)

* [ElasticSearch] Add compatibilityMode parameter (to use 7.x connector with server ES8)
* [ElasticSearch] Correction on error message when ssl enabled without truststore
* [Redis] Fix connector for Jedis cluster
* [Connectors] Fix pom parent


Release 4.3.1 - 2025/06/13
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-430-to-431)
* [Elastic] Add basic support for Elasticsearch 8, use connector `compatibilityMode` parameter
* [saml2] Fix signature type default value (`RSA-SHA256`)
* Update libs
  - azure 1.19.1 -> 1.21.0
  - influxdb 7.2.0 -> 7.3.0
  - javalin 6.5.0 -> 6.6.0
  - jsch 0.2.18 -> 0.2.26
  - bouncycastle 1.78.1 -> 1.81
  - mongodb 5.4.0 -> 5.5.1
  - neo4j 5.25.1 -> 5.26.7
  - oauth oidc 11.23.1 -> 11.25
  - saml2 5.1.3 -> 5.1.4
  - woodstox 7.1.0 -> 7.1.1
  - spring-context 6.2.5 -> 6.2.8


Release 4.3.0 - 2025/03/27
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-420-to-430)
* [OIDC] `scopes` and `externalUrl` parameters moved to `OIDCWebAuthenticationPlugin`
* [OIDC] `loginLocaleParamName` renamed to `localeParamNameOpt` and used on logout too
* [OIDC] `OIDCDeploymentConnector.getClient()` now return an usable client (`OIDCClient`) instead of a record of parameters
* [S3] Add region parameter (mandatory for some CSP)
* [Jsch] Better error message when missing key
* [Mail] Fix port configuration (property `mail.smtp.port` instead of `mail.port`)
* [Redis] Wrap unifiedJedis to close connexions only when closing the pool
* [Elastic] Elastic deprecated Transport protocol renamed maven artifact from `transport` to `x-pack-transport`
* Update libs
  - azure msal4j 1.16.0 -> 1.19.1
  - elasticsearch 7.17.14 -> 7.17.28
  - influxdb 7.1.0 -> 7.2.0
  - javalin 6.1.6 -> 6.5.0
  - jetty 11.0.21 -> 11.0.25
  - bouncycastle bcpkix-jdk18on 1.78.1 -> 1.80
  - keycloak-servlet-filter-adapter 24.0.5 -> 25.0.3
  - mongodb -> 5.1.1 -> 5.4.0
  - neo4j 5.21.0 -> 5.25.1
  - neo4j-driver 5.22.0 -> 5.26.3
  - oidc nimbusds 11.13 -> 11.23.1
  - jedis 5.1.3 -> 5.2.0
  - s3 8.5.11 -> 8.5.17
  - opensaml 5.1.2 -> 5.1.3
  - fasterxml 6.7.0 -> 7.1.0
  - spring-context 6.1.10 -> 6.2.5


Release 4.2.0 - 2024/07/04
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-410-to-420)

* **[All] Pom declare dependencyManagment to help dependencies versions config**
* [Redis] Add analytics tag `hasLock`
* [OIDC] Add `trustStore` optional parameter
* [OIDC] Change `scopes` parameter to optional
* [OIDC] Add parameters for logout redirect
* [OIDC] Add `overrideIssuer` parameter. Usefull if your SSO uses his external url as issuer and your backchannel is by another URL.
* [OIDC] Add `loginLocaleParamName` parameter to forward user locale into login url parameter
* [Keycloak] Remove keycloak connector (deprecated)
* [S3] Add object storage S3 connector using minio lib
* Update libs 
  - azure msal4j 1.14.0 -> 1.16.0
  - elasticsearch 7.17.14 -> 7.17.22
  - codelibs.elasticsearch 7.17.9 -> 7.17.22
  - influxdb 6.10.0 -> 7.1.0
  - javalin 5.6.3 -> 6.1.6
  - jetty 11.0.18 -> 11.0.21
  - jsch com.jcraft 0.1.55 -> github.mwiede 0.2.18
  - bouncycastle bcpkix-jdk15on 1.70 ->bcpkix-jdk18on 1.78.1
  - keycloak-servlet-filter-adapter 22.0.5 -> 24.0.5
  - mail -> javax.mail 1.6.2 -> jakarta.mail 2.0.1
  - mongodb -> 4.11.0 -> 5.1.1
  - minio 8.5.10 -> 8.5.11
  - neo4j 5.13.0 -> 5.21.0
  - oidc nimbusds 11.5 -> 11.13
  - jedis 4.4.6 -> 5.1.3
  - opensaml 4.3.0 -> 5.1.2
  - woodstox 6.5.1 -> 6.7.0
  - spring-context 6.0.13 -> 6.1.10


Release 4.1.0 - 2023/11/09
----------------------
* [Redis] Extends Redis Unified connector to all mode : single, sentinels and cluster
* [Redis] Support ssl and custom truststore
* [Redis] Add util for lock using redis
* [Elastic] Add security to RHL ES connector (username/password ; apiKeyId/apiKeySecret ; ssl + truststore/truststorePassword)
  * **ssl parameter is mandatory**
* [Javalin] Protect jetty mutlipart cleaner
* [OIDC] Add support for PKCE (enabled by default)
* Update libs 
  - azure 1.13.9 -> 1.14.0
  - elasticsearch 7.17.12 -> 7.17.14
  - influxdb 6.9.0 -> 6.10.0
  - javalin 5.6.1 -> 5.6.3
  - jetty 11.0.15 -> 11.0.18
  - mongodb 4.10.2 -> 4.11.0
  - neo4j 5.10.0 -> 5.13.0
  - oidc 10.11 -> 11.5
  - redis 4.4.3 -> 4.4.3
  - spring 6.0.11 -> 6.0.13
  - keycloak 21.1.1 -> 22.0.5


Release 4.0.0 - 2023/08/17
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-360-to-400)
* [keycloak] remove deprecated connector (https://www.keycloak.org/2022/02/adapter-deprecation)
* **[ui, vega] Update jakarta namespace ( Spring 6, Javalin 5, Jetty 11 )**
* [http-client] support custom trust store
* [ifttt] remove jersey dependency
* **[Javalin] Add security limit of request size to javalin maxRequestSize (default 10Ko)**
* **[Javalin] Add sniHostCheck param** for embedded server (active by default with jetty but need to inactivate when behind a proxy)
* [Redis] Add Redis Unified connector (for cluster)
* [Elastic] Add LTS connector for v7.17 (prepare update to 8.x)
* Updated libs
  - azure 1.13.8 -> 1.13.9
  - elasticsearch 7.17.6 -> 7.17.12
  - influxdb 6.8.0 -> 6.9.0
  - javalin 5.4.2 -> 5.6.1
  - jetty-server 9.4.51 -> 11.0.15
  - mongodb 4.9.1 -> 4.10.2
  - neo4j 4.4.16 -> 5.10.0 (jdk17)
  - woodstox 6.5.0 -> 6.5.1
  - spring-context 5.3.27 -> 6.0.11
  - oauth2-oidc-sdk : 10.8 -> 10.11
  - jedis : 4.3.2 -> 4.4.3


Release 3.6.0 - 2023/05/04
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-350-to-360)
* [http-client] support custom trust store
* Updated libs
  - msal4j : 1.13.3 -> 1.13.8
  - elasticsearch : 7.17.8 -> 7.17.9
  - influxdb-client-java : 6.7.0 -> 6.8.0
  - keycloak-servlet-filter-adapter :  20.0.2 -> 21.1.1
  - mongodb : 4.8.1 -> 4.9.1
  - neo4j : 4.4.16 -> 4.4.20
  - oauth2-oidc-sdk : 10.4 -> 10.8
  - jedis : 4.3.1 -> 4.3.2
  - opensaml-saml-impl : 4.2.0 -> 4.3.0
  - spring : 5.3.24 -> 5.3.27
 

Release 3.5.0 - 2023/01/06
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-340-to-350)
* Updated libs
  - azure msal4j 1.13.1 -> 1.13.3
  - elasticsearch 7.17.6 -> 7.17.8
  - jersey 3.0.8 -> 3.1.0
  - influxdb-client-java 6.5.0 -> 6.7.0
  - javalin 4.6.4 -> 4.6.7
  - jetty-server 9.4.49.v20220914 -> 9.4.50.v20221201
  - keycloak-servlet-filter-adapter 19.0.2
  - bcpkix-jdk15on 1.64 -> 1.70
  - keycloak 19.0.2 -> 20.0.2
  - oidc 9.43.1 -> 10.4
  - mongodb 4.7.1 -> 4.8.1
  - neo4j 4.4.11 -> 4.4.16
  - neo4j-java-driver 4.4.9 -> 4.4.11
  - jedis 4.2.3 -> 4.3.1
  - opensaml-saml-impl 4.0.1 -> 4.2.0
  - spring-context 5.3.23 -> 5.3.24
  - twitter 4.0.7 -> 4.1.2
  

Release 3.4.0 - 2022/10/12
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-330-to-340)
* Add jsch connector
* Add saml2 connector
* Add oidc connector
* Updated libs
  - azure msal4j 1.11.0 -> 1.13.1
  - elasticsearch 7.16.3 -> 7.17.6
  - jersey 3.0.3 -> 3.0.8
  - influxdb-client-java 4.0.0 -> 6.5.0
  - javalin 4.3.0 -> 4.6.4
  - keycloak-servlet-filter-adapter 16.1.0 -> 19.0.2
  - mongodb 4.4.1 -> 4.7.1
  - neo4j 4.4.3 -> 4.4.11
  - neo4j-java-driver 4.4.2 -> 4.4.9
  - jedis 4.0.1 -> 4.2.3
  - spring-context 5.3.15 -> 5.3.23

Release 3.3.0 - 2022/02/03
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-320-to-330)
* Add Azure connector
* Updated libs
  - elasticsearch 7.10.2 -> 7.16.3
  - jersey 2.34 -> 3.0.3
  - influxdb-client-java 2.2.0 -> 4.0.0
  - javalin 3.13.7 -> 4.3.0
  - keycloak-servlet-filter-adapter 13.0.1 -> 16.1.0
  - mongodb 4.2.3 -> 4.4.1
  - neo4j 4.2.7 -> 4.4.3 
  - neo4j-java-driver 4.3.0 -> 4.4.2
  - jedis 3.6.0 -> 4.0.1
  - spring-context 5.3.7 -> 5.3.15
  
Release 3.2.0 - 2021/06/21
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-311-to-320)
* Add HttpClient connector
* Switch to influxDb 2
* Updated libs
  - influxdb-client-java 2.21 -> 2.2.0
  - javalin 3.13.3 -> 3.13.7
  - keycloak-servlet-filter-adapter 12.0.2 -> 13.0.1
  - mongodb 4.2.0 -> 4.2.3
  - neo4j 4.1.3 -> 4.2.7
  - neo4j-java-driver 4.1.1 -> 4.3.0
  - jedis 3.5.1 -> 3.6.0
  - spring-context 5.3.3 -> 5.3.7

Release 3.1.0 - 2021/02/05
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-300-to-310)
* Updated libs
  - elasticsearch 7.9.3 -> 7.10.2
  - jersey 2.32 -> 2.33
  - influxdb 2.20 -> 2.21
  - javalin 3.12.0 -> 3.13.3
  - keycloak-servlet-filter-adapter 11.0.3 -> 12.0.2
  - mongodb 4.1.1 -> 4.2.0
  - jedis 3.3.0 -> 3.5.1
  - spring-context 5.3.0 -> 5.3.3
  
  

Release 3.0.0 - 2020/11/20
----------------------
[Migration help](https://github.com/vertigo-io/vertigo/wiki/Vertigo-Migration-Guide#from-210-to-300)
 * First release



