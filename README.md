# Java-FullStack
Recent Interview Question for Java, Spring Boot, Microservices, AWS, React, Angular as FullStack Developer

1. Introduction, Project and HR Questions

Please introduce yourself and describe your professional experience.

What is your total experience, and how much experience do you have in frontend and backend development?

What technologies do you currently work with?

Which domains have you worked in?

Can you describe your recent project and its architecture?

What was the business functionality and workflow of your project?

What were your roles and responsibilities?

Which modules did you develop or maintain?

What was the most challenging feature you implemented?

What interesting technical problem have you solved recently?

How did you handle large datasets in your project?

How do you take a feature from requirements to production delivery?

What technical documents do you prepare before starting a new feature?

How do you approach code reviews and incorporate feedback?

How do you write unit tests?

How do you use dependency injection to make your code testable?

How would you rate your Java, React, Angular and architecture skills?

Why did you leave your previous organization?

Are you currently serving a notice period?

What are your current and expected CTCs?

2. Java – Core Java and Advanced Java

Java fundamentals and OOP

What are the main features of Java?

What are the four pillars of OOP? Explain with examples.

What is the difference between a class and an object?

What is inheritance? Does Java support multiple inheritance?

What is polymorphism? Explain compile-time and runtime polymorphism.

What is encapsulation?

What is abstraction?

What is the difference between an abstract class and an interface?

When would you choose an abstract class over an interface?

What is the superclass of all Java classes?

What is the purpose of a constructor?

Can an abstract class have a constructor?

What is method overloading and method overriding?

What is the difference between == and equals()?

What happens if you override equals() without overriding hashCode()?

How do you implement equals() and hashCode() correctly?

What is the difference between String, StringBuilder and StringBuffer?

Why are Java Strings immutable?

What is the difference between a string literal and new String()?

What is the String Constant Pool?

What is the difference between static, final and transient?

Can an object referenced by a final variable be modified?

How do you create an immutable class containing mutable objects?

What is the difference between constants and enums?

Java versions and features

Which Java versions have you worked with?

What are the important features introduced in Java 8?

What features were introduced in Java 17?

What are the important features introduced in Java 21?

What are records, and when would you use them?

What are sealed classes?

What are hidden classes?

What are virtual threads, and why are they useful?

What is the difference between platform threads and virtual threads?

Which Java 17 and Java 21 features have you used in production?

What challenges do you face when migrating from Java 8 to Java 17 or 21?

Collections and data structures

Explain the Java Collections Framework.

What is the difference between List, Set and Map?

What is the difference between ArrayList and LinkedList?

Why is ArrayList faster for accessing elements?

What is the difference between HashMap and ConcurrentHashMap?

How does HashMap work internally?

How does HashMap handle hash collisions?

What happens when two different objects have the same hash code?

Can HashMap have multiple null keys?

Can a mutable object be used as a HashMap key?

What happens if equals() is not overridden?

What is the difference between Comparable and Comparator?

What is the difference between fail-fast and fail-safe iterators?

How do you choose the appropriate Java data structure?

Which collection would you use for a frequently queried sorted leaderboard?

How would you check whether a username exists among one million users?

Java 8, Streams and functional programming

What is a functional interface?

Is @FunctionalInterface mandatory?

What is a marker interface?

Why create a custom functional interface when Java provides built-in interfaces?

What are Predicate, Consumer, Supplier and Function?

What is the difference between map() and flatMap()?

What does Function.identity() do?

What is the difference between map() and mapToObj()?

What does Optional do, and why is it useful?

What is the internal implementation of the Stream API?

What does Collectors.toList() do?

What does Collectors.groupingBy() do?

What is the difference between intermediate and terminal operations?

Can you reuse a Java Stream after calling a terminal operation?

What is the difference between count(), distinct() and filter()?

Multithreading and concurrency

What are threads, and why are they useful?

What is the Executor Framework?

What is ExecutorService?

What is the difference between Runnable and Callable?

