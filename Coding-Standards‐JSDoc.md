<html>
<body>
<!--StartFragment--><html><head></head><body><h1>JSDoc Documentation Guide</h1>
<h2>Overview</h2>
<p>JSDoc is a powerful documentation generator for JavaScript that enables developers to create comprehensive, well-structured documentation directly from specially formatted comments in their source code. Like Javadoc for Java, JSDoc has become the standard tool in the JavaScript ecosystem for creating professional documentation.</p>
<hr>
<h2>Why Use JSDoc?</h2>
<h3>Core Benefits</h3>
<ul>
<li><strong>Enhanced Team Collaboration</strong> - Clear documentation helps team members understand code quickly</li>
<li><strong>Easier Maintenance and Debugging</strong> - Well-documented code is easier to maintain and troubleshoot</li>
<li><strong>Code Readability</strong> - Inline documentation improves code comprehension</li>
<li><strong>Automatic Documentation Generation</strong> - JSDoc automatically generates professional HTML documentation websites from annotated code with a simple command</li>
</ul>
<hr>
<h2>Installation</h2>
<h3>Global Installation</h3>
<p>Install JSDoc globally to use it across all projects:</p>
<pre><code class="language-bash">npm install -g jsdoc
</code></pre>
<h3>Local Installation (Recommended)</h3>
<p>Install JSDoc as a development dependency in your project:</p>
<pre><code class="language-bash">npm install --save-dev jsdoc
</code></pre>
<p>This is the preferred method for project-specific documentation.</p>
<hr>
<h2>Basic Syntax</h2>
<h3>Comment Structure</h3>
<p>JSDoc comments must follow specific formatting rules:</p>
<ul>
<li><strong>Start</strong> with <code>/**</code> to be recognized by the parser</li>
<li><strong>End</strong> with <code>*/</code></li>
<li>Each line within the comment (except first and last) should begin with an asterisk <code>*</code></li>
</ul>
<h3>Example</h3>
<pre><code class="language-javascript">/**
 * Calculates the sum of two numbers
 * @param {number} a - The first number
 * @param {number} b - The second number
 * @returns {number} The sum of a and b
 */
function add(a, b) {
  return a + b;
}
</code></pre>
<h3>Function Documentation Example</h3>
<pre><code class="language-javascript">/**
 * Fetches user data from the API
 * @async
 * @param {string} userId - The unique identifier of the user
 * @returns {Promise&lt;Object&gt;} A promise that resolves to user data
 * @throws {Error} Throws an error if the user is not found
 */
async function fetchUser(userId) {
  const response = await fetch(`/api/users/${userId}`);
  if (!response.ok) {
    throw new Error('User not found');
  }
  return response.json();
}
</code></pre>
<hr>
<h2>Generating Documentation</h2>
<h3>Setup</h3>
<p>Add a script to your <code>package.json</code> file:</p>
<pre><code class="language-json">{
  "scripts": {
    "jsdocs": "jsdoc -c jsdoc.json"
  }
}
</code></pre>
<h3>Generate HTML Documentation</h3>
<p>To generate HTML documentation for all JavaScript files, run:</p>
<pre><code class="language-bash">npm run jsdocs
</code></pre>
<p>This command will:</p>
<ol>
<li>Parse all JavaScript files in your project</li>
<li>Extract JSDoc comments</li>
<li>Generate a professional HTML documentation website</li>
<li>Output the documentation to a specified directory (typically <code>./docs</code> or <code>./out</code>)</li>
</ol>
<h3>Configuration File (Optional)</h3>
<p>Create a <code>jsdoc.json</code> configuration file in your project root:</p>
<pre><code class="language-json">{
  "source": {
    "include": ["src"],
    "includePattern": ".js$",
    "excludePattern": "(node_modules/|docs)"
  },
  "opts": {
    "destination": "./docs",
    "recurse": true
  }
}
</code></pre>
<hr>
<h2>JSDoc Tags Reference</h2>
<p>JSDoc tags are special annotations used within comments to provide structured documentation. Here are the most commonly used tags:</p>
<h3>Essential Tags</h3>

Tag | Description | Example
-- | -- | --
@param | Describes a function parameter | @param {string} name - User's name
@returns | Describes what a function returns | @returns {boolean} True if valid
@description | Provides a detailed description | @description Validates user input
@typedef | Documents custom types | @typedef {Object} User


<hr>
<h2>Practical Examples</h2>
<h3>Class Documentation</h3>
<pre><code class="language-javascript">/**
 * Represents a user in the system
 * @class
 */
