# MVP Feature Tracking

This page explains how to track the progress of features for your Minimum Viable Product (MVP) using the BitGeek Project Template.

## The Importance of MVP Tracking

Proper MVP tracking helps teams:

- Stay focused on essential features
- Track progress toward a releasable product
- Manage scope and prevent feature creep
- Prioritize work effectively
- Communicate progress to stakeholders
- Make data-driven decisions about release readiness

## Using the Major Features Template

BitGeek Software projects use a standardized approach to tracking MVP features using the `MAJOR_FEATURES.md` file created from the template.

### Setting Up Your MVP Tracking

1. Copy the template to your project root:

```bash
cp docs/boilerplate/MAJOR_FEATURES_TEMPLATE.md MAJOR_FEATURES.md
```

2. Edit the file to include your specific MVP features
3. Ensure each feature has an associated ticket reference
4. Review the file with stakeholders to confirm MVP scope

### Format and Structure

The MVP tracking file uses a checkbox-based approach with clear categorization:

```markdown
## MVP Features

### Category Name
- [ ] Feature 1 (TICKET-XXX)
- [ ] Feature 2 (TICKET-XXX)
- [ ] Feature 3 (TICKET-XXX)

### Another Category
- [ ] Feature 4 (TICKET-XXX)
- [ ] Feature 5 (TICKET-XXX)
```

Categories typically include:
- Authentication and Authorization
- Core Functionality
- Data Management
- User Interface
- Testing & Quality Assurance

### Marking Progress

- Use checkboxes to track completion status:
  - `[ ]` - Not started or in progress
  - `[x]` - Completed

- For partially complete features, include a percentage estimate:
  ```
  - [ ] Feature 1 (TICKET-XXX) (75%)
  ```

## Maintaining Your MVP Tracking

### When to Update

Update your MVP tracking:
- During sprint planning
- At the end of each sprint
- When significant progress is made on a feature
- When reprioritization occurs
- Before stakeholder meetings

### How to Update

1. Mark completed features with `[x]`
2. Update percentage completion for in-progress items
3. Document any scope changes (additions or removals)
4. Commit updates to version control to maintain a history of progress

## Post-MVP Features

The template also includes a section for tracking features planned for after the MVP release:

```markdown
## Post-MVP Features (Prioritized)

### Enhanced User Experience
- [ ] Feature A (TICKET-XXX)
- [ ] Feature B (TICKET-XXX)
```

This helps:
- Manage stakeholder expectations
- Capture important future features without derailing MVP
- Plan for future development phases
- Provide a parking lot for good ideas that aren't MVP-critical

## Best Practices for MVP Tracking

1. **Be ruthless about scope**: Only include genuinely essential features in the MVP section
2. **Keep tickets updated**: Ensure tickets referenced in the MVP doc stay current
3. **Review regularly**: Make MVP tracking reviews part of your team rituals
4. **Visualize progress**: Consider adding overall progress metrics (e.g., "MVP: 65% complete")
5. **Maintain history**: Commit updates regularly to create a record of progress
6. **Link to details**: Ensure tickets contain implementation details for each feature

## Example MVP Feature List

Here's an example of a well-structured MVP feature list:

```markdown
## MVP Features

### Authentication and Authorization
- [x] User registration (AV-101)
- [x] Login system (AV-102)
- [x] Password reset (AV-103)
- [ ] Role-based permissions (AV-104) (85%)
- [ ] Session management (AV-105) (50%)

### Core Functionality
- [x] Product catalog browsing (AV-110)
- [x] Product search (AV-111)
- [x] Product filtering (AV-112)
- [ ] Shopping cart (AV-113) (90%)
- [ ] Checkout process (AV-114) (30%)

### Data Management
- [x] Database schema setup (AV-120)
- [x] Data validation (AV-121)
- [x] CRUD operations for products (AV-122)
- [ ] CRUD operations for orders (AV-123) (75%)
```

## Additional Resources

- [Getting Started Guide](Getting-Started)
- [Project Structure](Project-Structure)
- [Naming Conventions](Naming-Conventions)

---

Made with ❤️ by BitGeek Software 