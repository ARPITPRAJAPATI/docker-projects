FROM eclipse-temurin:17-jdk-alpine

LABEL description="A simple Java application"

WORKDIR /app

COPY src/Main.java Main.java

RUN javac Main.java

CMD ["java", "Main"]

