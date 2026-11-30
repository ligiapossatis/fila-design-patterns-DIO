# Waitlist: Medication Availability Notification

The idea is simple: when a medication is out of stock, the patient joins a waitlist. As soon as a new batch arrives, the system sends an SMS or email alert saying "Available for pickup." No hassle, no need to go back to the pharmacy every single day just to check.

Beyond being a Spring Boot REST API, this project is also part of my hands-on lab to practice Design Patterns:

* **Singleton:** Spring handles this out of the box. Every `@Service` and `@RestController` is instantiated once, avoiding unnecessary object creation and memory overhead.
* **Strategy:** Each patient has their own preferred notification channel. Instead of bloating the code with conditionals, each notification method is isolated in its own class (`SmsNotificacao`, `EmailNotificacao`), implementing the same interface.
* **Facade:** Instead of making the Controller handle saving to the database, checking stock, and triggering notifications all at once, the Facade encapsulates that complexity behind the scenes and keeps the API entry point clean.

## Technologies Used
* Java 17
* Spring Boot 3 (Web, Data JPA)
* H2 Database

## Running Locally
1. Clone the repository.
2. Open it in your IDE.
3. Run the `FilaApplication` class.
4. Send `POST` requests to `/api/entrar-fila/{medicamentoId}` with the patient's details and chosen notification type.

I chose to build this project to bridge a real-world problem—which I have been continuously working to improve—with a deeper practical study of software architecture and Design Patterns.
