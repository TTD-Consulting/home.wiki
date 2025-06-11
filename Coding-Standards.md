Coding Standards

At TTD Consulting, we write clean, consistent, and maintainable code that is easy for any team member to understand, extend, and support.

These standards apply across all our projects unless specifically overridden by a client requirement or project-specific guideline.

---

##  General Principles

- **Clarity over cleverness** – Code should be easy to read and understand.
- **Consistency is key** – Follow conventions even if you disagree (unless team agrees to change it).
- **Leave the code better than you found it** – Refactor where safe and reasonable.
- **Fail fast, log clearly** – Handle errors gracefully and log meaningful information.

---

## Project Structure

- Use well-defined folder structures per technology (e.g., `src/`, `services/`, `interfaces/`, `models/`, etc.)
- Follow the project’s architectural style (e.g., Clean Architecture, Layered, Microservice boundaries)
- Avoid unnecessary nesting

---

##  Code Formatting

- Use automated formatters (`Prettier`, `.editorconfig`, `dotnet format`, etc.)
- Spaces over tabs (2 or 4 spaces depending on tech)
- Max line length: 120 characters
- No commented-out code in commits
- Use meaningful variable and method names (avoid abbreviations)

---

##  Language-Specific Conventions

### TypeScript / Angular

- Use `PascalCase` for classes and interfaces, `camelCase` for variables and functions
- Strong typing over `any`
- Use services for business logic, avoid putting logic in components
- Use `async/await` instead of `.then()`
- Group files by feature

### C# / .NET

- Use `PascalCase` for class, method, and property names
- Use `camelCase` for private fields, prefixed with `_`
- Prefer `async` methods with `Task<>`
- Group interfaces in `Interfaces` folders
- Structure projects into `Domain`, `Application`, `Infrastructure`, and `API` layers

---

## Testing

- Every feature/module must include tests (unit or integration)
- Use descriptive test names (what is being tested and the expected outcome)
- Follow **AAA** (Arrange, Act, Assert) pattern in tests
- Use `Bogus`, `TestDataBuilders`, or factories for clean test data

---

## Git & Version Control

- Commit messages should follow this structure:  
  `type(scope): summary`  
  _Example: `feat(auth): implement JWT-based login`_

- Use feature branches named like:  
  `feature/<short-description>` or `bugfix/<issue-description>`

- Pull requests must include:
  - Clear title and description
  - Reference to any related tickets
  - Code reviewers from relevant team members

---

## Security & Best Practices

- No secrets in code – use `.env`, Azure Key Vault, etc.
- Validate inputs on both frontend and backend
- Use HTTPS for all API communication
- Sanitize outputs if applicable (especially for rendering content)

---

## Documentation

- Public methods and business logic should include XML/JS doc comments
- README or module-specific `README.md` files should exist where useful
- Keep API specs (e.g., Swagger/OpenAPI) updated and versioned

---

## CI/CD & Automation

- Code must pass all tests before merging
- Linting and formatting should run in CI pipelines
- All PRs require at least one reviewer

---

##  From Benedict, Our Mascot

_"Write code like your future self has to debug it in a production outage with no coffee."_

---

> _This page will evolve — feel free to suggest updates or improvements!_