What is the difference between Future and CompletableFuture?

What is the difference between synchronized, volatile and AtomicInteger?

What is a race condition?

What is atomicity?

How do you make a shared variable thread-safe?

What happens when two threads update the same shared variable?

How would you prevent concurrent updates to a bank account balance?

How do you divide a task across multiple threads?

What is the difference between platform threads and virtual threads?

JVM and memory management

What are the different JVM runtime data areas?

Explain stack and heap memory.

What happens in memory when a Java method executes?

What is a ClassLoader?

What are the different types of ClassLoaders?

Explain the parent-delegation model.

What is garbage collection in Java?

What are the different garbage collectors?

What improvements have been introduced in garbage collection in recent Java versions?

What is a memory leak?

What objects commonly cause memory leaks?

What causes OutOfMemoryError?

How do you identify and resolve memory leaks?

What is JVM tuning?

Exception handling

What is the difference between checked and unchecked exceptions?

How do you handle exceptions in Java applications?

What is the difference between ClassNotFoundException and NoClassDefFoundError?

Can a try block have multiple finally blocks?

What happens when System.exit(0) is called inside a try block?

How do you create custom exceptions?

3. Spring Boot and Spring Framework

Spring fundamentals

What is Spring Framework?

What is Spring Boot, and why is it used?

What is the difference between Spring MVC and Spring Boot?

What is Inversion of Control (IoC)?

What is Dependency Injection (DI)?

What are the three types of dependency injection?

Why is constructor injection preferred over field injection?

What is the difference between @Component, @Service, @Repository and @Controller?

What is the difference between @Bean and @Component?

What is the purpose of @Autowired?

What are qualifiers in Spring?

What is a Spring Bean?

What is the Spring Bean lifecycle?

What are Singleton and Prototype bean scopes?

Is a Singleton Spring Bean thread-safe?

What happens when a Singleton Bean injects a Prototype Bean?

How does Spring Boot auto-configuration work?

How do Spring Boot annotations reduce boilerplate code?

What are Spring Profiles?

How do you configure development, QA, UAT and production environments?

How can you disable JPA auto-configuration?

Spring REST API development

What is a REST API?

Why do we use REST APIs?

What are the differences between GET, POST, PUT, PATCH and DELETE?

Which HTTP methods are idempotent?

Which HTTP method is not idempotent?

What is API versioning?

What are REST API design best practices?

What is the difference between @Controller and @RestController?

What is the difference between @PathVariable, @RequestParam and @RequestBody?

How do you create an API to retrieve an employee by ID?

How do you implement a PUT endpoint from the controller to the service layer?

How does a Spring Controller communicate with the service and repository layers?

How do you implement global exception handling using @ControllerAdvice?

How do you implement custom business exceptions?

How do you validate request data in Spring Boot?

Spring transactions and AOP

What is @Transactional, and how does it work?

Why might @Transactional not work when one method calls another method in the same class?

What are Spring transaction propagation types?

How do you prevent transaction-related issues?

What happens when @Transactional is added to every public service method?

What is Spring AOP?

What is an Aspect?

What is a Pointcut, and when does it execute?

What is the difference between Before, After and Around advice?

How do you use AOP for logging, auditing and security?

Spring Security

What security mechanisms have you implemented in Java applications?

How does JWT authentication work in Spring Boot?

What are the three components of a JWT?

What information does a JWT header contain?

How do you implement JWT authentication and authorization?

How do you secure REST API endpoints?

What is method-level authorization?

How do you secure REST and GraphQL endpoints?

Are JWTs stateless?

How do you invalidate a JWT after logout?

What is refresh-token rotation?

How do you secure communication between applications?

Spring Data JPA and Hibernate

What is JPA?

What is Hibernate?

What is the difference between JPA and Hibernate?

What are named queries?

What is the difference between lazy and eager loading?

What is the N+1 query problem?

How do you identify and fix N+1 query issues?

How do you connect a Spring Boot application to a database?

