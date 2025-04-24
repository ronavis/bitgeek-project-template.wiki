# Naming Conventions

This page outlines the naming conventions and standards used throughout BitGeek Software projects.

## Importance of Consistent Naming

Consistent naming conventions are crucial for:
- **Improved readability**: Code is easier to understand and follow
- **Better collaboration**: Team members can more easily work with each other's code
- **Reduced cognitive load**: Predictable patterns reduce mental overhead
- **Easier maintenance**: Consistent conventions make future modifications simpler
- **Effective searching**: Predictable naming makes finding files and code easier

## Ticket Naming Conventions

### Ticket IDs

Tickets follow a standardized ID format:

```
PROJECT-XXX
```

Where:
- `PROJECT` is the project identifier (e.g., `AV` for Avatar project)
- `XXX` is a sequential number (e.g., `175`)

Example: `AV-175`

### Ticket Filenames

Ticket files in the `tickets/` directory should be named:

```
PROJECT-XXX_brief_description.md
```

Example: `AV-175_user_authentication_flow.md`

## Ad-hoc Script Naming

Ad-hoc scripts **MUST** reference ticket numbers in their filenames:

```
PROJECT-XXX_purpose.py
```

Examples:
- ✅ `AV-175_improved_verification_guide.py`
- ❌ `fix_database_issue.py` (missing ticket reference)

## Directory and File Naming

- **Directories**: Use lowercase with underscores for separation (snake_case)
  - Example: `user_authentication/`
  
- **Python Files**: Use lowercase with underscores (snake_case)
  - Example: `database_connector.py`
  
- **JavaScript Files**: Use lowercase with underscores (snake_case)
  - Example: `form_validator.js`
  
- **CSS Files**: Use lowercase with hyphens (kebab-case)
  - Example: `main-styles.css`
  
- **Documentation Files**: Use uppercase with underscores for templates
  - Example: `TICKET_TEMPLATE.md`

## Code Naming Conventions

### Python

- **Variables and Functions**: snake_case
  ```python
  user_count = 0
  
  def calculate_total_price(items):
      pass
  ```

- **Classes**: PascalCase (CapitalizedWords)
  ```python
  class UserAuthentication:
      pass
  ```

- **Constants**: UPPER_CASE_WITH_UNDERSCORES
  ```python
  MAX_RETRY_COUNT = 5
  ```

### JavaScript

- **Variables and Functions**: camelCase
  ```javascript
  let userCount = 0;
  
  function calculateTotalPrice(items) {
      // code
  }
  ```

- **Classes**: PascalCase
  ```javascript
  class UserAuthentication {
      // code
  }
  ```

- **Constants**: UPPER_CASE_WITH_UNDERSCORES
  ```javascript
  const MAX_RETRY_COUNT = 5;
  ```

## Database Naming Conventions

- **Tables**: lowercase with underscores, plural
  - Example: `users`, `product_categories`
  
- **Columns**: lowercase with underscores
  - Example: `first_name`, `created_at`
  
- **Primary Keys**: Typically `id`

- **Foreign Keys**: Singular form of the referenced table + `_id`
  - Example: `user_id` (references users table)

## API Endpoint Naming

- Use lowercase
- Use hyphens for separating words
- Use nouns for resources
- Use plural nouns for collections

Examples:
- `/api/users`
- `/api/users/123`
- `/api/products/456/reviews`

## Branch Naming Conventions

- **Feature branches**: `feature/PROJECT-XXX_short_description`
  - Example: `feature/AV-175_user_authentication`
  
- **Bugfix branches**: `bugfix/PROJECT-XXX_short_description`
  - Example: `bugfix/AV-181_login_error`
  
- **Hotfix branches**: `hotfix/PROJECT-XXX_short_description`
  - Example: `hotfix/AV-192_security_vulnerability`

## Version Numbering

We follow [Semantic Versioning](https://semver.org/) (SemVer):

```
MAJOR.MINOR.PATCH
```

- **MAJOR**: Incompatible API changes
- **MINOR**: Backwards-compatible new functionality
- **PATCH**: Backwards-compatible bug fixes

Example: `1.2.3`

## Tips for Maintaining Naming Consistency

1. **Review existing code** before adding new code to understand the established patterns
2. **Use linters** to enforce naming conventions
3. **Document exceptions** when standard conventions can't be followed
4. **Use IDE tools** to assist with proper naming
5. **Include naming guidelines** in code reviews

---

Made with ❤️ by BitGeek Software 