## Hi, I'm Nathan 👋

CS @ Texas A&M ('28). I build **low-latency trading systems and backend infrastructure** in C++, Python and Go, and I prove they're correct before I say they're fast.

Previously: SWE co-op at **AMD** (CPU power-management validation infrastructure) · SWE intern at **Arkane Digital** (AI design-to-code workflows) · contributor to **Apache Arrow**.

## 📌 Featured work

**[Low-Latency Matching Engine](https://github.com/NathanChung4/cpp-matching-engine)** · C++20
Price-time priority limit order book (limit, market, IOC, FOK, cancel, modify) with directly indexed price levels, a bitmap of live levels and O(1) cancels. **30M+ orders/s on one core, p99 166 ns.** Differentially tested against a reference matcher on 2M+ seeded orders, identical on every event; benchmarks reproducible from a seed.

**[Market-Making Simulator](https://github.com/NathanChung4/market-making-simulator)** · Python, NumPy, FastAPI, React
Fixed-spread, inventory-skew and Avellaneda-Stoikov market makers trading identical seeded informed/uninformed flow, with 60-second markouts on every fill. Over 100 seeds with 95% CIs: **A-S earned 21% more PnL than a fixed spread; inventory skew cut PnL volatility 9× and ending inventory 23×.**

**[Financial Transaction Engine](https://github.com/NathanChung4/financial-transaction-engine)** · Go, PostgreSQL
Immutable double-entry ledger with exactly-once idempotent transfers via ordered row locking, a transactional outbox and holds. **5,630 transfers/s (11× target), 0 errors across 170K+ requests**, plus a documented real-world concurrency bug hunt.

**[Apache Arrow contribution](https://github.com/apache/arrow/pull/50877)** · C++, merged
Refactored Parquet C++'s hand-built JSON serialization (8 type implementations) onto Arrow's structured `JsonWriter`, fixing a latent invalid-JSON escaping bug, and extended `JsonWriter` with `GetPrettyString()` after maintainer review widened the scope.

**[DocAgent](https://huggingface.co/spaces/nathanwjchung/docagent)** · FastAPI, Postgres/pgvector
RAG agent with SSE streaming on a public demo: sub-500 ms first token, 93% answer correctness, 239 tests against real Postgres in CI.

## 🛠️ Stack

**C++20 · Python · Go · TypeScript · SQL** — FastAPI · PostgreSQL · React/Next.js · Docker · GitHub Actions · pytest · CMake · ASan/UBSan

## 🎓 At A&M

Asian American InterVarsity (Vision Team, Small Group Leader) · Aggie Coding Club · Aggie AI Society · KSEA

## 📫 Connect

[Portfolio](https://nathanchung.vercel.app/) · [Résumé](./Nathan_Chung_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/nathan-chung4/)