What is the repository pattern?

How do you write custom queries in Spring Data JPA?

4. Microservices Architecture

Fundamentals and architecture

What is microservices architecture?

What is the difference between monolithic and microservices architecture?

When would you choose microservices over a monolithic application?

What are the main advantages and disadvantages of microservices?

How do you migrate a monolithic application to microservices?

How do you identify service boundaries?

What is an API Gateway?

What is service discovery?

What is a load balancer?

How does a load balancer identify healthy service instances?

What is fault tolerance?

What is the difference between RESTful and RESTless services?

Interservice communication

How do microservices communicate with each other?

What are synchronous and asynchronous communications?

What are common interservice communication patterns?

What are the advantages of event-driven communication?

What is the difference between RestTemplate, WebClient and Feign Client?

Why would you choose RestTemplate over Feign Client?

How do you handle service-to-service authentication?

How do you secure communication between microservices?

Distributed transactions and reliability

What is the Saga design pattern?

What is Saga orchestration?

What is Saga choreography?

How do you maintain data consistency across microservices?

How do you manage distributed transactions without using two-phase commit?

What is the circuit breaker pattern?

How do you implement a circuit breaker when a downstream service is unavailable?

What is the retry pattern?

What is the bulkhead pattern?

How do you handle service failures and timeouts?

How do you prevent duplicate requests and duplicate processing?

How would you roll back a payment if a credit operation fails?

Kafka and RabbitMQ

What is message-driven architecture?

What is Kafka, and how does it work?

Explain Kafka producer, broker, topic, partition and consumer.

What happens when three Kafka partitions have ten consumers in one consumer group?

How does Kafka handle consumer downtime?

What happens when producers continue sending messages while consumers are unavailable?

What is Kafka message retention?

What is RabbitMQ?

What is a message in RabbitMQ?

What does a RabbitMQ producer do?

Which messaging technologies have you used in your projects?

When would you choose Kafka over RabbitMQ?

Caching, monitoring and scalability

How do you implement caching in microservices?

What is Redis, and why is it used?

Why would you choose Redis over other caching solutions?

How does Redis TTL expiration work?

How does cache eviction work?

How would you implement a TTL-based LRU cache?

How do you trace a request across multiple microservices?

What is distributed tracing?

How do you design logging and metrics for a migration process?

How do you profile a Spring Boot microservice?

How do you diagnose a slow API in production?

5. Angular

Angular fundamentals

What is Angular, and what are its main features?

What is the difference between Angular and React?

What is the difference between Angular modules and standalone components?

How does an Angular application load and execute?

How do you build an Angular application?

Which Angular packages and dependencies have you used?

What is dependency injection in Angular?

What are Angular services?

How do you share data between Angular components?

What is the difference between component communication using @Input() and @Output()?

What is ngModel?

What is data binding in Angular?

What are the different types of data binding?

What are Angular lifecycle hooks?

What is the purpose of ngOnDestroy()?

What is change detection in Angular?

What is the difference between Default and OnPush change detection?

What is lazy loading in Angular?

Which package handles navigation between Angular screens?

How does Angular Router work?

RxJS and asynchronous programming

What is RxJS?

What is an Observable?

What is the difference between Promise and Observable?

What is the difference between callbacks, Promises and async/await?

What is the difference between switchMap, mergeMap and exhaustMap?

What is debounceTime()?

What is distinctUntilChanged()?

How do you use switchMap() for search functionality?

How would you implement search using RxJS and REST APIs?

What is the difference between hot and cold Observables?

What is the difference between Subject, BehaviorSubject and ReplaySubject?

How do you unsubscribe from Observables?

How do you prevent memory leaks caused by subscriptions?

How do you combine multiple API calls in Angular?

What is the difference between forkJoin, combineLatest and merge?

Angular performance and forms

How do you improve Angular application performance?

How do you implement lazy loading and code splitting?

How do you handle large datasets in Angular?

How would you display more than 1,000 records efficiently?

