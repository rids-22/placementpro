1. What does @SpringBootApplication do?
It combines three annotations:

@SpringBootConfiguration marks the class as a source of Spring configuration (it is a specialized @Configuration).
@EnableAutoConfiguration makes Spring Boot configure things automatically based on the libraries on your classpath. For example, it sees the PostgreSQL driver and JPA, so it sets up a DataSource and Hibernate.
@ComponentScan scans the package of this class and its sub-packages for your @Controller, @Service, @Repository, and @Entity classes.
Because of the component scan, your classes must live in com.riddhi.backend or below. Classes outside that package won’t be found.

2. Why did a login page appear with no security code?
I added the Spring Security dependency. Spring Boot’s auto-configuration detected it and, by default, secured every URL with form login and one in-memory user named user. It prints a random password at startup (Using generated security password). It’s secure by default, so nothing is exposed until you configure it. We’ll replace this later with our own JWT login.

3. ddl-auto=update vs validate
update: Hibernate compares your entity classes with the database and creates or alters tables and columns to match. It’s convenient in development, but it can change a live database unexpectedly and never drops anything it no longer needs.
validate: Hibernate only checks that the tables match your entities and fails at startup if they don’t. It never changes the database.
In production, use validate (or none) and manage schema changes with migration tools like Flyway.

4. Why doesn’t React talk to the database directly?
React runs in the user’s browser, so anything in it, including a database password, can be read by anyone. The database would be exposed to the internet, and there would be nowhere to enforce rules like “a student can only see their own data” or “only recruiters can post jobs”. The Spring Boot backend sits in between: it authenticates users, checks permissions, validates input, and is the only thing that holds the database credentials.

5. Why ${DB_PASSWORD}?
The repo is public. Anything committed stays in Git history even if deleted later, so a real password in the file would be leaked. ${DB_PASSWORD} tells Spring to read the value from an environment variable at runtime, so the secret lives only on my machine (or the server) and never in the code. It also lets the same code use different passwords in development and production.

6. What is Hikari, and why a connection pool?
HikariCP is the connection pool Spring Boot uses by default. Opening a database connection is slow (network handshake, authentication). Instead of opening and closing one for every request, the pool opens a few connections at startup and reuses them: a request borrows one, uses it, and returns it. This makes requests faster and caps the number of connections the database has to handle.

7. Debugging story
“While setting up my Spring Boot project, IntelliJ’s build failed and the Maven panel showed ‘no Maven projects’, with an ‘Unable to create injector’ error. The project targeted Java 21 but I had JDK 24 installed. I suspected the JDK, so I installed Temurin 21 and set it as the project SDK, but the error remained. To find out whether the problem was my machine or the IDE, I ran .\mvnw -v in the terminal. It showed Maven running on Java 21, so the project and environment were fine and only IntelliJ’s Maven setting was at fault. I then ran the app with .\mvnw spring-boot:run and it started and connected to PostgreSQL. The lesson was to isolate the problem: test the tool outside the IDE before changing settings blindly.”