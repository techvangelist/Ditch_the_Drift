# Contributing to Ditch the Drift

Thank you for your interest in contributing to this project!

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/Ditch_the_Drift.git`
3. Create a feature branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes thoroughly
6. Commit with clear messages: `git commit -m "Add feature: description"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Create a Pull Request

## Development Guidelines

### Code Style

- Follow Ansible best practices and style guide
- Use YAML syntax with 2-space indentation
- Add comments for complex logic
- Keep roles modular and reusable
- Use meaningful variable names

### Testing

Before submitting a PR, ensure:
- All playbooks run without errors
- Variables are properly templated (no hardcoded values)
- Documentation is updated for new features
- Example configuration files are updated if needed

### Commit Messages

- Use clear, descriptive commit messages
- Start with a verb in present tense (Add, Fix, Update, Remove)
- Reference issue numbers when applicable: `Fix #123: description`

### Pull Requests

- Provide a clear description of the changes
- Link to related issues
- Update documentation as needed
- Ensure no sensitive data (passwords, keys, IPs) are included

## Areas for Contribution

We welcome contributions in these areas:

- **New Roles**: Additional infrastructure or application roles
- **Platform Support**: Support for other hypervisors (VMware, Proxmox)
- **Documentation**: Improved setup guides, troubleshooting tips
- **Testing**: Automated testing, validation scripts
- **Bug Fixes**: Issues, edge cases, compatibility problems

## Security

If you discover a security vulnerability, please email the maintainers privately rather than opening a public issue.

## Questions?

Open an issue with the `question` label for any questions about contributing.

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
