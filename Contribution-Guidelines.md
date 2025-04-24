# Contribution Guidelines

This page outlines the workflow and best practices for contributing to projects based on the BitGeek Project Template.

## Core Principles

All contributions to BitGeek Software projects should adhere to these principles:

1. **Quality First**: Code should be well-tested, maintainable, and documented
2. **Consistency**: Follow established patterns and conventions
3. **Traceability**: All changes should link to a specific ticket/issue
4. **Documentation**: Update relevant documentation with code changes
5. **Versioning**: Follow semantic versioning for all changes

## Versioning Policy

BitGeek Software follows [Semantic Versioning](https://semver.org/) (SemVer) for all projects:

```
MAJOR.MINOR.PATCH
```

Where:
- **MAJOR** version (x.0.0): Incompatible API changes or major redesigns
- **MINOR** version (0.x.0): New features in a backward compatible manner
- **PATCH** version (0.0.x): Bug fixes and minor improvements

### Version Update Requirements

Every pull request that modifies functionality **MUST** include appropriate version updates to:

1. `VERSION` file
2. Version badge in `README.md`
3. `CHANGELOG.md`

## Contribution Workflow

### 1. Begin with a Ticket

All work begins with a properly documented ticket:

1. Create a ticket in the `tickets/` directory following the template
2. Ensure the ticket has a unique ID (e.g., `AV-175`)
3. Include comprehensive information in the ticket

### 2. Create a Feature Branch

Branch naming should follow this convention:

```
feature/PROJECT-XXX_short_description
bugfix/PROJECT-XXX_short_description
hotfix/PROJECT-XXX_short_description
```

Example:
```bash
git checkout -b feature/AV-175_user_authentication
```

### 3. Make Your Changes

When implementing changes:

- Follow the [naming conventions](Naming-Conventions)
- Write clean, well-documented code
- Include tests for new functionality
- Update documentation as necessary

### 4. Update Version Information

For any functional changes:

1. Determine the appropriate version increment
2. Update the `VERSION` file
3. Update the version badge in `README.md`
4. Add an entry to `CHANGELOG.md`

Example `CHANGELOG.md` entry:

```markdown
## [1.2.0] - 2025-04-24

### Added
- User authentication system with multi-factor authentication (AV-175)
- Password strength meter on registration form (AV-176)

### Changed
- Improved error messages for form validation (AV-177)

### Fixed
- Fixed session timeout issues (AV-178)
```

### 5. Commit Your Changes

Follow these commit message guidelines:

- Include the ticket number at the beginning
- Use the present tense
- Be descriptive but concise
- Include version information for version changes

Examples:
```
AV-175: Add user authentication controller
AV-176: Implement password strength validation
v1.2.0: Update version and changelog for authentication features
```

### 6. Create a Pull Request

1. Push your branch to the remote repository
2. Create a pull request with a descriptive title and description
3. Reference the ticket number in the PR description
4. Complete the pull request template checklist
5. Request reviews from appropriate team members

### 7. Address Review Feedback

- Respond to all review comments
- Make requested changes
- Push additional commits to the PR
- Request re-review when ready

### 8. Merge and Tag

After approval:

1. Merge the PR into the main branch
2. If version changes were included, create and push a Git tag:

```bash
git tag -a vX.Y.Z -m "Version X.Y.Z release"
git push origin vX.Y.Z
```

## Code Style Guidelines

### Python

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guide
- Use meaningful variable and function names
- Add comments for complex logic
- Include docstrings for all functions and classes
- Keep functions small and focused on a single responsibility

### JavaScript

- Follow [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- Use ES6+ features where appropriate
- Add JSDoc comments for functions and classes
- Use meaningful variable and function names

### CSS

- Use consistent naming convention (preferably BEM)
- Organize CSS by components
- Use variables for colors, fonts, and other repeated values
- Comment on complex selectors or non-obvious styling

## Testing Requirements

- Unit tests must be included for new functionality
- Maintain or improve code coverage with changes
- Include integration tests for critical features
- Tests should be organized and clearly named

## Documentation Requirements

- Update relevant README files
- Update API documentation if endpoints change
- Update the Major Features tracking for completed items
- Include code examples for complex functionality

## Version Update Checklist

Before submitting a pull request, ensure:

- [ ] Version number is incremented appropriately
- [ ] `VERSION` file is updated
- [ ] Version badge in `README.md` is updated
- [ ] New entry is added at the top of `CHANGELOG.md`
- [ ] Commit message includes version number

## Additional Resources

- [Project Structure](Project-Structure)
- [Naming Conventions](Naming-Conventions)
- [MVP Tracking](MVP-Tracking)

---

Made with ❤️ by BitGeek Software 