class User {
  /**
   * Creates a new User instance
   * @param {string} name - The user's name
   * @param {string} email - The user's email address
   */
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  /**
   * Sends a welcome email to the user
   * @async
   * @returns {Promise&lt;boolean&gt;} True if email sent successfully
   * @throws {Error} If email service is unavailable
   */
  async sendWelcomeEmail() {
    // Implementation
  }
}
</code></pre>
<h3>Custom Type Definition</h3>
<pre><code class="language-javascript">/**
 * @typedef {Object} BusSchedule
 * @property {string} id - Unique schedule identifier
 * @property {string} route - Bus route name
 * @property {Date} departureTime - Scheduled departure time
 * @property {Date} arrivalTime - Scheduled arrival time
 * @property {number} availableSeats - Number of available seats
 */

/**
 * Fetches bus schedules for a specific route
 * @param {string} routeId - The route identifier
 * @returns {Promise&lt;BusSchedule[]&gt;} Array of bus schedules
 */
async function getSchedules(routeId) {
  // Implementation
}
</code></pre>
<h3>Complex Function with Multiple Tags</h3>
<pre><code class="language-javascript">/**
 * Processes a payment transaction
 * @async
 * @param {Object} paymentData - Payment information
 * @param {number} paymentData.amount - Payment amount in cents
 * @param {string} paymentData.currency - Currency code (e.g., 'USD')
 * @param {string} paymentData.method - Payment method ('card' or 'wallet')
 * @returns {Promise&lt;Object&gt;} Payment confirmation object
 * @throws {Error} If payment validation fails
 * @throws {Error} If payment gateway is unavailable
 * @example
 * const result = await processPayment({
 *   amount: 5000,
 *   currency: 'USD',
 *   method: 'card'
 * });
 * @see {@link validatePayment}
 * @private
 */
async function processPayment(paymentData) {
  // Implementation
}
</code></pre>
<hr>
<h2>Best Practices</h2>
<h3>1. Document All Public APIs</h3>
<p>Every public function, class, and method should have JSDoc comments.</p>
<h3>2. Be Specific with Types</h3>
<p>Use specific types instead of generic ones:</p>
<pre><code class="language-javascript">// Good
@param {string[]} names - Array of user names

// Bad
@param {Array} names - User names
</code></pre>
<h3>3. Include Examples</h3>
<p>Add <code>@example</code> tags for complex functions:</p>
<pre><code class="language-javascript">/**
 * @example
 * formatDate(new Date()) // Returns "2025-10-20"
 */
</code></pre>
<h3>4. Keep Descriptions Clear and Concise</h3>
<p>Write descriptions that are easy to understand without being verbose.</p>
<h3>5. Update Documentation with Code</h3>
<p>Always update JSDoc comments when you modify function signatures or behavior.</p>
<h3>6. Use Custom Types</h3>
<p>Define reusable types with <code>@typedef</code> for consistency:</p>
<pre><code class="language-javascript">/**
 * @typedef {Object} Config
 * @property {string} apiUrl
 * @property {number} timeout
 */
</code></pre>
<hr>
<h2>Integration with IDEs</h2>
<p>Most modern IDEs and editors support JSDoc:</p>
<ul>
<li><strong>VS Code</strong>: Built-in IntelliSense support</li>
<li><strong>WebStorm</strong>: Automatic JSDoc generation and validation</li>
<li><strong>Sublime Text</strong>: Available through plugins</li>
</ul>
<p>JSDoc comments will appear in:</p>
<ul>
<li>Autocomplete suggestions</li>
<li>Hover tooltips</li>
<li>Parameter hints</li>
</ul>
<hr>
<h2>Viewing Generated Documentation</h2>
<p>After running <code>npm run jsdocs</code>, open the generated documentation:</p>
<pre><code class="language-bash"># If output directory is ./docs
open docs/index.html

# Or serve it with a local server
npx http-server docs
</code></pre>
<p>The generated documentation will include:</p>
<ul>
<li>✅ All documented functions and classes</li>
<li>✅ Parameter and return type information</li>
<li>✅ Code examples</li>
<li>✅ Cross-references between related code</li>
<li>✅ Searchable interface</li>
</ul>
<hr>
<h2>Common Issues and Solutions</h2>
<h3>Issue: JSDoc not generating documentation</h3>
<p><strong>Solution</strong>: Ensure comments start with <code>/**</code> (not <code>/*</code>)</p>
<h3>Issue: Types not showing correctly</h3>
<p><strong>Solution</strong>: Use proper type syntax: <code>{string}</code>, <code>{number}</code>, <code>{Object}</code>, etc.</p>
<h3>Issue: Documentation incomplete</h3>
<p><strong>Solution</strong>: Check your <code>jsdoc.json</code> includes all source directories</p>
<hr>
<h2>Resources</h2>
<ul>
<li><a href="https://jsdoc.app/">Official JSDoc Documentation</a></li>
<li><a href="https://jsdoc.app/tags-type.html">JSDoc Type Definitions</a></li>
<li><a href="https://devhints.io/jsdoc">JSDoc Cheat Sheet</a></li>
</ul>
<hr>
<h2>Quick Reference</h2>
<pre><code class="language-javascript">/**
 * Brief description
 * @param {Type} name - Description
 * @returns {Type} Description
 * @throws {Error} Description
 * @example
 * // Usage example
 * @see RelatedFunction
 * @async
 * @private
 */
