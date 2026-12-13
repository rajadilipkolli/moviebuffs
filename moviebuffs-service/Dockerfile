FROM eclipse-temurin:25-jdk

WORKDIR /app

VOLUME /tmp

COPY target/*.jar app.jar

ENV SPRING_PROFILES_ACTIVE=default
ENV JAVA_OPTS=""

EXPOSE 8080 8787

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -Djava.security.egd=file:/dev/./urandom -Dspring.profiles.active=$SPRING_PROFILES_ACTIVE -jar app.jar"]
