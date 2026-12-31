### Hi, I'm Aurélien 👋

I'm a remote worker 🌍

- 🚀 Helping open-source repositories improve their performance:
  - **curl**
    - [mime: faster mime encoding](https://github.com/curl/curl/commit/6b8b274870ca980af657f391e20f2b78981dfb45) (co-authored) — base64 1.62×, quoted-printable text 4.13×, quoted-printable binary 3.94×
    - [http: reject header name candidates with a colon test before comparing](https://github.com/curl/curl/commit/d1ff7b28e203fce8110c094fcbd82d211194e2c2) — header dispatch −40% to −43%
    - [hsts: cache the hostname length](https://github.com/curl/curl/commit/434b1ffbd39fd664344970b5fc3265b7fe942b87) — HSTS file loading −35% to −40%
  - **actions-runner-controller**, the Kubernetes controller for GitHub Actions self-hosted runners
    - [perf: skip cache deep copy in EphemeralRunnerSet reconcile](https://github.com/actions/actions-runner-controller/pull/4789) — reconcile −85%, memory −83%, allocations −99.8%
    - [Rebuild the cached Actions client when proxy settings change](https://github.com/actions/actions-runner-controller/pull/4793) — proxy changes take effect without restarting the controller
  - **gin-contrib/sse**, the Server-Sent Events implementation used by the Gin Framework
    - [perf(encoder): fast-path string and []byte data without allocations](https://github.com/gin-contrib/sse/pull/70) — encoding time up to −95.1%, no more allocations
- 💻 Fullstack developer (Go / PHP / Python for Backend ; React / Vuejs for Frontend)
- 📝 Symfony source code and documentation contributor
- 💼 Working at @Qonto
- ⚡ Build Core Banking Systems, librairies for French Electronic Invoicing and many other topics
- ⚒️ I like working with PostgreSQL, RabbitMQ, Redis, Kafka...

You can sponsor my work by donating via [GitHub Sponsors](https://github.com/sponsors/AurelienPillevesse).