How do you implement pagination and virtual scrolling?

How do you create reactive forms?

How do you implement dynamic form validation?

How do you display dynamic validation error messages?

How do you integrate Angular Material with custom CSS?

How do you debug a slow or unresponsive Angular page?

6. React.js

React fundamentals

What is React, and what are its main features?

What is a functional component?

What is the Virtual DOM?

How does React render components?

What is reconciliation in React?

What are React props?

What is state in React?

What are the different types of state in React?

What is the difference between local and global state?

What are React Hooks?

Which React Hooks have you used in your projects?

What is the difference between useState and useEffect?

What is the purpose of useRef?

Which Hook would you use to reference a DOM element?

What is the difference between useEffect and useLayoutEffect?

What is useInsertionEffect?

What is React Context API?

What is prop drilling?

How can you prevent prop drilling?

What is the difference between Context API and Redux?

When would you use Redux instead of Context?

What is Zustand, and how is it different from Redux?

How do you decide between Redux, Zustand and local component state?

How do React components communicate with each other?

What is React Router?

How do you handle multiple pages in a single React application?

What is the difference between a single React application and micro-frontends?

React performance

How do you prevent unnecessary component re-renders?

What is React.memo()?

What is the difference between useMemo() and useCallback()?

How do you implement lazy loading in React?

What is code splitting?

What is tree shaking?

How do you handle large lists in React?

How do you prevent duplicate API calls?

How do you prevent repeated form submissions when users click a button multiple times?

How do you find memory leaks or dangling event listeners in React?

How do you clean up subscriptions and event listeners inside useEffect()?

How do you integrate React with REST APIs?

How do you manage API loading, success and error states?

What are Signals in React, and how do they relate to React state?

React practical development

How would you build a React Todo application with Add and Delete functionality?

How would you build a counter application using React Hooks?

How do you implement form validation for a form with 20 fields?

How do you create reusable components?

How do you implement dynamic tables and dashboards?

How do you handle API responses containing unstructured or inconsistent data?

How do you make a React page responsive?

How do you integrate a Figma design into React?

How do you connect a React frontend to Spring Boot APIs?

7. JavaScript, TypeScript, HTML and CSS

JavaScript fundamentals

What is JavaScript, and why is it used with HTML and CSS?

What is the difference between var, let and const?

What is hoisting?

What is the Temporal Dead Zone?

What is the difference between null and undefined?

What is event delegation?

What is a closure?

What is an anonymous function?

What is a higher-order function?

What are execution context and lexical environment?

What is the JavaScript call stack?

What is the event loop?

How does asynchronous JavaScript work?

What is the difference between callbacks, Promises and async/await?

What is debouncing?

What is throttling?

What is the difference between shallow copy and deep copy?

What is a function prototype?

What is the difference between map(), filter() and reduce()?

What is the difference between synchronous and asynchronous operations?

How do you handle multiple API calls concurrently?

What is the difference between TypeScript and JavaScript?

What are interfaces and types in TypeScript?

What are generics in TypeScript?

HTML and CSS

What is DOCTYPE, and why is it required?

What are the main features introduced in HTML5?

What is the difference between semantic and non-semantic HTML elements?

What are the purposes of the HTML head and body elements?

What does the title tag do?

What is the difference between an HTML class and an ID?

Can an HTML ID be reused multiple times?

What are the different CSS position values?

What is the difference between Flexbox and CSS Grid?

How do you make a webpage responsive?

How do you create a static page from a Figma design using HTML and CSS?

How do you use custom CSS classes with Material UI?

How do you improve frontend performance?

8. Database – SQL, PostgreSQL and MongoDB

SQL and relational databases

What is SQL?

What is the difference between SQL and NoSQL?

What is database normalization?

What are the different normal forms?

What are primary keys and foreign keys?

What are database indexes, and why are they needed?

What is the difference between clustered and non-clustered indexes?

What are SQL joins?

Explain INNER JOIN, LEFT JOIN, RIGHT JOIN and FULL JOIN.

