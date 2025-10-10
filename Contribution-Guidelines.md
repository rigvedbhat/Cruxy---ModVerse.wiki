# Contribution Guidelines

Thank you for your interest in contributing to the Cruxy--ModVerse project! We welcome contributions from the community. By participating, you are expected to uphold our Code of Conduct.

### How to Contribute

#### Reporting Bugs
If you find a bug, please ensure it hasn't already been reported by searching the [Issues](https://github.com/your-username/Cruxy--ModVerse/issues) page. If you can't find an open issue addressing the problem, please [open a new one](https://github.com/your-username/Cruxy--ModVerse/issues/new).

Be sure to include:
* A clear and descriptive title.
* A detailed description of the bug and the steps to reproduce it.
* The expected behavior and what actually happened.
* Any relevant screenshots or error logs from the console.

#### Suggesting Enhancements
If you have an idea for a new feature or an improvement to an existing one, please open an issue to discuss it. This allows us to coordinate efforts and prevent duplicated work.

#### Submitting a Pull Request
To contribute code, please follow these steps:

1.  **Fork the repository** by clicking the "Fork" button in the top-right corner.
2.  **Clone your fork** to your local machine:
    ```sh
    git clone [https://github.com/your-github-username/Cruxy--ModVerse.git](https://github.com/your-github-username/Cruxy--ModVerse.git)
    ```
3.  **Create a new branch** for your changes. Please use a descriptive name:
    ```sh
    # For a new feature
    git checkout -b feature/NameOfFeature

    # For a bug fix
    git checkout -b fix/DescriptionOfFix
    ```
4.  **Make your changes** to the code. Ensure your code adheres to the project's style guides.
5.  **Commit your changes** using a descriptive commit message. We follow the Conventional Commits specification.
    ```sh
    git add .
    git commit -m "feat: Add new `/poll` command"
    # or
    git commit -m "fix: Correctly handle embed character limit in buildserver"
    ```
6.  **Push your branch** to your fork on GitHub:
    ```sh
    git push origin feature/NameOfFeature
    ```
7.  **Open a Pull Request (PR)** from your fork to the main project's `main` branch. Provide a clear description of the changes you've made.

### Styleguides

#### Git Commit Messages
We use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). This makes the project history clean and easy to read. Common prefixes include:
* `feat:` (a new feature)
* `fix:` (a bug fix)
* `docs:` (documentation changes)
* `style:` (code formatting, white-space, etc.)
* `refactor:` (code changes that neither fix a bug nor add a feature)
* `chore:` (updating build tasks, package manager configs, etc.)

#### Python Styleguide
Please follow the [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guide for all Python code. Using a linter like `flake8` is highly recommended.

---
We appreciate your contributions to making Cruxy better!