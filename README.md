# hello-java-maven

Simple Java Maven project for Task 8 (Jenkins build).

## What I did
- Created `HelloWorld.java` and `pom.xml`
- Built locally with `mvn clean package`
- Configured Jenkins Freestyle job to run `mvn clean package`
- Captured console output showing `BUILD SUCCESS`

## How to run locally
1. Install JDK (8 or 11) and Maven
2. `mvn clean package`
3. Run jar if needed: `java -cp target hello.HelloWorld` (not packaged as jar in this simple example)

## Screenshots
- `screenshots/console_success.png` – Jenkins console output showing BUILD SUCCESS.