What is the difference between WHERE and HAVING?

What is the difference between DELETE, TRUNCATE and DROP?

What is the difference between GROUP BY and ORDER BY?

What are aggregate functions?

What is a subquery?

What are window functions in SQL?

How do you identify duplicate records in a table?

How do you retrieve the second-highest salary?

How do you optimize a slow SQL query?

How do you investigate a slow PostgreSQL query?

How do you insert 100,000 records efficiently across related tables?

What is database pagination?

What is the difference between offset and keyset pagination?

Database transactions and concurrency

What are ACID properties?

What is transaction isolation?

What are the different transaction isolation levels?

What is a database deadlock?

How do you prevent concurrent updates to the same database record?

How would you prevent two users from booking the same seat?

How do you maintain consistency between live and historical trade data?

How do you retrieve a user's trades from the past week?

How do you implement batch processing and pagination?

How would you manage database records with a defined retention period?

MongoDB and NoSQL

What is MongoDB?

What is the difference between MongoDB and PostgreSQL?

What are collections and documents in MongoDB?

How do you retrieve customer information stored across two MongoDB collections?

What is the MongoDB aggregation framework?

How do you optimize MongoDB queries?

9. Coding Questions – Java

Arrays and numbers

Find the maximum integer in a list using Java 8 Streams.

Find the repeating and missing numbers in an array.

Move all zeros to the end of an array while preserving the order of other elements.

Find the two numbers whose sum equals a given target (Two Sum).

Find the maximum profit from an array of stock prices by buying and selling once.

Merge two sorted lists into one sorted list without duplicates.

Find duplicate values in an array.

Find unique customer IDs from orders greater than 10,000 using Streams.

Count the frequency of each element in an array.

Find the minimum and maximum values in an array.

Maintain a leaderboard of the top five players using a PriorityQueue.

Implement a fixed-capacity LRU cache in Java.

Implement a TTL-based cache.

Strings and character operations

Find the first repeated character in a string.

Find the first non-repeating character in a string.

Find the index of the first repeated character.

Count the frequency of each character in a string.

Sort the characters of a string in ascending and descending order.

Handle uppercase and lowercase characters while sorting.

Check whether a string contains valid matching brackets.

Java Streams and collections

Given student names and scores, print students whose scores occur only once.

Group students by score using Collectors.groupingBy().

Find unique values using distinct().

Find the first non-repeating character using Java Streams.

Explain mapToObj() in a character-processing solution.

Use Predicate and Consumer to filter and process collections.

Count character or element frequencies using Java Streams.

Find the maximum value using reduce().

Demonstrate the use of Function.identity().

OOP and multithreading coding

Write a Java program demonstrating method overloading and overriding.

Fix errors in an inheritance and polymorphism example and show the output.

Implement a Singleton class.

Implement a thread-safe Singleton using a static inner holder class.

Create an immutable class using Java.

Create an immutable data model using Java records.

Write a thread-safe counter using AtomicInteger.

Write a program to prevent two threads from updating the same bank account balance.

Implement asynchronous execution using CompletableFuture.

Implement a concurrent task using ExecutorService.

10. Coding Questions – JavaScript and React

Find duplicate values in an array using JavaScript.

Count the frequency of characters in a string using JavaScript.

Find the first repeated element in an array and return its index.

Flatten a nested array without using flat().

Implement a counter application using React.

Build a Todo application with Add and Delete buttons.

Implement a search box with debouncing.

Implement API search using React Hooks.

Call two APIs concurrently and update the UI after both responses arrive.

Implement form validation with dynamic error messages.

Implement pagination for a large dataset.

Create reusable table and form components.

Implement a React component using useState, useEffect and useRef.

Prevent unnecessary re-renders in a React component.

Implement a component that fetches API data and cleans up its event listeners.

11. Coding Questions – Angular and Kotlin

Angular / TypeScript

Implement a search feature using debounceTime(), distinctUntilChanged() and switchMap().

