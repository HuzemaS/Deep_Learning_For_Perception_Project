# Contributing to Deep Learning for Perception Project

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to this project.

## 📋 Code of Conduct

Please note that this project is released with a Contributor Code of Conduct. By participating, you are expected to uphold this code of conduct and treat all contributors with respect.

---

## 🐛 Reporting Issues

Before creating bug reports, check the issue list as you might find out that you don't need to create one. When you create a bug report, please include as many details as possible:

- **Clear descriptive title**
- **Description of the issue** - step-by-step reproduction
- **Expected behavior** vs. **Actual behavior**
- **Screenshots or logs** (if applicable)
- **Your environment** - OS, Python version, CUDA version, etc.

---

## 💡 Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please include:

- **Clear descriptive title**
- **Detailed description** of the suggested enhancement
- **Use cases** and examples
- **Implementation considerations** (if you have ideas)

---

## 🔧 Development Setup

1. **Fork the repository** on GitHub

2. **Clone your fork locally:**
   ```bash
   git clone https://github.com/yourusername/dl-perception-project.git
   cd dl-perception-project
   ```

3. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

4. **Install development dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## 📝 Coding Standards

- **Python Style:** Follow [PEP 8](https://pep8.org/) guidelines
- **Naming Conventions:** Use clear, descriptive variable and function names
- **Documentation:** Include docstrings for functions and classes
- **Comments:** Add comments for complex logic
- **Type Hints:** Use type annotations where applicable (Python 3.8+)

---

## 📍 Pull Request Process

1. **Create a feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** and commit with clear, descriptive messages:
   ```bash
   git commit -m "Add brief description of changes"
   ```

3. **Push to your fork:**
   ```bash
   git push origin feature/your-feature-name
   ```

4. **Create a Pull Request** on the main repository with:
   - Clear title describing the changes
   - Detailed description of what was changed and why
   - Reference to any related issues (e.g., "Fixes #123")
   - Screenshots or outputs if applicable

5. **Address feedback** - Be responsive to code review comments

---

## 📊 Commit Message Guidelines

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally after the first line

Example:
```
Add YOLO inference pipeline

- Implement batch inference
- Add visualization utilities
- Closes #42
```

---

## 🧪 Testing

- Test your changes locally before submitting a PR
- For notebooks: verify all cells execute without errors
- For Python scripts: ensure dependencies are correctly imported

---

## 📚 Project Structure

```
├── Waste_Object_Detection_YOLO/
│   ├── README.md
│   ├── requirements.txt
│   ├── Waste_Object_Detection_and_Segmentation.ipynb
│   └── Checkpoints/
├── Urdu_Poetry_Generation/
│   ├── README.md
│   ├── requirements.txt
│   ├── RNN_LSTM_TRANSFORMER.ipynb
│   ├── Data/
│   └── Visualizations/
├── README.md
├── LICENSE
├── .gitignore
└── CONTRIBUTING.md
```

---

## ❓ Questions?

Feel free to open an issue with the `question` label or start a discussion. We're here to help!

---

## 🙏 Thank You!

Your contributions to this project are greatly appreciated. Thank you for helping make this a better resource for everyone!

---

**Happy Contributing!** 🎉
