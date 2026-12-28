# The build context is Projects/java (see docker-compose.yml),
# because Wregex depends on the EhuBio library in the sibling directory.

FROM maven:3.9-eclipse-temurin-11 AS build
WORKDIR /src
COPY EhuBio EhuBio
# gnu.jpdf is not in Maven Central: install it from EhuBio/libs
RUN mvn -B -q install:install-file -Dfile=EhuBio/libs/gnujpdf.jar \
        -DgroupId=gnu.jpdf -DartifactId=jpdf -Dversion=1.0 -Dpackaging=jar \
 && mvn -B -q -f EhuBio/pom.xml install -DskipTests
COPY Wregex/pom.xml Wregex/pom.xml
COPY Wregex/src Wregex/src
COPY Wregex/WebContent Wregex/WebContent
# The pom says "1.11", which javac 11 rejects
RUN mvn -B -q -f Wregex/pom.xml package -DskipTests \
        -Dmaven.compiler.source=11 -Dmaven.compiler.target=11

# WildFly 26 is the last branch with javax.* (27 onwards is jakarta.*)
FROM quay.io/wildfly/wildfly:26.1.3.Final-jdk11
# UID that runs the application (the base image already uses 1000 for "jboss")
ARG APP_UID=1000
# The default POST limit (10 MB) is lower than wregex.fasta (30 MB)
RUN /opt/jboss/wildfly/bin/jboss-cli.sh --commands="embed-server,/subsystem=undertow/server=default-server/http-listener=default:write-attribute(name=max-post-size,value=52428800),stop-embedded-server" \
 && rm -rf /opt/jboss/wildfly/standalone/configuration/standalone_xml_history
USER root
# Only the folders WildFly writes to, not the whole installation
RUN useradd --uid ${APP_UID} --non-unique --no-create-home --no-log-init app \
 && cd /opt/jboss/wildfly/standalone \
 && mkdir -p configuration data deployments log tmp \
 && chown -R ${APP_UID}:${APP_UID} configuration data deployments log tmp
COPY --chown=${APP_UID}:${APP_UID} --from=build /src/Wregex/target/*.war /opt/jboss/wildfly/standalone/deployments/wregex.war
USER ${APP_UID}:${APP_UID}
