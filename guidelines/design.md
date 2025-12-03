# Design Guidelines & Coding Principles

### **1. Architecture Principles**

* **Clean Architecture**
  * Layers: `Domain → Application → Interface (API/CLI/UI) → Infrastructure`
* **Hexagonal/Ports and Adapters Pattern**
  * Business logic independent of frameworks, DB, or external systems.

### **2. General Coding Principles**

* **DRY** — Don’t Repeat Yourself.
* **KISS** — Keep It Simple, Stupid.
* **YAGNI** — You Aren’t Gonna Need It (only build what’s needed now).
* **SOLID Principles** — For clean OOP (Single-responsibility, Open-closed, etc.).
* **Separation of Concerns** — Each module has one reason to change.
* **Explicit over Implicit** — Always prefer explicit definitions/configurations.

### **3. Development Best Practices**

* Type-safe code (e.g., TypeScript, Python with type hints, etc.).
* Automated testing: Unit, Integration, E2E.
* Linting, formatting (e.g., Black + Ruff in Python).
* Documentation inline (docstrings) and external (README, Swagger/OpenAPI).
* Error handling and observability (logs, metrics, tracing).

### **4. Local Development Setup**

* Use Docker for consistent local environments.
* Use `docker-compose` for multi-container setups.
* Use `.env` files for configuration management (each microservice should have its own).

### **5. Use UV package manager for python projects**

* Install dependencies using `uv` instead of `pip` and specify them in `pyproject.toml`.
* Use `uv run` to execute scripts, ensuring consistent environments.
* Use `uv test` for running tests, ensuring all dependencies are correctly set up.