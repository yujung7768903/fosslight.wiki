

## 에러 로그
```
/Library/Java/JavaVirtualMachines/jdk-15.0.2.jdk/Contents/Home/bin/java -Droot.dir=./service/osc -XX:TieredStopAtLevel=1 -Dspring.output.ansi.enabled=always -Dcom.sun.management.jmxremote -Dspring.jmx.enabled=true -Dspring.liveBeansView.mbeanDomain -Dspring.application.admin.enabled=true -javaagent:/Users/User/Library/Application Support/JetBrains/Toolbox/apps/IDEA-U/ch-0/222.3345.118/IntelliJ IDEA.app/Contents/lib/idea_rt.jar=58210:/Users/User/Library/Application Support/JetBrains/Toolbox/apps/IDEA-U/ch-0/222.3345.118/IntelliJ IDEA.app/Contents/bin -Dfile.encoding=UTF-8 -classpath /Users/User/Desktop/프로그래밍/fosslight/build/classes/java/main:/Users/User/Desktop/프로그래밍/fosslight/build/resources/main:/Users/User/.gradle/caches/modules-2/files-2.1/org.projectlombok/lombok/1.18.24/13a394eed5c4f9efb2a6d956e2086f1d81e857d9/lombok-1.18.24.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-batch/2.6.8/3ff362b398def5f995e8fcdcc066166bc7555e39/spring-boot-starter-batch-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-cache/2.6.8/a4258b8f6342c6daa47ea38ea0c120d83cddbba3/spring-boot-starter-cache-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-data-jpa/2.6.8/cba8f0309cd6b2300c0ed3a4fd9a351c84d86979/spring-boot-starter-data-jpa-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-integration/2.6.8/28c9f40eaac91bd7b1bb406c54b51e78312ee253/spring-boot-starter-integration-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-mail/2.6.8/612a7b51f20d4abb9a4be95a3c070ac2e915f415/spring-boot-starter-mail-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-quartz/2.6.8/e88a6fe45bf86abdbd0213d450c9571cb6ef747/spring-boot-starter-quartz-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-security/2.6.8/63d502bdd89969a9e1d7e5c5bc69ffe79df34e4e/spring-boot-starter-security-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-velocity/1.4.7.RELEASE/54ec3ea8a157dea2da1d1d731e51653ae61fbe92/spring-boot-starter-velocity-1.4.7.RELEASE.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-web/2.6.8/81a3f6bf2b072da9ab67a5a0c33d9140736c436a/spring-boot-starter-web-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-webflux/2.6.8/746f6f3e5df1aa38846b5283e721734b6132089b/spring-boot-starter-webflux-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.session/spring-session-core/2.6.3/5ec04c9edc9406c30c9551c6215ef3d56ef6d901/spring-session-core-2.6.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/mysql/mysql-connector-java/8.0.29/16bfffda393ac4fe56f0985f1f035b37d3fc48f/mysql-connector-java-8.0.29.jar:/Users/User/.gradle/caches/modules-2/files-2.1/javax.cache/cache-api/1.1.1/c56fb980eb5208bfee29a9a5b9d951aba076bd91/cache-api-1.1.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.ehcache/ehcache/3.9.2/aea012176b0892986a43a32ffa21d47aee2b31bb/ehcache-3.9.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.security/spring-security-taglibs/5.6.5/267b62bfdb11477870c5855cb184026cfce8bb50/spring-security-taglibs-5.6.5.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.security/spring-security-core/5.6.5/b40371a6ff8895f6dcd12f58cce649ad4fe1975c/spring-security-core-5.6.5.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.mybatis.spring.boot/mybatis-spring-boot-starter/2.2.2/e4aff8ef9e02358f90b361acc938be3558f29285/mybatis-spring-boot-starter-2.2.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.zaxxer/HikariCP/4.0.0/e4ad7be781090721d17e17a51c53f859fbaa9928/HikariCP-4.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.mariadb.jdbc/mariadb-java-client/2.7.2/138fb9b8caee700bf4793bc42947113a1dbc8532/mariadb-java-client-2.7.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.postgresql/postgresql/42.2.19/85cb20fe8151b6d90900d5ae5cfe0ad7c3e8f921/postgresql-42.2.19.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.spdx/tools-java/1.0.3/63ddf4353e825e211bb022b8a77ba59642a40f1e/tools-java-1.0.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.httpcomponents/httpclient/4.5.13/e5f6cae5ca7ecaac1ec2827a9e2d65ae2869cada/httpclient-4.5.13.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tomcat.embed/tomcat-embed-jasper/9.0.63/a4642054732725c2b850ff236747ddfaf4774b17/tomcat-embed-jasper-9.0.63.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.taglibs/taglibs-standard-impl/1.2.5/9b9783ccb2a323383e6e20e36d368f8997b71967/taglibs-standard-impl-1.2.5.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tiles/tiles-jsp/3.0.8/7465a65e4b3821a9785995bcb5ce2f74098ab023/tiles-jsp-3.0.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tiles/tiles-core/3.0.8/1f71d0545540ad4bd7b4d883b2ff763cffde237/tiles-core-3.0.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.commons/commons-csv/1.8/37ca9a9aa2d4be2599e55506a6d3170dd7a3df4/commons-csv-1.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.poi/poi-excelant/4.1.2/e650e49e8374af6e64886e7b7a7c2d8add383ab1/poi-excelant-4.1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.monitorjbl/xlsx-streamer/2.2.0/b75106f257fcd9bb4b5363c5f0c1874e74e22d85/xlsx-streamer-2.2.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.poi/poi-ooxml/4.1.2/87d9a22aa9a7dd26e80c360e709f7ee02e32ab3b/poi-ooxml-4.1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.poi/poi-scratchpad/4.1.2/1be379e91d3d3fb0cd11425451acdbfb0d2264e7/poi-scratchpad-4.1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.poi/poi/4.1.2/964bf41cf68bce08e4ef6b2279b559fdf8d454f4/poi-4.1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.poi/poi-ooxml-schemas/4.1.2/550cc22a598c0b0a51d1f55f8371e83c1229802d/poi-ooxml-schemas-4.1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/javax.servlet/jstl/1.2/74aca283cd4f4b4f3e425f5820cda58f44409547/jstl-1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.navercorp.lucy/lucy-xss/1.6.3/30abf9c577e524cf965b20f1d2a45d299ea1fd1c/lucy-xss-1.6.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/commons-codec/commons-codec/1.15/49d94806b6e3dc933dacbd8acb0fdbab8ebd1e5d/commons-codec-1.15.jar:/Users/User/.gradle/caches/modules-2/files-2.1/commons-io/commons-io/2.8.0/92999e26e6534606b5678014e66948286298a35c/commons-io-2.8.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/joda-time/joda-time/2.10.10/29e8126e31f41e5c12b9fe3a7eb02e704c47d70b/joda-time-2.10.10.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.google.guava/guava/30.1.1-jre/87e0fd1df874ea3cbe577702fe6f17068b790fd8/guava-30.1.1-jre.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.google.code.gson/gson/2.8.6/9180733b7df8542621dc12e21e87557e8c99b8cb/gson-2.8.6.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-boot-starter/3.0.0/5486365e263f8acca014b97efa50c3419d58e8f6/springfox-boot-starter-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.fasterxml.jackson.core/jackson-annotations/2.13.3/7198b3aac15285a49e218e08441c5f70af00fc51/jackson-annotations-2.13.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.fasterxml.jackson.dataformat/jackson-dataformat-yaml/2.13.3/9363ded5441b1fee62d5be0604035690ca759a2a/jackson-dataformat-yaml-2.13.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.fasterxml.jackson.core/jackson-databind/2.13.3/56deb9ea2c93a7a556b3afbedd616d342963464e/jackson-databind-2.13.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.fasterxml.jackson.core/jackson-core/2.13.3/a27014716e4421684416e5fa83d896ddb87002da/jackson-core-2.13.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.codehaus.jackson/jackson-mapper-asl/1.9.13/1ee2f2bed0e5dd29d1cb155a166e6f8d50bbddb7/jackson-mapper-asl-1.9.13.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.codehaus.jackson/jackson-core-asl/1.9.13/3c304d70f42f832e0a86d45bd437f692129299a4/jackson-core-asl-1.9.13.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.json/json/20210307/528c8df3757e8bcf151817b1d7b9b434f6aa08d5/json-20210307.jar:/Users/User/.gradle/caches/modules-2/files-2.1/net.minidev/json-smart/2.4.2/a7fcd0f985696c37cd3546f19c85c2ff367f2e85/json-smart-2.4.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.jcraft/jsch/0.1.55/bbd40e5aa7aa3cfad5db34965456cee738a42a50/jsch-0.1.55.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.opencsv/opencsv/4.6/b7ce164e9e75be4b5eb42fd89c9c53ebecea6729/opencsv-4.6.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.jsoup/jsoup/1.13.1/f9577f3732bb7caa4fee8aba5053158f4010c118/jsoup-1.13.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.googlecode.juniversalchardet/juniversalchardet/1.0.3/cd49678784c46aa8789c060538e0154013bb421b/juniversalchardet-1.0.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.googlecode.java-diff-utils/diffutils/1.3.0/7e060dd5b19431e6d198e91ff670644372f60fbd/diffutils-1.3.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-swagger-ui/2.10.5/6378e4b8c894fbc876055bb1b6ceb38b6da114f2/springfox-swagger-ui-2.10.5.jar:/Users/User/.gradle/caches/modules-2/files-2.1/net.sf.sociaal/xmlpull-xpp3/3.0.0.20130526/908f5092cbc5e01993feed2893376d194ceba2fd/xmlpull-xpp3-3.0.0.20130526.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.jsonwebtoken/jjwt-api/0.11.2/57c34dce3e88f2972c5c5465b6291acfb5628084/jjwt-api-0.11.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-jdbc/2.6.8/54a11916b7754326379f6e460bd98449dce6e5f8/spring-boot-starter-jdbc-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.batch/spring-batch-core/4.3.6/86b8b16e53ccd167ac27bf46bea1ebce4a3dd484/spring-batch-core-4.3.6.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter/2.6.8/d6ad2d708e9bf7ebc71f85e0b001a68d591ba2d0/spring-boot-starter-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-context-support/5.3.20/67c501ee0f6a0a93c1a1791fb9a176e1351de538/spring-context-support-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-aop/2.6.8/760513c76e22b9dacd4e038baaf9421dcfbb2f5b/spring-boot-starter-aop-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/jakarta.transaction/jakarta.transaction-api/1.3.3/c4179d48720a1e87202115fbed6089bdc4195405/jakarta.transaction-api-1.3.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/jakarta.persistence/jakarta.persistence-api/2.2.3/8f6ea5daedc614f07a3654a455660145286f024e/jakarta.persistence-api-2.2.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.hibernate/hibernate-core/5.6.9.Final/8ec2c7b13de2fbcb19feddfb3a30932bb6a8228a/hibernate-core-5.6.9.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.data/spring-data-jpa/2.6.4/21180cf5c2853453d73d372e736fbe6f5287e28a/spring-data-jpa-2.6.4.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-aspects/5.3.20/161a2ccb1d68aed17922981909081bd6d1e46628/spring-aspects-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.integration/spring-integration-core/5.5.12/4e75c9eb5be3ffb7d72a13880c5b4a1befdb36c1/spring-integration-core-5.5.12.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.sun.mail/jakarta.mail/1.6.7/319df0e9d536c1a01acdfe49b6e82b97d2393073/jakarta.mail-1.6.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-tx/5.3.20/9a4ec2249dc3523ac70e0710a64288c14fc3ff78/spring-tx-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.quartz-scheduler/quartz/2.3.2/18a6d6b5a40b77bd060b34cb9f2acadc4bae7c8a/quartz-2.3.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.security/spring-security-config/5.6.5/5ebb981672dae98b459dd9e9be5e1ae5609db269/spring-security-config-5.6.5.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.security/spring-security-web/5.6.5/180e11abbb129a2c40821e3a3d32b40a4c57132a/spring-security-web-5.6.5.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-aop/5.3.20/c82f17997ab18ecafa8d08ce34a7c7aa4a04ef9e/spring-aop-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.velocity/velocity-tools/2.0/69936384de86857018b023a8c56ae0635c56b6a0/velocity-tools-2.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/commons-digester/commons-digester/2.1/73a8001e7a54a255eef0f03521ec1805dc738ca0/commons-digester-2.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/commons-beanutils/commons-beanutils/1.9.3/c845703de334ddc6b4b3cd26835458cb1cba1f3d/commons-beanutils-1.9.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.velocity/velocity/1.7/2ceb567b8f3f21118ecdec129fe1271dbc09aa7a/velocity-1.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/commons-collections/commons-collections/3.2.2/8ad72fe39fa8c91eaaf12aadb21e0c3661fe26d5/commons-collections-3.2.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-json/2.6.8/ea3311052a96a1bf0f975334cda285769d40a6b/spring-boot-starter-json-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-webmvc/5.3.20/8ac1b72a1f5c41fdc2cb3340cd94f795af260301/spring-webmvc-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-tomcat/2.6.8/8e27a09f7099648149d40b601fc6df862772f85d/spring-boot-starter-tomcat-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-web/5.3.20/3c2fe9363760d62d5b7c9f087bb4255e3377a0b2/spring-web-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-webflux/5.3.20/4f93011f4c62be81463fe4d944c115989d465465/spring-webflux-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-reactor-netty/2.6.8/647038dc085a4006b624841b71682a9be472a2b/spring-boot-starter-reactor-netty-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-jcl/5.3.20/35119231d09863699567ce579c21512ddcbc5407/spring-jcl-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.slf4j/slf4j-api/1.7.36/6c62681a2f655b49963a5983b8b0950a6120ae14/slf4j-api-1.7.36.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.glassfish.jaxb/jaxb-runtime/2.3.6/1e6cd0e5d9f9919c8c8824fb4d310b09a978a60e/jaxb-runtime-2.3.6.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.security/spring-security-acl/5.6.5/eb668e738573d0c95fdf77870e65b8a63482f19d/spring-security-acl-5.6.5.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-context/5.3.20/517a42165221ea944c8b794154c10b69c0128281/spring-context-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-beans/5.3.20/ab88bd9e3a8307f5c0516c15d295c88ec318659/spring-beans-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-expression/5.3.20/20e179f0dfabf0a46428f22c2150c9c4850fd15d/spring-expression-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-core/5.3.20/4b88aa3c401ede3d6c8ac78ea0c646cf326ec24b/spring-core-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.security/spring-security-crypto/5.6.5/25f898dfe1c927c885086166db1e177c7b10945e/spring-security-crypto-5.6.5.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.mybatis.spring.boot/mybatis-spring-boot-autoconfigure/2.2.2/44d8e5740eb89fcdd3d4f7ce60693b87a5cdbd32/mybatis-spring-boot-autoconfigure-2.2.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.mybatis/mybatis/3.5.9/991a4095dbb95d929dfe0a18a69692fd4c614e/mybatis-3.5.9.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.mybatis/mybatis-spring/2.0.7/f10e399232df99280df56d39662c00ea33756112/mybatis-spring-2.0.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.spdx/spdx-rdf-store/1.0.3/479da36a72b6ae723eb58914c256fc827e872180/spdx-rdf-store-1.0.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.spdx/spdx-spreadsheet-store/1.0.2/48e109a7e4993f5771c69e3558a97702a2117886/spdx-spreadsheet-store-1.0.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.github.java-json-tools/json-schema-validator/2.2.14/10c42918adc1fd4454e83bb21365f30df497a076/json-schema-validator-2.2.14.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.spdx/spdx-jackson-store/1.0.2/15559f12ededebdf6558342fd1c4f9a1e222cf6/spdx-jackson-store-1.0.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.spdx/spdx-tagvalue-store/1.0.3/6e81605e695c1e8a7f21fb4d3314f990248e9996/spdx-tagvalue-store-1.0.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.spdx/java-spdx-library/1.0.9/c72f9abf27eb224ffb2105e2dd0836894e34146a/java-spdx-library-1.0.9.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.ws.xmlschema/xmlschema-core/2.2.5/789b4ad32ad7ff021c7731fa43d324c0ce8105f2/xmlschema-core-2.2.5.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.httpcomponents/httpcore/4.4.15/7f2e0c573eaa7a74bac2e89b359e1f73d92a0a1d/httpcore-4.4.15.jar:/Users/User/.gradle/caches/modules-2/files-2.1/commons-logging/commons-logging/1.2/4bfc12adfe4842bf07b657f0369c4cb522955686/commons-logging-1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tomcat.embed/tomcat-embed-core/9.0.63/f427a282d02439570f1e2af2c00376d4188c5291/tomcat-embed-core-9.0.63.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tomcat.embed/tomcat-embed-el/9.0.63/b595f0bdae0392c8b3c8592fea10023956a3f619/tomcat-embed-el-9.0.63.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.eclipse.jdt/ecj/3.18.0/4d5d0911b30db24c8eb844702c8adf8e434314ff/ecj-3.18.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tiles/tiles-servlet/3.0.8/56c7ed54e70912ef6628dca464a54a5ecac587b3/tiles-servlet-3.0.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tiles/tiles-template/3.0.8/70b396cce5516f7069d15398f07bb32c9020a5df/tiles-template-3.0.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tiles/tiles-request-jsp/1.0.7/6a9bde44749334e9ef85d0bdf854ff20641c113/tiles-request-jsp-1.0.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tiles/tiles-api/3.0.8/a3c4f741b1cf5ce578b85155cf640a932f617167/tiles-api-3.0.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.slf4j/jcl-over-slf4j/1.7.36/d877e195a05aca4a2f1ad2ff14bfec1393af4b5e/jcl-over-slf4j-1.7.36.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.ant/ant/1.8.2/fc33bf7cd8c5309dd7b81228e8626515ee42efd9/ant-1.8.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/xml-apis/xml-apis/1.4.01/3789d9fada2d3d458c4ba2de349d48780f381ee3/xml-apis-1.4.01.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.commons/commons-compress/1.21/4ec95b60d4e86b5c95a0e919cb172a0af98011ef/commons-compress-1.21.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.github.virtuald/curvesapi/1.06/159dd2e8956459a4eb0a9a6ecda9004d8d289708/curvesapi-1.06.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.commons/commons-collections4/4.4/62ebe7544cb7164d87e0637a2a6a2bdc981395e8/commons-collections4-4.4.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.commons/commons-math3/3.6.1/e4ba98f1d4b3c80ec46392f25e094a6a2e58fcbf/commons-math3-3.6.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.zaxxer/SparseBitSet/1.2/8467c813d442837fcaeddbc42cf5c5359fab4933/SparseBitSet-1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.xmlbeans/xmlbeans/3.1.0/6dac1f897dfb3e3f17fc79b18a3353b2e51c464e/xmlbeans-3.1.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.commons/commons-lang3/3.12.0/c6842c86792ff03b9f1d1fe2aab8dc23aa6c6f0e/commons-lang3-3.12.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.google.guava/failureaccess/1.0.1/1dcf1de382a0bf95a3d8b0849546c88bac1292c9/failureaccess-1.0.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.google.guava/listenablefuture/9999.0-empty-to-avoid-conflict-with-guava/b421526c5f297295adef1c886e5246c39d4ac629/listenablefuture-9999.0-empty-to-avoid-conflict-with-guava.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.google.code.findbugs/jsr305/3.0.2/25ea2e8b0c338a877313bd4672d3fe056ea78f0d/jsr305-3.0.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.checkerframework/checker-qual/3.8.0/6b83e4a33220272c3a08991498ba9dc09519f190/checker-qual-3.8.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.google.errorprone/error_prone_annotations/2.5.1/562d366678b89ce5d6b6b82c1a073880341e3fba/error_prone_annotations-2.5.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.google.j2objc/j2objc-annotations/1.3/ba035118bc8bac37d7eff77700720999acd9986d/j2objc-annotations-1.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-oas/3.0.0/e7bc9c1319cf1b64ae714a249c3db3b8fe01e42b/springfox-oas-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-swagger2/3.0.0/7bcb18d496576eff76ef7bb72684e149cbb75c1d/springfox-swagger2-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-data-rest/3.0.0/40f5e834d6696ae1d3212fa5a2d5e1ec406bedc0/springfox-data-rest-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-bean-validators/3.0.0/80c646fdebe5f2b2b337a5a686e540fee0b7304f/springfox-bean-validators-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.plugin/spring-plugin-metadata/2.0.0.RELEASE/6fb3a1fc0f05dc826687b7686ad8a5960ecdd57c/spring-plugin-metadata-2.0.0.RELEASE.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.plugin/spring-plugin-core/2.0.0.RELEASE/95fc8c13037630f4aba9c51141f535becec00fe6/spring-plugin-core-2.0.0.RELEASE.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.fasterxml/classmate/1.5.1/3fe0bed568c62df5e89f4f174c101eab25345b6c/classmate-1.5.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.yaml/snakeyaml/1.29/6d0cdafb2010f1297e574656551d7145240f6e25/snakeyaml-1.29.jar:/Users/User/.gradle/caches/modules-2/files-2.1/net.minidev/accessors-smart/2.4.2/4f09981a3c80f0766998c68d83bfd060812d5bcd/accessors-smart-2.4.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.commons/commons-text/1.3/9abf61708a66ab5e55f6169a200dbfc584b546d9/commons-text-1.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-jdbc/5.3.20/140414df1080754fcefe12921543c599e51dfbb2/spring-jdbc-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.batch/spring-batch-infrastructure/4.3.6/2705e1ecee0fda29e2a94918e55919f55138c02/spring-batch-infrastructure-4.3.6.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.micrometer/micrometer-core/1.8.6/571fa2cc3bcd0caee61b7cdcf44b09e762383cb0/micrometer-core-1.8.6.jar:/Users/User/.gradle/caches/modules-2/files-2.1/javax.batch/javax.batch-api/1.0/65392d027a6eb369fd9fcd1b75cae150e25ac03c/javax.batch-api-1.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.codehaus.jettison/jettison/1.2/765a6181653f4b05c18c7a9e8f5c1f8269bf9b2/jettison-1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-autoconfigure/2.6.8/cd1a9b61a270219ba6964fc8f4212fc80990be6/spring-boot-autoconfigure-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot/2.6.8/2bfaf71bfba3d7dcbc0ad0301a0c0aa3af8513af/spring-boot-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-starter-logging/2.6.8/8b473f1982ebd19f2fd16f7e3f65b6e8c070d0ea/spring-boot-starter-logging-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/jakarta.annotation/jakarta.annotation-api/1.3.5/59eb84ee0d616332ff44aba065f3888cf002cd2d/jakarta.annotation-api-1.3.5.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.aspectj/aspectjweaver/1.9.7/158f5c255cd3e4408e795b79f7c3fbae9b53b7ca/aspectjweaver-1.9.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.hibernate.common/hibernate-commons-annotations/5.1.2.Final/e59ffdbc6ad09eeb33507b39ffcf287679a498c8/hibernate-commons-annotations-5.1.2.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.jboss.logging/jboss-logging/3.4.3.Final/c4bd7e12a745c0e7f6cf98c45cdcdf482fd827ea/jboss-logging-3.4.3.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/net.bytebuddy/byte-buddy/1.11.22/8b4c7fa5562a09da1c2a9ab0873cb51f5034d83f/byte-buddy-1.11.22.jar:/Users/User/.gradle/caches/modules-2/files-2.1/antlr/antlr/2.7.7/83cd2cd674a217ade95a4bb83a8a14f351f48bd0/antlr-2.7.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.jboss/jandex/2.4.2.Final/1e1c385990b258ff1a24c801e84aebbacf70eb39/jandex-2.4.2.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-orm/5.3.20/4eaf36c114a3aa2d1603834cfb197b5742ccde5b/spring-orm-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.data/spring-data-commons/2.6.4/8bf118f8f249e1d9b7cd5410b7dc6482531b173b/spring-data-commons-2.6.4.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework/spring-messaging/5.3.20/b535dd4dc86acdf3a562f996185dd47d78545956/spring-messaging-5.3.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.retry/spring-retry/1.3.3/13a6f4edb1f5a8956ec6aa867757e325bc98eee7/spring-retry-1.3.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.projectreactor/reactor-core/3.4.18/29f4f3a4876a65861deffc0f7f189029bcaf7946/reactor-core-3.4.18.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.sun.activation/jakarta.activation/1.2.2/74548703f9851017ce2f556066659438019e7eb5/jakarta.activation-1.2.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.mchange/mchange-commons-java/0.2.15/6ef5abe5f1b94ac45b7b5bad42d871da4fda6bbc/mchange-commons-java-0.2.15.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.struts/struts-taglib/1.3.8/e87e9817bdf03c2367fb5f6d5ead953db2df4c21/struts-taglib-1.3.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.struts/struts-tiles/1.3.8/6d212f8ea5d908bc9906e669428b7694dff60785/struts-tiles-1.3.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.struts/struts-core/1.3.8/66178d4a9279ebb1cd1eb79c10dc204b4199f061/struts-core-1.3.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/commons-chain/commons-chain/1.1/3038bd41dcdb2b63b8c6dcc8c15f0fdf3f389012/commons-chain-1.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/commons-validator/commons-validator/1.3.1/d1fd6b1510f25e827adffcf17de3c85fa00e9391/commons-validator-1.3.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/dom4j/dom4j/1.1/690b3108a502c8f033ea87e7278aec309ffa668/dom4j-1.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/oro/oro/2.0.8/5592374f834645c4ae250f4c9fbb314c9369d698/oro-2.0.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/sslext/sslext/1.2-0/c86a7db4ac0bc450e675f3d44b3d64cdc934361b/sslext-1.2-0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/commons-lang/commons-lang/2.4/16313e02a793435009f1e458fa4af5d879f6fb11/commons-lang-2.4.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.fasterxml.jackson.datatype/jackson-datatype-jsr310/2.13.3/ad2f4c61aeb9e2a8bb5e4a3ed782cfddec52d972/jackson-datatype-jsr310-2.13.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.fasterxml.jackson.datatype/jackson-datatype-jdk8/2.13.3/d4884595d5aab5babdb00ddbd693b8fd36b5ec3c/jackson-datatype-jdk8-2.13.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.fasterxml.jackson.module/jackson-module-parameter-names/2.13.3/f71c4ecc1a403787c963f68bc619b78ce1d2687b/jackson-module-parameter-names-2.13.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tomcat.embed/tomcat-embed-websocket/9.0.63/c0bedf7bad4c0552e1805b2bc802604171c64146/tomcat-embed-websocket-9.0.63.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.projectreactor.netty/reactor-netty-http/1.0.19/bcb2d93714306e8d1235e16cc953ac2bf88ac93c/reactor-netty-http-1.0.19.jar:/Users/User/.gradle/caches/modules-2/files-2.1/jakarta.xml.bind/jakarta.xml.bind-api/2.3.3/48e3b9cfc10752fba3521d6511f4165bea951801/jakarta.xml.bind-api-2.3.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.glassfish.jaxb/txw2/2.3.6/45db7b69a8f1ec2c21eb7d4fc0ee729f53c1addc/txw2-2.3.6.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.sun.istack/istack-commons-runtime/3.0.12/cbbe1a62b0cc6c85972e99d52aaee350153dc530/istack-commons-runtime-3.0.12.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.jena/jena-arq/4.2.0/60332dc3aac602745cb110622359318b6889ea07/jena-arq-4.2.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.jena/jena-core/4.2.0/3f895f851c57491531e175d0af7b0055f4bd56d5/jena-core-4.2.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.jena/jena-base/4.2.0/32bb47ad5c365fa43352ee2fd9763f0b0fab3da2/jena-base-4.2.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.github.java-json-tools/json-schema-core/1.2.14/39d4efcf7e538684200fea15e08d47d0198c19fb/json-schema-core-1.2.14.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.github.java-json-tools/jackson-coreutils-equivalence/1.0/8b928cf1f95dc5fe6b1648f5da93befab031da19/jackson-coreutils-equivalence-1.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.sun.mail/mailapi/1.6.2/208b6439dfbe6713c384ebf54ecd62cd4423cc50/mailapi-1.6.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.googlecode.libphonenumber/libphonenumber/8.11.1/6bb6115fd5a0bf00964afec358496faea66b7db5/libphonenumber-8.11.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/net.sf.jopt-simple/jopt-simple/5.0.4/4fdac2fbe92dfad86aa6e9301736f6b4342a3f5c/jopt-simple-5.0.4.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.fasterxml.jackson.dataformat/jackson-dataformat-xml/2.13.3/ec52dc41977a927a6ff175042576d716cd55c7c5/jackson-dataformat-xml-2.13.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tiles/tiles-request-servlet/1.0.7/e9b9e3cda2a489b3292ed3a15a558b2b57ad0940/tiles-request-servlet-1.0.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tiles/tiles-autotag-core-runtime/1.2/100bd3cae1a5debf9afb4ef5c8b36c508d06326/tiles-autotag-core-runtime-1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.tiles/tiles-request-api/1.0.7/c649a9be6df263c888a2195447cd602d530cc233/tiles-request-api-1.0.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.ant/ant-launcher/1.8.2/6a5466384e7e2086b13d3d281dadaa059b0d0923/ant-launcher-1.8.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.swagger.core.v3/swagger-models/2.1.2/e7edeed6456a16d707542c003af03a594ecafe3a/swagger-models-2.1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-swagger-common/3.0.0/2e2fae840984cfcabfd50e1b4b1c23422135ba12/springfox-swagger-common-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-spring-webmvc/3.0.0/7ed22363fdfd651cd811c0b2391f16bddb91db8b/springfox-spring-webmvc-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-spring-web/3.0.0/a76f2fbe805bfd2798e20dc8f2cfbfad554d52da/springfox-spring-web-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-schema/3.0.0/32c5d6965617830ef6480fadb9030008945bcd9c/springfox-schema-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-spi/3.0.0/bae0b820d4b5a922063d34a42aaf4f763308b828/springfox-spi-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-core/3.0.0/7c3367ce577c8acd9bf64c74488c9269253516c9/springfox-core-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.springfox/springfox-spring-webflux/3.0.0/efccbcfe1d23f2ba520bd87cc156bf2b81f3568e/springfox-spring-webflux-3.0.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.swagger.core.v3/swagger-annotations/2.1.2/d407a33aa71444802c640080eb4d5f499b027f96/swagger-annotations-2.1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.swagger/swagger-models/1.5.20/fb3a23bad80c5ed84db9dd150db2cba699531458/swagger-models-1.5.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.swagger/swagger-annotations/1.5.20/16051f93ce11ca489a5313775d825f82fcc2cd6c/swagger-annotations-1.5.20.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.ow2.asm/asm/8.0.1/3f5199523fb95304b44563f5d56d9f5a07270669/asm-8.0.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.hdrhistogram/HdrHistogram/2.1.12/6eb7552156e0d517ae80cc2247be1427c8d90452/HdrHistogram-2.1.12.jar:/Users/User/.gradle/caches/modules-2/files-2.1/ch.qos.logback/logback-classic/1.2.11/4741689214e9d1e8408b206506cbe76d1c6a7d60/logback-classic-1.2.11.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.logging.log4j/log4j-to-slf4j/2.17.2/17dd0fae2747d9a28c67bc9534108823d2376b46/log4j-to-slf4j-2.17.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.slf4j/jul-to-slf4j/1.7.36/ed46d81cef9c412a88caef405b58f93a678ff2ca/jul-to-slf4j-1.7.36.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.reactivestreams/reactive-streams/1.0.3/d9fb7a7926ffa635b3dcaa5049fb2bfa25b3e7d0/reactive-streams-1.0.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.projectreactor.netty/reactor-netty-core/1.0.19/adb58ba62d297b56d6b7915a50f048eddcfc81a6/reactor-netty-core-1.0.19.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-codec-http2/4.1.77.Final/9e58eeeacc74f8ad2b2acb240b1f01d2c40159d7/netty-codec-http2-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-codec-http/4.1.77.Final/c5ac5afa9af5b4dc0e8bdbfd686979af77ebdb3c/netty-codec-http-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-resolver-dns-native-macos/4.1.77.Final/ba23bed7fd221158b5064096f9f8e286b190250c/netty-resolver-dns-native-macos-4.1.77.Final-osx-x86_64.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-resolver-dns/4.1.77.Final/aad506ab6804e2720771634e2de2a065fa678126/netty-resolver-dns-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-transport-native-epoll/4.1.77.Final/8d10e9e138dac52172dd83229bdc89197100c723/netty-transport-native-epoll-4.1.77.Final-linux-x86_64.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.httpcomponents/httpclient-cache/4.5.13/4abee263cbc9edc12393212ca3a7c89af0755b1f/httpclient-cache-4.5.13.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.thrift/libthrift/0.14.2/1dbe56c3123801f954cf8f1fd5b2f533bee459e4/libthrift-0.14.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.github.jsonld-java/jsonld-java/0.13.3/526719022e1d534c3f05f587fcc2a5c6b41ba3a8/jsonld-java-0.13.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.apicatalog/titanium-json-ld/1.1.0/12bef0c5ed7aff3d1ad5e8e815d7611c440c1671/titanium-json-ld-1.1.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.glassfish/jakarta.json/2.0.1/da6c75e591cf2a89ddc479cbdbd8fe5f41d3efc9/jakarta.json-2.0.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.jena/jena-iri/4.2.0/c96831bffcb9279ddf881631e588d07f44cea512/jena-iri-4.2.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/commons-cli/commons-cli/1.4/c51c00206bb913cd8612b24abd9fa98ae89719b1/commons-cli-1.4.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.jena/jena-shaded-guava/4.2.0/31a9d2f00a0a7e1f0c1105b84da1853b3d7101d4/jena-shaded-guava-4.2.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.github.andrewoma.dexx/collection/0.7/264efc08bdcd22126bd429aaea9efaf5158b2b90/collection-0.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.github.java-json-tools/uri-template/0.10/6e8cf7b04f5ed679c76f15e0b19918906d84dbc4/uri-template-0.10.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.github.java-json-tools/jackson-coreutils/2.0/6374371261b91b829d10f21256b2feefdf8f0a78/jackson-coreutils-2.0.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.mozilla/rhino/1.7.7.2/a7c4a9ba8b6922374580d71060ef71eafa994256/rhino-1.7.7.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.fasterxml.woodstox/woodstox-core/6.2.7/86622cfd0a9933628b6b876d0c92589148d3b42e/woodstox-core-6.2.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.codehaus.woodstox/stax2-api/4.2.1/a3f7325c52240418c2ba257b103c3c550e140c83/stax2-api-4.2.1.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.github.classgraph/classgraph/4.8.83/7be289f451cedf9e35ed97caba3953226b4e6d9/classgraph-4.8.83.jar:/Users/User/.gradle/caches/modules-2/files-2.1/ch.qos.logback/logback-core/1.2.11/a01230df5ca5c34540cdaa3ad5efb012f1f1f792/logback-core-1.2.11.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.apache.logging.log4j/log4j-api/2.17.2/f42d6afa111b4dec5d2aea0fe2197240749a4ea6/log4j-api-2.17.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-handler-proxy/4.1.77.Final/d1ac0d95b770098c46b6679fbfd417ae277012d4/netty-handler-proxy-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-handler/4.1.77.Final/47a81089de03635a27f509f3e4e13386ae1db275/netty-handler-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-codec/4.1.77.Final/4efc5f59335301d6ba0d7cd31dd10651119b03c8/netty-codec-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-transport/4.1.77.Final/2a3373bbd20d520c821f210bd5ee886788512043/netty-transport-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-buffer/4.1.77.Final/d97571f99e5e739d86824d0df99f35d295276b5f/netty-buffer-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-common/4.1.77.Final/ea0fc20f4e6178966b9d62017b7fcb83dfe0e713/netty-common-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-resolver-dns-classes-macos/4.1.77.Final/60a6b7a3d81982bcf98db89c20b04f870d2d5ea0/netty-resolver-dns-classes-macos-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-codec-dns/4.1.77.Final/a0a9bc85703efbab626fb8642e08e221b59dc604/netty-codec-dns-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-resolver/4.1.77.Final/4a239dbf8d8bb5f98aa51462c35011c0516395fd/netty-resolver-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-transport-classes-epoll/4.1.77.Final/dd70dbccbcf98382223a59044f3c08d8e9920cad/netty-transport-classes-epoll-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-transport-native-unix-common/4.1.77.Final/c95d53486414b3270d08057957c5da8e0c37e4eb/netty-transport-native-unix-common-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/javax.annotation/javax.annotation-api/1.3.2/934c04d3cfef185a8008e7bf34331b79730a9d43/javax.annotation-api-1.3.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.github.java-json-tools/msg-simple/1.2/a06afa2d5d75c98e54ab370107930978fc3f9937/msg-simple-1.2.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.netty/netty-codec-socks/4.1.77.Final/17bb510aa545fc73a18ab804c594593e32de1a1d/netty-codec-socks-4.1.77.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/com.github.java-json-tools/btf/1.3/6cf5405e214cbc83337a107cdef8401fb6aa6383/btf-1.3.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-devtools/2.6.8/fd18923f2d859ead520780867be682248eb2d4a5/spring-boot-devtools-2.6.8.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.jsonwebtoken/jjwt-jackson/0.10.7/52b5a612da95a0c0edc867ccac65bb0f6762ed7b/jjwt-jackson-0.10.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/io.jsonwebtoken/jjwt-impl/0.10.7/49cf3b0b6f10eb024104ae39c111c1fd0cd3be64/jjwt-impl-0.10.7.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.mapstruct/mapstruct/1.3.1.Final/6ab184bbc7a7029738277a244e4c535fcdc3f558/mapstruct-1.3.1.Final.jar:/Users/User/.gradle/caches/modules-2/files-2.1/org.latencyutils/LatencyUtils/2.0.3/769c0b82cb2421c8256300e907298a9410a2a3d3/LatencyUtils-2.0.3.jar oss.fosslight.FOSSLightApplication
17:22:33.879 [Thread-0] DEBUG org.springframework.boot.devtools.restart.classloader.RestartClassLoader - Created RestartClassLoader org.springframework.boot.devtools.restart.classloader.RestartClassLoader@1c674d8

 _______  _______  _______  _______  ___      ___   _______  __   __  _______ 
|       ||       ||       ||       ||   |    |   | |       ||  | |  ||       |
|    ___||   _   ||  _____||  _____||   |    |   | |    ___||  |_|  ||_     _|
|   |___ |  | |  || |_____ | |_____ |   |    |   | |   | __ |       |  |   |  
|    ___||  |_|  ||_____  ||_____  ||   |___ |   | |   ||  ||       |  |   |  
|   |    |       | _____| | _____| ||       ||   | |   |_| ||   _   |  |   |  
|___|    |_______||_______||_______||_______||___| |_______||__| |__|  |___|  

INFO  22-08-07 17:22:34[restartedMain] [oss.fosslight.FOSSLightApplication:55] - Starting FOSSLightApplication using Java 15.0.2 on MacBook-Air-2.local with PID 19929 (/Users/User/Desktop/프로그래밍/fosslight/build/classes/java/main started by User in /Users/User/Desktop/프로그래밍/fosslight)
INFO  22-08-07 17:22:34[restartedMain] [oss.fosslight.FOSSLightApplication:645] - No active profile set, falling back to 1 default profile: "default"
INFO  22-08-07 17:22:34[restartedMain] [o.s.b.d.e.DevToolsPropertyDefaultsPostProcessor:255] - Devtools property defaults active! Set 'spring.devtools.add-properties' to 'false' to disable
INFO  22-08-07 17:22:34[restartedMain] [o.s.b.d.e.DevToolsPropertyDefaultsPostProcessor:255] - For additional web related logging consider setting the 'logging.level.web' property to 'DEBUG'
INFO  22-08-07 17:22:36[restartedMain] [o.s.d.r.c.RepositoryConfigurationDelegate:132] - Bootstrapping Spring Data JPA repositories in DEFAULT mode.
INFO  22-08-07 17:22:36[restartedMain] [o.s.d.r.c.RepositoryConfigurationDelegate:201] - Finished Spring Data repository scanning in 31 ms. Found 0 JPA repository interfaces.
INFO  22-08-07 17:22:37[restartedMain] [o.s.i.c.DefaultConfiguringBeanFactoryPostProcessor:292] - No bean named 'errorChannel' has been explicitly defined. Therefore, a default PublishSubscribeChannel will be created.
INFO  22-08-07 17:22:37[restartedMain] [o.s.i.c.DefaultConfiguringBeanFactoryPostProcessor:292] - No bean named 'integrationHeaderChannelRegistry' has been explicitly defined. Therefore, a default DefaultHeaderChannelRegistry will be created.
INFO  22-08-07 17:22:38[restartedMain] [o.s.c.s.PostProcessorRegistrationDelegate$BeanPostProcessorChecker:376] - Bean 'org.springframework.integration.config.IntegrationManagementConfiguration' of type [org.springframework.integration.config.IntegrationManagementConfiguration] is not eligible for getting processed by all BeanPostProcessors (for example: not eligible for auto-proxying)
INFO  22-08-07 17:22:38[restartedMain] [o.s.c.s.PostProcessorRegistrationDelegate$BeanPostProcessorChecker:376] - Bean 'integrationChannelResolver' of type [org.springframework.integration.support.channel.BeanFactoryChannelResolver] is not eligible for getting processed by all BeanPostProcessors (for example: not eligible for auto-proxying)
INFO  22-08-07 17:22:39[restartedMain] [o.s.b.w.e.tomcat.TomcatWebServer:108] - Tomcat initialized with port(s): 8180 (http)
INFO  22-08-07 17:22:39[restartedMain] [o.s.b.w.s.c.ServletWebServerApplicationContext:290] - Root WebApplicationContext: initialization completed in 5232 ms
INFO  22-08-07 17:22:41[restartedMain] [o.e.s.o.t.o.p.UpfrontAllocatingPageSource:149] - Allocating 10.0MB in chunks
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.core.EhcacheManager:305] - Cache 'licenseInfoCache' created in EhcacheManager.
INFO  22-08-07 17:22:41[restartedMain] [o.e.s.o.t.o.p.UpfrontAllocatingPageSource:149] - Allocating 10.0MB in chunks
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.core.EhcacheManager:305] - Cache 'autocompleteVulnerabilityCache' created in EhcacheManager.
INFO  22-08-07 17:22:41[restartedMain] [o.e.s.o.t.o.p.UpfrontAllocatingPageSource:149] - Allocating 10.0MB in chunks
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.core.EhcacheManager:305] - Cache 'autocompleteProjectCache' created in EhcacheManager.
INFO  22-08-07 17:22:41[restartedMain] [o.e.s.o.t.o.p.UpfrontAllocatingPageSource:149] - Allocating 10.0MB in chunks
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.core.EhcacheManager:305] - Cache 'tlshDistanceCache' created in EhcacheManager.
INFO  22-08-07 17:22:41[restartedMain] [o.e.s.o.t.o.p.UpfrontAllocatingPageSource:149] - Allocating 10.0MB in chunks
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.core.EhcacheManager:305] - Cache 'autocompleteCache' created in EhcacheManager.
INFO  22-08-07 17:22:41[restartedMain] [o.e.s.o.t.o.p.UpfrontAllocatingPageSource:149] - Allocating 10.0MB in chunks
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.core.EhcacheManager:305] - Cache 'ossInfoCache' created in EhcacheManager.
INFO  22-08-07 17:22:41[restartedMain] [o.e.s.o.t.o.p.UpfrontAllocatingPageSource:149] - Allocating 10.0MB in chunks
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.core.EhcacheManager:305] - Cache 'tlshDistanceDbCache' created in EhcacheManager.
INFO  22-08-07 17:22:41[restartedMain] [o.e.s.o.t.o.p.UpfrontAllocatingPageSource:149] - Allocating 10.0MB in chunks
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.core.EhcacheManager:305] - Cache 'tlshDistanceDbCache2' created in EhcacheManager.
INFO  22-08-07 17:22:41[restartedMain] [o.e.s.o.t.o.p.UpfrontAllocatingPageSource:149] - Allocating 10.0MB in chunks
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.core.EhcacheManager:305] - Cache 'tlshFindOssInfoCache' created in EhcacheManager.
INFO  22-08-07 17:22:41[restartedMain] [o.e.s.o.t.o.p.UpfrontAllocatingPageSource:149] - Allocating 10.0MB in chunks
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.core.EhcacheManager:305] - Cache 'autocompletePartnerCache' created in EhcacheManager.
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=licenseInfoCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=autocompleteVulnerabilityCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=tlshDistanceDbCache2
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=autocompleteProjectCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=tlshDistanceCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=tlshFindOssInfoCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=autocompleteCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=ossInfoCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=tlshDistanceDbCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=autocompletePartnerCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=licenseInfoCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=autocompleteVulnerabilityCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=tlshDistanceDbCache2
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=autocompleteProjectCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=tlshDistanceCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=tlshFindOssInfoCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=autocompleteCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=ossInfoCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=tlshDistanceDbCache
INFO  22-08-07 17:22:41[restartedMain] [org.ehcache.jsr107.Eh107CacheManager:389] - Registering Ehcache MBean javax.cache:type=CacheStatistics,CacheManager=file./Users/User/Desktop/프로그래밍/fosslight/build/resources/main/ehcache.xml,Cache=autocompletePartnerCache
INFO  22-08-07 17:22:41[restartedMain] [com.zaxxer.hikari.HikariDataSource:110] - HikariPool-1 - Starting...
INFO  22-08-07 17:22:42[restartedMain] [com.zaxxer.hikari.HikariDataSource:123] - HikariPool-1 - Start completed.
INFO  22-08-07 17:22:42[restartedMain] [o.h.jpa.internal.util.LogHelper:31] - HHH000204: Processing PersistenceUnitInfo [name: default]
INFO  22-08-07 17:22:42[restartedMain] [org.hibernate.Version:44] - HHH000412: Hibernate ORM core version 5.6.9.Final
INFO  22-08-07 17:22:42[restartedMain] [o.h.annotations.common.Version:56] - HCANN000001: Hibernate Commons Annotations {5.1.2.Final}
INFO  22-08-07 17:22:42[restartedMain] [org.hibernate.dialect.Dialect:175] - HHH000400: Using dialect: org.hibernate.dialect.MySQLDialect
INFO  22-08-07 17:22:43[restartedMain] [o.h.e.t.j.p.i.JtaPlatformInitiator:52] - HHH000490: Using JtaPlatform implementation: [org.hibernate.engine.transaction.jta.platform.internal.NoJtaPlatform]
INFO  22-08-07 17:22:43[restartedMain] [o.s.o.j.LocalContainerEntityManagerFactoryBean:437] - Initialized JPA EntityManagerFactory for persistence unit 'default'
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/js/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/js/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/css/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/css/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/images/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/images/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/template/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/template/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/font/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/font/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/imageView/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/imageView/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/mobile/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/mobile/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/attach/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/attach/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/sample/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/sample/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/favicon.ico']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/favicon.ico']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/robots.txt']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/robots.txt']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/healthCheck']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/healthCheck']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/v2/api-docs']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/v2/api-docs']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/swagger-resources/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/swagger-resources/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/swagger-ui.html']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/swagger-ui.html']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/webjars/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/webjars/**']
WARN  22-08-07 17:22:50[restartedMain] [o.s.s.c.a.web.builders.WebSecurity:294] - You are asking Spring Security to ignore Ant [pattern='/swagger/**']. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:52] - Will not secure Ant [pattern='/swagger/**']
INFO  22-08-07 17:22:50[restartedMain] [o.s.s.web.DefaultSecurityFilterChain:55] - Will secure any request with [org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter@72440a53, org.springframework.security.web.context.SecurityContextPersistenceFilter@778b86a7, org.springframework.security.web.header.HeaderWriterFilter@28da6bfe, org.springframework.security.web.authentication.logout.LogoutFilter@27e8e040, org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter@f76fdfc, org.springframework.security.web.savedrequest.RequestCacheAwareFilter@57f2c722, org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter@550976b1, org.springframework.security.web.authentication.AnonymousAuthenticationFilter@757da66, org.springframework.security.web.session.SessionManagementFilter@3dd03720, org.springframework.security.web.access.ExceptionTranslationFilter@665906d7, org.springframework.security.web.access.intercept.FilterSecurityInterceptor@54378624]
INFO  22-08-07 17:22:51[restartedMain] [o.s.b.d.a.OptionalLiveReloadServer:58] - LiveReload server is running on port 35729
INFO  22-08-07 17:22:55[restartedMain] [o.s.i.endpoint.EventDrivenConsumer:174] - Adding {logging-channel-adapter:_org.springframework.integration.errorLogger} as a subscriber to the 'errorChannel' channel
INFO  22-08-07 17:22:55[restartedMain] [o.s.i.c.PublishSubscribeChannel:174] - Channel 'application.errorChannel' has 1 subscriber(s).
INFO  22-08-07 17:22:55[restartedMain] [o.s.i.endpoint.EventDrivenConsumer:292] - started bean '_org.springframework.integration.errorLogger'
INFO  22-08-07 17:22:55[restartedMain] [o.s.b.w.e.tomcat.TomcatWebServer:220] - Tomcat started on port(s): 8180 (http) with context path ''
WARN  22-08-07 17:23:03[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:04[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:05[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:05[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:05[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:05[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:05[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:05[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
WARN  22-08-07 17:23:05[restartedMain] [s.d.s.r.o.OperationImplicitParameterReader:170] - Unable to interpret the implicit parameter configuration with dataType: String, dataTypeClass: class java.lang.Void
INFO  22-08-07 17:23:05[restartedMain] [o.s.s.quartz.SchedulerFactoryBean:729] - Starting Quartz Scheduler now
INFO  22-08-07 17:23:05[restartedMain] [oss.fosslight.FOSSLightApplication:61] - Started FOSSLightApplication in 31.435 seconds (JVM running for 33.273)
INFO  22-08-07 17:23:05[restartedMain] [oss.fosslight.FOSSLightApplication:72] - ========================== Memory Info ==========================
INFO  22-08-07 17:23:05[restartedMain] [oss.fosslight.FOSSLightApplication:73] - Free memory: 90 MB
INFO  22-08-07 17:23:05[restartedMain] [oss.fosslight.FOSSLightApplication:74] - Allocated memory: 187 MB
INFO  22-08-07 17:23:05[restartedMain] [oss.fosslight.FOSSLightApplication:75] - Max memory: 2,048 MB
INFO  22-08-07 17:23:05[restartedMain] [oss.fosslight.FOSSLightApplication:76] - Total free memory: 1,951 MB
INFO  22-08-07 17:23:05[restartedMain] [oss.fosslight.FOSSLightApplication:77] - =================================================================

INFO  22-08-07 17:25:09[http-nio-8180-exec-2] [o.s.web.servlet.DispatcherServlet:525] - Initializing Servlet 'dispatcherServlet'
INFO  22-08-07 17:25:09[http-nio-8180-exec-2] [o.s.web.servlet.DispatcherServlet:547] - Completed initialization in 34 ms
ERROR 22-08-07 17:30:21[http-nio-8180-exec-5] [o.fosslight.controller.OssController:168] - 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
org.springframework.jdbc.BadSqlGrammarException: 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at org.springframework.jdbc.support.SQLExceptionSubclassTranslator.doTranslate(SQLExceptionSubclassTranslator.java:93)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:70)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:79)
	at org.mybatis.spring.MyBatisExceptionTranslator.translateExceptionIfPossible(MyBatisExceptionTranslator.java:91)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:441)
	at com.sun.proxy.$Proxy161.selectOne(Unknown Source)
	at org.mybatis.spring.SqlSessionTemplate.selectOne(SqlSessionTemplate.java:160)
	at org.apache.ibatis.binding.MapperMethod.execute(MapperMethod.java:87)
	at org.apache.ibatis.binding.MapperProxy$PlainMethodInvoker.invoke(MapperProxy.java:145)
	at org.apache.ibatis.binding.MapperProxy.invoke(MapperProxy.java:86)
	at com.sun.proxy.$Proxy183.selectOssMasterTotalCount(Unknown Source)
	at oss.fosslight.service.impl.OssServiceImpl.getOssMasterList(OssServiceImpl.java:112)
	at oss.fosslight.service.impl.OssServiceImpl$$FastClassBySpringCGLIB$$d92b109b.invoke(<generated>)
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
	at org.springframework.aop.framework.CglibAopProxy.invokeMethod(CglibAopProxy.java:386)
	at org.springframework.aop.framework.CglibAopProxy.access$000(CglibAopProxy.java:85)
	at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:704)
	at oss.fosslight.service.impl.OssServiceImpl$$EnhancerBySpringCGLIB$$d0c76029.getOssMasterList(<generated>)
	at oss.fosslight.controller.OssController.listAjax(OssController.java:166)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.springframework.web.method.support.InvocableHandlerMethod.doInvoke(InvocableHandlerMethod.java:205)
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:150)
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:117)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandlerMethod(RequestMappingHandlerAdapter.java:895)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:808)
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:87)
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:1067)
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:963)
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1006)
	at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:898)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:655)
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:883)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:764)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:227)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:327)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.invoke(FilterSecurityInterceptor.java:115)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.doFilter(FilterSecurityInterceptor.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:122)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:116)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:126)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AnonymousAuthenticationFilter.doFilter(AnonymousAuthenticationFilter.java:109)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter.doFilter(SecurityContextHolderAwareRequestFilter.java:149)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.savedrequest.RequestCacheAwareFilter.doFilter(RequestCacheAwareFilter.java:63)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:219)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:213)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:103)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:89)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.header.HeaderWriterFilter.doHeadersAfter(HeaderWriterFilter.java:90)
	at org.springframework.security.web.header.HeaderWriterFilter.doFilterInternal(HeaderWriterFilter.java:75)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:110)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:80)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter.doFilterInternal(WebAsyncManagerIntegrationFilter.java:55)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.FilterChainProxy.doFilterInternal(FilterChainProxy.java:211)
	at org.springframework.security.web.FilterChainProxy.doFilter(FilterChainProxy.java:183)
	at org.springframework.web.filter.DelegatingFilterProxy.invokeDelegate(DelegatingFilterProxy.java:354)
	at org.springframework.web.filter.DelegatingFilterProxy.doFilter(DelegatingFilterProxy.java:267)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.web.filter.CharacterEncodingFilter.doFilterInternal(CharacterEncodingFilter.java:201)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at oss.fosslight.common.CorsFilter.doFilter(CorsFilter.java:40)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:197)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:97)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:541)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:135)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:92)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:78)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:360)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:399)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:65)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:890)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1743)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1191)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:659)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.base/java.lang.Thread.run(Thread.java:832)
Caused by: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:120)
	at com.mysql.cj.jdbc.exceptions.SQLExceptionsMapping.translateException(SQLExceptionsMapping.java:122)
	at com.mysql.cj.jdbc.ClientPreparedStatement.executeInternal(ClientPreparedStatement.java:916)
	at com.mysql.cj.jdbc.ClientPreparedStatement.execute(ClientPreparedStatement.java:354)
	at com.zaxxer.hikari.pool.ProxyPreparedStatement.execute(ProxyPreparedStatement.java:44)
	at com.zaxxer.hikari.pool.HikariProxyPreparedStatement.execute(HikariProxyPreparedStatement.java)
	at org.apache.ibatis.executor.statement.PreparedStatementHandler.query(PreparedStatementHandler.java:64)
	at org.apache.ibatis.executor.statement.RoutingStatementHandler.query(RoutingStatementHandler.java:79)
	at org.apache.ibatis.executor.SimpleExecutor.doQuery(SimpleExecutor.java:63)
	at org.apache.ibatis.executor.BaseExecutor.queryFromDatabase(BaseExecutor.java:325)
	at org.apache.ibatis.executor.BaseExecutor.query(BaseExecutor.java:156)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:109)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:89)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:151)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:145)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:140)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectOne(DefaultSqlSession.java:76)
	at jdk.internal.reflect.GeneratedMethodAccessor230.invoke(Unknown Source)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:427)
	... 97 common frames omitted
ERROR 22-08-07 17:30:23[http-nio-8180-exec-10] [o.fosslight.controller.OssController:168] - 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
org.springframework.jdbc.BadSqlGrammarException: 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at org.springframework.jdbc.support.SQLExceptionSubclassTranslator.doTranslate(SQLExceptionSubclassTranslator.java:93)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:70)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:79)
	at org.mybatis.spring.MyBatisExceptionTranslator.translateExceptionIfPossible(MyBatisExceptionTranslator.java:91)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:441)
	at com.sun.proxy.$Proxy161.selectOne(Unknown Source)
	at org.mybatis.spring.SqlSessionTemplate.selectOne(SqlSessionTemplate.java:160)
	at org.apache.ibatis.binding.MapperMethod.execute(MapperMethod.java:87)
	at org.apache.ibatis.binding.MapperProxy$PlainMethodInvoker.invoke(MapperProxy.java:145)
	at org.apache.ibatis.binding.MapperProxy.invoke(MapperProxy.java:86)
	at com.sun.proxy.$Proxy183.selectOssMasterTotalCount(Unknown Source)
	at oss.fosslight.service.impl.OssServiceImpl.getOssMasterList(OssServiceImpl.java:112)
	at oss.fosslight.service.impl.OssServiceImpl$$FastClassBySpringCGLIB$$d92b109b.invoke(<generated>)
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
	at org.springframework.aop.framework.CglibAopProxy.invokeMethod(CglibAopProxy.java:386)
	at org.springframework.aop.framework.CglibAopProxy.access$000(CglibAopProxy.java:85)
	at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:704)
	at oss.fosslight.service.impl.OssServiceImpl$$EnhancerBySpringCGLIB$$d0c76029.getOssMasterList(<generated>)
	at oss.fosslight.controller.OssController.listAjax(OssController.java:166)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.springframework.web.method.support.InvocableHandlerMethod.doInvoke(InvocableHandlerMethod.java:205)
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:150)
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:117)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandlerMethod(RequestMappingHandlerAdapter.java:895)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:808)
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:87)
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:1067)
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:963)
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1006)
	at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:898)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:655)
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:883)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:764)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:227)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:327)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.invoke(FilterSecurityInterceptor.java:115)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.doFilter(FilterSecurityInterceptor.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:122)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:116)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:126)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AnonymousAuthenticationFilter.doFilter(AnonymousAuthenticationFilter.java:109)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter.doFilter(SecurityContextHolderAwareRequestFilter.java:149)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.savedrequest.RequestCacheAwareFilter.doFilter(RequestCacheAwareFilter.java:63)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:219)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:213)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:103)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:89)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.header.HeaderWriterFilter.doHeadersAfter(HeaderWriterFilter.java:90)
	at org.springframework.security.web.header.HeaderWriterFilter.doFilterInternal(HeaderWriterFilter.java:75)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:110)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:80)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter.doFilterInternal(WebAsyncManagerIntegrationFilter.java:55)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.FilterChainProxy.doFilterInternal(FilterChainProxy.java:211)
	at org.springframework.security.web.FilterChainProxy.doFilter(FilterChainProxy.java:183)
	at org.springframework.web.filter.DelegatingFilterProxy.invokeDelegate(DelegatingFilterProxy.java:354)
	at org.springframework.web.filter.DelegatingFilterProxy.doFilter(DelegatingFilterProxy.java:267)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.web.filter.CharacterEncodingFilter.doFilterInternal(CharacterEncodingFilter.java:201)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at oss.fosslight.common.CorsFilter.doFilter(CorsFilter.java:40)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:197)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:97)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:541)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:135)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:92)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:78)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:360)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:399)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:65)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:890)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1743)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1191)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:659)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.base/java.lang.Thread.run(Thread.java:832)
Caused by: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:120)
	at com.mysql.cj.jdbc.exceptions.SQLExceptionsMapping.translateException(SQLExceptionsMapping.java:122)
	at com.mysql.cj.jdbc.ClientPreparedStatement.executeInternal(ClientPreparedStatement.java:916)
	at com.mysql.cj.jdbc.ClientPreparedStatement.execute(ClientPreparedStatement.java:354)
	at com.zaxxer.hikari.pool.ProxyPreparedStatement.execute(ProxyPreparedStatement.java:44)
	at com.zaxxer.hikari.pool.HikariProxyPreparedStatement.execute(HikariProxyPreparedStatement.java)
	at org.apache.ibatis.executor.statement.PreparedStatementHandler.query(PreparedStatementHandler.java:64)
	at org.apache.ibatis.executor.statement.RoutingStatementHandler.query(RoutingStatementHandler.java:79)
	at org.apache.ibatis.executor.SimpleExecutor.doQuery(SimpleExecutor.java:63)
	at org.apache.ibatis.executor.BaseExecutor.queryFromDatabase(BaseExecutor.java:325)
	at org.apache.ibatis.executor.BaseExecutor.query(BaseExecutor.java:156)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:109)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:89)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:151)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:145)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:140)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectOne(DefaultSqlSession.java:76)
	at jdk.internal.reflect.GeneratedMethodAccessor230.invoke(Unknown Source)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:427)
	... 97 common frames omitted
WARN  22-08-07 17:30:49[http-nio-8180-exec-6] [o.fosslight.controller.OssController:1078] - Same OSS, version already exists.:sample v1.0
WARN  22-08-07 17:30:50[http-nio-8180-exec-6] [o.fosslight.controller.OssController:1078] - Same OSS, version already exists.:hi v2
ERROR 22-08-07 17:31:00[http-nio-8180-exec-1] [o.fosslight.controller.OssController:168] - 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
org.springframework.jdbc.BadSqlGrammarException: 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at org.springframework.jdbc.support.SQLExceptionSubclassTranslator.doTranslate(SQLExceptionSubclassTranslator.java:93)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:70)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:79)
	at org.mybatis.spring.MyBatisExceptionTranslator.translateExceptionIfPossible(MyBatisExceptionTranslator.java:91)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:441)
	at com.sun.proxy.$Proxy161.selectOne(Unknown Source)
	at org.mybatis.spring.SqlSessionTemplate.selectOne(SqlSessionTemplate.java:160)
	at org.apache.ibatis.binding.MapperMethod.execute(MapperMethod.java:87)
	at org.apache.ibatis.binding.MapperProxy$PlainMethodInvoker.invoke(MapperProxy.java:145)
	at org.apache.ibatis.binding.MapperProxy.invoke(MapperProxy.java:86)
	at com.sun.proxy.$Proxy183.selectOssMasterTotalCount(Unknown Source)
	at oss.fosslight.service.impl.OssServiceImpl.getOssMasterList(OssServiceImpl.java:112)
	at oss.fosslight.service.impl.OssServiceImpl$$FastClassBySpringCGLIB$$d92b109b.invoke(<generated>)
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
	at org.springframework.aop.framework.CglibAopProxy.invokeMethod(CglibAopProxy.java:386)
	at org.springframework.aop.framework.CglibAopProxy.access$000(CglibAopProxy.java:85)
	at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:704)
	at oss.fosslight.service.impl.OssServiceImpl$$EnhancerBySpringCGLIB$$d0c76029.getOssMasterList(<generated>)
	at oss.fosslight.controller.OssController.listAjax(OssController.java:166)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.springframework.web.method.support.InvocableHandlerMethod.doInvoke(InvocableHandlerMethod.java:205)
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:150)
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:117)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandlerMethod(RequestMappingHandlerAdapter.java:895)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:808)
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:87)
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:1067)
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:963)
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1006)
	at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:898)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:655)
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:883)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:764)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:227)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:327)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.invoke(FilterSecurityInterceptor.java:115)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.doFilter(FilterSecurityInterceptor.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:122)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:116)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:126)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AnonymousAuthenticationFilter.doFilter(AnonymousAuthenticationFilter.java:109)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter.doFilter(SecurityContextHolderAwareRequestFilter.java:149)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.savedrequest.RequestCacheAwareFilter.doFilter(RequestCacheAwareFilter.java:63)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:219)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:213)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:103)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:89)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.header.HeaderWriterFilter.doHeadersAfter(HeaderWriterFilter.java:90)
	at org.springframework.security.web.header.HeaderWriterFilter.doFilterInternal(HeaderWriterFilter.java:75)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:110)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:80)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter.doFilterInternal(WebAsyncManagerIntegrationFilter.java:55)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.FilterChainProxy.doFilterInternal(FilterChainProxy.java:211)
	at org.springframework.security.web.FilterChainProxy.doFilter(FilterChainProxy.java:183)
	at org.springframework.web.filter.DelegatingFilterProxy.invokeDelegate(DelegatingFilterProxy.java:354)
	at org.springframework.web.filter.DelegatingFilterProxy.doFilter(DelegatingFilterProxy.java:267)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.web.filter.CharacterEncodingFilter.doFilterInternal(CharacterEncodingFilter.java:201)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at oss.fosslight.common.CorsFilter.doFilter(CorsFilter.java:40)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:197)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:97)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:541)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:135)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:92)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:78)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:360)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:399)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:65)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:890)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1743)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1191)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:659)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.base/java.lang.Thread.run(Thread.java:832)
Caused by: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:120)
	at com.mysql.cj.jdbc.exceptions.SQLExceptionsMapping.translateException(SQLExceptionsMapping.java:122)
	at com.mysql.cj.jdbc.ClientPreparedStatement.executeInternal(ClientPreparedStatement.java:916)
	at com.mysql.cj.jdbc.ClientPreparedStatement.execute(ClientPreparedStatement.java:354)
	at com.zaxxer.hikari.pool.ProxyPreparedStatement.execute(ProxyPreparedStatement.java:44)
	at com.zaxxer.hikari.pool.HikariProxyPreparedStatement.execute(HikariProxyPreparedStatement.java)
	at org.apache.ibatis.executor.statement.PreparedStatementHandler.query(PreparedStatementHandler.java:64)
	at org.apache.ibatis.executor.statement.RoutingStatementHandler.query(RoutingStatementHandler.java:79)
	at org.apache.ibatis.executor.SimpleExecutor.doQuery(SimpleExecutor.java:63)
	at org.apache.ibatis.executor.BaseExecutor.queryFromDatabase(BaseExecutor.java:325)
	at org.apache.ibatis.executor.BaseExecutor.query(BaseExecutor.java:156)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:109)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:89)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:151)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:145)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:140)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectOne(DefaultSqlSession.java:76)
	at jdk.internal.reflect.GeneratedMethodAccessor230.invoke(Unknown Source)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:427)
	... 97 common frames omitted
ERROR 22-08-07 17:31:17[http-nio-8180-exec-8] [o.fosslight.controller.OssController:168] - 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
org.springframework.jdbc.BadSqlGrammarException: 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at org.springframework.jdbc.support.SQLExceptionSubclassTranslator.doTranslate(SQLExceptionSubclassTranslator.java:93)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:70)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:79)
	at org.mybatis.spring.MyBatisExceptionTranslator.translateExceptionIfPossible(MyBatisExceptionTranslator.java:91)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:441)
	at com.sun.proxy.$Proxy161.selectOne(Unknown Source)
	at org.mybatis.spring.SqlSessionTemplate.selectOne(SqlSessionTemplate.java:160)
	at org.apache.ibatis.binding.MapperMethod.execute(MapperMethod.java:87)
	at org.apache.ibatis.binding.MapperProxy$PlainMethodInvoker.invoke(MapperProxy.java:145)
	at org.apache.ibatis.binding.MapperProxy.invoke(MapperProxy.java:86)
	at com.sun.proxy.$Proxy183.selectOssMasterTotalCount(Unknown Source)
	at oss.fosslight.service.impl.OssServiceImpl.getOssMasterList(OssServiceImpl.java:112)
	at oss.fosslight.service.impl.OssServiceImpl$$FastClassBySpringCGLIB$$d92b109b.invoke(<generated>)
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
	at org.springframework.aop.framework.CglibAopProxy.invokeMethod(CglibAopProxy.java:386)
	at org.springframework.aop.framework.CglibAopProxy.access$000(CglibAopProxy.java:85)
	at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:704)
	at oss.fosslight.service.impl.OssServiceImpl$$EnhancerBySpringCGLIB$$d0c76029.getOssMasterList(<generated>)
	at oss.fosslight.controller.OssController.listAjax(OssController.java:166)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.springframework.web.method.support.InvocableHandlerMethod.doInvoke(InvocableHandlerMethod.java:205)
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:150)
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:117)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandlerMethod(RequestMappingHandlerAdapter.java:895)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:808)
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:87)
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:1067)
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:963)
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1006)
	at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:898)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:655)
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:883)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:764)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:227)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:327)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.invoke(FilterSecurityInterceptor.java:115)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.doFilter(FilterSecurityInterceptor.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:122)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:116)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:126)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AnonymousAuthenticationFilter.doFilter(AnonymousAuthenticationFilter.java:109)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter.doFilter(SecurityContextHolderAwareRequestFilter.java:149)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.savedrequest.RequestCacheAwareFilter.doFilter(RequestCacheAwareFilter.java:63)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:219)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:213)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:103)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:89)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.header.HeaderWriterFilter.doHeadersAfter(HeaderWriterFilter.java:90)
	at org.springframework.security.web.header.HeaderWriterFilter.doFilterInternal(HeaderWriterFilter.java:75)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:110)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:80)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter.doFilterInternal(WebAsyncManagerIntegrationFilter.java:55)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.FilterChainProxy.doFilterInternal(FilterChainProxy.java:211)
	at org.springframework.security.web.FilterChainProxy.doFilter(FilterChainProxy.java:183)
	at org.springframework.web.filter.DelegatingFilterProxy.invokeDelegate(DelegatingFilterProxy.java:354)
	at org.springframework.web.filter.DelegatingFilterProxy.doFilter(DelegatingFilterProxy.java:267)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.web.filter.CharacterEncodingFilter.doFilterInternal(CharacterEncodingFilter.java:201)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at oss.fosslight.common.CorsFilter.doFilter(CorsFilter.java:40)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:197)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:97)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:541)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:135)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:92)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:78)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:360)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:399)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:65)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:890)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1743)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1191)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:659)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.base/java.lang.Thread.run(Thread.java:832)
Caused by: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:120)
	at com.mysql.cj.jdbc.exceptions.SQLExceptionsMapping.translateException(SQLExceptionsMapping.java:122)
	at com.mysql.cj.jdbc.ClientPreparedStatement.executeInternal(ClientPreparedStatement.java:916)
	at com.mysql.cj.jdbc.ClientPreparedStatement.execute(ClientPreparedStatement.java:354)
	at com.zaxxer.hikari.pool.ProxyPreparedStatement.execute(ProxyPreparedStatement.java:44)
	at com.zaxxer.hikari.pool.HikariProxyPreparedStatement.execute(HikariProxyPreparedStatement.java)
	at org.apache.ibatis.executor.statement.PreparedStatementHandler.query(PreparedStatementHandler.java:64)
	at org.apache.ibatis.executor.statement.RoutingStatementHandler.query(RoutingStatementHandler.java:79)
	at org.apache.ibatis.executor.SimpleExecutor.doQuery(SimpleExecutor.java:63)
	at org.apache.ibatis.executor.BaseExecutor.queryFromDatabase(BaseExecutor.java:325)
	at org.apache.ibatis.executor.BaseExecutor.query(BaseExecutor.java:156)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:109)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:89)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:151)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:145)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:140)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectOne(DefaultSqlSession.java:76)
	at jdk.internal.reflect.GeneratedMethodAccessor230.invoke(Unknown Source)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:427)
	... 97 common frames omitted
ERROR 22-08-07 17:31:25[http-nio-8180-exec-4] [o.fosslight.controller.OssController:168] - 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
org.springframework.jdbc.BadSqlGrammarException: 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at org.springframework.jdbc.support.SQLExceptionSubclassTranslator.doTranslate(SQLExceptionSubclassTranslator.java:93)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:70)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:79)
	at org.mybatis.spring.MyBatisExceptionTranslator.translateExceptionIfPossible(MyBatisExceptionTranslator.java:91)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:441)
	at com.sun.proxy.$Proxy161.selectOne(Unknown Source)
	at org.mybatis.spring.SqlSessionTemplate.selectOne(SqlSessionTemplate.java:160)
	at org.apache.ibatis.binding.MapperMethod.execute(MapperMethod.java:87)
	at org.apache.ibatis.binding.MapperProxy$PlainMethodInvoker.invoke(MapperProxy.java:145)
	at org.apache.ibatis.binding.MapperProxy.invoke(MapperProxy.java:86)
	at com.sun.proxy.$Proxy183.selectOssMasterTotalCount(Unknown Source)
	at oss.fosslight.service.impl.OssServiceImpl.getOssMasterList(OssServiceImpl.java:112)
	at oss.fosslight.service.impl.OssServiceImpl$$FastClassBySpringCGLIB$$d92b109b.invoke(<generated>)
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
	at org.springframework.aop.framework.CglibAopProxy.invokeMethod(CglibAopProxy.java:386)
	at org.springframework.aop.framework.CglibAopProxy.access$000(CglibAopProxy.java:85)
	at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:704)
	at oss.fosslight.service.impl.OssServiceImpl$$EnhancerBySpringCGLIB$$d0c76029.getOssMasterList(<generated>)
	at oss.fosslight.controller.OssController.listAjax(OssController.java:166)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.springframework.web.method.support.InvocableHandlerMethod.doInvoke(InvocableHandlerMethod.java:205)
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:150)
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:117)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandlerMethod(RequestMappingHandlerAdapter.java:895)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:808)
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:87)
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:1067)
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:963)
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1006)
	at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:898)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:655)
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:883)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:764)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:227)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:327)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.invoke(FilterSecurityInterceptor.java:115)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.doFilter(FilterSecurityInterceptor.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:122)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:116)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:126)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AnonymousAuthenticationFilter.doFilter(AnonymousAuthenticationFilter.java:109)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter.doFilter(SecurityContextHolderAwareRequestFilter.java:149)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.savedrequest.RequestCacheAwareFilter.doFilter(RequestCacheAwareFilter.java:63)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:219)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:213)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:103)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:89)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.header.HeaderWriterFilter.doHeadersAfter(HeaderWriterFilter.java:90)
	at org.springframework.security.web.header.HeaderWriterFilter.doFilterInternal(HeaderWriterFilter.java:75)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:110)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:80)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter.doFilterInternal(WebAsyncManagerIntegrationFilter.java:55)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.FilterChainProxy.doFilterInternal(FilterChainProxy.java:211)
	at org.springframework.security.web.FilterChainProxy.doFilter(FilterChainProxy.java:183)
	at org.springframework.web.filter.DelegatingFilterProxy.invokeDelegate(DelegatingFilterProxy.java:354)
	at org.springframework.web.filter.DelegatingFilterProxy.doFilter(DelegatingFilterProxy.java:267)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.web.filter.CharacterEncodingFilter.doFilterInternal(CharacterEncodingFilter.java:201)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at oss.fosslight.common.CorsFilter.doFilter(CorsFilter.java:40)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:197)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:97)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:541)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:135)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:92)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:78)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:360)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:399)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:65)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:890)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1743)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1191)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:659)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.base/java.lang.Thread.run(Thread.java:832)
Caused by: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:120)
	at com.mysql.cj.jdbc.exceptions.SQLExceptionsMapping.translateException(SQLExceptionsMapping.java:122)
	at com.mysql.cj.jdbc.ClientPreparedStatement.executeInternal(ClientPreparedStatement.java:916)
	at com.mysql.cj.jdbc.ClientPreparedStatement.execute(ClientPreparedStatement.java:354)
	at com.zaxxer.hikari.pool.ProxyPreparedStatement.execute(ProxyPreparedStatement.java:44)
	at com.zaxxer.hikari.pool.HikariProxyPreparedStatement.execute(HikariProxyPreparedStatement.java)
	at org.apache.ibatis.executor.statement.PreparedStatementHandler.query(PreparedStatementHandler.java:64)
	at org.apache.ibatis.executor.statement.RoutingStatementHandler.query(RoutingStatementHandler.java:79)
	at org.apache.ibatis.executor.SimpleExecutor.doQuery(SimpleExecutor.java:63)
	at org.apache.ibatis.executor.BaseExecutor.queryFromDatabase(BaseExecutor.java:325)
	at org.apache.ibatis.executor.BaseExecutor.query(BaseExecutor.java:156)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:109)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:89)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:151)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:145)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:140)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectOne(DefaultSqlSession.java:76)
	at jdk.internal.reflect.GeneratedMethodAccessor230.invoke(Unknown Source)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:427)
	... 97 common frames omitted
ERROR 22-08-07 17:31:27[http-nio-8180-exec-3] [o.fosslight.controller.OssController:168] - 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
org.springframework.jdbc.BadSqlGrammarException: 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at org.springframework.jdbc.support.SQLExceptionSubclassTranslator.doTranslate(SQLExceptionSubclassTranslator.java:93)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:70)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:79)
	at org.mybatis.spring.MyBatisExceptionTranslator.translateExceptionIfPossible(MyBatisExceptionTranslator.java:91)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:441)
	at com.sun.proxy.$Proxy161.selectOne(Unknown Source)
	at org.mybatis.spring.SqlSessionTemplate.selectOne(SqlSessionTemplate.java:160)
	at org.apache.ibatis.binding.MapperMethod.execute(MapperMethod.java:87)
	at org.apache.ibatis.binding.MapperProxy$PlainMethodInvoker.invoke(MapperProxy.java:145)
	at org.apache.ibatis.binding.MapperProxy.invoke(MapperProxy.java:86)
	at com.sun.proxy.$Proxy183.selectOssMasterTotalCount(Unknown Source)
	at oss.fosslight.service.impl.OssServiceImpl.getOssMasterList(OssServiceImpl.java:112)
	at oss.fosslight.service.impl.OssServiceImpl$$FastClassBySpringCGLIB$$d92b109b.invoke(<generated>)
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
	at org.springframework.aop.framework.CglibAopProxy.invokeMethod(CglibAopProxy.java:386)
	at org.springframework.aop.framework.CglibAopProxy.access$000(CglibAopProxy.java:85)
	at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:704)
	at oss.fosslight.service.impl.OssServiceImpl$$EnhancerBySpringCGLIB$$d0c76029.getOssMasterList(<generated>)
	at oss.fosslight.controller.OssController.listAjax(OssController.java:166)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.springframework.web.method.support.InvocableHandlerMethod.doInvoke(InvocableHandlerMethod.java:205)
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:150)
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:117)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandlerMethod(RequestMappingHandlerAdapter.java:895)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:808)
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:87)
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:1067)
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:963)
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1006)
	at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:898)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:655)
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:883)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:764)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:227)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:327)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.invoke(FilterSecurityInterceptor.java:115)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.doFilter(FilterSecurityInterceptor.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:122)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:116)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:126)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AnonymousAuthenticationFilter.doFilter(AnonymousAuthenticationFilter.java:109)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter.doFilter(SecurityContextHolderAwareRequestFilter.java:149)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.savedrequest.RequestCacheAwareFilter.doFilter(RequestCacheAwareFilter.java:63)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:219)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:213)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:103)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:89)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.header.HeaderWriterFilter.doHeadersAfter(HeaderWriterFilter.java:90)
	at org.springframework.security.web.header.HeaderWriterFilter.doFilterInternal(HeaderWriterFilter.java:75)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:110)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:80)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter.doFilterInternal(WebAsyncManagerIntegrationFilter.java:55)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.FilterChainProxy.doFilterInternal(FilterChainProxy.java:211)
	at org.springframework.security.web.FilterChainProxy.doFilter(FilterChainProxy.java:183)
	at org.springframework.web.filter.DelegatingFilterProxy.invokeDelegate(DelegatingFilterProxy.java:354)
	at org.springframework.web.filter.DelegatingFilterProxy.doFilter(DelegatingFilterProxy.java:267)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.web.filter.CharacterEncodingFilter.doFilterInternal(CharacterEncodingFilter.java:201)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at oss.fosslight.common.CorsFilter.doFilter(CorsFilter.java:40)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:197)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:97)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:541)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:135)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:92)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:78)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:360)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:399)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:65)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:890)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1743)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1191)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:659)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.base/java.lang.Thread.run(Thread.java:832)
Caused by: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:120)
	at com.mysql.cj.jdbc.exceptions.SQLExceptionsMapping.translateException(SQLExceptionsMapping.java:122)
	at com.mysql.cj.jdbc.ClientPreparedStatement.executeInternal(ClientPreparedStatement.java:916)
	at com.mysql.cj.jdbc.ClientPreparedStatement.execute(ClientPreparedStatement.java:354)
	at com.zaxxer.hikari.pool.ProxyPreparedStatement.execute(ProxyPreparedStatement.java:44)
	at com.zaxxer.hikari.pool.HikariProxyPreparedStatement.execute(HikariProxyPreparedStatement.java)
	at org.apache.ibatis.executor.statement.PreparedStatementHandler.query(PreparedStatementHandler.java:64)
	at org.apache.ibatis.executor.statement.RoutingStatementHandler.query(RoutingStatementHandler.java:79)
	at org.apache.ibatis.executor.SimpleExecutor.doQuery(SimpleExecutor.java:63)
	at org.apache.ibatis.executor.BaseExecutor.queryFromDatabase(BaseExecutor.java:325)
	at org.apache.ibatis.executor.BaseExecutor.query(BaseExecutor.java:156)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:109)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:89)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:151)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:145)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:140)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectOne(DefaultSqlSession.java:76)
	at jdk.internal.reflect.GeneratedMethodAccessor230.invoke(Unknown Source)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:427)
	... 97 common frames omitted
ERROR 22-08-07 17:33:08[http-nio-8180-exec-5] [o.fosslight.controller.OssController:168] - 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
org.springframework.jdbc.BadSqlGrammarException: 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at org.springframework.jdbc.support.SQLExceptionSubclassTranslator.doTranslate(SQLExceptionSubclassTranslator.java:93)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:70)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:79)
	at org.mybatis.spring.MyBatisExceptionTranslator.translateExceptionIfPossible(MyBatisExceptionTranslator.java:91)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:441)
	at com.sun.proxy.$Proxy161.selectOne(Unknown Source)
	at org.mybatis.spring.SqlSessionTemplate.selectOne(SqlSessionTemplate.java:160)
	at org.apache.ibatis.binding.MapperMethod.execute(MapperMethod.java:87)
	at org.apache.ibatis.binding.MapperProxy$PlainMethodInvoker.invoke(MapperProxy.java:145)
	at org.apache.ibatis.binding.MapperProxy.invoke(MapperProxy.java:86)
	at com.sun.proxy.$Proxy183.selectOssMasterTotalCount(Unknown Source)
	at oss.fosslight.service.impl.OssServiceImpl.getOssMasterList(OssServiceImpl.java:112)
	at oss.fosslight.service.impl.OssServiceImpl$$FastClassBySpringCGLIB$$d92b109b.invoke(<generated>)
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
	at org.springframework.aop.framework.CglibAopProxy.invokeMethod(CglibAopProxy.java:386)
	at org.springframework.aop.framework.CglibAopProxy.access$000(CglibAopProxy.java:85)
	at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:704)
	at oss.fosslight.service.impl.OssServiceImpl$$EnhancerBySpringCGLIB$$d0c76029.getOssMasterList(<generated>)
	at oss.fosslight.controller.OssController.listAjax(OssController.java:166)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.springframework.web.method.support.InvocableHandlerMethod.doInvoke(InvocableHandlerMethod.java:205)
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:150)
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:117)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandlerMethod(RequestMappingHandlerAdapter.java:895)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:808)
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:87)
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:1067)
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:963)
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1006)
	at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:898)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:655)
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:883)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:764)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:227)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:327)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.invoke(FilterSecurityInterceptor.java:115)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.doFilter(FilterSecurityInterceptor.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:122)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:116)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:126)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AnonymousAuthenticationFilter.doFilter(AnonymousAuthenticationFilter.java:109)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter.doFilter(SecurityContextHolderAwareRequestFilter.java:149)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.savedrequest.RequestCacheAwareFilter.doFilter(RequestCacheAwareFilter.java:63)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:219)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:213)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:103)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:89)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.header.HeaderWriterFilter.doHeadersAfter(HeaderWriterFilter.java:90)
	at org.springframework.security.web.header.HeaderWriterFilter.doFilterInternal(HeaderWriterFilter.java:75)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:110)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:80)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter.doFilterInternal(WebAsyncManagerIntegrationFilter.java:55)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.FilterChainProxy.doFilterInternal(FilterChainProxy.java:211)
	at org.springframework.security.web.FilterChainProxy.doFilter(FilterChainProxy.java:183)
	at org.springframework.web.filter.DelegatingFilterProxy.invokeDelegate(DelegatingFilterProxy.java:354)
	at org.springframework.web.filter.DelegatingFilterProxy.doFilter(DelegatingFilterProxy.java:267)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.web.filter.CharacterEncodingFilter.doFilterInternal(CharacterEncodingFilter.java:201)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at oss.fosslight.common.CorsFilter.doFilter(CorsFilter.java:40)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:197)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:97)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:541)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:135)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:92)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:78)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:360)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:399)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:65)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:890)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1743)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1191)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:659)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.base/java.lang.Thread.run(Thread.java:832)
Caused by: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:120)
	at com.mysql.cj.jdbc.exceptions.SQLExceptionsMapping.translateException(SQLExceptionsMapping.java:122)
	at com.mysql.cj.jdbc.ClientPreparedStatement.executeInternal(ClientPreparedStatement.java:916)
	at com.mysql.cj.jdbc.ClientPreparedStatement.execute(ClientPreparedStatement.java:354)
	at com.zaxxer.hikari.pool.ProxyPreparedStatement.execute(ProxyPreparedStatement.java:44)
	at com.zaxxer.hikari.pool.HikariProxyPreparedStatement.execute(HikariProxyPreparedStatement.java)
	at org.apache.ibatis.executor.statement.PreparedStatementHandler.query(PreparedStatementHandler.java:64)
	at org.apache.ibatis.executor.statement.RoutingStatementHandler.query(RoutingStatementHandler.java:79)
	at org.apache.ibatis.executor.SimpleExecutor.doQuery(SimpleExecutor.java:63)
	at org.apache.ibatis.executor.BaseExecutor.queryFromDatabase(BaseExecutor.java:325)
	at org.apache.ibatis.executor.BaseExecutor.query(BaseExecutor.java:156)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:109)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:89)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:151)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:145)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:140)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectOne(DefaultSqlSession.java:76)
	at jdk.internal.reflect.GeneratedMethodAccessor230.invoke(Unknown Source)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:427)
	... 97 common frames omitted
ERROR 22-08-07 17:33:16[http-nio-8180-exec-3] [o.fosslight.controller.OssController:168] - 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
org.springframework.jdbc.BadSqlGrammarException: 
### Error querying database.  Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
### The error may exist in oss/fosslight/repository/OssMapper.xml
### The error may involve oss.fosslight.repository.OssMapper.selectOssMasterTotalCount-Inline
### The error occurred while setting parameters
### SQL: SELECT COUNT(1) FROM (   SELECT     T1.OSS_ID    , T1.OSS_NAME    , T1.OSS_VERSION    , T1.LICENSE_DIV    , T1.HOMEPAGE    , T1.DOWNLOAD_LOCATION    , T1.SUMMARY_DESCRIPTION    , T1.ATTRIBUTION    , T1.CREATOR    , T1.MODIFIER             , T1.CVSS_SCORE                   , T1.CVE_ID          , T1.CREATED_DATE    , T1.MODIFIED_DATE    , T3.LICENSE_NAME             , IFNULL(              (SELECT CD_DTL_EXP FROM T2_CODE_DTL WHERE CD_NO = '217' AND CD_DTL_NO = T1.OBLIGATION_TYPE)               , CONCAT(               IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,' <span class=\"iconSet ops\" title=\"Notice\"></span> ', '')                , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,' <span class=\"iconSet man\" title=\"Source Code\"></span> ', '')              )              ) AS OBLIGATION    , T1.OBLIGATION_TYPE             , CONCAT(              IF(  T3.OBLIGATION_NOTIFICATION_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_DISCLOSING_SRC_YN='Y' ,'Y', 'N')              , IF( T3.OBLIGATION_NEEDS_CHECK_YN='Y' ,'Y', 'N')             ) AS OBLIGATION_CHECKS             , SUB1.OSS_TYPE AS OSS_TYPE    , IFNULL((SELECT CD_DTL_NM FROM T2_CODE_DTL WHERE CD_NO= '201' AND CD_DTL_NO = T1.LICENSE_TYPE), T5.CD_DTL_NM ) AS LICENSE_TYPE    , T1.DEACTIVATE_FLAG   FROM OSS_MASTER     T1   INNER JOIN OSS_LICENSE_DECLARED T2 ON T1.OSS_ID = T2.OSS_ID   INNER JOIN LICENSE_MASTER   T3 ON T2.LICENSE_ID = T3.LICENSE_ID AND T3.USE_YN = 'Y'   INNER JOIN (SELECT OSS_ID, CONCAT(IF(MULTI_LICENSE_FLAG = 'N', '0', '1'), IF(DUAL_LICENSE_FLAG = 'N', '0', '1'), IF(VERSION_DIFF_FLAG = 'N', '0', '1') ) AS OSS_TYPE FROM OSS_MASTER_LICENSE_FLAG ) SUB1 ON T1.OSS_ID = SUB1.OSS_ID   LEFT OUTER JOIN T2_CODE_DTL  T5 ON T3.LICENSE_TYPE = T5.CD_DTL_NO AND T5.CD_NO = '201'   /*Code Table*/       WHERE T1.USE_YN = 'Y'   /*검색 쿼리 시작*/       AND (           T1.OSS_NAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')            OR EXISTS (SELECT *           FROM OSS_NICKNAME A1             WHERE A1.OSS_NAME = T1.OSS_NAME                            AND A1.OSS_NICKNAME LIKE CONCAT('%',REGEXP_REPLACE(?, '_', '\\\\_'),'%')                        )   )                                                           GROUP BY T1.OSS_NAME   ) RESULT
### Cause: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
; bad SQL grammar []; nested exception is java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at org.springframework.jdbc.support.SQLExceptionSubclassTranslator.doTranslate(SQLExceptionSubclassTranslator.java:93)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:70)
	at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:79)
	at org.mybatis.spring.MyBatisExceptionTranslator.translateExceptionIfPossible(MyBatisExceptionTranslator.java:91)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:441)
	at com.sun.proxy.$Proxy161.selectOne(Unknown Source)
	at org.mybatis.spring.SqlSessionTemplate.selectOne(SqlSessionTemplate.java:160)
	at org.apache.ibatis.binding.MapperMethod.execute(MapperMethod.java:87)
	at org.apache.ibatis.binding.MapperProxy$PlainMethodInvoker.invoke(MapperProxy.java:145)
	at org.apache.ibatis.binding.MapperProxy.invoke(MapperProxy.java:86)
	at com.sun.proxy.$Proxy183.selectOssMasterTotalCount(Unknown Source)
	at oss.fosslight.service.impl.OssServiceImpl.getOssMasterList(OssServiceImpl.java:112)
	at oss.fosslight.service.impl.OssServiceImpl$$FastClassBySpringCGLIB$$d92b109b.invoke(<generated>)
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
	at org.springframework.aop.framework.CglibAopProxy.invokeMethod(CglibAopProxy.java:386)
	at org.springframework.aop.framework.CglibAopProxy.access$000(CglibAopProxy.java:85)
	at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:704)
	at oss.fosslight.service.impl.OssServiceImpl$$EnhancerBySpringCGLIB$$d0c76029.getOssMasterList(<generated>)
	at oss.fosslight.controller.OssController.listAjax(OssController.java:166)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.springframework.web.method.support.InvocableHandlerMethod.doInvoke(InvocableHandlerMethod.java:205)
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:150)
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:117)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandlerMethod(RequestMappingHandlerAdapter.java:895)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:808)
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:87)
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:1067)
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:963)
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1006)
	at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:898)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:655)
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:883)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:764)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:227)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:327)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.invoke(FilterSecurityInterceptor.java:115)
	at org.springframework.security.web.access.intercept.FilterSecurityInterceptor.doFilter(FilterSecurityInterceptor.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:122)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:116)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:126)
	at org.springframework.security.web.session.SessionManagementFilter.doFilter(SessionManagementFilter.java:81)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AnonymousAuthenticationFilter.doFilter(AnonymousAuthenticationFilter.java:109)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter.doFilter(SecurityContextHolderAwareRequestFilter.java:149)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.savedrequest.RequestCacheAwareFilter.doFilter(RequestCacheAwareFilter.java:63)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:219)
	at org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter.doFilter(AbstractAuthenticationProcessingFilter.java:213)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:103)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:89)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.header.HeaderWriterFilter.doHeadersAfter(HeaderWriterFilter.java:90)
	at org.springframework.security.web.header.HeaderWriterFilter.doFilterInternal(HeaderWriterFilter.java:75)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:110)
	at org.springframework.security.web.context.SecurityContextPersistenceFilter.doFilter(SecurityContextPersistenceFilter.java:80)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter.doFilterInternal(WebAsyncManagerIntegrationFilter.java:55)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:336)
	at org.springframework.security.web.FilterChainProxy.doFilterInternal(FilterChainProxy.java:211)
	at org.springframework.security.web.FilterChainProxy.doFilter(FilterChainProxy.java:183)
	at org.springframework.web.filter.DelegatingFilterProxy.invokeDelegate(DelegatingFilterProxy.java:354)
	at org.springframework.web.filter.DelegatingFilterProxy.doFilter(DelegatingFilterProxy.java:267)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.springframework.web.filter.CharacterEncodingFilter.doFilterInternal(CharacterEncodingFilter.java:201)
	at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:117)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at oss.fosslight.common.CorsFilter.doFilter(CorsFilter.java:40)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:189)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:162)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:197)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:97)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:541)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:135)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:92)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:78)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:360)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:399)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:65)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:890)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1743)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1191)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:659)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.base/java.lang.Thread.run(Thread.java:832)
Caused by: java.sql.SQLSyntaxErrorException: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'fosslight.T1.OSS_ID' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:120)
	at com.mysql.cj.jdbc.exceptions.SQLExceptionsMapping.translateException(SQLExceptionsMapping.java:122)
	at com.mysql.cj.jdbc.ClientPreparedStatement.executeInternal(ClientPreparedStatement.java:916)
	at com.mysql.cj.jdbc.ClientPreparedStatement.execute(ClientPreparedStatement.java:354)
	at com.zaxxer.hikari.pool.ProxyPreparedStatement.execute(ProxyPreparedStatement.java:44)
	at com.zaxxer.hikari.pool.HikariProxyPreparedStatement.execute(HikariProxyPreparedStatement.java)
	at org.apache.ibatis.executor.statement.PreparedStatementHandler.query(PreparedStatementHandler.java:64)
	at org.apache.ibatis.executor.statement.RoutingStatementHandler.query(RoutingStatementHandler.java:79)
	at org.apache.ibatis.executor.SimpleExecutor.doQuery(SimpleExecutor.java:63)
	at org.apache.ibatis.executor.BaseExecutor.queryFromDatabase(BaseExecutor.java:325)
	at org.apache.ibatis.executor.BaseExecutor.query(BaseExecutor.java:156)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:109)
	at org.apache.ibatis.executor.CachingExecutor.query(CachingExecutor.java:89)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:151)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:145)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectList(DefaultSqlSession.java:140)
	at org.apache.ibatis.session.defaults.DefaultSqlSession.selectOne(DefaultSqlSession.java:76)
	at jdk.internal.reflect.GeneratedMethodAccessor230.invoke(Unknown Source)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:564)
	at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:427)
	... 97 common frames omitted

```