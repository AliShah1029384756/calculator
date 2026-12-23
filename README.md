# Calculator

![Project Type](https://img.shields.io/badge/Project-Frontend%20Utility-0ea5e9)
![Stack](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20Vanilla%20JavaScript-16a34a)
![Runtime](https://img.shields.io/badge/Runtime-Browser-lightgrey)

A lightweight browser-based arithmetic calculator with an iOS-inspired interface, live expression feedback, mouse/touch button input, and keyboard support. The project is implemented with plain HTML, CSS, and JavaScript; it does not require a package manager, build step, backend, or database.

## Project at a glance

| Field | Details |
|---|---|
| Project | Calculator |
| Repository | [AliShah1029384756/calculator](https://github.com/AliShah1029384756/calculator) |
| Category | Frontend utility |
| Project type | Browser-based calculator |
| Implementation | HTML, CSS, vanilla JavaScript |
| Runtime | Modern web browser |
| Data storage | No persistent storage |
| Backend / database | None present in the inspected implementation |
| Current documentation status | README expanded from source inspection |
| License | No LICENSE file was present at the time of review; do not assume open-source reuse permissions |

## Purpose

This project provides a compact calculator interface and demonstrates how a small interactive browser application can manage input state, respond to user events, perform arithmetic, and update the page without a frontend framework.

## Features implemented

- Addition, subtraction, multiplication, and division.
- Decimal number input with a guard against entering more than one decimal point in the current input.
- Clear-all (AC) control.
- Sign toggle (+/-) for a non-empty current input.
- Percentage control that divides the current input by 100.
- Expression feedback showing the selected operation and completed calculation.
- Active visual state for the selected arithmetic operator.
- Keyboard input for digits, decimal point, arithmetic operators, Enter / =, Backspace, and Escape.
- Result display formatting that switches to exponential notation when the displayed value exceeds 12 characters.
- Division-by-zero handling that displays Error and resets calculator state.

## Technology and tools

| Technology / tool | Role | Evidence |
|---|---|---|
| HTML5 | Page structure, calculator display, and controls | index.html |
| CSS3 | Layout, responsive hero layout, calculator styling, and interaction states | style.css and embedded page styles in index.html |
| Vanilla JavaScript | Input state, arithmetic operations, DOM updates, click and keyboard event handling | app.js |
| Google Fonts | Loads Syne and Inter for the page presentation | Font stylesheet link in index.html |
| Web browser | Runtime environment | HTML, CSS, and browser DOM APIs |
| GitHub | Source-code repository and version history | Repository URL |

No JavaScript framework, external calculation library, package manager, bundler, backend service, database, or automated test framework is identified in the inspected project files.

## How it works

The calculator logic is implemented in app.js.

1. The application keeps four state values: currentInput, previousInput, operator, and justEvaluated.
2. Number and decimal input is handled by handleNumber().
3. Operator selection is handled by handleOperator(). If an earlier operation is pending and a second operand is present, the current operation is calculated before the next operator is selected.
4. calculate() parses the two operands, performs the selected arithmetic operation, updates the expression and result displays, and clears the pending operation.
5. reset(), toggleSign(), and applyPercent() implement the clear, sign, and percentage controls.
6. Button click listeners and a document-level keyboard listener connect user input to these functions.

The page uses direct DOM access and event listeners. There is no separate application framework or backend data flow.

## Repository structure

```text
calculator/
├── README.md
├── index.html
├── style.css
└── app.js
```

- index.html — page metadata, introductory content, calculator markup, Google Fonts links, and embedded page-level layout styles.
- style.css — calculator component styling and button states.
- app.js — calculator state, arithmetic logic, display updates, and input event handling.
- README.md — project documentation.

## Run locally

This is a static browser project.

1. Clone or download the repository.
2. Open the project folder.
3. Open index.html in a modern web browser.

No dependency installation, environment variables, build command, server, or database setup is required for the current implementation.

## Usage

### Mouse or touch

- Tap number buttons to enter a value.
- Tap an arithmetic operator.
- Enter the next value.
- Tap = to calculate.
- Use AC to clear the calculator.
- Use +/- to change the sign of the current input.
- Use % to divide the current input by 100.

### Keyboard

| Key | Action |
|---|---|
| 0–9 | Enter a digit |
| . | Enter a decimal point |
| +, -, *, / | Select an arithmetic operator |
| Enter or = | Calculate |
| Backspace | Remove the last character from the current input |
| Escape | Clear the calculator |

## Current behavior and limitations

The following points describe the inspected implementation; they are not claims about features that may be added later.

- The calculator supports basic two-operand arithmetic, not a full scientific or expression-parser interface.
- The percentage control applies currentInput / 100; it does not implement context-sensitive financial calculator percentage rules.
- There is no calculation history, memory register, scientific functions, parentheses, or configurable precision.
- There is no persistent history, account, cloud synchronization, backend, or database.
- The sign control does nothing when the current input is empty.
- Backspace edits the current input only; it is not a complete editing system for expressions or prior results.
- The implementation does not include automated unit or end-to-end tests.
- Google Fonts are loaded from an external service; the page's font choice may fall back if that service is unavailable.
- No formal browser/device compatibility matrix has been documented.

## Verification and recommended manual checks

The source files were inspected for this documentation update. A separate automated test suite was not found, and no claim of a completed runtime test pass is made here.

Recommended manual checks before presenting the project as fully verified:

1. Check each arithmetic operation with positive, negative, integer, and decimal values.
2. Check division by zero and confirm the error/reset behavior.
3. Check repeated decimal input, clear, sign toggle, and percentage behavior.
4. Check operator replacement and chained operations.
5. Check all documented keyboard controls.
6. Check narrow mobile screens, touch targets, and browser zoom.
7. Check result formatting for very large and very small values.

Record actual outcomes and browser/device details when these checks are performed.

## Learning outcomes demonstrated

The current source provides evidence of practice with:

- Structuring a small interactive page using HTML.
- Styling a component-based interface with CSS Grid and responsive page layout.
- Managing simple application state in vanilla JavaScript.
- Handling click and keyboard events.
- Updating the DOM based on application state.
- Implementing basic arithmetic and handling division by zero.

These are implementation areas demonstrated by this repository; they should not be treated by themselves as proof of advanced or production-level expertise.

## Possible future improvements

These are suggestions, not currently implemented features:

- Add automated tests for arithmetic and state transitions.
- Improve expression editing and keyboard edge-case handling.
- Add a calculation history panel if the project scope requires it.
- Add accessibility checks for focus visibility, labels, and keyboard navigation.
- Add a documented browser and mobile-device verification matrix.
- Consider a more formal expression parser if support for longer expressions is desired.

## Ownership, credits, and reuse

The repository is maintained under the GitHub account linked above. Specific third-party code contributions or external assets were not identified in the inspected source files. Google Fonts are loaded externally; review their applicable font licenses before redistributing bundled font files.

No LICENSE file was present during this review. Until a license is added, visitors should not assume that the source is available for unrestricted reuse.

---

*Documentation note: This README reflects the repository files inspected for this update. Re-audit it when features, dependencies, deployment, or project ownership details change.*
