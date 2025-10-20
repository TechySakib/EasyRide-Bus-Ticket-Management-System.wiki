# Coding Standards

Welcome to our project's coding standards documentation. Following these guidelines ensures consistency, maintainability, and quality across our codebase.

---

## JavaScript Standards

### Core Principles

- **Strict Equality**: Always use `===` and `!==` instead of `==` and `!=`
- **Variable Declaration**: Use `const` for fixed values and `let` for reassignable variables. Never use `var`
- **Braces**: Always use curly braces, even for single-line statements
- **Naming Convention**: Use camelCase for variables and functions

### Code Organization

- Group related imports together at the top of files
- Utilize ES6+ features (arrow functions, template literals, spread operators)
- Remove unnecessary `console.log` statements from production code

**Example:**
```javascript
// Good
const userAge = 25;
let isActive = true;

if (isActive) {
  console.log('User is active');
}

// Bad
var userAge = 25;
if (isActive) console.log('User is active');
```

---

## React/Next.js Standards

### Component Structure

- **Naming**: Use PascalCase for component names (e.g., `BusSchedule`, `SeatSelector`)
- **Type**: Use functional components with hooks instead of class components
- **Props**: Destructure props at the component level
- **Organization**: Order sections as imports → component logic → return statement

**Example:**
```javascript
import { useState, useEffect } from 'react';
import { Button } from './Button';

const BusSchedule = ({ routes, onSelect }) => {
  const [selectedRoute, setSelectedRoute] = useState(null);

  useEffect(() => {
    // Component logic
  }, []);

  return (
    <div>
      {/* JSX */}
    </div>
  );
};

export default BusSchedule;
```

### Hooks Usage

- Call hooks at the top level of components (never inside conditions or loops)
- Create custom hooks for reusable logic

### File Organization

- One component per file
- Component filename must match component name (e.g., `BusSchedule.jsx`)
- Group related components in folders

---

## Node.js/Express Standards

### Route Handling

- Use RESTful naming conventions for routes
- Organize routes by resource (e.g., `/api/buses`, `/api/bookings`, `/api/users`)
- Use proper HTTP methods:
  - `GET` - Retrieve data
  - `POST` - Create new resources
  - `PUT` - Update existing resources
  - `DELETE` - Remove resources
- Implement middleware for authentication and validation

### Error Handling

- Wrap async operations in try-catch blocks
- Log errors with appropriate context for debugging

### Code Structure

- Separate routes, controllers, and models into different files
- Store sensitive configuration in environment variables
- Never commit `.env` files to version control

**Example:**
```javascript
// routes/buses.js
const express = require('express');
const router = express.Router();
const busController = require('../controllers/busController');

router.get('/api/buses', busController.getAllBuses);
router.post('/api/buses', busController.createBus);

module.exports = router;
```

---

## MySQL/Database Standards

### Table Naming

- Use lowercase with underscores (snake_case): `bus_schedules`, `ticket_bookings`
- Use plural nouns for table names

### Column Naming

- Use snake_case for column names: `user_id`, `departure_time`
- Use descriptive names that clearly indicate the stored data
- Apply consistent suffixes:
  - `_id` for primary/foreign keys
  - `_at` for timestamps

### Query Writing

- Always use parameterized queries to prevent SQL injection
- Use meaningful aliases in complex queries
- Index frequently queried columns for performance
- Avoid `SELECT *` in production code - specify needed columns

**Example:**
```javascript
// Good - Parameterized query
const query = 'SELECT id, name, email FROM users WHERE id = ?';
db.query(query, [userId]);

// Bad - SQL injection vulnerable
const query = `SELECT * FROM users WHERE id = ${userId}`;
```

---

## General Standards

<img width="624" height="252" alt="Picture1" src="https://github.com/user-attachments/assets/dc1bde73-066b-40dd-8b77-de9d9e60a8d3" />

### Comments and Documentation

- Write self-documenting code with clear variable and function names
- Add comments only for complex logic that isn't immediately obvious
- Document API endpoints with clear descriptions
- Maintain a `README.md` with setup instructions

### Code Quality

- Keep lines under 80-100 characters when possible
- Use consistent indentation (2 spaces recommended)
- Remove unused imports and variables before committing
- Delete commented-out code before committing

**Code Review Checklist:**
- [ ] No unused imports or variables
<img width="624" height="252" alt="Picture1" src="https://github.com/user-attachments/assets/04da63bb-0db4-4402-a76e-9e3c427d7012" />

- [ ] No commented-out code
- [ ] Consistent formatting
- [ ] Clear naming conventions followed
- [ ] No sensitive data hardcoded

---

## Git/Version Control Standards

### Commit Messages

- Use clear, descriptive commit messages
- Start with a verb in present tense
- Keep the subject line under 50 characters

**Examples:**
- ✅ `Add booking feature for bus tickets`
- ✅ `Fix seat selection bug in mobile view`
- ✅ `Update user authentication middleware`
- ❌ `changes`
- ❌ `fixed stuff`

### Branching

- Use feature branches for new development
- Name branches descriptively with prefixes:
  - `feature/` - New features (e.g., `feature/seat-selection`)
  - `fix/` - Bug fixes (e.g., `fix/payment-bug`)
  - `hotfix/` - Urgent production fixes
  - `refactor/` - Code refactoring
- Keep `main`/`master` branch stable and deployable

### Pull Requests

- Provide clear PR descriptions explaining what and why
- Link related issues if applicable
- Request reviews from team members
- Ensure all tests pass before merging

**PR Template:**
```markdown
## Description
[Brief description of changes]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Related Issues
Fixes #[issue number]

## Testing
[Describe testing performed]
```



