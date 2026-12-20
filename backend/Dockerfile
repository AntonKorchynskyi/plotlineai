# syntax=docker/dockerfile:1

FROM eclipse-temurin:25-jdk AS build
WORKDIR /app
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
# Maven Central sometimes answers 429 (too many requests) to shared CI runners. This image has
# no curl or wget, so the wrapper fetches Maven with a small Java downloader that gives up on the
# first error. Retry with growing pauses so one rate-limited request does not fail the build.
RUN attempt=1; \
    until ./mvnw -q -B dependency:go-offline; do \
      if [ "$attempt" -ge 4 ]; then exit 1; fi; \
      echo "dependency download failed (attempt $attempt of 4), retrying" >&2; \
      sleep $((attempt * 20)); \
      attempt=$((attempt + 1)); \
    done
COPY src/ src/
RUN ./mvnw -q -B clean package -DskipTests

FROM eclipse-temurin:25-jre AS runtime
WORKDIR /app
# upgrade applies Ubuntu's security fixes released since the base image was built, so a
# fixed OS package does not wait for the next eclipse-temurin rebuild.
# The Ubuntu base copies in Canonical's pebble service manager outside any package, so upgrade
# never patches its Go runtime. Nothing here runs it (the entrypoint is java), so it goes.
RUN groupadd -r spring && useradd -r -g spring spring \
 && apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/* /usr/bin/pebble /var/lib/pebble
COPY --from=build /app/target/backend-0.0.1-SNAPSHOT.jar app.jar
USER spring
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
