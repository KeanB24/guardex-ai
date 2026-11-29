# Contributing to GuardEx

Thank you for your interest in contributing! This guide will help you get started and ensure a smooth collaboration process.

## How to Contribute

1. **Fork** the repository – click the "Fork" button on GitHub.
2. **Clone** your fork:
   ```bash
   git clone https://github.com/<your-username>/guardex-ai.git
   ```
3. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. **Make your changes** following the project's coding style.
5. **Run tests** locally:
   ```bash
   pytest tests/ -v
   ```
6. **Commit** with a clear message and push:
   ```bash
   git push origin feature/your-feature-name
   ```
7. **Open a Pull Request** against `main`.

## Code Style

- 4‑space indentation
- Line length < 80 characters
- Commit messages start with a verb (Add, Fix, Update, Remove)

## Testing

Run the full test suite:
```bash
pytest tests/ -v
```
All tests must pass before merging.

## Documentation

If you add new features, update the relevant docs.

## Code of Conduct

Please follow the repository's Code of Conduct. Be respectful and constructive.

---

For more details, see the [CONTRIBUTING.md template](https://github.com/atliq/guardex-ai/blob/main/CONTRIBUTING.md).
