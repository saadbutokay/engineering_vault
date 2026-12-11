**[React](https://react.dev/) is a free, open-source JavaScript library for building interactive user interfaces** out of reusable pieces called components. Created at Facebook (now Meta) and released in 2013, it is one of the most widely used tools for modern web and mobile app development.

---
### Stage 1: React Foundations

- What React is: a UI library, declarative, component-based
- Virtual DOM (conceptual understanding)
- Setup with **Vite** (`npm create vite@latest`, choose React + TypeScript)
- Project structure walkthrough
- **JSX:** rules, expressions in `{}`, `className`, self-closing tags, fragments
- Your first components

---
### Stage 2: Core Concepts

- **Components:** function components, composition, and organizing files
- **Props:** passing data, `children`, prop destructuring, typing props with TS
- **Rendering lists** with `map` and the `key` prop
- **Conditional rendering:** `&&`, ternary, early returns
- **Events:** `onClick`, `onChange`, `onSubmit`
- **State with `useState`:** updating state, immutability, and functional updates
- **Controlled components and forms**
- **Lifting state up** and one-way data flow

**Project:** todo app, then a quiz app or expense tracker

---
### Stage 3: Hooks and Side Effects

- **`useEffect`:** dependency array, cleanup, and common pitfalls (infinite loops, stale closures)
- **Data fetching** in `useEffect` (learn this once, then replace it with TanStack Query)
- **`useRef`:** DOM access and persisted values
- **`useContext`:** avoiding prop drilling
- **`useReducer`:** complex state logic
- **`useMemo`, `useCallback`, `React.memo`:** learn when _not_ to use them
- **Custom hooks:** extracting reusable logic (`useFetch`, `useLocalStorage`)
- Rules of hooks
- Component lifecycle mental model

**Project:** a movie browser or GitHub profile finder with search, loading, and error states

---
### Stage 4: Routing and Forms

- **React Router:** routes, `Link`, `useParams`, nested routes, protected routes, navigation, `useNavigate`
- **Forms:** **React Hook Form** and validation with **Zod**
- Handling file uploads and form errors

---
### Stage 5: Server State and Global State

- **TanStack Query (React Query):** `useQuery`, `useMutation`, caching, invalidation, loading and error states
- **Global client state:** Context API for simple cases, **Zustand** (simple) or Redux Toolkit (common in enterprise)
- When to use local, context, server, or global state

---
### Stage 6: Styling and UI

- CSS fundamentals: Flexbox, Grid, responsive design (don't skip these)
- **Tailwind CSS** (very popular)
- Component libraries: shadcn/ui, MUI, or Chakra
- Accessibility basics (semantic HTML, labels, keyboard navigation)

---
### Stage 7: Connecting to Django

- Build a REST API with **Django REST Framework** (or Django Ninja)
- Set up **CORS** (`django-cors-headers`)
- **Authentication:** JWT (SimpleJWT) or session/cookie auth, and token refresh flow
- Axios or fetch wrapper with interceptors
- Environment variables (`.env`, `VITE_API_URL`)
- Protected routes in React tied to auth state
- Pagination, filtering, and error handling across the stack
- File uploads from React to Django

**Project:** full-stack app (e.g., task manager, blog platform, or expense tracker) with auth and CRUD

---
### Stage 8: Quality and Professional Skills

- **Testing:** Vitest + React Testing Library, plus basic **Playwright** or Cypress for end-to-end
- **Performance:** code splitting, lazy loading, `Suspense`, memoization, and profiling with React DevTools
- **Error boundaries**
- **Git workflow:** branches, PRs, and commit hygiene
- **Docker** basics for both apps
- **CI/CD** with GitHub Actions
- **Deployment:** frontend on Vercel or Netlify, backend on Render, Railway, Fly.io, or AWS

---