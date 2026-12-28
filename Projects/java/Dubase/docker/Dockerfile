# The build context is Projects/java (see docker-compose.yml),
# because DUBase depends on the EhuBio library in the sibling directory.

FROM maven:3.9-eclipse-temurin-11 AS build
WORKDIR /src
COPY EhuBio EhuBio
# gnu.jpdf is not in Maven Central: install it from EhuBio/libs
RUN mvn -B -q install:install-file -Dfile=EhuBio/libs/gnujpdf.jar \
        -DgroupId=gnu.jpdf -DartifactId=jpdf -Dversion=1.0 -Dpackaging=jar \
 && mvn -B -q -f EhuBio/pom.xml install -DskipTests
COPY Dubase/java/pom.xml Dubase/java/pom.xml
COPY Dubase/java/src Dubase/java/src
COPY Dubase/java/WebContent Dubase/java/WebContent
RUN mvn -B -q -f Dubase/java/pom.xml package -DskipTests \
        -Dproject.build.sourceEncoding=UTF-8

# MySQL JDBC driver
ADD https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/8.4.0/mysql-connector-j-8.4.0.jar /src/mysql-connector-j.jar

# WildFly 26 is the last branch with javax.* (27 onwards is jakarta.*)
FROM quay.io/wildfly/wildfly:26.1.3.Final-jdk11
ARG APP_UID=1000
COPY --from=build --chown=jboss:root --chmod=644 /src/mysql-connector-j.jar /tmp/mysql-connector-j.jar
COPY --chmod=644 Dubase/docker/datasource.cli /tmp/datasource.cli
RUN /opt/jboss/wildfly/bin/jboss-cli.sh --file=/tmp/datasource.cli \
 && rm -rf /opt/jboss/wildfly/standalone/configuration/standalone_xml_history
# User that runs the server: it only owns the folders WildFly writes to
USER root
RUN useradd --uid ${APP_UID} --non-unique --no-create-home --no-log-init app \
 && cd /opt/jboss/wildfly/standalone \
 && chown -R ${APP_UID}:${APP_UID} configuration data deployments log tmp
COPY --from=build --chown=${APP_UID}:${APP_UID} /src/Dubase/java/target/dubase.war /opt/jboss/wildfly/standalone/deployments/dubase.war
USER ${APP_UID}:${APP_UID}
