# CURRICULUM — Sabit Sıralı Müfredat (her oturum okunur)

> **DURUM: İSKELET.** Domain başlıkları aşağıda sabit sırada listelendi.
> Her domain'in modül kırılımı, exit kriterleri ve görevleri **"müfredatı üret" dediğinde** doldurulacak.

Kural: Domainler sırayla işlenir; her domain içinde konular sıralıdır.
Mentor sırayı atlamaz, yalnızca zayıflıkta geri döner.

---

## Domain Sırası (sabit)

### A. CS Temelleri
> Kapsam: program nasıl çalışır, CPU/bellek/stack/heap/register, OS temelleri, process/thread,
> scheduling, I/O, filesystem, networking, HTTP/TCP/TLS/DNS, Big-O, veri yapıları, algoritmalar,
> recursion, sorting/searching, graph/tree, hashing, memory model.
- _(modüller doldurulacak)_

### B. Core Java
> Kapsam: JVM mimarisi, bytecode, class loading, stack vs heap, GC, Java Memory Model,
> collections internals, generics, exceptions, reflection, annotations, serialization, streams,
> functional interfaces, records, sealed classes, pattern matching, Java 17/21+, virtual threads,
> concurrency, executors, locks, atomics, CompletableFuture, thread safety, performance tuning.
- _(modüller doldurulacak)_

### C. Spring & Spring Boot
> Kapsam: DI, IoC, bean lifecycle, proxy, AOP, transactions, MVC, validation, exception handling,
> REST tasarımı, Spring Security, Spring Data JPA, Hibernate internals, lazy/eager, N+1,
> transaction propagation, Actuator, config, profiles, testing, observability, production readiness.
- _(modüller doldurulacak)_

### D. Veritabanı & Persistence
> Kapsam: SQL, index, query plan, transaction, isolation levels, lock, deadlock,
> optimistic/pessimistic locking, connection pooling, JPA vs JDBC, ORM trade-off, caching, Redis,
> eventual consistency, outbox pattern, migration.
- _(modüller doldurulacak)_

### E. Dağıtık Sistemler & Mimari
> Kapsam: scalability, availability, reliability, CAP, consistency models, load balancing,
> API gateway, rate limiting, circuit breaker, retry/timeout, idempotency, message queue,
> Kafka/RabbitMQ, event-driven, saga, CQRS, microservices, modular monolith, service discovery,
> distributed tracing, resilience, Docker, Kubernetes temelleri, CI/CD, feature flags.
- _(modüller doldurulacak)_

### F. Test & Kalite
> Kapsam: unit, integration, contract testing, Testcontainers, mocking, TDD, mutation testing,
> code review, refactoring, clean code, design smells, tech debt, legacy code.
- _(modüller doldurulacak)_

### G. Design Patterns & Mimari
> Kapsam: SOLID, GoF, enterprise patterns, hexagonal, clean architecture, layered,
> DDD temelleri, aggregate, domain/application service, anti-corruption layer.
- _(modüller doldurulacak)_

### H. Live Coding & LeetCode
> Kapsam: pattern-bazlı DSA (array, string, hashmap, two pointers, sliding window, stack/queue,
> binary search, tree, graph, DP temelleri, backtracking, priority queue, greedy)
> + mülakat iletişimi, sesli düşünme, panik yönetimi.
- _(modüller doldurulacak)_

### I. System Design Mülakatı
> Kapsam: gereksinim, kapasite, API, veri modeli, bileşen, trade-off, bottleneck, failure,
> observability, güvenlik, maliyet, senior vs principal beklenti farkı.
- _(modüller doldurulacak)_

### J. Behavioral & Seniority
> Kapsam: ownership, mentoring, conflict, production incident, teknik liderlik, karar verme,
> trade-off, product/business iletişimi, geçmiş proje etkisini anlatma,
> zayıf deneyimi dürüst ama güçlü hikâyeye çevirme.
- _(modüller doldurulacak)_

---

## Her Modül İçin Üretilecek Alanlar (doldurulurken kullanılacak şablon)
- Neden senior mülakatında önemli
- Yüzeysel anlama nasıl görünür
- Senior / (varsa) principal anlama nasıl görünür
- Pratik görev
- Debugging görevi
- Mülakat soruları
- **Exit kriteri**
- Tekrar tetikleyici
- Mobil karta ve mock soruya dönüştürme
