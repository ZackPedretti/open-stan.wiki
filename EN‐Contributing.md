# 🤝 Contributing

Open STAN is an open-source project that welcomes **contributions, issue reports, feature requests, and pull requests**.  
Whether you're fixing a bug, improving documentation, or adding a new endpoint, your help is greatly appreciated.

This page explains how to contribute effectively and consistently with the project's architecture and standards.

---

## Contribution Workflow

### 1. **Open an Issue (Optional but Recommended)**
Before starting work, consider opening an issue to:
- Propose a new feature  
- Report a bug  
- Discuss an architectural question  
- Suggest an improvement  

This ensures alignment and avoids duplicate work.

---

### 2. **Follow the Architecture**
When contributing code, try to respect the existing structure described in the [Architecture wiki page](https://github.com/ZackPedretti/open-stan/wiki/EN%E2%80%90Architecture):

- Each endpoint belongs in the `endpoints/` module  
- All public JSON types must live in the `entities/` module  
- Shared logic goes into `utils.rs`  
- Complexity should be hidden behind clean, normalized structs  
- Token logic must remain inside `navitia_token.rs`

Maintaining this structure keeps the project readable and predictable.

---

### 3. **Write Clear, Explicit Code**
Open STAN values clarity over cleverness.  
Please ensure that your code:

- Is easy to understand  
- Is explicit rather than implicit  
- Uses meaningful variable names  
- Includes comments when behavior is not obvious  
- Avoids unnecessary abstraction  

If something is complex, leave a comment explaining **why**, not just *what*.

---

### 4. **Create a Pull Request**
Once you are ready:

1. Push your changes to a branch  
2. Open a pull request on GitHub  
3. Provide a clear description of:
   - The problem solved  
   - The approach used  
   - Any limitations or considerations  
4. Link relevant issues if applicable  

Pull requests are reviewed for:
- Code clarity  
- Architectural consistency  
- Potential edge cases  
- Impact on maintainability  

---

## About Tests

Open STAN currently lacks automated tests, but this is **temporary**.  
A crate to test endpoints more easily is planned to streamline testing for **every function that makes requests**.

A separate page explains the testing goals and future structure:  
➡️ See the **[Tests wiki page](https://github.com/ZackPedretti/open-stan/wiki/EN%E2%80%90Tests)**.

Contributors are encouraged to keep testability in mind when designing new features, even before the full test suite is introduced.

---

## 🙌 Thank You

Every contribution—small or large—helps make Open STAN more robust, reliable, and useful to the community.

If you’re unsure where to start, feel free to open an issue or ask a question!
