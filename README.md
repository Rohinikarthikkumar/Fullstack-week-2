# Week 2 — Component Reusability and Form Handling

## Practice covered
- Reusable UI components: `createButton`, `createInputField`, `createCard`
  (see `js/components.js`)
- A small reusable validation rules engine (`required`, `email`, `minLength`,
  `matches`) plus a `validateForm(schema)` runner (see `js/validation.js`)
- A working demo (`demo.html` + `js/demo.js`) that assembles those pieces
  into a real, validated signup-style form

## Files
```
week2-components-forms/
├── demo.html              # Open this in a browser
├── css/components.css     # Styles shared by all components
└── js/
    ├── components.js      # Button / Input / Card factory functions
    ├── validation.js      # Reusable validation rule engine
    └── demo.js             # Wires components + validation together
```

## How to run
No build tools required.
```bash
cd week2-components-forms
npx serve .
# or simply open demo.html directly in your browser
```

## Design notes
- Components are plain functions that return DOM elements — no framework
  dependency, so the same mental model (props in, element out) transfers
  directly if this project is later ported to React or Vue.
- Validation is schema-driven: each form field maps to an array of rule
  functions, so new fields/forms are added by extending the schema, not by
  writing new imperative if/else validation code.
- This demo does **not** call the backend (it's a component/validation
  practice sandbox). The Week 1 `signup.html`/`login.html` pages show the
  same validation pattern wired to the real Week 3 API.