</code></pre>
<hr>
<p>Start documenting your code today and improve your project's maintainability and team collaboration!</p></body></html><!--EndFragment-->
</body>
</html># JSDoc Documentation Guide

## Overview

JSDoc is a powerful documentation generator for JavaScript that enables developers to create comprehensive, well-structured documentation directly from specially formatted comments in their source code. Like Javadoc for Java, JSDoc has become the standard tool in the JavaScript ecosystem for creating professional documentation.

---

## Why Use JSDoc?

### Core Benefits

- **Enhanced Team Collaboration** - Clear documentation helps team members understand code quickly
- **Easier Maintenance and Debugging** - Well-documented code is easier to maintain and troubleshoot
- **Code Readability** - Inline documentation improves code comprehension
- **Automatic Documentation Generation** - JSDoc automatically generates professional HTML documentation websites from annotated code with a simple command

---

## Installation

### Global Installation

Install JSDoc globally to use it across all projects:

```bash
npm install -g jsdoc
```

### Local Installation (Recommended)

Install JSDoc as a development dependency in your project:

```bash
npm install --save-dev jsdoc
```

This is the preferred method for project-specific documentation.

---

## Basic Syntax

### Comment Structure

JSDoc comments must follow specific formatting rules:

- **Start** with `/**` to be recognized by the parser
- **End** with `*/`
- Each line within the comment (except first and last) should begin with an asterisk `*`

### Example

```javascript
/**
 * Calculates the sum of two numbers
 * @param {number} a - The first number
 * @param {number} b - The second number
 * @returns {number} The sum of a and b
 */
function add(a, b) {
  return a + b;
}
```

### Function Documentation Example

```javascript
/**
 * Fetches user data from the API
 * @async
 * @param {string} userId - The unique identifier of the user
 * @returns {Promise<Object>} A promise that resolves to user data
 * @throws {Error} Throws an error if the user is not found
 */
async function fetchUser(userId) {
  const response = await fetch(`/api/users/${userId}`);
  if (!response.ok) {
    throw new Error('User not found');
  }
  return response.json();
}
```

---

## Generating Documentation

### Setup

Add a script to your `package.json` file:

```json
{
  "scripts": {
    "jsdocs": "jsdoc -c jsdoc.json"
  }
}
```

### Generate HTML Documentation

To generate HTML documentation for all JavaScript files, run:

```bash
npm run jsdocs
```

This command will:
1. Parse all JavaScript files in your project
2. Extract JSDoc comments
3. Generate a professional HTML documentation website
4. Output the documentation to a specified directory (typically `./docs` or `./out`)

### Configuration File (Optional)

Create a `jsdoc.json` configuration file in your project root:

```json
{
  "source": {
    "include": ["src"],
    "includePattern": ".js$",
    "excludePattern": "(node_modules/|docs)"
  },
  "opts": {
    "destination": "./docs",
    "recurse": true
  }
}
```

---

## JSDoc Tags Reference

JSDoc tags are special annotations used within comments to provide structured documentation. Here are the most commonly used tags:

### Essential Tags

| Tag | Description | Example |
|-----|-------------|---------|
| `@param` | Describes a function parameter | `@param {string} name - User's name` |
| `@returns` | Describes what a function returns | `@returns {boolean} True if valid` |
| `@description` | Provides a detailed description | `@description Validates user input` |
| `@typedef` | Documents custom types | `@typedef {Object} User` |

### Additional Tags

| Tag | Description | Example |
|-----|-------------|---------|
| `@async` | Indicates an asynchronous function | `@async` |
| `@throws` | Describes errors that may be thrown | `@throws {Error} Invalid input error` |
| `@see` | Provides references to related code | `@see {@link OtherFunction}` |
| `@example` | Provides usage examples | `@example add(2, 3) // returns 5` |

### Visibility Tags

