# Getting Started

This guide will help you set up and start using the BitGeek Project Template.

## Prerequisites

Before you begin, make sure you have the following tools installed:

- **Git**: For version control
- **Python 3.7+**: For running scripts and applications
- **Virtual environment tool**: Such as venv, pipenv, or conda
- **Code editor**: Such as VS Code, PyCharm, or Sublime Text

## Setting Up a New Project

### 1. Clone the Template Repository

Start by cloning the BitGeek Project Template repository:

```bash
git clone https://github.com/ronavis/bitgeek-project-template.git my-new-project
cd my-new-project
```

### 2. Set Up a Virtual Environment

Create and activate a virtual environment:

```bash
# Using venv
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# OR using pipenv
pipenv install
pipenv shell
```

### 3. Install Dependencies

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 4. Initialize the Project Structure

Run the initialization script to set up your project:

```bash
python scripts/init_project.py --name "My Project Name"
```

### 5. Update Documentation

Update the following files with your project-specific information:

- `README.md`: Project overview and getting started guide
- `VERSION`: Initial version (typically 0.1.0)
- `CHANGELOG.md`: Initial changelog entry
- Other documentation files as needed

### 6. Set Up Major Features Tracking

Create a Major Features tracking document:

```bash
cp docs/boilerplate/MAJOR_FEATURES_TEMPLATE.md MAJOR_FEATURES.md
```

Edit this file to include the specific features planned for your project's MVP.

### 7. Initialize Git

If you cloned the template, reset Git to start fresh:

```bash
# Remove the existing Git history
rm -rf .git

# Initialize a new Git repository
git init
git add .
git commit -m "Initial commit using BitGeek Project Template"
```

## Working with AI Agents

The BitGeek Project Template is designed to work efficiently with AI agents like Claude or GitHub Copilot. Here's how to help AI tools understand your project:

### Project Entry Points

Direct AI tools to these starting points:

- **Main application code**: The `app/` directory
- **Documentation templates**: The `docs/boilerplate/` directory
- **MVP status**: The `MAJOR_FEATURES.md` file

### AI Analysis Path

Suggest this analysis path to AI tools:

1. Review the project structure in `README.md`
2. Check the current priorities in `MAJOR_FEATURES.md`
3. Examine relevant ticket documentation in the `tickets/` directory
4. Look for related code in `app/` or ad-hoc scripts in `adhoc/`

## Creating a New Ticket

1. Copy the ticket template:

```bash
cp docs/boilerplate/TICKET_TEMPLATE.md tickets/PROJECT-XXX_feature_name.md
```

2. Edit the ticket file with:
   - A clear description of the feature or bug
   - Implementation details
   - Validation criteria
   - Related files or components
   - Testing requirements

## Creating an Ad-hoc Script

1. Create a new script in the `adhoc/` directory with the ticket number:

```bash
touch adhoc/PROJECT-XXX_script_purpose.py
```

2. Add a comment header to the script with:
   - The ticket number
   - The purpose of the script
   - Any special instructions or requirements

3. Document the script in the corresponding ticket

## Next Steps

- Explore the [Project Structure](Project-Structure) to understand how files are organized
- Review the [Naming Conventions](Naming-Conventions) to maintain consistency
- Check out the [Contribution Guidelines](Contribution-Guidelines) for best practices

---

Made with ❤️ by BitGeek Software 