Call multiple APIs using forkJoin().

Implement a component using Angular lifecycle hooks.

Create a reactive form with dynamic validation.

Implement pagination for a large table.

Implement an Observable subscription with proper cleanup.

Kotlin

What is the difference between var, val and const?

What is the difference between lazy and lateinit?

Write a Kotlin extension function to convert snake_case into kebab-case.

Write a Kotlin extension function using Kotlin Playground.

Write a higher-order function in Kotlin.

What is an inline function, and why is it used?

What are coroutines?

What is the difference between launch and async?

How do you return a result from a coroutine?

How do you execute two API calls concurrently using coroutines?

What are Kotlin Flows?

What is the difference between StateFlow and SharedFlow?

Are Kotlin Flows hot or cold streams?

12. Scenario-Based Interview Questions

Application performance

Your application becomes slow when loading more than 1,000 records. How would you investigate and resolve the issue?

A React or Angular page becomes unresponsive. Where would you start debugging?

Your Spring Boot API suddenly becomes slow in production. How would you identify the root cause?

A PostgreSQL query takes several seconds to execute. How would you optimize it?

Your application has memory leaks. How would you identify and fix them?

A page makes duplicate API calls when a user clicks a button repeatedly. How would you prevent this?

How would you handle large datasets without loading all records into memory?

How would you improve application response time using caching?

Distributed systems and transactions

Two users try to book the same seat simultaneously. How would you prevent double booking?

Two threads update the same bank account balance simultaneously. How would you prevent inconsistent data?

A payment succeeds, but the credit operation fails. How would you handle rollback?

One microservice becomes unavailable while another service depends on it. How would you handle the failure?

A downstream API frequently times out. How would you implement retries and a circuit breaker?

A consumer is down while Kafka producers continue publishing messages. How would you recover?

How would you maintain consistency across multiple microservices?

How would you prevent duplicate payment processing?

How would you coordinate multiple microservices during a distributed transaction?

Frontend and full-stack scenarios

You receive a Figma design. How would you convert it into a responsive frontend?

You need to display a dashboard using data from multiple APIs. How would you design it?

API responses contain inconsistent or unstructured data. How would you process them before displaying them?

How would you implement a user search feature with real-time API results?

A React component keeps re-rendering unnecessarily. How would you debug it?

An Angular component has memory leaks due to subscriptions. How would you fix them?

How would you design a form with 20 fields and dynamic validations?

How would you handle frontend authentication and authorization?

How would you secure payment gateway integration with Amazon Payfort and Apple Pay?

Production support and troubleshooting

What was the hardest production incident you handled end to end?

How would you diagnose an API timeout in production?

What metrics, logs and traces would you examine?

What would you do if you did not know the solution while a customer was waiting?

When would you escalate a production incident?

How would you explain a technical production incident to a non-technical person?

How would you investigate an OutOfMemoryError?

How would you troubleshoot a Spring Boot Whitelabel 404 error?

How would you diagnose an undefined property error in JavaScript?

How would you identify and fix a failed application deployment?

13. AWS, Cloud and DevOps

AWS

Which AWS services have you used in your projects?

How have you deployed a full-stack application using AWS?

What is Amazon S3?

What is the difference between S3 and EC2?

What is an S3 bucket?

How do you authenticate access to an S3 bucket?

How does a Spring Boot application authenticate with S3?

What encryption options are available in S3?

What is SSE-KMS?

What is AWS Lambda, and when would you use it?

Where do you deploy Spring Boot applications in AWS?

What is the difference between Nginx and Tomcat?

How would you monitor an application deployed on AWS?

What is Azure API Management, and how do you manage APIs using it?

Docker, Kubernetes and CI/CD

What is Docker?

What is a Dockerfile?

How do you create a Docker image for a Spring Boot application?

How would you troubleshoot a failing Docker build?

How do you verify that a corrected Dockerfile works?

What is Kubernetes?

