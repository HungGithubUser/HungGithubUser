### Hi, I'm Hung. I make .NET backends reliable.

Senior backend engineer (ex-Thoughtworks), based in Ho Chi Minh City. I build event-driven .NET systems: Kafka, outbox, idempotent handlers, event sourcing, on AWS and PostgreSQL.

**Available part-time** for EU teams, 15–20 h/week during your afternoons (12:00–17:00 CET).

- 🔍 **Reliability review** of your .NET message processing: €450 fixed, one week, no fee if it finds nothing worth fixing
- 🛠️ **Fix sprints** and **part-time backend capacity**

🔬 Sample review: [eshop-reliability-review](https://github.com/HungGithubUser/eshop-reliability-review): 4 messaging bugs in Microsoft's eShop, each proven by a failing test ([shared with the eShop team](https://github.com/dotnet/eShop/issues/1134)).

✍️ Blog: [Reliable message processing in .NET](https://hunggithubuser.github.io/reliable-backend/blog/): outbox, idempotent consumers, retries, ordering, testing failure.

📈 Latest, each measured with tests:
- [One setting took an outbox relay from 170 to 4,000 Kafka messages a second](https://hunggithubuser.github.io/reliable-backend/blog/kafka-outbox-relay-linger-ms-dotnet.html)
- [Per-key parallel Kafka consumers: 7.8 s → 0.31 s without breaking order or losing offsets](https://hunggithubuser.github.io/reliable-backend/blog/kafka-parallel-consumer-dotnet.html)
- [The outbox relay that silently skips messages (sequence ids vs commit order in PostgreSQL)](https://hunggithubuser.github.io/reliable-backend/blog/outbox-commit-order-postgresql.html)
- [Outbox relay latency: polling vs LISTEN/NOTIFY, measured](https://hunggithubuser.github.io/reliable-backend/blog/outbox-listen-notify-dotnet.html)

📦 Example: [reliable-orders](https://github.com/HungGithubUser/reliable-orders): outbox, idempotent Kafka consumers, optimistic concurrency, Testcontainers tests.

📫 hungduong150698@gmail.com · 🌐 [hunggithubuser.github.io](https://hunggithubuser.github.io)

<sub>C# · .NET · ASP.NET Core · Kafka · AWS · PostgreSQL · Marten · Docker · Kubernetes</sub>
