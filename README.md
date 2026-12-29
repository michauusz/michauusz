# Michał Pawłowski

Backend .NET Developer with 5+ years of commercial experience in banking, investment fund software and travel management. I work mainly with C#/.NET, ASP.NET Core, Azure Functions and SQL Server.

**Stack:** C#, .NET, ASP.NET Core, Azure (Functions, Durable Functions, Service Bus, Key Vault), SQL Server, Python, RabbitMQ, Redis, Docker, Azure DevOps

### Pinned projects

- [reconciliation-service](https://github.com/michauusz/reconciliation-service) – .NET 10 Web API and background worker that reconcile supplier invoices with purchase orders. Transactional outbox, retries, crash recovery, a tuned SQL report, and integration tests on real SQL Server and RabbitMQ.
- [vat-whitelist-checker](https://github.com/michauusz/vat-whitelist-checker) – a Windows program for Polish companies that checks many bank accounts at once against the Ministry of Finance's VAT white list (.NET 10, ASP.NET Core). Streams a 250 MB daily archive into a compact index, works from the browser or the command line, and is tested on Windows and Linux. [Download](https://github.com/michauusz/vat-whitelist-checker/releases/latest).
- [durable-price-refresh](https://github.com/michauusz/durable-price-refresh) – Azure Durable Functions (.NET 10, isolated worker) with the Async Request-Reply pattern: parallel batches with a limit, retries, progress, idempotent start and cancellation. Unit tests and CI.
- [GroupMailer](https://github.com/michauusz/GroupMailer) – ASP.NET Core API that sends emails to contact groups through a RabbitMQ queue (EF Core, SQL Server, MailKit, Docker Compose).
- [CardAction](https://github.com/michauusz/CardAction) – recruitment task: an API that returns allowed card actions based on card type, status and PIN, with one class per rule and xUnit tests.

[LinkedIn](https://linkedin.com/in/pawlowski-michal)