| Tag | Description |
|-----|-------------|
| `@private` | Marks as private (internal use only) |
| `@public` | Marks as public API |
| `@protected` | Marks as protected (subclass access) |

---

## Practical Examples

### Class Documentation

```javascript
/**
 * Represents a user in the system
 * @class
 */
class User {
  /**
   * Creates a new User instance
   * @param {string} name - The user's name
   * @param {string} email - The user's email address
   */
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  /**
   * Sends a welcome email to the user
   * @async
   * @returns {Promise<boolean>} True if email sent successfully
   * @throws {Error} If email service is unavailable
   */
  async sendWelcomeEmail() {
    // Implementation
  }
}
```

### Custom Type Definition

```javascript
/**
 * @typedef {Object} BusSchedule
 * @property {string} id - Unique schedule identifier
 * @property {string} route - Bus route name
 * @property {Date} departureTime - Scheduled departure time
 * @property {Date} arrivalTime - Scheduled arrival time
 * @property {number} availableSeats - Number of available seats
 */

/**
 * Fetches bus schedules for a specific route
 * @param {string} routeId - The route identifier
 * @returns {Promise<BusSchedule[]>} Array of bus schedules
 */
async function getSchedules(routeId) {
  // Implementation
}
```

### Complex Function with Multiple Tags

```javascript
/**
 * Processes a payment transaction
 * @async
 * @param {Object} paymentData - Payment information
 * @param {number} paymentData.amount - Payment amount in cents
 * @param {string} paymentData.currency - Currency code (e.g., 'USD')
 * @param {string} paymentData.method - Payment method ('card' or 'wallet')
 * @returns {Promise<Object>} Payment confirmation object
 * @throws {Error} If payment validation fails
 * @throws {Error} If payment gateway is unavailable
 * @example
 * const result = await processPayment({
 *   amount: 5000,
 *   currency: 'USD',
 *   method: 'card'
 * });
 * @see {@link validatePayment}
 * @private
 */
async function processPayment(paymentData) {
  // Implementation
}
```

---

## Best Practices

### 1. Document All Public APIs
Every public function, class, and method should have JSDoc comments.

### 2. Be Specific with Types
Use specific types instead of generic ones:
```javascript
// Good
@param {string[]} names - Array of user names

// Bad
@param {Array} names - User names
```

### 3. Include Examples
Add `@example` tags for complex functions:
```javascript
/**
 * @example
 * formatDate(new Date()) // Returns "2025-10-20"
 */
```

### 4. Keep Descriptions Clear and Concise
Write descriptions that are easy to understand without being verbose.

### 5. Update Documentation with Code
Always update JSDoc comments when you modify function signatures or behavior.

### 6. Use Custom Types
Define reusable types with `@typedef` for consistency:
```javascript
/**
 * @typedef {Object} Config
 * @property {string} apiUrl
 * @property {number} timeout
 */
```

---

## Integration with IDEs

Most modern IDEs and editors support JSDoc:

- **VS Code**: Built-in IntelliSense support
- **WebStorm**: Automatic JSDoc generation and validation
- **Sublime Text**: Available through plugins

JSDoc comments will appear in:
- Autocomplete suggestions
- Hover tooltips
- Parameter hints

---

## Viewing Generated Documentation

After running `npm run jsdocs`, open the generated documentation:

```bash
# If output directory is ./docs
open docs/index.html

# Or serve it with a local server
npx http-server docs
```

The generated documentation will include:
- ✅ All documented functions and classes
- ✅ Parameter and return type information
- ✅ Code examples
- ✅ Cross-references between related code
- ✅ Searchable interface

---

## Common Issues and Solutions

### Issue: JSDoc not generating documentation
**Solution**: Ensure comments start with `/**` (not `/*`)

### Issue: Types not showing correctly
**Solution**: Use proper type syntax: `{string}`, `{number}`, `{Object}`, etc.

### Issue: Documentation incomplete
**Solution**: Check your `jsdoc.json` includes all source directories

---

## Resources

- [[Official JSDoc Documentation](https://jsdoc.app/)](https://jsdoc.app/)
- [[JSDoc Type Definitions](https://jsdoc.app/tags-type.html)](https://jsdoc.app/tags-type.html)
- [[JSDoc Cheat Sheet](https://devhints.io/jsdoc)](https://devhints.io/jsdoc)

---

## Quick Reference

```javascript
/**
 * Brief description
 * @param {Type} name - Description
 * @returns {Type} Description
 * @throws {Error} Description
 * @example
 * // Usage example
 * @see RelatedFunction
 * @async
 * @private
 */
```

---
