# The build context is the project root (see docker-compose.yml)

FROM maven:3.9-eclipse-temurin-11 AS build
WORKDIR /src
COPY pom.xml .
COPY src src
COPY WebContent WebContent
RUN mvn -B -q package -Dproject.build.sourceEncoding=UTF-8

# WildFly 26 is the last branch with javax.* (27 onwards is jakarta.*)
FROM quay.io/wildfly/wildfly:26.1.3.Final-jdk11
# UID that runs the application (the base image already uses 1000 for "jboss")
ARG APP_UID=1000
# No WildFly welcome page (it shows at / while the application is being deployed).
# Behind a reverse proxy that terminates HTTPS: honour the X-Forwarded-* headers
RUN /opt/jboss/wildfly/bin/jboss-cli.sh --commands="embed-server,/subsystem=undertow/server=default-server/http-listener=default:write-attribute(name=proxy-address-forwarding,value=true),/subsystem=undertow/server=default-server/host=default-host/location=\"/\":remove,/subsystem=undertow/configuration=handler/file=welcome-content:remove,stop-embedded-server" \
 && rm -rf /opt/jboss/wildfly/standalone/configuration/standalone_xml_history
USER root
# Only the folders WildFly writes to, not the whole installation
RUN useradd --uid ${APP_UID} --non-unique --no-create-home --no-log-init app \
 && cd /opt/jboss/wildfly/standalone \
 && mkdir -p configuration data deployments log tmp \
 && chown -R ${APP_UID}:${APP_UID} configuration data deployments log tmp
# ROOT.war: the application is served at /
COPY --from=build --chown=${APP_UID}:${APP_UID} /src/target/EhuBioPortal.war /opt/jboss/wildfly/standalone/deployments/ROOT.war
USER ${APP_UID}:${APP_UID}