Which Kubernetes features have you used?

How do you deploy applications across different environments using Kubernetes?

What is CI/CD?

How have you used Jenkins in your projects?

How do you move code from your local environment to production?

What do you check in GitLab after pushing a feature branch?

How do you handle merge-request feedback?

What happens after a successful Jenkins build?

How do you promote a build to QA, UAT and production?

Where do you select the build number or deployment version?

Where do you check application logs in QA and production?

14. Design Patterns, Architecture and Security

Design patterns and principles

What are design patterns?

Which design patterns have you used in your projects?

What is the Singleton pattern?

Why would you use Singleton?

How do you implement a thread-safe Singleton?

What is the difference between lazy and eager initialization?

Why use a static inner holder class for Singleton?

How would you achieve Singleton-like behavior across multiple containers?

What are SOLID principles?

Explain the Liskov Substitution Principle.

Explain the Interface Segregation Principle.

What is the Strategy pattern?

What is the Factory pattern?

What is the Builder pattern?

Which design patterns are commonly used in Spring Boot?

What is a secure design pattern?

Which security design patterns have you implemented?

Security and networking

How does HTTPS work?

How do a browser and server agree on encryption keys?

What is TLS?

How does JWT-based authentication work?

How do you secure APIs using role-based access control?

How do you prevent unauthorized access to sensitive resources?

How do you secure communication between microservices?

How do you prevent token reuse after logout?

15. End-to-End Full Stack and Project Architecture

Explain an end-to-end feature from React/Angular UI to Spring Boot and the database.

How does a Spring Boot controller receive requests from a React application?

How does the controller communicate with the service and repository layers?

How do you integrate frontend applications with REST APIs?

Explain the request flow in a payment application.

Which layer handles business logic in Spring Boot?

How do you implement authentication from frontend login to backend authorization?

How are access tokens generated and attached to API requests?

How do you integrate a payment gateway?

How did you integrate Amazon Payfort and Apple Pay securely?

How do you design a dynamic analytics dashboard?

Did your dashboard retrieve information from one service or multiple microservices?

How did you handle authorization when multiple APIs supplied dashboard data?

Was your frontend a micro-frontend or a single React application?

How do you manage communication between frontend components?

How do you handle live trading data and historical trade queries?

How do you design an application to support large datasets?

How do you manage application configuration across environments?

How do you monitor and troubleshoot an end-to-end application?

How do you use AI coding assistants without allowing them to modify unrelated modules?

16. Additional Technologies and Tools

Have you worked with Sencha Ext JS?

How many years of experience do you have with Sencha?

What is the difference between Sencha Ext JS and Angular?

Have you worked with GraphQL?

What is the difference between GraphQL and REST?

Have you worked with Python?

Have you integrated an LLM API into a Java or Python application?

How have you used ChatGPT, GitHub Copilot or Microsoft Copilot?

How do you use AI tools during development, debugging and testing?

Have you used observability or APM tools?

Which monitoring and logging tools have you used?

Have you worked with application support or L3 support?

How do you automate daily, weekly and monthly support reports?


Recommended Preparation Priority

Priority 1 – Core technical

Core Java, Java 8/17/21; Collections, HashMap and Streams; Spring Boot, DI, JPA and Transactions; Microservices, Saga and Kafka.

Priority 2 – Frontend

React Hooks, Redux and Zustand; Angular and RxJS; JavaScript and TypeScript; frontend performance.

Priority 3 – Practical coding

Java Streams; arrays and strings; HashMap and collections; React and Angular practical exercises.

Priority 4 – Real-world scenarios

Production troubleshooting; distributed transactions; database optimization; concurrency and performance.

Priority 5 – Infrastructure

AWS, S3, EC2 and Lambda; Docker and Kubernetes; Jenkins and GitLab CI/CD; security and observability.

Preparation tip: Do not only memorize definitions. Prepare one practical example from your projects for each major topic, especially Java, Spring Boot, React, Angular, microservices and database optimization.
