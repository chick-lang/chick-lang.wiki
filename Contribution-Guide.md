Thank you for contributing to this project. Please follow the guidelines below when participating in development.

## 1. Using AI Tools
- **Ultimate responsibility lies with humans**: Even if code is created or assisted by AI tools (such as GitHub Copilot or ChatGPT), the submitter (a human) bears full responsibility for the content, behavior, and security of the submitted PR.
- Please ensure you have verified the code, confirmed compliance with the license, and verified that it behaves as intended before submitting a PR.

## 2. Development Methodology (TDD)
- This project adopts **Test-Driven Development (TDD)**.
- When implementing new features or fixing bugs, be sure to **write the test code (Red) before the implementation** and proceed with the implementation only after the tests pass (Green).

## 3. Branch Strategy (GitHub Flow)
- We use **GitHub Flow** for development.
  1. Fetch the latest code from the `main` branch and create a feature branch for your work (e.g., `feature/xxx`, `fix/yyy`).
  2. Commit your changes locally and push them to the remote repository.
  3. To get reviews and feedback early on, create a Draft Pull Request as needed.
  4. Once the review is approved and all CI/tests have passed, merge into the `main` branch.