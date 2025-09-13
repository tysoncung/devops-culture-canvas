# Contributing to DevOps Culture Canvas

First off, thank you for considering contributing to the DevOps Culture Canvas! It's people like you that make this tool better for everyone in the DevOps community.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Enhancements](#suggesting-enhancements)
- [Contributing Code](#contributing-code)
- [Contributing Documentation](#contributing-documentation)
- [Sharing Success Stories](#sharing-success-stories)
- [Translation Guidelines](#translation-guidelines)
- [Style Guides](#style-guides)
- [Community](#community)

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to devops-culture@example.com.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples**
- **Describe the behavior you observed and what you expected**
- **Include screenshots if relevant**
- **Note your environment** (OS, browser, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear and descriptive title**
- **Provide a detailed description of the suggested enhancement**
- **Explain why this enhancement would be useful**
- **List any similar tools or examples that demonstrate the enhancement**

### Contributing Code

#### Pull Request Process

1. **Fork the repository** and create your branch from `main`
2. **Make your changes** following our style guides
3. **Test your changes** thoroughly
4. **Update documentation** if needed
5. **Submit a pull request** with a clear description

#### Pull Request Guidelines

- Fill in the required template
- Include screenshots for UI changes
- Update the README.md with details of changes if applicable
- Ensure all tests pass
- Request review from maintainers

### Contributing Documentation

Documentation improvements are always welcome! This includes:

- Fixing typos or clarifying language
- Adding examples or diagrams
- Translating documentation
- Creating video tutorials
- Writing blog posts

### Sharing Success Stories

We love hearing how organizations use the DevOps Culture Canvas! Share your story:

1. Create a markdown file in `/examples`
2. Include:
   - Organization context (size, industry)
   - Initial state and challenges
   - How you used the canvas
   - Results and metrics
   - Lessons learned
3. Submit a pull request

### Translation Guidelines

Help make the canvas accessible globally:

1. Create a new directory: `/translations/[language-code]`
2. Translate the main files:
   - README.md
   - QUICK_ASSESSMENT.md
   - Canvas templates
3. Maintain formatting and structure
4. Include translator credits
5. Submit pull request

## Style Guides

### Git Commit Messages

- Use present tense ("Add feature" not "Added feature")
- Use imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit first line to 72 characters
- Reference issues and pull requests

Example:
```
Add Spanish translation for workshop guide

- Translate all workshop materials
- Update navigation to include language selector
- Add translator credits to README

Fixes #123
```

### Documentation Style

- Use Markdown formatting
- Include table of contents for long documents
- Add code examples where relevant
- Use clear, concise language
- Include visual aids (diagrams, screenshots)

### Code Style

For HTML/CSS/JavaScript contributions:

- Use 2 spaces for indentation
- Use semantic HTML
- Follow accessibility guidelines
- Comment complex logic
- Test across browsers

## Community

### Getting Help

- **GitHub Discussions**: Ask questions and share ideas
- **Slack Channel**: Join our community chat
- **Email**: devops-culture@example.com

### Recognition

Contributors are recognized in:

- [CONTRIBUTORS.md](CONTRIBUTORS.md) file
- Release notes
- Annual contributor spotlight
- Conference presentations

## Development Setup

### Prerequisites

- Git
- Text editor
- Web browser
- Optional: Local web server

### Local Development

1. Fork and clone the repository:
```bash
git clone https://github.com/yourusername/devops-culture-canvas.git
cd devops-culture-canvas
```

2. Create a branch:
```bash
git checkout -b feature/your-feature-name
```

3. Make your changes

4. Test locally:
```bash
# For HTML files
python -m http.server 8000
# Or
npx http-server
```

5. Commit and push:
```bash
git add .
git commit -m "Description of changes"
git push origin feature/your-feature-name
```

6. Create pull request on GitHub

## Review Process

### What to Expect

- **Initial Review**: Within 3 business days
- **Feedback**: Constructive suggestions for improvements
- **Iterations**: May require changes before merging
- **Merge**: Once approved by maintainers
- **Recognition**: Added to contributors list

### Review Criteria

- Alignment with project goals
- Quality and completeness
- Documentation updates
- Test coverage
- Community impact

## Types of Contributions We're Looking For

### High Priority

- 🌟 Industry-specific adaptations
- 🌟 Case studies with metrics
- 🌟 Integration guides for other tools
- 🌟 Accessibility improvements
- 🌟 Mobile-responsive designs

### Always Welcome

- ✅ Bug fixes
- ✅ Documentation improvements
- ✅ Translation updates
- ✅ Example scenarios
- ✅ Workshop materials

### Future Ideas

- 💡 Assessment automation tools
- 💡 Progress tracking dashboards
- 💡 Integration with CI/CD tools
- 💡 Machine learning insights
- 💡 Gamification elements

## Questions?

Don't hesitate to reach out:

- **GitHub Issues**: Technical questions
- **Discussions**: General questions
- **Email**: devops-culture@example.com
- **Twitter**: @DevOpsCulture

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Thank you for making the DevOps Culture Canvas better for everyone!** 🚀