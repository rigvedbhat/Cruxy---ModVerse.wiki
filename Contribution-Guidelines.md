# Contribution Guidelines for Cruxy

Thank you for your interest in contributing to Cruxy! To keep this project organized, high-quality, and consistent, please follow these guidelines.

---

## 1. Reporting Issues

Before submitting a new issue:

* Check existing issues to see if your bug, suggestion, or question has already been reported.
* Include clear steps to reproduce bugs, screenshots if applicable, and any error messages.

### Template for Bug Reports:

```
**Description:** Brief description of the bug.
**Steps to Reproduce:**
1. 
2. 
3. 
**Expected Behavior:** What you expected to happen.
**Actual Behavior:** What actually happened.
**Environment:** Python version, OS, bot version, Discord API version.
```

---

## 2. Feature Requests

* Open an issue describing the feature.
* Include use cases, benefits, and any optional sketches/mockups.
* Discuss your idea with maintainers if it’s a large or complex feature.

---

## 3. Setting Up the Development Environment

1. **Fork the repository**
2. **Clone your fork**

```
git clone https://github.com/yourusername/Cruxy---ModVerse.git
cd Cruxy---ModVerse
```

3. **Install dependencies**

```
pip install -r requirements.txt
```

4. **Create a `.env` file** with your Discord bot token and Gemini API key:

```
DISCORD_TOKEN=your_discord_token
GEMINI_API_KEY=your_gemini_api_key
```

5. **Run the bot locally**

```
python bot.py
```

---

## 4. Branching Strategy

* Use `main` for production-ready code.
* Create feature branches from `main` for each new addition or bugfix.

  * Example: `feature/profanity-improvements` or `bugfix/database-schema`
* Keep your branch focused and small.

---

## 5. Coding Standards

* Use **Python 3.10+**.
* Follow **PEP8** style guidelines.
* Use descriptive variable names.
* Write clear docstrings for all functions and classes.
* Keep cogs modular and organized.
* Avoid committing sensitive information (tokens, API keys).

---

## 6. Committing Changes

* Commit only related changes together.
* Use clear, concise commit messages.

  * Format: `<category>: <short description>`
  * Example: `moderation: add configurable mute duration`
* Include issue numbers if applicable: `fixes #12`

---

## 7. Pull Requests

* Ensure your branch is up-to-date with `main`.

```
git fetch origin
git rebase origin/main
```

* Push your branch to your fork.
* Open a Pull Request (PR) against `main`.
* Include a detailed description of your changes and their purpose.
* Ensure all existing functionality works and add tests if possible.
* Maintainers may request changes; respond politely and update accordingly.

---

## 8. Code Review

* Be prepared for constructive feedback.
* Focus on readability, maintainability, and correctness.
* Reviewers may suggest improvements or request refactoring.

---

## 9. Style Guide and Linting

* Use `flake8` or `pylint` to check code style.
* Run linting before committing.
* Keep code clean and organized.

---

## 10. Testing

* Test your changes locally before submitting.
* Ensure you do not break existing commands.
* For new features, provide usage instructions and test cases.

---

## 11. Additional Notes

* Contributions are welcome for documentation, code, and ideas.
* Avoid force-pushing to shared branches.
* Communicate clearly when proposing major changes.

---

Thank you for helping improve Cruxy! Your contributions make this bot smarter, safer, and more reliable for the community.
