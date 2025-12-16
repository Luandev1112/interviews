# React and Frontend Development Interview Questions

## Table of Contents
1. [React Fundamentals](#react-fundamentals)
2. [React Hooks](#react-hooks)
3. [React Patterns & Best Practices](#react-patterns--best-practices)
4. [State Management](#state-management)
5. [Performance Optimization](#performance-optimization)
6. [Testing](#testing)
7. [JavaScript/TypeScript](#javascripttypescript)
8. [CSS & Styling](#css--styling)
9. [HTML & DOM](#html--dom)
10. [Build Tools & Bundlers](#build-tools--bundlers)
11. [Browser APIs](#browser-apis)
12. [Security](#security)
13. [Accessibility](#accessibility)
14. [Architecture & Design Patterns](#architecture--design-patterns)
15. [Code Quality & Best Practices](#code-quality--best-practices)

---

## React Fundamentals

### 1. What is React and why was it created?
**Answer**: React is a JavaScript library for building user interfaces, particularly web applications. It was created by Facebook to solve the problem of building large applications with data that changes over time. React uses a component-based architecture and a virtual DOM to efficiently update the UI.

### 2. Explain the Virtual DOM and how it works.
**Answer**: The Virtual DOM is a JavaScript representation of the real DOM. When state changes, React creates a new Virtual DOM tree, compares it with the previous one (diffing), and then updates only the changed parts in the real DOM (reconciliation). This process is more efficient than directly manipulating the DOM.

### 3. What is JSX?
**Answer**: JSX (JavaScript XML) is a syntax extension that allows you to write HTML-like code in JavaScript. It gets transpiled to `React.createElement()` calls. JSX makes React code more readable and expressive.

### 4. What are React Components?
**Answer**: Components are reusable pieces of UI that encapsulate their own structure, styling, and behavior. They can be functional (functions) or class-based (ES6 classes). Components accept props as input and return React elements.

### 5. What is the difference between functional and class components?
**Answer**: 
- **Functional Components**: Simple JavaScript functions that accept props and return JSX. They use hooks for state and lifecycle.
- **Class Components**: ES6 classes that extend `React.Component`. They use `this.state` and lifecycle methods.

### 6. What are Props and how do they differ from State?
**Answer**: 
- **Props**: Read-only data passed from parent to child components. Props are immutable.
- **State**: Mutable data managed within a component. State changes trigger re-renders.

### 7. What is the component lifecycle in React?
**Answer**: The lifecycle consists of three main phases:
- **Mounting**: Component is created and inserted into the DOM
- **Updating**: Component re-renders due to props/state changes
- **Unmounting**: Component is removed from the DOM

### 8. Explain React's reconciliation algorithm.
**Answer**: Reconciliation is the process by which React updates the DOM. It uses a diffing algorithm to compare the new Virtual DOM tree with the previous one and determines the most efficient way to update the real DOM.

### 9. What are keys in React and why are they important?
**Answer**: Keys are special string attributes used to identify which items have changed, been added, or removed. They help React efficiently update the UI by tracking elements in lists. Keys should be unique among siblings.

### 10. What is the difference between controlled and uncontrolled components?
**Answer**:
- **Controlled**: Form data is handled by React state. The component's value is controlled by React.
- **Uncontrolled**: Form data is handled by the DOM itself using refs. React doesn't control the value.

### 11. What is the purpose of `React.Fragment`?
**Answer**: `React.Fragment` allows you to group multiple elements without adding an extra DOM node. It's useful when you need to return multiple elements from a component.

### 12. What is the difference between `React.memo()`, `useMemo()`, and `useCallback()`?
**Answer**:
- **React.memo()**: HOC that memoizes a component, preventing re-renders if props haven't changed (shallow comparison by default)
- **useMemo()**: Hook that memoizes a computed value, recalculating only when dependencies change
- **useCallback()**: Hook that memoizes a function reference, returning the same function unless dependencies change

### 13. Explain the concept of lifting state up.
**Answer**: Lifting state up means moving state from a child component to a common parent component so multiple children can share and update the same state.

### 14. What are Higher-Order Components (HOCs)?
**Answer**: HOCs are functions that take a component and return a new component with additional functionality. They're used for code reuse, logic abstraction, and cross-cutting concerns.

### 15. What is the Context API and when should you use it?
**Answer**: Context API provides a way to pass data through the component tree without prop drilling. Use it for data that needs to be accessible by many components at different nesting levels.

---

## React Hooks

### 16. What are React Hooks and why were they introduced?
**Answer**: Hooks are functions that let you use state and other React features in functional components. They were introduced to allow functional components to have the same capabilities as class components.

### 17. Explain `useState` hook.
**Answer**: `useState` is a hook that adds state to functional components. It returns an array with the current state value and a function to update it: `const [state, setState] = useState(initialValue)`

### 18. Explain `useEffect` hook.
**Answer**: `useEffect` handles side effects in functional components. It runs after render and can return a cleanup function. It replaces `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount`.

### 19. What are the dependencies array in `useEffect`?
**Answer**: The dependencies array controls when the effect runs:
- Empty array `[]`: Runs only on mount
- No array: Runs on every render
- With values: Runs when those values change

### 20. Explain `useContext` hook.
**Answer**: `useContext` allows you to consume context values in functional components. It takes a context object and returns the current context value.

### 21. Explain `useReducer` hook.
**Answer**: `useReducer` is an alternative to `useState` for managing complex state logic. It follows the reducer pattern: `const [state, dispatch] = useReducer(reducer, initialState)`

### 22. Explain `useCallback` hook.
**Answer**: `useCallback` memoizes a function, returning the same function reference unless dependencies change. It's useful for preventing unnecessary re-renders of child components.

### 23. Explain `useMemo` hook.
**Answer**: `useMemo` memoizes a computed value, recalculating only when dependencies change. It's useful for expensive calculations.

### 24. Explain `useRef` hook.
**Answer**: `useRef` returns a mutable ref object that persists across renders. It can hold a value that doesn't trigger re-renders when changed, or reference a DOM element.

### 25. Explain `useLayoutEffect` hook.
**Answer**: `useLayoutEffect` is similar to `useEffect` but runs synchronously after all DOM mutations. Use it when you need to read layout and synchronously re-render.

### 26. What are custom hooks?
**Answer**: Custom hooks are JavaScript functions that start with "use" and can call other hooks. They allow you to extract component logic into reusable functions.

### 27. What are the Rules of Hooks?
**Answer**:
1. Only call hooks at the top level (not inside loops, conditions, or nested functions)
2. Only call hooks from React functions (components or custom hooks)

### 28. Explain `useImperativeHandle` hook.
**Answer**: `useImperativeHandle` customizes the instance value exposed when using `ref`. It's used with `forwardRef` to expose specific methods to parent components.

### 29. Explain `useDebugValue` hook.
**Answer**: `useDebugValue` is used to display a label for custom hooks in React DevTools. It's only useful for custom hooks.

### 30. What is the difference between `useEffect` and `useLayoutEffect`?
**Answer**: `useEffect` runs asynchronously after paint, while `useLayoutEffect` runs synchronously before paint. Use `useLayoutEffect` when you need to measure DOM or prevent visual flicker.

---

## React Patterns & Best Practices

### 31. What is the composition pattern in React?
**Answer**: Composition is building complex components from simpler ones. It's achieved through component nesting, children props, and render props.

### 32. What are Render Props?
**Answer**: Render props is a pattern where a component accepts a function as a prop that returns React elements. The component calls this function to render content.

### 33. What is the Compound Components pattern?
**Answer**: Compound components are components that work together to form a complete UI. They share implicit state and are used together (e.g., `<Select>` and `<Option>`).

### 34. Explain the Container/Presentational pattern.
**Answer**: Separating components into:
- **Container**: Handles data fetching and state management
- **Presentational**: Handles UI rendering and receives data via props

### 35. What is prop drilling and how to avoid it?
**Answer**: Prop drilling is passing props through multiple levels of components. Solutions: Context API, state management libraries, or component composition.

### 36. How do you handle errors in React?
**Answer**: Use Error Boundaries (class components) or error handling libraries. Error boundaries catch errors in child components and display fallback UI.

### 37. What is code splitting in React?
**Answer**: Code splitting is splitting your bundle into smaller chunks that load on demand. Use `React.lazy()` and `Suspense` for component-level code splitting.

### 38. Explain Server-Side Rendering (SSR) in React.
**Answer**: SSR renders React components on the server and sends HTML to the client. Benefits include faster initial load and better SEO.

### 39. What is Static Site Generation (SSG)?
**Answer**: SSG pre-renders pages at build time, generating static HTML. It's used in frameworks like Next.js for optimal performance.

### 40. How do you handle forms in React?
**Answer**: Use controlled components with state, form libraries (Formik, React Hook Form), or uncontrolled components with refs.

### 41. What is the difference between `React.lazy()` and dynamic imports?
**Answer**: `React.lazy()` is specifically for React components and works with `Suspense`. Dynamic imports are a general JavaScript feature for code splitting.

### 42. Explain the Portal pattern.
**Answer**: Portals render children into a DOM node outside the parent component hierarchy. Useful for modals, tooltips, and overlays.

### 43. What is the difference between shallow and deep rendering?
**Answer**: 
- **Shallow**: Renders only the component, not its children
- **Deep**: Renders the component and all its children recursively

### 44. How do you optimize React application performance?
**Answer**: 
- Use `React.memo()` for component memoization
- Use `useMemo()` and `useCallback()` for expensive operations
- Code splitting and lazy loading
- Virtualization for long lists
- Optimize images and assets

### 45. What is the difference between `React.PureComponent` and `React.Component`?
**Answer**: `PureComponent` implements `shouldComponentUpdate` with shallow prop and state comparison, preventing unnecessary re-renders.

---

## State Management

### 46. What is Redux and why use it?
**Answer**: Redux is a predictable state container for JavaScript apps. It centralizes application state, making it easier to manage and debug.

### 47. Explain Redux principles.
**Answer**:
1. Single source of truth (store)
2. State is read-only (immutable)
3. Changes are made with pure functions (reducers)

### 48. What are Actions, Reducers, and Store in Redux?
**Answer**:
- **Actions**: Plain objects describing what happened
- **Reducers**: Pure functions that specify how state changes
- **Store**: Holds application state

### 49. What is Redux Thunk?
**Answer**: Redux Thunk is middleware that allows action creators to return functions instead of actions, enabling async operations.

### 50. What is Redux Saga?
**Answer**: Redux Saga is middleware for managing side effects using ES6 generators. It's more powerful than Thunk for complex async flows.

### 51. Explain Context API vs Redux.
**Answer**: 
- **Context API**: Built-in, simpler, good for small-medium apps
- **Redux**: More features, DevTools, middleware, better for large apps

### 52. What is Zustand?
**Answer**: Zustand is a small, fast state management library with a simple API. It's lighter than Redux and easier to use.

### 53. What is Jotai?
**Answer**: Jotai is an atomic state management library for React. It uses atoms (small pieces of state) that can be composed.

### 54. What is Recoil?
**Answer**: Recoil is Meta's (formerly Facebook) state management library that provides a more React-like way to manage state with atoms and selectors. It offers fine-grained reactivity and derived state.

### 55. How do you handle async state in React?
**Answer**: Use `useState` with loading/error states, custom hooks, or state management libraries with async support.

---

## Performance Optimization

### 56. How does React optimize rendering?
**Answer**: React uses Virtual DOM diffing, batching updates, and reconciliation algorithm to minimize DOM operations.

### 57. What is the difference between `React.memo()` and `useMemo()`?
**Answer**: `React.memo()` memoizes a component, while `useMemo()` memoizes a value.

### 58. When should you use `useMemo()`?
**Answer**: Use `useMemo()` for expensive calculations that don't need to run on every render.

### 59. When should you use `useCallback()`?
**Answer**: Use `useCallback()` when passing functions to child components to prevent unnecessary re-renders.

### 60. What is virtualization and when to use it?
**Answer**: Virtualization renders only visible items in a list. Use it for long lists (1000+ items) to improve performance.

### 61. How do you prevent unnecessary re-renders?
**Answer**: 
- Use `React.memo()` for components
- Use `useMemo()` and `useCallback()` for values and functions
- Avoid creating objects/arrays in render
- Use proper keys in lists

### 62. What is the difference between `shouldComponentUpdate` and `React.memo()`?
**Answer**: `shouldComponentUpdate` is for class components, while `React.memo()` is for functional components.

### 63. Explain React's batching mechanism.
**Answer**: React batches multiple state updates into a single re-render for better performance. In React 18, batching works for all updates, not just event handlers.

### 64. What is Concurrent Mode in React?
**Answer**: Concurrent Mode (now called Concurrent Features) allows React to interrupt rendering to handle high-priority updates, improving perceived performance. It includes features like `startTransition`, `useDeferredValue`, and Suspense.

### 65. What are Suspense boundaries?
**Answer**: Suspense boundaries catch components that are loading and display fallback UI. Used with `React.lazy()` and data fetching.

---

## Testing

### 66. How do you test React components?
**Answer**: Use testing libraries like Jest and React Testing Library. Test user interactions, not implementation details.

### 67. What is the difference between unit, integration, and E2E tests?
**Answer**:
- **Unit**: Test individual functions/components in isolation
- **Integration**: Test how components work together
- **E2E**: Test complete user flows in a real browser

### 68. What is Jest?
**Answer**: Jest is a JavaScript testing framework with built-in test runner, assertion library, and mocking capabilities.

### 69. What is React Testing Library?
**Answer**: React Testing Library is a testing utility that focuses on testing components from the user's perspective.

### 70. How do you test hooks?
**Answer**: Use `@testing-library/react` with `renderHook` (hooks testing utilities are now part of the main library) or render hooks in a test component and test their behavior.

### 71. How do you test async operations?
**Answer**: Use `waitFor`, `findBy` queries, or mock async functions with Jest.

### 72. What is mocking and when to use it?
**Answer**: Mocking replaces real implementations with fake ones. Use it to isolate tests and control dependencies.

### 73. How do you test Redux-connected components?
**Answer**: Wrap components in Redux Provider with test store, or test presentational components separately.

### 74. What is snapshot testing?
**Answer**: Snapshot testing captures component output and compares it to a stored snapshot. Useful for detecting unintended changes.

### 75. How do you test error boundaries?
**Answer**: Trigger errors in child components and verify the error boundary renders fallback UI.

---

## JavaScript/TypeScript

### 76. What is the difference between `var`, `let`, and `const`?
**Answer**:
- `var`: Function-scoped, hoisted, can be redeclared
- `let`: Block-scoped, not hoisted, cannot be redeclared
- `const`: Block-scoped, not hoisted, cannot be redeclared or reassigned

### 77. Explain closures in JavaScript.
**Answer**: Closures allow inner functions to access outer function variables even after the outer function returns. They "remember" their lexical environment.

### 78. What is the difference between `==` and `===`?
**Answer**: `==` performs type coercion, while `===` checks both value and type (strict equality).

### 79. Explain `this` keyword in JavaScript.
**Answer**: `this` refers to the object that owns the function. Its value depends on how the function is called (context).

### 80. What are arrow functions and their differences from regular functions?
**Answer**: Arrow functions are shorter syntax. Differences: no `this` binding, no `arguments` object, cannot be used as constructors.

### 81. Explain promises and async/await.
**Answer**: Promises represent async operations. `async/await` is syntactic sugar for promises, making async code look synchronous.

### 82. What is the event loop?
**Answer**: The event loop handles async operations in JavaScript. It continuously checks the call stack and task queue, executing callbacks when the stack is empty.

### 83. Explain destructuring in JavaScript.
**Answer**: Destructuring extracts values from arrays or objects into variables. Example: `const {name, age} = person`

### 84. What are spread and rest operators?
**Answer**: 
- **Spread** (`...`): Expands arrays/objects
- **Rest** (`...`): Collects remaining items into an array

### 85. What is TypeScript and why use it?
**Answer**: TypeScript is a typed superset of JavaScript. It provides static typing, better IDE support, and catches errors at compile time.

### 86. Explain TypeScript interfaces vs types.
**Answer**: Interfaces can be extended and merged, while types can represent unions and intersections. Use interfaces for object shapes, types for unions/intersections.

### 87. What are TypeScript generics?
**Answer**: Generics allow creating reusable components that work with multiple types. They provide type safety while maintaining flexibility.

### 88. Explain TypeScript utility types.
**Answer**: Utility types transform existing types. Examples: `Partial<T>`, `Pick<T, K>`, `Omit<T, K>`, `Required<T>`.

### 89. What is the difference between `any` and `unknown`?
**Answer**: `any` disables type checking, while `unknown` requires type checking before use. `unknown` is type-safe.

### 90. How do you handle null/undefined in TypeScript?
**Answer**: Use optional chaining (`?.`), nullish coalescing (`??`), type guards, or strict null checks.

---

## CSS & Styling

### 91. What is CSS-in-JS?
**Answer**: CSS-in-JS is styling components using JavaScript. Libraries include styled-components, Emotion, and CSS Modules.

### 92. Explain CSS Modules.
**Answer**: CSS Modules scope CSS to components, preventing style conflicts. Class names are hashed and unique to each component.

### 93. What is the difference between inline styles and CSS classes?
**Answer**: Inline styles are in the `style` attribute, while CSS classes are in stylesheets. Inline styles have higher specificity.

### 94. What is Tailwind CSS?
**Answer**: Tailwind CSS is a utility-first CSS framework. It provides utility classes for rapid UI development.

### 95. Explain CSS specificity.
**Answer**: Specificity determines which CSS rule applies. Order: inline styles > IDs > classes > elements.

### 96. What are CSS preprocessors?
**Answer**: CSS preprocessors extend CSS with variables, nesting, and functions. Examples: Sass, Less, Stylus.

### 97. What is the Box Model?
**Answer**: The box model describes how elements are sized: content, padding, border, and margin.

### 98. Explain Flexbox.
**Answer**: Flexbox is a layout model for arranging items in one dimension (row or column). It provides flexible sizing and alignment.

### 99. Explain CSS Grid.
**Answer**: CSS Grid is a layout system for two-dimensional layouts. It creates rows and columns for precise positioning.

### 100. What is the difference between `display: none` and `visibility: hidden`?
**Answer**: `display: none` removes element from layout, while `visibility: hidden` hides element but keeps space.

---

## HTML & DOM

### 101. What is the DOM?
**Answer**: DOM (Document Object Model) is a tree representation of HTML. It allows JavaScript to interact with and modify web pages.

### 102. What is the difference between `innerHTML` and `textContent`?
**Answer**: `innerHTML` parses HTML, while `textContent` treats content as plain text (safer, prevents XSS).

### 103. Explain event delegation.
**Answer**: Event delegation attaches event listeners to parent elements, handling events from child elements. Useful for dynamic content.

### 104. What is the difference between `addEventListener` and inline event handlers?
**Answer**: `addEventListener` allows multiple listeners and better separation of concerns. Inline handlers mix HTML and JavaScript.

### 105. Explain the event bubbling and capturing phases.
**Answer**: 
- **Capturing**: Event travels from root to target
- **Bubbling**: Event travels from target to root

### 106. What is the difference between `preventDefault()` and `stopPropagation()`?
**Answer**: 
- `preventDefault()`: Prevents default browser behavior
- `stopPropagation()`: Stops event from bubbling/capturing

### 107. What are semantic HTML elements?
**Answer**: Semantic elements clearly describe their meaning (e.g., `<header>`, `<nav>`, `<article>`, `<section>`). They improve SEO and accessibility.

### 108. Explain the difference between `<div>` and `<section>`.
**Answer**: `<div>` is generic container, while `<section>` is semantic and represents a thematic grouping of content.

---

## Build Tools & Bundlers

### 109. What is Webpack?
**Answer**: Webpack is a module bundler that bundles JavaScript modules and assets for browsers. It handles dependencies and optimization.

### 110. What is Vite?
**Answer**: Vite is a fast build tool that uses native ES modules. It provides instant server start and fast HMR.

### 111. What is the difference between Webpack and Vite?
**Answer**: Webpack bundles everything, while Vite serves modules directly in dev. Vite is faster for development.

### 112. What is Babel?
**Answer**: Babel is a JavaScript compiler that transpiles modern JavaScript to older versions for browser compatibility.

### 113. What is ESLint?
**Answer**: ESLint is a JavaScript linter that finds and fixes code quality issues and enforces coding standards.

### 114. What is Prettier?
**Answer**: Prettier is a code formatter that automatically formats code according to style rules.

### 115. Explain tree shaking.
**Answer**: Tree shaking removes unused code from the bundle, reducing bundle size. It works with ES modules.

### 116. What is code splitting?
**Answer**: Code splitting divides code into smaller chunks loaded on demand, improving initial load time.

### 117. What is hot module replacement (HMR)?
**Answer**: HMR updates modules in the browser without full page reload, preserving application state.

### 118. What is a polyfill?
**Answer**: Polyfills provide functionality for older browsers that don't support modern features natively.

---

## Browser APIs

### 119. What is the Fetch API?
**Answer**: Fetch API provides a modern way to make HTTP requests. It returns promises and is more flexible than XMLHttpRequest.

### 120. What is the difference between Fetch and Axios?
**Answer**: 
- **Fetch**: Native browser API, requires manual error handling
- **Axios**: Library with automatic JSON parsing, better error handling, interceptors

### 121. Explain Local Storage vs Session Storage.
**Answer**: 
- **Local Storage**: Persists until cleared, shared across tabs
- **Session Storage**: Cleared when tab closes, tab-specific

### 122. What is the Intersection Observer API?
**Answer**: Intersection Observer API efficiently detects when elements enter/exit viewport. Useful for lazy loading and infinite scroll.

### 123. What is the Web Workers API?
**Answer**: Web Workers run JavaScript in background threads, preventing UI blocking for heavy computations.

### 124. Explain the History API.
**Answer**: History API allows manipulation of browser history without page reload. Used in SPAs for routing.

### 125. What is Service Workers?
**Answer**: Service Workers are scripts that run in background, enabling offline functionality, push notifications, and caching.

---

## Security

### 126. What is XSS (Cross-Site Scripting)?
**Answer**: XSS is injecting malicious scripts into web pages. Prevent by sanitizing user input and using `textContent` instead of `innerHTML`.

### 127. What is CSRF (Cross-Site Request Forgery)?
**Answer**: CSRF tricks users into performing actions they didn't intend. Prevent with CSRF tokens and SameSite cookies.

### 128. How do you prevent XSS in React?
**Answer**: React automatically escapes values in JSX. Avoid `dangerouslySetInnerHTML` unless necessary, and sanitize if used.

### 129. What is Content Security Policy (CSP)?
**Answer**: CSP is a security header that restricts which resources can be loaded, preventing XSS attacks.

### 130. Explain CORS (Cross-Origin Resource Sharing).
**Answer**: CORS allows web pages to request resources from different origins. Servers must send appropriate headers to allow cross-origin requests.

---

## Accessibility

### 131. What is ARIA?
**Answer**: ARIA (Accessible Rich Internet Applications) provides attributes to make web content accessible to screen readers.

### 132. What are semantic HTML elements?
**Answer**: Semantic elements clearly describe their purpose (e.g., `<nav>`, `<main>`, `<article>`), improving accessibility and SEO.

### 133. How do you make React apps accessible?
**Answer**: 
- Use semantic HTML
- Add ARIA attributes
- Ensure keyboard navigation
- Provide alt text for images
- Test with screen readers

### 134. What is the difference between `div` and `button` for clickable elements?
**Answer**: `button` is semantic, keyboard accessible, and has built-in ARIA. `div` requires manual keyboard handling and ARIA.

### 135. Explain focus management in React.
**Answer**: Focus management ensures keyboard users can navigate. Use refs, `tabIndex`, and focus traps for modals.

---

## Architecture & Design Patterns

### 136. What is the difference between MVC, MVP, and MVVM?
**Answer**:
- **MVC**: Model-View-Controller, separates concerns
- **MVP**: Model-View-Presenter, presenter handles logic
- **MVVM**: Model-View-ViewModel, two-way data binding

### 137. What is the Observer pattern?
**Answer**: Observer pattern defines one-to-many dependency. When one object changes, all dependents are notified (e.g., React's state updates).

### 138. Explain the Singleton pattern.
**Answer**: Singleton ensures only one instance exists. Used for global state, configuration, or services.

### 139. What is the Factory pattern?
**Answer**: Factory pattern creates objects without specifying exact class. Useful for creating components dynamically.

### 140. Explain the Strategy pattern.
**Answer**: Strategy pattern defines a family of algorithms and makes them interchangeable. Useful for different rendering strategies.

### 141. What is micro-frontends?
**Answer**: Micro-frontends break frontend into smaller, independent applications. Each team owns a part of the UI.

### 142. What is the difference between monolith and microservices in frontend?
**Answer**: 
- **Monolith**: Single application
- **Microservices**: Multiple independent services (micro-frontends for UI)

### 143. Explain the Feature Flag pattern.
**Answer**: Feature flags enable/disable features without code deployment. Useful for A/B testing and gradual rollouts.

---

## Code Quality & Best Practices

### 144. What is SOLID principles?
**Answer**: SOLID is five design principles:
- **S**: Single Responsibility
- **O**: Open/Closed
- **L**: Liskov Substitution
- **I**: Interface Segregation
- **D**: Dependency Inversion

### 145. What is DRY (Don't Repeat Yourself)?
**Answer**: DRY principle avoids code duplication by extracting common logic into reusable functions/components.

### 146. What is KISS (Keep It Simple, Stupid)?
**Answer**: KISS principle favors simple solutions over complex ones. Simpler code is easier to understand and maintain.

### 147. Explain code review best practices.
**Answer**: 
- Review for correctness, performance, security
- Provide constructive feedback
- Check tests and documentation
- Ensure consistency with codebase

### 148. What is technical debt?
**Answer**: Technical debt is the cost of choosing quick solutions over better long-term solutions. It accumulates and needs to be paid back.

### 149. How do you handle errors in production?
**Answer**: 
- Use error boundaries
- Log errors to monitoring services
- Show user-friendly error messages
- Implement retry mechanisms

### 150. What is the difference between development and production builds?
**Answer**: 
- **Development**: Source maps, verbose errors, no minification
- **Production**: Minified, optimized, no source maps, smaller bundles

---

## Advanced Topics

### 151. What is React Server Components?
**Answer**: React Server Components (RSC) render on the server, reducing client bundle size. They can't use hooks, browser APIs, or event handlers. They can directly access server-side resources like databases. Currently available in Next.js 13+ and other React Server Component implementations.

### 152. Explain React's Suspense for data fetching.
**Answer**: Suspense allows components to "wait" for data, showing fallback UI. It works with concurrent features.

### 153. What is the difference between `useTransition` and `useDeferredValue`?
**Answer**: 
- `useTransition`: Marks state updates as transitions (lower priority)
- `useDeferredValue`: Defers value updates (shows old value while new loads)

### 154. What is React Query/TanStack Query?
**Answer**: React Query is a data-fetching library that provides caching, synchronization, and background updates for server state.

### 155. Explain the difference between server state and client state.
**Answer**: 
- **Server state**: Data from API, shared across users, cached
- **Client state**: UI state, user preferences, local to app

### 156. What is GraphQL and how does it differ from REST?
**Answer**: GraphQL is a query language and runtime that allows clients to request exactly the data they need in a single request. REST has fixed endpoints that return predefined data structures. GraphQL provides a single endpoint, type system, and allows clients to specify fields, while REST uses multiple endpoints with standard HTTP methods.

### 157. What is the difference between `useId` and keys?
**Answer**: `useId` generates unique IDs for accessibility attributes. Keys are for React's reconciliation algorithm.

### 158. Explain React's automatic batching in React 18.
**Answer**: React 18 batches all state updates automatically, not just in event handlers. Improves performance.

### 159. What is the difference between `startTransition` and `useTransition`?
**Answer**: `useTransition` is a hook that returns `[isPending, startTransition]` where `isPending` indicates if a transition is active. `startTransition` can be imported directly from React for use outside of hooks. Both mark state updates as non-urgent transitions.

### 160. How do you implement infinite scroll in React?
**Answer**: Use Intersection Observer API to detect when user reaches bottom, then fetch more data and append to list.

---

## Behavioral Questions

### 161. How do you approach debugging a React application?
**Answer**: Use React DevTools, browser DevTools, console logs, breakpoints, and error boundaries to identify and fix issues.

### 162. How do you handle performance issues in a React app?
**Answer**: Profile with React DevTools Profiler, identify bottlenecks, optimize re-renders, implement code splitting, and use performance best practices.

### 163. How do you ensure code quality in a team?
**Answer**: Use ESLint/Prettier, code reviews, testing, documentation, and establish coding standards and best practices.

### 164. How do you handle conflicting requirements from stakeholders?
**Answer**: Communicate trade-offs, propose solutions, prioritize based on business value, and document decisions.

### 165. How do you stay updated with React and frontend technologies?
**Answer**: Follow official blogs, read documentation, participate in communities, build side projects, and attend conferences.

---

## Scenario-Based Questions

### 166. How would you optimize a slow React application?
**Answer**: Profile to find bottlenecks, memoize components, implement code splitting, optimize images, use virtualization, and reduce bundle size.

### 167. How would you implement a real-time chat feature?
**Answer**: Use WebSockets or Server-Sent Events, manage connection state, handle reconnection, and update UI efficiently.

### 168. How would you implement authentication in a React app?
**Answer**: Use JWT tokens, store securely, implement protected routes, handle token refresh, and manage auth state.

### 169. How would you handle a large form with many fields?
**Answer**: Use form libraries (React Hook Form), implement field-level validation, use controlled components, and optimize re-renders.

### 170. How would you implement a search feature with debouncing?
**Answer**: Use `useDebounce` hook or `lodash.debounce`, update search query, and fetch results from API.

---

## System Design for Frontend

### 171. How would you design a component library?
**Answer**: Create reusable, documented components with consistent APIs, theming support, accessibility, TypeScript types, Storybook for documentation, versioning strategy, and clear contribution guidelines.

### 172. How would you design a state management architecture for a large application?
**Answer**: Separate concerns: local state (hooks), global UI state (Context/Redux), server state (React Query), form state (React Hook Form). Use selectors, middleware, and normalized state structure.

### 173. How would you design a real-time dashboard?
**Answer**: Use WebSockets/SSE for updates, React Query for caching, virtualization for large lists, debouncing/throttling for updates, optimistic updates, error boundaries, and graceful degradation.

### 174. How would you design a file upload component with progress?
**Answer**: Chunked uploads, progress tracking, resumable uploads, drag-and-drop, preview, validation, error handling, retry mechanism, and cancellation support.

### 175. How would you design a search interface with autocomplete?
**Answer**: Debounced input, caching results, highlighting matches, keyboard navigation, virtual scrolling for results, loading states, error handling, and accessibility (ARIA).

### 176. How would you design a form builder?
**Answer**: Dynamic form generation, field types, validation rules, conditional logic, nested forms, drag-and-drop reordering, preview mode, and export/import functionality.

### 177. How would you design a notification system?
**Answer**: Toast/notification component, queue management, priority levels, auto-dismiss, action buttons, stacking, positioning, accessibility, and persistence for important notifications.

### 178. How would you design a data table with sorting/filtering?
**Answer**: Virtual scrolling, column sorting, multi-column filters, pagination, column resizing, row selection, export functionality, and responsive design.

### 179. How would you design a multi-step wizard?
**Answer**: Step management, progress indicator, validation per step, navigation controls, state persistence, conditional steps, and completion handling.

### 180. How would you design a collaborative editing feature?
**Answer**: Operational transforms or CRDTs, WebSocket for real-time sync, conflict resolution, presence indicators, change tracking, and optimistic updates.

## Frontend Architecture & Design Patterns

### 181. What is the difference between atomic design and component composition?
**Answer**: Atomic design (atoms, molecules, organisms) is a methodology; component composition is a pattern. Both promote reusability, but composition is more flexible and React-idiomatic.

### 182. How do you structure a large React application?
**Answer**: Feature-based folders, shared components, hooks, utilities, types, constants. Use barrel exports, clear boundaries, and consistent naming conventions.

### 183. What is the difference between container and presentational components?
**Answer**: Containers handle logic and data fetching; presentational components focus on UI. This separation improves testability and reusability.

### 184. How do you handle feature flags in React?
**Answer**: Use a feature flag service, evaluate flags at component level, implement gradual rollouts, A/B testing, and kill switches for quick rollbacks.

### 185. What is the difference between micro-frontends and monolith?
**Answer**: Micro-frontends split app into independent deployable parts; monolith is single app. Choose based on team size, deployment needs, and complexity.

### 186. How do you implement progressive enhancement?
**Answer**: Start with basic HTML/CSS, enhance with JavaScript, use feature detection, graceful degradation, and ensure core functionality works without JS.

### 187. What is the difference between client-side and server-side routing?
**Answer**: Client-side (React Router) handles navigation in browser; server-side (Next.js) handles on server. SSR improves SEO and initial load; CSR improves interactivity.

### 188. How do you implement internationalization (i18n)?
**Answer**: Use libraries (react-i18next), extract strings, support pluralization, date/number formatting, RTL languages, lazy-load translations, and maintain translation files.

### 189. What is the difference between progressive web apps and native apps?
**Answer**: PWAs run in browsers with native-like features (offline, push notifications); native apps are platform-specific. PWAs offer cross-platform with web technologies.

### 190. How do you handle offline functionality?
**Answer**: Service Workers for caching, IndexedDB for storage, background sync, offline indicators, queue actions, and sync when online.

## Performance Engineering

### 191. How do you measure and optimize Core Web Vitals?
**Answer**: Monitor LCP (optimize images, reduce render-blocking), FID/INP (reduce JavaScript, optimize event handlers), CLS (reserve space, avoid layout shifts). Use Lighthouse, RUM tools.

### 192. How do you implement code splitting at route level?
**Answer**: Use `React.lazy()` with `Suspense`, split by routes, preload critical routes, monitor bundle sizes, and use dynamic imports strategically.

### 193. How do you optimize images in React?
**Answer**: Use modern formats (WebP, AVIF), responsive images, lazy loading, CDN, compression, and consider next/image or similar libraries.

### 194. How do you reduce JavaScript bundle size?
**Answer**: Code splitting, tree shaking, remove unused dependencies, use dynamic imports, analyze bundles, optimize dependencies, and consider alternatives.

### 195. How do you implement prefetching and preloading?
**Answer**: Prefetch for likely next routes, preload critical resources, use `<link rel="prefetch">`, React Router prefetching, and measure impact.

### 196. How do you optimize re-renders in a large component tree?
**Answer**: Use `React.memo`, `useMemo`, `useCallback`, split components, lift state appropriately, use Context selectively, and profile with React DevTools.

### 197. How do you handle memory leaks in React?
**Answer**: Clean up subscriptions, cancel requests, remove event listeners, clear timers, avoid closures capturing stale state, and use `useEffect` cleanup.

### 198. How do you implement virtual scrolling for large lists?
**Answer**: Use libraries (react-window, react-virtualized) or implement custom: render only visible items, estimate heights, handle scrolling, and maintain scroll position.

### 199. How do you optimize API calls?
**Answer**: Debounce/throttle, caching (React Query), request deduplication, pagination, compression, batch requests, and cancel in-flight requests.

### 200. How do you implement progressive loading?
**Answer**: Load critical content first, lazy load below-fold content, use skeleton screens, prioritize above-fold resources, and implement streaming SSR.

## Advanced React Patterns

### 201. What is the difference between render props and hooks?
**Answer**: Render props pass functions as props; hooks are functions that use React features. Hooks are more composable and avoid wrapper hell.

### 202. How do you implement a custom hook for API calls?
**Answer**: Use `useState` for data/loading/error, `useEffect` for fetching, cleanup for cancellation, memoization, and return state and refetch function.

### 203. What is the difference between `useImperativeHandle` and `forwardRef`?
**Answer**: `forwardRef` forwards refs to child components; `useImperativeHandle` customizes what's exposed via ref. Use together to expose specific methods.

### 204. How do you implement a custom hook for debouncing?
**Answer**: Use `useState` for value, `useEffect` with timeout, cleanup on unmount, return debounced value. Handle edge cases and provide flexibility.

### 205. What is the difference between `useTransition` and `useDeferredValue`?
**Answer**: `useTransition` marks state updates as transitions; `useDeferredValue` defers a value update. Both help with non-urgent updates.

### 206. How do you implement error boundaries with hooks?
**Answer**: Error boundaries are currently class components (React 18 and earlier). You can create wrapper class components or use libraries like `react-error-boundary` that provide hooks-like APIs. Handle errors at appropriate levels in the component tree.

### 207. How do you implement a custom hook for local storage?
**Answer**: Use `useState` with localStorage, sync on changes, handle SSR, provide fallback, and return value and setter.

### 208. What is the difference between `useId` and generating IDs?
**Answer**: `useId` generates stable IDs across server/client, handles hydration; manual IDs may cause mismatches. Use `useId` for accessibility attributes.

### 209. How do you implement a custom hook for infinite scroll?
**Answer**: Use Intersection Observer, track loading state, fetch more data, append to list, handle errors, and provide reset functionality.

### 210. How do you test custom hooks?
**Answer**: Use `@testing-library/react` with `renderHook` utility, or render in test component, test behavior, edge cases, cleanup, and return values.

## Database & Backend Integration

### 211. How do you handle optimistic updates?
**Answer**: Update UI immediately, send request, revert on error, show loading states, handle race conditions, and provide user feedback.

### 212. How do you implement real-time data synchronization?
**Answer**: Use WebSockets, Server-Sent Events, or polling. Manage connection state, handle reconnection, merge updates, resolve conflicts, and show connection status.

### 213. How do you handle pagination in React?
**Answer**: Track page/cursor, fetch data, update state, handle loading/errors, provide navigation controls, and implement infinite scroll option.

### 214. How do you implement search with filters?
**Answer**: Manage filter state, debounce search input, build query, fetch results, handle loading/errors, update URL params, and provide clear filters.

### 215. How do you handle file uploads in React?
**Answer**: Use input or drag-and-drop, validate files, show preview, track progress, handle errors, implement retry, and provide feedback.

### 216. How do you implement authentication flow?
**Answer**: Store tokens securely, protect routes, handle refresh, manage auth state, redirect on login/logout, and handle token expiration.

### 217. How do you handle form validation?
**Answer**: Use libraries (React Hook Form, Formik) or custom validation, show errors, validate on submit/blur, handle async validation, and provide clear feedback.

### 218. How do you implement data caching?
**Answer**: Use React Query or SWR, configure cache keys, TTL, stale-while-revalidate, manual invalidation, and handle cache updates.

### 219. How do you handle API error responses?
**Answer**: Parse error responses, map to user-friendly messages, handle different status codes, retry transient errors, show appropriate UI, and log errors.

### 220. How do you implement request cancellation?
**Answer**: Use AbortController, cancel on unmount, cancel previous requests, handle cancellation errors, and clean up resources.

## Behavioral & Problem-Solving Questions

### 221. How do you approach debugging a complex React issue?
**Answer**: Reproduce issue, check React DevTools, console logs, network tab, error boundaries, isolate problem, test hypotheses, and document solution.

### 222. How do you handle conflicting requirements from designers and product managers?
**Answer**: Understand all perspectives, propose technical solutions, communicate trade-offs, find compromises, and focus on user value.

### 223. Describe a time you improved application performance significantly.
**Answer**: Identify bottleneck (profiling), analyze root cause, implement solution (code splitting, memoization, etc.), measure impact, and document learnings.

### 224. How do you ensure accessibility in your React applications?
**Answer**: Use semantic HTML, ARIA attributes, keyboard navigation, screen reader testing, color contrast, focus management, and automated testing (axe).

### 225. How do you handle technical debt in a React codebase?
**Answer**: Identify debt, prioritize, create tickets, refactor incrementally, add tests, document, and prevent future debt with code reviews.

### 226. How do you mentor junior developers on React?
**Answer**: Pair programming, code reviews with explanations, share resources, encourage questions, provide feedback, and celebrate learning.

### 227. How do you stay updated with React ecosystem?
**Answer**: Follow official blog, read RFCs, participate in communities, build projects, attend conferences, contribute to open source, and experiment.

### 228. Describe a challenging feature you implemented.
**Answer**: Explain requirements, technical challenges, approach, trade-offs, solution, testing, and results. Show problem-solving and technical depth.

### 229. How do you handle production bugs under pressure?
**Answer**: Stay calm, assess impact, investigate systematically, implement fix, test thoroughly, deploy carefully, communicate, and post-mortem.

### 230. How do you balance feature development with code quality?
**Answer**: Set standards, automate checks (linting, tests), code reviews, allocate time for refactoring, and make quality part of definition of done.

## Real-World Scenarios

### 231. How would you migrate a class component to functional component?
**Answer**: Convert to function, replace lifecycle methods with hooks, convert state to `useState`, handle refs with `useRef`, test thoroughly, and review edge cases.

### 232. How would you implement a dark mode feature?
**Answer**: Use Context for theme, CSS variables or theme objects, persist preference, system preference detection, smooth transitions, and test contrast.

### 233. How would you implement a drag-and-drop interface?
**Answer**: Use libraries (react-beautiful-dnd, dnd-kit) or native API, handle drag events, visual feedback, reordering logic, and accessibility.

### 234. How would you implement a rich text editor?
**Answer**: Use libraries (Draft.js, Slate, TipTap) or contentEditable, handle formatting, undo/redo, serialization, and accessibility.

### 235. How would you implement a calendar/scheduler component?
**Answer**: Handle date calculations, time zones, events rendering, drag to reschedule, multiple views (month/week/day), and date navigation.

### 236. How would you implement a data visualization dashboard?
**Answer**: Use charting libraries (Recharts, D3), handle data transformation, responsive design, interactivity, loading states, and accessibility.

### 237. How would you implement a video player with controls?
**Answer**: Use HTML5 video or libraries, custom controls, progress tracking, playback speed, fullscreen, keyboard shortcuts, and accessibility.

### 238. How would you implement a shopping cart?
**Answer**: Manage cart state, persist to localStorage, handle quantities, calculate totals, apply discounts, handle out-of-stock, and provide checkout flow.

### 239. How would you implement a comment system with threading?
**Answer**: Nested data structure, recursive rendering, handle replies, edit/delete, voting, moderation, pagination, and real-time updates.

### 240. How would you implement a social media feed?
**Answer**: Infinite scroll, pagination, real-time updates, like/share functionality, image optimization, lazy loading, and handle large datasets.

## Conclusion

This comprehensive list covers fundamental to advanced topics in React and frontend development. Use these questions to prepare for interviews or assess candidates' knowledge across different skill levels.

**Tips for Interviewers**:
- Start with fundamentals and progress to advanced topics
- Ask follow-up questions to understand depth of knowledge
- Include practical coding exercises
- Assess problem-solving approach, not just memorized answers
- Test system design thinking for senior roles

**Tips for Candidates**:
- Understand concepts, don't just memorize
- Practice explaining concepts clearly
- Build projects to gain practical experience
- Be honest about what you don't know
- Show willingness to learn
- Practice system design for frontend architecture
- Prepare behavioral examples using STAR method

---

*Last Updated: 2024*

