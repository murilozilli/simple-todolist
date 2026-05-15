# Simple To-Do List Constitution

## Core Principles

### I. Vanilla-First Philosophy
The application is built with pure HTML, CSS, and JavaScript — no frameworks, no build tools, no transpilation. This choice ensures minimal dependencies, instant execution, and maximum portability. All enhancements must preserve this approach. Features must not introduce npm packages, bundlers, or compilation steps unless there is a compelling, documented reason that cannot be solved within the vanilla stack.

### II. Clarity Over Complexity
The user experience must remain simple, intuitive, and self-explanatory. Every UI element, interaction pattern, and workflow must communicate purpose and effect instantly. No hidden state, no confusing affordances, no feature bloat. When in doubt, remove rather than add. The interface should guide users through their task without requiring external documentation.

### III. Priority as a First-Class Signal
Users must understand at a glance what needs attention. Priorities (High, Medium, Low) are always visible, always sorted, and always actionable. The priority system is never hidden, deprecated, or made optional. Changing or circumventing priority sorting requires explicit constitutional amendment.

### IV. Input Validation as a Boundary
All user input is validated against explicit rules: allowed characters, length constraints (3–100 characters), and alphanumeric start requirement. These constraints must never be silently widened without amendment. Invalid input triggers clear, immediate feedback. Validation rules are documented in comments and maintained as the canonical source of truth.

### V. Responsive Design is Non-Negotiable
The application must work flawlessly on mobile, tablet, and desktop. No feature is considered complete until verified on multiple viewports. Mobile performance and usability are equal priority to desktop. CSS media queries and flexible layouts are the only means of achieving this; no separate mobile app or platform-specific code.

### VI. Local-First Persistence
All data persists to localStorage under a single JSON key. No backend, no cloud sync, no external dependencies. Users own their data. The persistence layer must remain simple and synchronous. Breaking changes to the storage format require migration tooling.

### VII. Minimalist UI Patterns
The interface uses only essential UI elements: text input, select dropdown, buttons, modal dialog, toast notifications, and icon indicators. Every element must serve a direct user need. Decorative or superfluous elements are rejected. Styling is inline within the HTML file for maximum portability; no external stylesheets.

## Development Constraints

### Input Validation Standards
- Regex: `/^[A-Za-z0-9][A-Za-z0-9 ,.!?'"-]{2,99}$/`
- Minimum length: 3 characters; Maximum length: 100 characters
- Allowed punctuation: `,.!?'"-`
- Must start with alphanumeric character
- Validation rules are non-negotiable; changes require amendment

### Priority Levels
- Three levels only: High (3), Medium (2), Low (1)
- Always sorted descending by priority value
- Always visible as colored indicators (Red=High, Orange=Medium, Green=Low)
- Cycling through priorities is a first-class interaction pattern

### UI Constraints
- Single-file architecture: all HTML, CSS, and JavaScript in one file
- No CSS frameworks or preprocessors
- TodoList max-height: 400px (scrollable, not infinite)
- Toast notifications: 3.5 seconds duration
- Undo window for deletion: 5 seconds
- Modal animations must use CSS keyframes only
- No loading spinners, progress bars, or async UI patterns unless explicitly justified

### Feature Scope
- CRUD operations: Add, Read, Update (Edit), Delete
- Filtering: All, Active, Completed
- Clearing completed todos in bulk
- Undo deletion within 5-second window
- No features beyond task management (no calendar, no categories, no sharing, no collaboration features)

## Governance

This constitution supersedes all other practices and design decisions. Every code change, feature request, and enhancement must explicitly align with these principles or trigger a formal amendment process.

### Amendment Process
1. Document the justification for the change in detail
2. Show why existing principles cannot accommodate the feature
3. Propose new or modified principles
4. Update this constitution document with version bump and date
5. All future work follows the amended constitution

### Compliance Verification
- Code reviews must verify adherence to vanilla-first, single-file, and validation principles
- Breaking changes to input validation rules require constitutional amendment
- New UI elements require justification under "Minimalist UI Patterns"
- Mobile responsiveness must be tested before feature completion

**Version**: 1.0.0 | **Ratified**: 2026-05-15 | **Last Amended**: 2026-05-15
