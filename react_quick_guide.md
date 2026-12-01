# React JS: Interview Guide (Beginner to Senior / 10+ Years)

Every concept has a **definition**, a **why**, and a **small example**. The guide moves from fundamentals to senior-level design trade-offs and interview discussion points.

**Scope:** this is React-focused, not a complete FAANG frontend interview syllabus. Frontend loops can also test JavaScript/TypeScript, browser APIs, CSS/layout, accessibility, data structures, and frontend system design.

---

## Table of Contents

1. [Core Concepts and Definitions](#1-core-concepts-and-definitions)
2. [Project Setup](#2-project-setup)
3. [JSX and Components](#3-jsx-and-components)
4. [Props and State](#4-props-and-state)
5. [How React Renders (needed to understand hooks)](#5-how-react-renders-needed-to-understand-hooks)
6. [Events, Lists, Conditional Rendering](#6-events-lists-conditional-rendering)
7. [Hooks](#7-hooks)
8. [Forms: Controlled vs Uncontrolled](#8-forms-controlled-vs-uncontrolled)
9. [Context API, Provider, Prop Drilling, Redux](#9-context-api-provider-prop-drilling-redux)
10. [Routing with Context and Provider](#10-routing-with-context-and-provider)
11. [Basic API Calls: fetch and axios](#11-basic-api-calls-fetch-and-axios)
12. [Large-Scale Request/Response Architecture (Layers, DTO, Domain, Mapper)](#12-large-scale-requestresponse-architecture)
13. [Theme (Dark/Light)](#13-theme-darklight)
14. [Performance Optimization](#14-performance-optimization)
15. [Lazy Loading and Code Splitting](#15-lazy-loading-and-code-splitting)
16. [Rendering Strategies: CSR, SSR, SSG](#16-rendering-strategies-csr-ssr-ssg)
17. [Large-Scale App Architecture and Folder Structure](#17-large-scale-app-architecture-and-folder-structure)
18. [Outside Topics (Ecosystem)](#18-outside-topics-ecosystem)
19. [Best Practices Checklist](#19-best-practices-checklist)
20. [Senior-Level Interview Discussion](#20-senior-level-interview-discussion)
21. [React-Specific Interview Question Bank](#21-react-specific-interview-question-bank)

---

## 1. Core Concepts and Definitions

| Term | Definition |
|---|---|
| **React** | A JavaScript **library** for building user interfaces from components. It only handles the view. Routing, data fetching, and project structure are your choice (that is why it is a library, not a framework). |
| **Component** | A reusable function (or class) that takes input (props) and returns UI (JSX). |
| **JSX** | A syntax extension that lets you write HTML-like markup inside JavaScript. A compiler turns it into `React.createElement(...)` calls. |
| **Props** | Read-only inputs passed from a parent component to a child. |
| **State** | Data that belongs to a component and changes over time. Changing it makes React re-render that component. |
| **Render** | React calling your component function to compute what the UI should look like. |
| **Re-render** | Calling the component function again because state, props, or context changed. |
| **DOM** | The browser's real tree of UI elements. Changing it is slow. |
| **Virtual DOM** | A lightweight JavaScript copy of the UI that React keeps in memory. |
| **Reconciliation** | React compares the new virtual tree with the previous one (diffing) and applies only the minimal changes to the real DOM. |
| **Declarative UI** | You describe *what* the UI should look like for the current state. React decides *how* to update the DOM. |
| **One-way data flow** | Data moves down (parent to child via props). Children send events up through callback props. |
| **Hook** | A special function (name starts with `use`) that lets a function component use React features such as state, effects, refs, and context. Defined fully in section 7. |
| **Side effect** | Anything that reaches outside the render calculation: API calls, timers, subscriptions, touching the DOM, writing to localStorage. |
| **Pure function** | Same inputs always give the same output, with no side effects. Render code should be pure. |

**Class lifecycle mapped to hooks**

| Class component | Function component |
|---|---|
| `this.state`, `setState` | `useState` |
| `componentDidMount` | `useEffect(fn, [])` |
| `componentDidUpdate` | `useEffect(fn, [dep])` |
| `componentWillUnmount` | cleanup function returned from `useEffect` |

---

## 2. Project Setup

```bash
npm create vite@latest my-app -- --template react-ts   # or: react (plain JS)
cd my-app
npm install
npm run dev
```

Common packages:

```bash
npm i react-router-dom axios @tanstack/react-query zod
npm i @reduxjs/toolkit react-redux      # only if you need Redux
```

---

## 3. JSX and Components

**Component**: a function whose name starts with a capital letter and which returns JSX.

```jsx
function Welcome({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

JSX rules:
- One root element, or a fragment: `<>...</>`.
- `className` instead of `class`, `htmlFor` instead of `for`.
- JavaScript expressions go inside `{ }`.
- Lists need a unique `key`.

```jsx
function UserList({ users }) {
  return (
    <ul>
      {users.map((u) => <li key={u.id}>{u.name}</li>)}
    </ul>
  );
}
```

**Kinds of components**

| Kind | Definition |
|---|---|
| **Function component** | A plain function using hooks. The modern standard. |
| **Class component** | A class with `render()` and lifecycle methods. Legacy; still works. |
| **Pure / presentational component** | Output depends only on props, no own state or side effects. Easy to test and reuse. |
| **Container / smart component** | Fetches data and holds logic, then passes data to presentational components. |
| **Higher-Order Component (HOC)** | A function that takes a component and returns an enhanced component (`withAuth(Page)`). Mostly replaced by hooks. |

```jsx
// Class component (legacy, for reference)
class Counter extends React.Component {
  state = { count: 0 };
  componentDidMount() { console.log("mounted"); }
  render() {
    return (
      <button onClick={() => this.setState({ count: this.state.count + 1 })}>
        {this.state.count}
      </button>
    );
  }
}
```

---

## 4. Props and State

### Props
**Definition:** arguments to a component. Read-only: a child must never modify its props.

```jsx
function Card({ title, children }) {
  return <div className="card"><h2>{title}</h2>{children}</div>;
}

<Card title="Profile"><p>Body content</p></Card>
```

`children` is a special prop holding whatever is placed between the tags.

### State
**Definition:** memory that a component keeps between renders. Updating it schedules a re-render.

```jsx
const [count, setCount] = useState(0);
<button onClick={() => setCount((prev) => prev + 1)}>Clicked {count}</button>
```

Rules:
- Never mutate state. Create a new value: `setUser({ ...user, name: "Ava" })`, `setList([...list, item])`.
- Use the functional form `setX(prev => ...)` when the new value depends on the old one.
- Updates are **batched** and applied on the next render. The variable you hold in this render does not change immediately.

```jsx
setCount(count + 1);
setCount(count + 1);          // count is still the old value, so the result is +1, not +2

setCount((p) => p + 1);
setCount((p) => p + 1);       // result is +2
```

**Lifting state up:** when siblings need the same data, move the state to their closest common parent and pass it down as props.

**Props vs State**

| | Props | State |
|---|---|---|
| Owner | Parent | The component itself |
| Mutable by the component | No | Yes (via setter) |
| Change causes re-render | Yes | Yes |

---

## 5. How React Renders (needed to understand hooks)

```
Trigger  ->  Render phase  ->  Commit phase  ->  Browser paint  ->  Effects
(state/props/  (call component   (apply changes     (user sees       (useEffect
 context        functions,         to real DOM)       the update)      runs)
 changed)       build new
                virtual tree)
```

1. **Trigger:** a state setter is called, a parent re-renders, or a context value changes.
2. **Render phase:** React calls your component function. Output is a tree of elements. Must be pure.
3. **Commit phase:** React diffs old vs new tree and updates the real DOM. `useLayoutEffect` runs here, right after DOM updates.
4. **Paint:** browser draws pixels.
5. **Effects:** `useEffect` callbacks run.

**Key facts that explain most hook behavior**

- A component function is **called again from the top** on every render. Local variables are recreated each time.
- React stores per-component memory (state, refs, memo caches, effects) **outside** the function, in an ordered list attached to that component instance. Each hook call reads its slot by **call order**. That is why hooks cannot be called inside `if` or loops.
- **A parent re-render re-renders all its children by default**, even if their props did not change. `React.memo` is the tool to stop that.
- Props that are objects, arrays, or functions created inside the parent are **new references every render**, even if their content is identical.

```jsx
// Every render creates a brand new object and function:
<Child config={{ a: 1 }} onSave={() => save()} />
// {a:1} !== {a:1}   and   (() => {}) !== (() => {})   (compared by reference)
```

**Keys and reconciliation:** `key` tells React which list item is which between renders. Use a stable unique id. Index keys cause wrong state reuse when items are reordered or deleted.

---

## 6. Events, Lists, Conditional Rendering

```jsx
function Demo() {
  const [text, setText] = useState("");
  const [loggedIn, setLoggedIn] = useState(false);

  return (
    <div>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button onClick={() => setLoggedIn(!loggedIn)}>Toggle</button>

      {loggedIn ? <p>Welcome back</p> : <p>Please log in</p>}   {/* ternary */}
      {text && <p>You typed: {text}</p>}                         {/* && : beware of 0 */}
      {!loggedIn && <button>Login</button>}
    </div>
  );
}
```

- **Event handler:** a function you pass to `onClick`, `onChange`, `onSubmit`, `onKeyDown`, `onFocus`, `onBlur`, `onScroll`, `onMouseEnter`. React wraps the browser event in a *SyntheticEvent* that works the same across browsers.
- **Pass a function, do not call it:** `onClick={handle}` (correct), `onClick={handle()}` (runs during render, wrong).
- **Prevent form reload:** `e.preventDefault()`.
- **Conditional rendering:** choose what to show with `if`, ternary `? :`, `&&`, or early `return null`.

---

## 7. Hooks

### 7.1 What is a hook?

**Definition:** a hook is a function whose name begins with `use` that lets a function component "hook into" React features (state, lifecycle-like effects, context, refs, performance caches) that previously required classes.

**Why they exist**
- Function components had no state or lifecycle. Hooks add them.
- Logic can be shared between components as **custom hooks**, without wrapper components or HOCs.
- Related code stays together (a subscription's setup and cleanup are in one place), unlike scattered lifecycle methods.

**Two rules (enforced by `eslint-plugin-react-hooks`)**
1. Call hooks only at the **top level** of a component or custom hook. Never inside `if`, loops, or nested functions. (React identifies hooks by call order.)
2. Call hooks only from **React function components or custom hooks**, never from plain functions.

**All built-in hooks at a glance**

| Hook | One-line purpose |
|---|---|
| `useState` | Local state |
| `useReducer` | Local state with reducer logic |
| `useContext` | Read a context value |
| `useRef` | Mutable box / DOM reference without re-render |
| `useEffect` | Side effects after paint |
| `useLayoutEffect` | Side effects before paint (layout measurements) |
| `useInsertionEffect` | Inject styles before layout (for CSS-in-JS libraries) |
| `useMemo` | Cache a computed value |
| `useCallback` | Cache a function reference |
| `useTransition` | Mark a state update as non-urgent |
| `useDeferredValue` | Use a lagging copy of a value for heavy UI |
| `useId` | Generate unique, stable ids |
| `useImperativeHandle` | Choose what a parent can call on a child's ref |
| `useSyncExternalStore` | Subscribe to a non-React data source |
| `useDebugValue` | Label a custom hook in DevTools |
| `use` (React 19) | Read a Promise or Context during render |
| `useActionState`, `useFormStatus`, `useOptimistic` (React 19) | Form actions, pending status, optimistic UI |

---

### 7.2 useState

**Definition:** gives a component a piece of state and a setter. Calling the setter schedules a re-render with the new value.

```jsx
const [value, setValue] = useState(initial);
```

Extras:
```jsx
// Lazy initial value: function runs only on first render (use for expensive init)
const [data, setData] = useState(() => JSON.parse(localStorage.getItem("data") || "[]"));

// Functional update (safe when depending on previous value)
setCount((prev) => prev + 1);
```

If you set state to the **same value** (compared with `Object.is`), React skips the re-render.

---

### 7.3 useEffect and the dependency array

**Definition:** runs a function **after React has rendered and the browser has painted**. Use it to synchronize your component with something outside React (API, timer, event listener, document title).

```jsx
useEffect(() => {
  // 1. setup: runs after render
  return () => {
    // 2. cleanup: runs before the next effect run, and on unmount
  };
}, [dependencies]);
```

**The dependency array** tells React *when to re-run the effect*. React compares each item with its value from the previous render using `Object.is` (reference comparison for objects).

| Form | When the effect runs | Typical use |
|---|---|---|
| **No array** `useEffect(fn)` | After **every** render | Rare. Debugging, or syncing something that must always match. Easy to cause loops. |
| **Empty array** `useEffect(fn, [])` | **Once**, after the first render (mount). Cleanup runs on unmount. | Initial fetch, one-time subscription, one-time setup. |
| **Array with values** `useEffect(fn, [a, b])` | After first render, then **whenever `a` or `b` changed** since the last render | Refetch when `userId` changes, resubscribe when `roomId` changes. |

```jsx
// 1. No array: runs after every render
useEffect(() => { document.title = "Rendered"; });

// 2. Empty array: once on mount
useEffect(() => {
  const id = setInterval(() => console.log("tick"), 1000);
  return () => clearInterval(id);       // cleanup on unmount
}, []);

// 3. With values: re-run when userId changes
useEffect(() => {
  let ignore = false;
  fetchUser(userId).then((u) => { if (!ignore) setUser(u); });
  return () => { ignore = true; };      // runs before the next effect when userId changes
}, [userId]);
```

**Rule:** every reactive value (props, state, variables or functions declared inside the component) that the effect uses **must** be in the array. The linter checks this. Leaving values out creates **stale closures**: the effect keeps using old values.

```jsx
// Bug: count is always 0 inside the interval
useEffect(() => {
  const id = setInterval(() => console.log(count), 1000);
  return () => clearInterval(id);
}, []);                                  // count missing

// Fix A: add the dependency
}, [count]);
// Fix B: use the functional update so no dependency is needed
setInterval(() => setCount((c) => c + 1), 1000);
```

**Common mistakes**

```jsx
// Infinite loop: sets state every render, which triggers a render, which runs the effect...
useEffect(() => { setCount(count + 1); });

// Object/array/function dependency created in render: new reference each time, effect runs every render
const options = { limit: 10 };
useEffect(() => { load(options); }, [options]);   // re-runs every render
// Fix: move the object outside the component, put it inside the effect, or useMemo it.

// async callback is not allowed directly
useEffect(async () => { ... }, []);               // wrong: returns a Promise, not a cleanup
useEffect(() => { (async () => { ... })(); }, []); // correct
```

**Order within one update:** render, commit to DOM, browser paints, cleanup of previous effect, run new effect.

**Do you need an effect?** Not for deriving values from props/state (calculate during render) and not for handling user clicks (use event handlers). Effects are for synchronizing with external systems.

**React StrictMode (dev only)** runs effects twice on mount (setup, cleanup, setup) to expose missing cleanups. This is expected.

---

### 7.4 useLayoutEffect

**Definition:** same signature as `useEffect`, but runs **synchronously after DOM updates and before the browser paints**.

| | useEffect | useLayoutEffect |
|---|---|---|
| Runs | After paint | After DOM update, before paint |
| Blocks paint | No | Yes |
| Use for | API calls, subscriptions, logging | Measuring size/position, then adjusting layout (tooltips, popovers) to avoid flicker |

```jsx
const boxRef = useRef(null);
const [height, setHeight] = useState(0);

useLayoutEffect(() => {
  setHeight(boxRef.current.getBoundingClientRect().height);   // measured before the user sees anything
}, []);
```

Prefer `useEffect`. Use `useLayoutEffect` only when you see a visible flicker. It does not run on the server.

---

### 7.5 useRef

**Definition:** returns a mutable object `{ current: value }` that **persists across renders** and **does not cause a re-render when changed**.

Two uses:

```jsx
// 1. Reference to a DOM element
const inputRef = useRef(null);
<input ref={inputRef} />
<button onClick={() => inputRef.current.focus()}>Focus</button>

// 2. Mutable value that survives renders (timer ids, previous value, "is mounted" flags)
const timerId = useRef(null);
timerId.current = setTimeout(...);
```

| | useState | useRef |
|---|---|---|
| Survives re-renders | Yes | Yes |
| Change triggers re-render | **Yes** | **No** |
| Use for | Data shown on screen | Data not shown (DOM nodes, timers, previous values) |

Do not read or write `ref.current` during render (except initialization). Do it in effects or event handlers.

---

### 7.6 useMemo (how the cache really works)

**Definition:** `useMemo(fn, deps)` runs `fn`, stores the **returned value**, and on later renders returns the stored value again **unless a dependency changed**.

```jsx
const total = useMemo(() => items.reduce((s, i) => s + i.price, 0), [items]);
```

**Where is the cache stored?**
React keeps, for every mounted component instance, an ordered list of hook "slots" (internally on the component's *fiber*, in `memoizedState`). Each hook owns one slot:

| Hook | What its slot holds |
|---|---|
| `useState` | current state value + update queue |
| `useRef` | the `{ current }` object |
| `useEffect` | the effect function + previous deps |
| `useMemo` | `[cachedValue, previousDeps]` |
| `useCallback` | `[cachedFunction, previousDeps]` |

So the memo cache is **not state** (changing it never triggers a render), but it lives in the same per-component storage and is found by the same call-order mechanism.

**What happens each render (simplified pseudo-code):**

```js
function useMemo(calculate, deps) {
  const slot = getSlotForThisHookCall();        // found by call order
  if (slot.exists && depsAreEqual(slot.deps, deps)) {
    return slot.value;                          // CACHE HIT: skip calculate()
  }
  const value = calculate();                    // CACHE MISS: recompute
  slot.value = value;
  slot.deps = deps;
  return value;
}

function depsAreEqual(prev, next) {
  return prev.every((p, i) => Object.is(p, next[i]));   // shallow, per item
}
```

**Facts that follow from this**
- The cache is **per component instance**. Two `<List />` components each have their own cache.
- It holds **only the latest value** (one entry). It is not a history/dictionary.
- It is destroyed when the component unmounts.
- It is a **performance hint, not a semantic guarantee**: React may discard it (for example, in future for memory reasons). Your code must still be correct without it.
- Dependencies compare by reference (`Object.is`), so an object or array dependency recreated each render causes a miss every time.
- Memoizing helps only if the calculation is actually expensive (measure with `console.time`) or you need a **stable reference** (to pass to a memoized child or to use as an effect dependency).

```jsx
// Typical case 1: expensive calculation, re-render caused by unrelated state
function Products({ products }) {
  const [theme, setTheme] = useState("light");          // changing theme re-renders...
  const sorted = useMemo(
    () => [...products].sort(heavySort),                // ...but sorting reruns only if products changes
    [products]
  );
}

// Typical case 2: stable reference so React.memo child is not broken
const style = useMemo(() => ({ color: theme === "dark" ? "#fff" : "#000" }), [theme]);
<MemoChild style={style} />
```

---

### 7.7 useCallback

**Definition:** `useCallback(fn, deps)` caches the **function itself** (not its result) and returns the same function reference until a dependency changes. It is exactly `useMemo(() => fn, deps)`.

```jsx
const handleDelete = useCallback((id) => {
  setItems((prev) => prev.filter((i) => i.id !== id));  // functional update, so no `items` dependency
}, []);
```

Why it matters: on each render, a normal inline function is a **new object**. If you pass it to a `React.memo` child, the child sees a changed prop and re-renders anyway. `useCallback` keeps the reference stable. It does **not** make the function run faster, and does not prevent the function from being called.

Use it when: the function is passed to a memoized child, or it is a dependency of `useEffect`/`useMemo`. Otherwise it is unnecessary.

---

### 7.8 React.memo

**Definition:** a wrapper that makes a component **skip re-rendering when its props are shallow-equal** to the previous props.

```jsx
const Row = React.memo(function Row({ item, onDelete }) {
  console.log("render row", item.id);
  return <li onClick={() => onDelete(item.id)}>{item.name}</li>;
});
```

How it works (simplified):

```js
function memo(Component, areEqual = shallowEqual) {
  return function Wrapped(nextProps) {
    if (areEqual(prevProps, nextProps)) return previousResult;  // skip render
    return render(Component, nextProps);
  };
}
// shallowEqual: every prop compared with Object.is
```

Important:
- It only checks **props**. If the memoized component has its own state or uses a context that changes, it still re-renders.
- Primitive props (string, number, boolean) compare by value. Objects, arrays, and functions compare by **reference**, so pair `React.memo` with `useMemo` / `useCallback` in the parent.
- You can pass a custom comparison: `React.memo(Comp, (prev, next) => prev.id === next.id)`.

**The three together:**

| Tool | Caches | Skips |
|---|---|---|
| `React.memo` | Component output | Re-rendering a child |
| `useMemo` | A computed value | Re-running a calculation |
| `useCallback` | A function reference | Changing a prop identity |

```jsx
function Parent({ items }) {
  const [count, setCount] = useState(0);
  const onDelete = useCallback((id) => { /* ... */ }, []);   // stable function
  return (
    <>
      <button onClick={() => setCount(count + 1)}>{count}</button>
      {items.map((i) => <Row key={i.id} item={i} onDelete={onDelete} />)}  {/* Rows do not re-render on count change */}
    </>
  );
}
```

---

### 7.9 useReducer

**Definition:** state management where changes are described by **actions** and applied by a pure **reducer** function `(state, action) => newState`. Better than `useState` when state has several fields or complex transitions.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "added":   return { ...state, items: [...state.items, action.item] };
    case "removed": return { ...state, items: state.items.filter((i) => i.id !== action.id) };
    default:        throw new Error("Unknown action " + action.type);
  }
}

const [state, dispatch] = useReducer(reducer, { items: [] });
dispatch({ type: "added", item: { id: 1, name: "Pen" } });
```

---

### 7.10 useContext

**Definition:** reads the current value of a Context from the nearest matching Provider above in the tree. Fully explained with Provider in section 9.

```jsx
const theme = useContext(ThemeContext);
```

---

### 7.11 useId

**Definition:** generates a **unique, stable id string** that is the same on the server and the client. Used to link form fields and labels (and ARIA attributes) without id collisions when a component is rendered multiple times.

```jsx
function EmailField() {
  const id = useId();                       // e.g. ":r1:"
  return (
    <>
      <label htmlFor={id}>Email</label>
      <input id={id} type="email" />
    </>
  );
}
```

Do **not** use it for list `key`s. Keys must come from your data.

---

### 7.12 useTransition

**Definition:** lets you mark a state update as a **non-urgent "transition"**. React keeps the UI responsive: urgent updates (typing, clicking) are handled first, and the slow update can be interrupted and finished later.

```jsx
const [isPending, startTransition] = useTransition();
const [tab, setTab] = useState("home");

function selectTab(next) {
  startTransition(() => {
    setTab(next);                // heavy tab content renders without freezing the click
  });
}

<button onClick={() => selectTab("posts")}>Posts</button>
{isPending && <Spinner />}
```

Use when a state change triggers an expensive render (large lists, charts, heavy tabs). Only synchronous state updates can be wrapped.

---

### 7.13 useDeferredValue

**Definition:** returns a **lagging copy of a value**. During an urgent update it returns the old value first, then re-renders in the background with the new one. Use when you do not control the code that sets the value (props, input state) and want the heavy part of the UI to lag behind.

```jsx
function Search({ items }) {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);   // lags while typing is fast

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />   {/* always instant */}
      <HeavyList items={items} filter={deferredQuery} />                   {/* updates when React is free */}
    </>
  );
}
```

| | Debounce | useDeferredValue |
|---|---|---|
| Waits a fixed time | Yes | No, adapts to device speed |
| Interruptible rendering | No | Yes |
| Reduces network calls | **Yes** | No (only render work) |

Use debounce to limit API calls, `useDeferredValue` to keep heavy rendering smooth.

---

### 7.14 useImperativeHandle

**Definition:** customizes the value a **parent receives through a `ref`** to a child. Instead of exposing the whole DOM node, the child exposes only chosen methods (an "imperative" API such as `focus()`, `reset()`, `scrollToTop()`).

```jsx
// React 19: ref is a normal prop. In React 18, wrap the component with forwardRef.
function FancyInput({ ref }) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() { inputRef.current.focus(); },
    clear() { inputRef.current.value = ""; },
  }), []);

  return <input ref={inputRef} />;
}

function Parent() {
  const fancy = useRef(null);
  return (
    <>
      <FancyInput ref={fancy} />
      <button onClick={() => fancy.current.focus()}>Focus</button>
      <button onClick={() => fancy.current.clear()}>Clear</button>
    </>
  );
}
```

Use rarely. Prefer props and state; use this for imperative actions (focus, scroll, play/pause) and for library components.

---

### 7.15 useSyncExternalStore

**Definition:** subscribes a component to a **data source that lives outside React** and keeps the UI consistent with it (safe with concurrent rendering and SSR). Used by libraries such as Redux, Zustand, and for browser APIs.

```jsx
// subscribe(callback) -> returns unsubscribe;  getSnapshot() -> current value
function subscribe(callback) {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);
  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
}

function useOnlineStatus() {
  return useSyncExternalStore(
    subscribe,
    () => navigator.onLine,        // client snapshot
    () => true                     // server snapshot (for SSR)
  );
}

function StatusBar() {
  return <p>{useOnlineStatus() ? "Online" : "Offline"}</p>;
}
```

`getSnapshot` must return the **same value** if nothing changed (do not create a new object each call).

---

### 7.16 Other hooks

```jsx
// useDebugValue: label for custom hooks in React DevTools
useDebugValue(isOnline ? "Online" : "Offline");

// useInsertionEffect: runs before DOM changes; meant for CSS-in-JS library authors

// use (React 19): read a Promise (with Suspense) or a Context, even conditionally
const user = use(userPromise);

// useActionState (React 19): state + action for forms
const [error, submitAction, isPending] = useActionState(async (prev, formData) => { /* ... */ }, null);

// useOptimistic (React 19): show the expected result instantly, roll back on failure
const [optimisticTodos, addOptimistic] = useOptimistic(todos, (cur, newTodo) => [...cur, newTodo]);
```

---

### 7.17 Custom hooks

**Definition:** your own function, named `useSomething`, that calls other hooks to package reusable stateful logic. Each component that calls it gets its **own independent state**.

```jsx
function useLocalStorage(key, initial) {
  const [value, setValue] = useState(() => {
    const saved = localStorage.getItem(key);
    return saved ? JSON.parse(saved) : initial;
  });
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);
  return [value, setValue];
}

function useDebounce(value, delay = 400) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(t);
  }, [value, delay]);
  return debounced;
}
```

---

## 8. Forms: Controlled vs Uncontrolled

| | **Controlled** | **Uncontrolled** |
|---|---|---|
| Definition | React state is the single source of truth for the input value | The DOM element keeps the value; you read it through a ref when needed |
| Re-renders on typing | Yes | No |
| Live validation, formatting | Easy | Harder |
| File input | Not possible (read-only value) | Natural |

```jsx
// Controlled
const [email, setEmail] = useState("");
<input value={email} onChange={(e) => setEmail(e.target.value)} />

// Uncontrolled
const emailRef = useRef();
<input ref={emailRef} defaultValue="" />
<button onClick={() => console.log(emailRef.current.value)}>Read</button>
```

For bigger forms use **React Hook Form** with **Zod** validation (uncontrolled under the hood, fewer re-renders).

---

## 9. Context API, Provider, Prop Drilling, Redux

### 9.1 Prop drilling

**Definition:** passing props through several intermediate components that do not use them, only so a deeply nested child can receive them.

```
App(user) -> Layout(user) -> Sidebar(user) -> UserMenu(user) -> Avatar(user)
                  only Avatar needs `user`; the three middle ones just forward it
```

Problems: noisy code, hard refactoring, middle components re-render for data they do not use. Solutions: Context, composition (`children`), or a state library.

### 9.2 Context, Provider, and `useContext`: what each one is

These are three different things that work together.

| Piece | What it is | Holds state? |
|---|---|---|
| **Context** (`createContext`) | A **channel definition**: an object created once, with a default value. Think "radio frequency". | No |
| **Provider** (`<Ctx.Provider value={...}>`) | A **component that broadcasts** a value to everything below it in the tree. Think "radio transmitter". | No. It only carries the value you give it. |
| **Consumer** (`useContext(Ctx)`) | A hook that **reads** the nearest Provider's value. Think "receiver". | No |
| **Provider component** (your `AuthProvider`) | **Your own wrapper component** that owns the state (`useState`/`useReducer`) and renders `<Ctx.Provider value={state}>`. | **Yes, the state lives here** |

Key points:
- The Context object stores nothing. The state lives in a component (usually your own `XProvider`), and the Provider component only distributes it.
- `useContext` looks **upward** to the nearest Provider of that context. If none exists, it returns the **default value** passed to `createContext`.
- You can nest the same Context's Provider in different places to give a subtree a different value.
- When the Provider's `value` changes (by `Object.is`), **every component calling `useContext` for it re-renders**, even if wrapped in `React.memo`.

```jsx
// AuthContext.jsx
import { createContext, useContext, useMemo, useState } from "react";

// 1. Context: channel definition (default value used when no Provider exists)
const AuthContext = createContext(null);

// 2. Provider component: owns state, broadcasts it
export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  const value = useMemo(() => ({
    user,
    login: (u) => setUser(u),
    logout: () => setUser(null),
  }), [user]);                                   // stable reference unless user changes

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
  // React 19 also allows: <AuthContext value={value}>
}

// 3. Consumer hook: safe, friendly access
export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth must be used inside <AuthProvider>");
  return ctx;
}
```

```jsx
// main.jsx
<AuthProvider><App /></AuthProvider>

// Any depth below:
function Avatar() {
  const { user } = useAuth();
  return <span>{user?.name}</span>;
}
```

**Context performance rules**
- Split contexts by concern (`AuthContext`, `ThemeContext`), not one giant context.
- Memoize the `value` object (as above) so consumers do not re-render when the Provider re-renders for unrelated reasons.
- Separate "state" and "dispatch/actions" into two contexts if many components only need actions.
- Context is for **low-frequency** data (theme, auth, locale). For fast-changing or large shared state use a store (Redux, Zustand).

### 9.3 Redux Toolkit

**Definition:** a predictable global **store** outside React. State changes only through dispatched **actions** handled by **reducers** (slices). Components subscribe with `useSelector` and only re-render when the selected piece changes.

```js
// store/counterSlice.js
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment: (state) => { state.value += 1; },          // Immer lets you "mutate" safely
    addBy: (state, action) => { state.value += action.payload; },
  },
});
export const { increment, addBy } = counterSlice.actions;
export default counterSlice.reducer;

// store/index.js
export const store = configureStore({ reducer: { counter: counterSlice.reducer } });
```

```jsx
<Provider store={store}><App /></Provider>

const value = useSelector((s) => s.counter.value);
const dispatch = useDispatch();
<button onClick={() => dispatch(increment())}>{value}</button>
```

**Context vs Redux**

| | Context | Redux Toolkit |
|---|---|---|
| What it is | Built-in way to **pass** values down | External **store** with rules and tooling |
| Re-render behavior | All consumers re-render on any value change | Only components whose selected slice changed |
| Devtools, middleware, time travel | No | Yes |
| Best for | Theme, auth, locale, small shared state | Large complex client state |

**Which tool for which state**

| Kind of state | Tool |
|---|---|
| Local UI (modal open, input text) | `useState` / `useReducer` |
| Shared by a few nearby components | Lift state up |
| Rarely changing global (theme, auth, locale) | Context |
| **Server data** (lists, details, caches) | TanStack Query / RTK Query |
| Complex client-global state | Redux Toolkit / Zustand |
| URL state (filters, page, tab) | Router search params |

---

## 10. Routing with Context and Provider

**Definition: Router** maps the browser URL to components, so one page app can have many "screens" without reloading. React has no built-in router; **React Router** is the standard.

**Provider order matters.** Providers that call router hooks (`useNavigate`, `useLocation`) must be **inside** the router.

```jsx
// main.jsx
import { BrowserRouter } from "react-router-dom";

ReactDOM.createRoot(document.getElementById("root")).render(
  <BrowserRouter>            {/* 1. Router provider (URL + history) */}
    <ThemeProvider>          {/* 2. Context providers */}
      <AuthProvider>
        <App />              {/* 3. Routes, which can use useAuth(), useTheme(), useNavigate() */}
      </AuthProvider>
    </ThemeProvider>
  </BrowserRouter>
);
```

### Auth Context used by routes (complete small example)

```jsx
// auth/AuthContext.jsx
import { createContext, useContext, useState, useMemo } from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(() => JSON.parse(localStorage.getItem("user") || "null"));

  const value = useMemo(() => ({
    user,
    isLoggedIn: !!user,
    login(u) { localStorage.setItem("user", JSON.stringify(u)); setUser(u); },
    logout() { localStorage.removeItem("user"); setUser(null); },
  }), [user]);

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}
export const useAuth = () => useContext(AuthContext);
```

This small example persists a user object only to keep the routing demo simple. In production, do not treat that cached object as a valid session: restore auth state by checking the server session (for example, a `/me` endpoint) and represent the initial state as **checking**, **authenticated**, or **anonymous** so protected routes do not briefly show the wrong screen.

### Authentication: JWT storage, session restoration, and logout

Treat authentication as a **server-owned session**, not just a frontend boolean. A protected route improves navigation and user experience; it does not secure an API. The backend must authenticate every request and authorize access to each resource.

**JWT facts interviewers expect**
- A JWT is usually **signed, not encrypted**. Its claims can be decoded by anyone who has the token; never put secrets in its payload.
- Decoding a token in the browser is not signature or authorization validation. The server validates the signature, issuer, audience, expiry, and applicable permissions.
- Do not treat a role or `isLoggedIn` value stored in browser state as proof of authorization.

**Storage trade-offs**

| Strategy | Advantages | Risks / considerations |
|---|---|---|
| `HttpOnly; Secure; SameSite` session/refresh cookie | JavaScript cannot read the cookie; a good default for first-party web apps | Browser sends it automatically, so design CSRF defenses; configure CORS and credentials correctly |
| Short-lived access token in memory + refresh token in an `HttpOnly` cookie | Limits persistence of the bearer token while allowing session renewal | Refresh rotation, reuse detection, expiry, and concurrent refresh requests need a server/client contract |
| Access or refresh token in `localStorage` / `sessionStorage` | Simple to implement and survives the chosen storage lifetime | Any successful same-origin XSS can read it; `sessionStorage` is not an XSS defense |

Prefer a backend-for-frontend (BFF) or `HttpOnly` cookie session when the architecture allows it. If a SPA must use bearer tokens, keep access tokens in memory where practical, use short expiry, and protect refresh tokens with `HttpOnly` cookies. Cookie-based auth still needs an appropriate CSRF strategy (for example SameSite plus server-side origin checks or CSRF tokens, based on deployment). Never ship signing keys or other secrets in frontend code.

**Logout is a coordinated flow**, not only a redirect:
1. Clear the authenticated UI immediately and remove the in-memory access token.
2. Clear private server-state caches (for example `queryClient.clear()`), and cancel or ignore in-flight requests so data from the old session cannot repopulate the UI.
3. Call the server logout/revocation endpoint with the session credential required by the API, while the session cookie is still available when cookie-based auth is used. The server should revoke the refresh token/session and expire the cookie.
4. Navigate with history replacement to the public/login page. If remote logout fails, keep the user locally logged out and surface the failure; the server-side session may remain valid until revoked or expired.
5. If the app supports multiple tabs, broadcast the logout event (for example with `BroadcastChannel`) so other tabs clear their UI and caches too.

Example flow for a cookie-backed session (service and cleanup helpers are application-specific):

```jsx
async function handleLogout() {
  setUser(null);                         // immediately hide protected UI
  clearAccessToken();                    // if the app keeps one in memory
  queryClient.clear();                   // remove private cached responses
  abortPrivateRequests();
  navigate("/login", { replace: true });

  try {
    await authApi.logout();              // server revokes session and expires cookie
  } catch (error) {
    showLogoutError(error);               // local logout happened; remote revocation may not
  }
}
```

For access-token refresh, handle `401` separately from `403`: use a single in-flight refresh operation, retry the original request at most once, and clear the session if refresh fails. A `403` normally means the user is authenticated but not allowed to perform that action; it should not automatically log the user out.

```jsx
// App.jsx
import { Routes, Route, Link, Navigate, Outlet, useLocation, useNavigate, useParams } from "react-router-dom";
import { useAuth } from "./auth/AuthContext";

export default function App() {
  return (
    <Routes>
      <Route path="/login" element={<Login />} />

      {/* Layout route: renders shared UI + <Outlet /> for the matching child */}
      <Route element={<Layout />}>
        <Route index element={<Home />} />
        <Route path="users" element={<Users />} />
        <Route path="users/:id" element={<UserDetail />} />

        {/* Protected group */}
        <Route element={<RequireAuth />}>
          <Route path="dashboard" element={<Dashboard />} />
        </Route>
      </Route>

      <Route path="*" element={<p>Not found</p>} />
    </Routes>
  );
}

function Layout() {
  const { user, logout } = useAuth();                  // context inside layout
  return (
    <>
      <nav>
        <Link to="/">Home</Link> | <Link to="/users">Users</Link> | <Link to="/dashboard">Dashboard</Link>
        {user ? <button onClick={logout}>Logout {user.name}</button> : <Link to="/login">Login</Link>}
      </nav>
      <Outlet />                                       {/* child route renders here */}
    </>
  );
}

function RequireAuth() {
  const { isLoggedIn } = useAuth();
  const location = useLocation();
  // remember where the user wanted to go
  return isLoggedIn ? <Outlet /> : <Navigate to="/login" replace state={{ from: location }} />;
}

function Login() {
  const { login } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();
  const from = location.state?.from?.pathname || "/dashboard";

  function handleSubmit(e) {
    e.preventDefault();
    login({ name: "Ava" });                            // normally: call API, then login(user)
    navigate(from, { replace: true });                 // go back to the page they wanted
  }
  return <form onSubmit={handleSubmit}><button>Login</button></form>;
}

function UserDetail() {
  const { id } = useParams();                          // /users/42 -> "42"
  const navigate = useNavigate();
  return (
    <>
      <p>User {id}</p>
      <button onClick={() => navigate(-1)}>Back</button>
    </>
  );
}
```

**Router hooks cheat sheet**

| Hook / component | Purpose |
|---|---|
| `<Link to>` / `<NavLink>` | Navigate without page reload (`NavLink` knows if it is active) |
| `useNavigate()` | Navigate from code: `navigate("/x")`, `navigate(-1)`, `{ replace: true }`, `{ state }` |
| `useParams()` | Path parameters (`/users/:id`) |
| `useSearchParams()` | Query string (`?tab=posts`) |
| `useLocation()` | Current location object, including `state` passed through navigation |
| `<Outlet />` | Where a nested child route renders |
| `<Outlet context={...} />` + `useOutletContext()` | Pass data from a layout route to its child routes |
| `<Navigate to />` | Redirect during render |

---

## 11. Basic API Calls: fetch and axios

**HTTP basics:** methods `GET` (read), `POST` (create), `PUT/PATCH` (update), `DELETE`. Status codes: `2xx` success, `4xx` client error (401 unauthenticated, 403 forbidden, 404 not found), `5xx` server error.

**fetch (built in).** Does **not** throw on 4xx/5xx. Check `res.ok`.

```jsx
useEffect(() => {
  const controller = new AbortController();
  (async () => {
    try {
      const res = await fetch("/api/users", { signal: controller.signal });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      setUsers(await res.json());
    } catch (e) {
      if (e.name !== "AbortError") setError(e.message);
    } finally {
      setLoading(false);
    }
  })();
  return () => controller.abort();         // cancel when unmounting or deps change
}, []);

// POST
await fetch("/api/users", {
  method: "POST",
  headers: { "Content-Type": "application/json", Authorization: `Bearer ${token}` },
  body: JSON.stringify({ name: "Ava" }),
});
```

**axios** is a library that adds: automatic JSON, throws on 4xx/5xx, interceptors, timeouts, base URL, cancellation. The next section shows how to use it properly in a large app.

Pagination, in short: ask the server for a slice (`?page=2&page_size=20`) and keep `page` in state or in the URL. Infinite scroll uses `IntersectionObserver` on a sentinel element at the end of the list to load the next page.

---

## 12. Large-Scale Request/Response Architecture

### 12.1 The problem

If components call `axios.get(...)` directly and use the raw JSON, then:
- A backend rename (`first_name` to `firstName`) breaks many components.
- Date strings, nulls, and codes are handled differently everywhere.
- Error handling and tokens are copy-pasted.
- Testing requires mocking HTTP in every UI test.

**Solution:** separate the frontend into **layers**, each with one job, and define **data shapes** at each boundary.

### 12.2 Layers

```
┌──────────────────────────────────────────────────────────────┐
│ 1. UI LAYER            pages/, components/                    │
│    Renders data, handles user events. No HTTP, no mapping.    │
├──────────────────────────────────────────────────────────────┤
│ 2. APPLICATION LAYER   hooks/ (useUsers, useCreateUser)       │
│    Use-cases, loading/error state, caching (TanStack Query),  │
│    orchestration. Talks in DOMAIN models.                     │
├──────────────────────────────────────────────────────────────┤
│ 3. DOMAIN LAYER        models/ (User, Order, Money)           │
│    The shapes and rules the APP wants. Framework-free.        │
├──────────────────────────────────────────────────────────────┤
│ 4. DATA LAYER          repository/ + mappers/ + dto/          │
│    Builds requests, calls HTTP, converts DTO <-> Domain.      │
│    The ONLY place that knows the backend's shape.             │
├──────────────────────────────────────────────────────────────┤
│ 5. INFRASTRUCTURE      http client (axios), interceptors,     │
│                        token, error normalization, env config │
└──────────────────────────────────────────────────────────────┘
                              │
                          Backend API
```

**Dependency rule:** arrows point **down** only (UI knows hooks, hooks know repository, repository knows http). The domain models know nothing about React or HTTP. UI never imports a DTO.

### 12.3 The data types (the "data classes")

| Type | Definition | Lives in | Example field style |
|---|---|---|---|
| **DTO** (Data Transfer Object) | The **exact shape of the API request/response**, as the backend defines it. A dumb data container. | `dto/` | `first_name`, `created_at: string` |
| **Domain model / Entity** | The shape the **frontend uses internally**, designed for the UI and business rules. | `models/` | `fullName`, `createdAt: Date` |
| **Mapper** | Pure functions converting **DTO to Domain** (response) and **Domain/form to Request DTO** (request). | `mappers/` | `toDomain(dto)`, `toCreateDto(form)` |
| **View model / Form values** | Shape used only by a form or a screen (optional). | component/feature | `{ firstName, lastName }` |
| **Envelope** | The wrapper around data (`{ success, data, meta }`). Unwrapped in the data layer. | `dto/` | `ApiEnvelope<T>` |
| **AppError** | One normalized error type for the whole app. | infra | `{ code, message, status }` |

**How do they connect?** The backend is *outside your control*, so you protect the app with a translation point (called an **anti-corruption layer**): the mapper. Data flows:

```
RESPONSE:  Backend JSON ──> UserDto ──(mapper.toDomain)──> User ──> hook ──> UI
REQUEST:   UI form ──> NewUser (domain) ──(mapper.toCreateDto)──> CreateUserRequestDto ──> Backend
```

If the backend changes a field, you edit **only the DTO and mapper**. UI, hooks, and domain stay untouched.

### 12.4 Complete example (TypeScript)

**Infrastructure: one HTTP client with token, error normalization**

```ts
// shared/http/appError.ts
export class AppError extends Error {
  constructor(
    public code: "NETWORK" | "UNAUTHORIZED" | "FORBIDDEN" | "NOT_FOUND" | "VALIDATION" | "SERVER" | "UNKNOWN",
    message: string,
    public status?: number,
    public details?: unknown,
  ) { super(message); }
}
```

```ts
// shared/http/httpClient.ts
import axios, { AxiosError } from "axios";
import { AppError } from "./appError";

export const http = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 15000,
});

// REQUEST interceptor: runs before every request
http.interceptors.request.use((config) => {
  const token = tokenStorage.get();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// RESPONSE interceptor: success passes through, errors become AppError
http.interceptors.response.use(
  (res) => res,
  (err: AxiosError<{ message?: string; errors?: unknown }>) => {
    if (!err.response) return Promise.reject(new AppError("NETWORK", "Network error"));
    const { status, data } = err.response;
    const message = data?.message ?? "Something went wrong";
    if (status === 401) { /* refresh token or logout */ return Promise.reject(new AppError("UNAUTHORIZED", message, status)); }
    if (status === 403) return Promise.reject(new AppError("FORBIDDEN", message, status));
    if (status === 404) return Promise.reject(new AppError("NOT_FOUND", message, status));
    if (status === 422) return Promise.reject(new AppError("VALIDATION", message, status, data?.errors));
    if (status >= 500)  return Promise.reject(new AppError("SERVER", message, status));
    return Promise.reject(new AppError("UNKNOWN", message, status));
  },
);
```

**DTOs: exactly what the backend sends/expects**

```ts
// features/users/dto/user.dto.ts
export interface ApiEnvelope<T> {
  success: boolean;
  data: T;
  message?: string;
  meta?: { page: number; page_size: number; total: number };
}

export interface UserDto {
  id: number;
  first_name: string;
  last_name: string;
  email: string;
  role: "ADMIN" | "USER";
  is_active: 0 | 1;
  created_at: string;            // ISO string
  avatar_url: string | null;
}

export interface CreateUserRequestDto {
  first_name: string;
  last_name: string;
  email: string;
  role: "ADMIN" | "USER";
}
```

**Domain model: what the app wants**

```ts
// features/users/models/user.ts
export type Role = "admin" | "user";

// Plain data (interface/type): best default, easy to serialize, works well in React state
export interface User {
  id: string;
  firstName: string;
  lastName: string;
  fullName: string;
  email: string;
  role: Role;
  isActive: boolean;
  createdAt: Date;
  avatarUrl?: string;
}

// Data that the user fills in to create a user (no id yet)
export interface NewUser {
  firstName: string;
  lastName: string;
  email: string;
  role: Role;
}

export interface UserListQuery { page: number; pageSize: number; search?: string; }
export interface Page<T> { items: T[]; total: number; page: number; pageSize: number; }

// Business rules as pure functions (or use a class if you prefer data + behavior together)
export const canEditUser = (actor: User, target: User) =>
  actor.role === "admin" || actor.id === target.id;
```

> **Interface vs class:** use an `interface` for plain data (most cases). Use a `class` only when you need behavior attached to data (getters, methods) or `instanceof`; never mutate class instances stored in React state, create a new one.

**Mapper: the translation layer (pure functions, easiest thing to unit test)**

```ts
// features/users/mappers/user.mapper.ts
import { UserDto, CreateUserRequestDto } from "../dto/user.dto";
import { User, NewUser } from "../models/user";

export const userMapper = {
  // RESPONSE: DTO -> Domain
  toDomain(dto: UserDto): User {
    return {
      id: String(dto.id),
      firstName: dto.first_name,
      lastName: dto.last_name,
      fullName: `${dto.first_name} ${dto.last_name}`.trim(),
      email: dto.email.toLowerCase(),
      role: dto.role === "ADMIN" ? "admin" : "user",
      isActive: dto.is_active === 1,
      createdAt: new Date(dto.created_at),
      avatarUrl: dto.avatar_url ?? undefined,       // null -> undefined
    };
  },
  toDomainList: (dtos: UserDto[]): User[] => dtos.map(userMapper.toDomain),

  // REQUEST: Domain -> DTO
  toCreateDto(u: NewUser): CreateUserRequestDto {
    return {
      first_name: u.firstName.trim(),
      last_name: u.lastName.trim(),
      email: u.email.trim(),
      role: u.role === "admin" ? "ADMIN" : "USER",
    };
  },
};
```

**Repository: builds the request, calls HTTP, maps the response**

```ts
// features/users/repository/user.repository.ts
import { http } from "@/shared/http/httpClient";
import { ApiEnvelope, UserDto } from "../dto/user.dto";
import { userMapper } from "../mappers/user.mapper";
import { NewUser, Page, User, UserListQuery } from "../models/user";

export const userRepository = {
  async list(q: UserListQuery, signal?: AbortSignal): Promise<Page<User>> {
    // 1. CREATE REQUEST: translate app query into backend query names
    const res = await http.get<ApiEnvelope<UserDto[]>>("/users", {
      params: { page: q.page, page_size: q.pageSize, q: q.search || undefined },
      signal,
    });
    // 2. HANDLE RESPONSE: unwrap envelope, map DTO -> domain
    return {
      items: userMapper.toDomainList(res.data.data),
      total: res.data.meta?.total ?? 0,
      page: q.page,
      pageSize: q.pageSize,
    };
  },

  async getById(id: string, signal?: AbortSignal): Promise<User> {
    const res = await http.get<ApiEnvelope<UserDto>>(`/users/${id}`, { signal });
    return userMapper.toDomain(res.data.data);
  },

  async create(input: NewUser): Promise<User> {
    const body = userMapper.toCreateDto(input);               // domain -> request DTO
    const res = await http.post<ApiEnvelope<UserDto>>("/users", body);
    return userMapper.toDomain(res.data.data);
  },

  async remove(id: string): Promise<void> {
    await http.delete(`/users/${id}`);
  },
};
```

**Application layer: hooks with caching, loading, error state**

```ts
// features/users/hooks/useUsers.ts
import { keepPreviousData, useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { userRepository } from "../repository/user.repository";
import { NewUser, UserListQuery } from "../models/user";

// Central place for cache keys
export const userKeys = {
  all: ["users"] as const,
  list: (q: UserListQuery) => [...userKeys.all, "list", q] as const,
  detail: (id: string) => [...userKeys.all, "detail", id] as const,
};

export function useUsers(query: UserListQuery) {
  return useQuery({
    queryKey: userKeys.list(query),
    queryFn: ({ signal }) => userRepository.list(query, signal),   // auto-cancel on unmount
    placeholderData: keepPreviousData,                              // smooth pagination
    staleTime: 30_000,
  });
}

export function useCreateUser() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (input: NewUser) => userRepository.create(input),
    onSuccess: () => qc.invalidateQueries({ queryKey: userKeys.all }),   // refetch lists
  });
}
```

**UI layer: only renders domain data, handles the three states**

```tsx
// features/users/pages/UserListPage.tsx
export function UserListPage() {
  const [page, setPage] = useState(1);
  const [search, setSearch] = useState("");
  const debounced = useDebounce(search, 400);

  const { data, isLoading, isError, error, isFetching } = useUsers({ page, pageSize: 20, search: debounced });
  const createUser = useCreateUser();

  if (isLoading) return <Spinner />;
  if (isError)   return <ErrorMessage error={error as AppError} />;
  if (!data?.items.length) return <Empty text="No users found" />;

  return (
    <>
      <input value={search} onChange={(e) => setSearch(e.target.value)} placeholder="Search" />
      <ul>
        {data.items.map((u) => (
          <li key={u.id}>
            {u.fullName} ({u.role}) joined {u.createdAt.toLocaleDateString()}
          </li>
        ))}
      </ul>
      <button disabled={page === 1} onClick={() => setPage((p) => p - 1)}>Prev</button>
      <button disabled={page * 20 >= data.total} onClick={() => setPage((p) => p + 1)}>Next</button>
      {isFetching && <small>Updating...</small>}
    </>
  );
}
```

### 12.5 Request/response life cycle

1. **UI** event: user submits the form with `NewUser` values.
2. **Hook** (`useCreateUser`) starts the mutation and tracks `isPending`.
3. **Repository** maps `NewUser` to `CreateUserRequestDto` and builds URL, params, body.
4. **HTTP client** adds the token (request interceptor) and sends it.
5. **Backend** responds with JSON `ApiEnvelope<UserDto>`.
6. **HTTP client** passes success through, or turns failures into `AppError` (response interceptor).
7. **Repository** unwraps the envelope and maps `UserDto` to `User`.
8. **Hook** updates cache, invalidates lists, exposes `data`, `error`, `isPending`.
9. **UI** re-renders from the domain model and shows success or the error message.

### 12.6 Validating unknown data at the boundary (optional but valuable)

TypeScript types disappear at runtime. If the backend sends unexpected data, the app can crash later. Validate **once**, in the data layer:

```ts
import { z } from "zod";
const UserDtoSchema = z.object({
  id: z.number(), first_name: z.string(), last_name: z.string(),
  email: z.string().email(), role: z.enum(["ADMIN", "USER"]),
  is_active: z.union([z.literal(0), z.literal(1)]),
  created_at: z.string(), avatar_url: z.string().nullable(),
});
const dto = UserDtoSchema.parse(res.data.data);   // throws if the shape is wrong
```

### 12.7 Where does each concern go?

| Concern | Layer / file |
|---|---|
| Base URL, timeout, token header | `shared/http/httpClient.ts` |
| Status code to error type | response interceptor, `AppError` |
| Backend field names, envelopes | `dto/` |
| App-friendly shapes and business rules | `models/` |
| Renaming, date parsing, null handling | `mappers/` |
| Endpoint paths, query building | `repository/` |
| Caching, retries, loading flags, invalidation | `hooks/` (TanStack Query) |
| Debounce, pagination state, form state | hooks / page |
| Rendering, text, styling | `components/`, `pages/` |
| Global toast for errors | a single `QueryClient` `onError` or an error boundary |

### 12.8 Benefits

- **Maintainable:** a backend change touches DTO + mapper only.
- **Testable:** mappers and domain rules are pure functions; UI tests mock the hook or repository, not HTTP.
- **Replaceable:** swap axios for fetch, or REST for GraphQL, by changing only the data/infra layers.
- **Consistent:** one error type, one date handling, one way to call APIs.
- **Team-friendly:** developers work on different layers or features without conflicts.

> For tiny apps this is overkill. Start simple; adopt the layers when the app and team grow.

---

## 13. Theme (Dark/Light)

Approach: a Context stores the theme name, CSS variables hold the colors, and an attribute on `<html>` switches the set.

```jsx
// theme/ThemeContext.jsx
const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState(() => localStorage.getItem("theme") || "light");

  useEffect(() => {
    document.documentElement.setAttribute("data-theme", theme);
    localStorage.setItem("theme", theme);
  }, [theme]);

  const value = useMemo(() => ({
    theme,
    toggle: () => setTheme((t) => (t === "light" ? "dark" : "light")),
  }), [theme]);

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}
export const useTheme = () => useContext(ThemeContext);
```

```css
:root               { --bg: #ffffff; --text: #111111; --primary: #2563eb; }
[data-theme="dark"] { --bg: #0f172a; --text: #f1f5f9; --primary: #60a5fa; }
body   { background: var(--bg); color: var(--text); }
button { background: var(--primary); color: #fff; }
```

```jsx
function ThemeToggle() {
  const { theme, toggle } = useTheme();
  return <button onClick={toggle}>{theme === "light" ? "Dark" : "Light"} mode</button>;
}
```

Styling options: CSS Modules, Tailwind CSS, styled-components/Emotion, component libraries with theming (MUI, Chakra, shadcn/ui).

---

## 14. Performance Optimization

**Rule: measure first** (React DevTools Profiler, Lighthouse), then optimize.

| Technique | What it does | When |
|---|---|---|
| `React.memo` | Skips child re-render if props are shallow-equal | Expensive children that re-render with unchanged props |
| `useMemo` | Caches a computed value or stable object | Heavy calculations; stable reference for memoized children/effects |
| `useCallback` | Stable function reference | Callbacks passed to memoized children |
| Stable unique `key` | Correct, cheap list updates | Always |
| List virtualization (`@tanstack/react-virtual`, `react-window`) | Renders only visible rows | Hundreds to thousands of rows |
| Code splitting / `lazy` | Smaller initial bundle | Route-level pages, heavy libraries |
| Debounce / throttle | Fewer events and API calls | Search box, scroll, resize |
| `useTransition` / `useDeferredValue` | Keeps input responsive during heavy renders | Filtering large lists, tabs |
| Colocate state | Keep state in the lowest component that needs it | Prevents re-rendering big trees |
| Split contexts, memoize provider value | Fewer consumer re-renders | Any context |
| Move `children` composition | Passing JSX as `children` avoids re-rendering it when the wrapper state changes | Wrapper with fast-changing state |
| Image optimization | `loading="lazy"`, WebP, correct size | Media-heavy pages |
| Avoid inline objects/functions to memoized children | Prevents breaking memo | With `React.memo` |

```jsx
// State colocation: typing here no longer re-renders <ExpensiveTree />
function Page() {
  return (<><SearchBox /><ExpensiveTree /></>);
}
function SearchBox() {
  const [text, setText] = useState("");       // state lives only where needed
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
```

---

## 15. Lazy Loading and Code Splitting

**Definition:** **Code splitting** breaks the bundle into chunks; **lazy loading** downloads a chunk only when needed.

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./pages/Dashboard"));   // separate chunk

<Suspense fallback={<p>Loading...</p>}>
  <Routes>
    <Route path="/dashboard" element={<Dashboard />} />
  </Routes>
</Suspense>
```

- **Suspense** shows its fallback while a descendant using a Suspense-enabled source is not ready. `React.lazy` is supported directly; data suspension depends on the framework or data library. A fetch started in a normal `useEffect` does **not** suspend automatically.
- Put boundaries at useful UX units (often route or major panel boundaries). Nested boundaries can let independent page regions reveal separately instead of replacing the entire screen with one spinner.
- **Error Boundary** handles rendering errors; Suspense handles the waiting state. They solve different problems, so use both around lazy-loaded routes/components and provide a retry or recovery path where appropriate.

```jsx
import { ErrorBoundary } from "react-error-boundary";
<ErrorBoundary
  fallbackRender={() => (
    <div role="alert">
      <p>Could not load this section. Please try again later.</p>
    </div>
  )}
>
  <Suspense fallback={<p>Loading dashboard...</p>}>
    <Dashboard />
  </Suspense>
</ErrorBoundary>
```

Lazy loading also applies to images (`loading="lazy"`), and data (pagination, infinite scroll). Do not lazy-load every tiny component: extra chunks and loading transitions can make navigation worse. Measure bundle size and user experience, and prioritize route-level or large/rarely used features. A failed dynamic import may need a page reload or explicit cache-busting recovery depending on deployment and stale CDN assets.

---

## 16. Rendering Strategies: CSR, SSR, SSG

| | **CSR** Client-Side Rendering | **SSR** Server-Side Rendering | **SSG** Static Site Generation |
|---|---|---|---|
| Who builds the HTML | Browser, after downloading JS | Server, on each request | Build step, once |
| First load | Slower (empty page until JS runs) | Fast (HTML arrives ready) | Fastest (served from CDN) |
| Navigation afterward | Fast | Depends | Fast |
| SEO | Weaker | Strong | Strong |
| Server load | Low | High | Very low |
| Best for | Dashboards, admin apps | Dynamic public pages | Blogs, docs, marketing |
| Tools | Vite + React | Next.js, Remix | Next.js, Astro |

**Hydration:** after server HTML is shown, React attaches event handlers in the browser so the page becomes interactive.
**React Server Components (RSC):** components that run only on the server (zero JS sent to the client), used in Next.js App Router.

---

## 17. Large-Scale App Architecture and Folder Structure

### Principles
1. **Feature-based modules:** group by feature (auth, users, orders), not by file type.
2. **Layers with one-way dependencies:** UI, hooks, domain, data, infrastructure (section 12).
3. **Server state is not client state:** server data in TanStack Query; only true UI/client state in Context/Redux/Zustand.
4. **Public API per feature:** each feature exposes what others may use through `index.ts`; no deep imports into another feature.
5. **Shared design system:** reusable `Button`, `Input`, `Modal`, `Table` in `shared/`.
6. **TypeScript** for contracts between layers.
7. **Config in environment variables** (`.env`), never hardcoded.
8. **Automation:** ESLint, Prettier, Husky pre-commit, CI running tests and build.

### Folder structure

```
my-app/
├── public/
├── src/
│   ├── app/                         # app-wide setup
│   │   ├── App.tsx
│   │   ├── routes.tsx
│   │   ├── providers.tsx            # Router, Theme, Auth, QueryClient providers
│   │   └── store.ts                 # redux store (if used)
│   │
│   ├── features/                    # one folder per business feature
│   │   └── users/
│   │       ├── components/          # UserCard, UserForm (UI)
│   │       ├── pages/               # UserListPage, UserDetailPage
│   │       ├── hooks/               # useUsers, useCreateUser (application layer)
│   │       ├── models/              # User, NewUser (domain)
│   │       ├── dto/                 # UserDto, CreateUserRequestDto (backend shapes)
│   │       ├── mappers/             # user.mapper.ts (DTO <-> domain)
│   │       ├── repository/          # user.repository.ts (requests)
│   │       ├── __tests__/
│   │       └── index.ts             # public exports of the feature
│   │   ├── auth/
│   │   └── orders/
│   │
│   ├── shared/                      # used by many features
│   │   ├── components/              # Button, Input, Modal, Spinner, ErrorMessage
│   │   ├── hooks/                   # useDebounce, useLocalStorage
│   │   ├── http/                    # httpClient.ts, appError.ts, tokenStorage.ts
│   │   ├── utils/                   # formatDate, formatMoney
│   │   └── constants/
│   │
│   ├── layouts/                     # MainLayout, AuthLayout
│   ├── theme/                       # ThemeContext, theme.css
│   ├── i18n/                        # translations
│   ├── assets/                      # images, fonts
│   ├── main.tsx
│   └── index.css
│
├── .env                             # VITE_API_URL=https://api.example.com
├── eslint.config.js
├── .prettierrc
├── vite.config.ts
├── tsconfig.json
└── package.json
```

Import alias (cleaner imports) in `vite.config.ts` and `tsconfig.json`:

```ts
resolve: { alias: { "@": path.resolve(__dirname, "./src") } }
// import { Button } from "@/shared/components/Button";
```

### Scaling further
- **Monorepo** (Turborepo, Nx) for several apps and shared packages.
- **Micro-frontends** (Module Federation) when separate teams deploy separate parts.
- **Storybook** to build and document UI components in isolation.
- **Feature flags** for safe rollouts.
- **Observability:** Sentry for errors, web-vitals and analytics for performance.
- **Auth:** prefer `httpOnly` cookies or in-memory access tokens over `localStorage` (XSS risk); refresh token flow handled in the HTTP interceptor.

---

## 18. Outside Topics (Ecosystem)

| Area | Tools |
|---|---|
| Build tools | **Vite** (recommended), Webpack, Parcel |
| React frameworks | **Next.js**, Remix, Gatsby; **React Native / Expo** for mobile |
| Language | **TypeScript** |
| Routing | React Router, TanStack Router |
| Server state | TanStack Query, SWR, RTK Query |
| Client state | Redux Toolkit, Zustand, Jotai, Recoil |
| Forms and validation | React Hook Form, Formik, Zod, Yup |
| Styling | Tailwind, CSS Modules, styled-components, Emotion |
| UI libraries | MUI, Chakra UI, Ant Design, shadcn/ui |
| Animation | Framer Motion, React Spring |
| Testing | Vitest/Jest, React Testing Library, MSW (mock API), Cypress/Playwright (E2E) |
| Docs / UI dev | Storybook |
| Code quality | ESLint, Prettier, Husky, lint-staged |
| i18n | react-i18next |
| Charts, tables | Recharts, Chart.js, TanStack Table, AG Grid |
| Dates | date-fns, dayjs |
| Auth providers | Auth0, Firebase Auth, Clerk, NextAuth |
| Browser storage | `localStorage` (persistent), `sessionStorage` (per tab), cookies (sent to server), IndexedDB (large data) |
| Networking | REST, GraphQL (Apollo), WebSocket, Server-Sent Events, CORS, JWT |
| Deployment | Vercel, Netlify, AWS S3 + CloudFront, Docker + Nginx |

**Web storage basics**

```js
localStorage.setItem("token", "abc");
const token = localStorage.getItem("token");
localStorage.removeItem("token");
// Values are strings: use JSON.stringify / JSON.parse for objects.
```

This snippet demonstrates the Web Storage API only. Avoid storing production session secrets this way; see [Authentication: JWT storage, session restoration, and logout](#authentication-jwt-storage-session-restoration-and-logout) for the security trade-offs.

**Testing the layers**

```ts
// Mapper test: pure, no React, no HTTP
test("maps UserDto to User", () => {
  const user = userMapper.toDomain({ id: 1, first_name: "Ava", last_name: "Roy", email: "A@x.com",
    role: "ADMIN", is_active: 1, created_at: "2025-01-01T00:00:00Z", avatar_url: null });
  expect(user.fullName).toBe("Ava Roy");
  expect(user.role).toBe("admin");
});
```

```jsx
// Component test with React Testing Library
render(<Counter />);
fireEvent.click(screen.getByRole("button"));
expect(screen.getByRole("button")).toHaveTextContent("1");
```

---

## 19. Best Practices Checklist

- [ ] Function components and hooks only
- [ ] Small, single-purpose components
- [ ] Stable, unique `key` in lists
- [ ] Never mutate state or props
- [ ] Complete dependency arrays; clean up effects (timers, listeners, requests)
- [ ] Do not store derived data in state; compute it during render
- [ ] Do not use effects for things event handlers can do
- [ ] Handle loading, error, and empty states for every request
- [ ] UI never calls HTTP directly; go through hooks and repositories
- [ ] Map DTOs to domain models in one place (mappers)
- [ ] One HTTP client and one `AppError` type
- [ ] Server data in TanStack Query, not in Redux/Context
- [ ] Treat client-side route guards as UX; enforce authentication and authorization on the server
- [ ] Choose token/session storage with an explicit XSS/CSRF threat model; clear private caches on logout
- [ ] Memoize only after measuring
- [ ] Split contexts; memoize provider values
- [ ] Lazy load routes; add error boundaries
- [ ] Environment variables for config; no secrets in frontend code
- [ ] Accessible markup (semantic tags, labels, alt text, keyboard support)
- [ ] Tests for mappers, critical hooks, and key user flows

---

## Learning Path

1. **Beginner:** JSX, components, props, state, events, lists, forms
2. **Intermediate:** `useEffect` and dependency arrays, `useRef`, Context + Provider, routing, API calls, custom hooks
3. **Advanced:** memoization internals, concurrent hooks (`useTransition`, `useDeferredValue`), TanStack Query, TypeScript, testing
4. **Expert:** layered architecture (DTO, domain, mapper, repository), SSR/Next.js, monorepo, micro-frontends, observability

---

## 20. Senior-Level Interview Discussion

At 10+ years, interviewers usually look for **trade-offs, failure modes, and team-scale decisions**, not just API definitions. Structure an answer as: constraints → options → trade-offs → decision → how you would measure or test it.

| Interview prompt | Strong answer should cover |
|---|---|
| How would you design state for a large application? | Separate local UI state, URL state, server/cache state, and cross-feature client state. Choose tools accordingly; explain cache invalidation and ownership rather than putting everything in Redux or Context. |
| How do you secure authentication in a React app? | Browser storage threat model, XSS and CSRF, cookie/session or BFF options, refresh rotation, server-side authorization, logout/revocation, and cross-tab behavior. |
| How do you diagnose a slow React page? | Reproduce and profile first; distinguish expensive rendering from network or layout work; inspect component commits and bundle size; optimize the measured bottleneck (state placement, memoization, virtualization, splitting). |
| When would you use Suspense? | Explain what actually suspends in the chosen stack, boundary placement, loading UX, error-boundary pairing, and why an ordinary effect-based fetch does not suspend. |
| How do you prevent stale or duplicate requests? | Query cache keys and invalidation, `AbortSignal`/cancellation, race handling, deduplication, optimistic updates with rollback, and clear ownership of retries. |
| How do you make a component API reusable at scale? | Composition and controlled/uncontrolled modes, accessibility and keyboard behavior, stable contracts, sensible defaults, styling/theming seams, and tests for public behavior. Avoid over-generalized abstractions. |
| What changes when rendering with SSR or React Server Components? | Server/client boundaries, hydration and mismatch risks, serializable props, browser-only APIs, caching, data exposure, and the effect on bundle size and interactivity. |
| How would you test a critical user flow? | Unit-test pure domain/mapping logic, integration-test user-visible behavior with React Testing Library and network mocks, and use a small number of end-to-end tests for high-value flows. Include accessibility and failure paths. |
| How do you evolve a large frontend safely? | Feature ownership and boundaries, incremental migration, shared design-system/API contracts, observability, performance budgets, CI checks, and rollout/rollback strategy. |

**Senior answer checklist:** state assumptions; distinguish frontend UX from backend guarantees; discuss at least one failure mode; explain why an alternative was rejected; describe how you would verify the outcome.

---

## 21. React-Specific Interview Question Bank

These are common React-focused prompts, not guaranteed questions. Practice explaining the reasoning and trade-offs, then support the answer with a small example.

| Prompt | Key points a strong answer should include |
|---|---|
| What causes a component to re-render? | Its state, consumed context, or parent rendering; `memo` can skip some parent-driven renders when props compare equal, but does not block the component's own state or context updates. A render does not necessarily mean React changed the DOM. |
| What are render and commit? | Render calculates the next UI and should stay pure; commit applies changes to the host environment. Effects run after commit, while layout effects run before paint. Rendering may be repeated or abandoned. |
| How does reconciliation use keys? | Keys identify siblings across renders. Stable keys preserve the right component identity/state; changing a key intentionally resets identity. Index keys are unsafe when a list can reorder, insert, or delete items. |
| Why use a functional state updater? | State values belong to a particular render; queued updates may be batched. `setCount(c => c + 1)` composes updates against the latest queued state and avoids stale captured values. |
| What does Strict Mode do? | Development-only checks can re-run render logic and perform an extra effect setup/cleanup cycle to expose impurity and missing cleanup. Code should be correct under repeated setup; do not use a `didRun` ref to hide the issue. |
| When should logic go in an event handler versus an effect? | Event handlers represent a specific interaction; effects synchronize with external systems after rendering. Derived values and event-specific work usually do not need an effect. |
| How do effect dependencies and cleanup work? | Include every reactive value used by the effect. Cleanup runs before a changed effect is set up again and on unmount. Use cancellation/ignore patterns to prevent stale asynchronous results from winning races. |
| `useEffect` vs `useLayoutEffect`? | Both synchronize after commit; layout effect runs before paint and can block it, so reserve it for layout measurement or avoiding visible flicker. Prefer `useEffect` otherwise; account for SSR. |
| When are `memo`, `useMemo`, and `useCallback` useful? | They are performance tools, not correctness tools. Profile first, understand shallow/reference equality and cache invalidation, and avoid adding them when work is cheap or dependencies make them ineffective. |
| Why might Context cause broad renders? | Consumers update when the provider value changes by identity. Split contexts by concern or use selector-capable state tools for high-frequency, large state; memoizing the provider object only addresses needless identity changes. |
| How do transitions differ from debouncing? | A transition marks React rendering as non-urgent and interruptible; it does not rate-limit a network request. Debouncing delays work by time and can reduce request volume. |
| When does Suspense show its fallback? | Only when a descendant uses a Suspense-enabled source (including `lazy`). A regular fetch in an effect does not suspend. Pair loading boundaries with error boundaries and choose a boundary size that fits the UX. |
| What errors do Error Boundaries catch? | Rendering errors in descendant trees, not ordinary event-handler errors or arbitrary asynchronous callbacks. Provide a recovery path and report errors; handle async failures in the relevant promise/query state. |
| How do SSR and hydration affect React code? | Initial client output must match server HTML. Avoid render-time dependence on `window`, random values, or differing time/locale data; use the framework's client-only mechanisms for browser-only work. |
| What is the React Server Component boundary? | Server Components run on the server and can access server-only data; Client Components are needed for state, effects, and browser interaction. Keep secrets server-side and pass only safe serializable data across the boundary. |
| When is `useSyncExternalStore` appropriate? | When React must subscribe consistently to a store or external mutable source. The subscription needs cleanup and the snapshot must be stable when unchanged; SSR needs a compatible server snapshot. |
| How do you handle server data versus UI state? | Server data needs caching, deduplication, invalidation, retries, and stale/fresh semantics; use a query/cache layer. Keep transient UI state local or in the URL when it should be shareable/bookmarkable. |
| How do you design a reusable form or input? | Specify controlled and uncontrolled modes, validation/error contracts, labels and accessible descriptions, keyboard behavior, focus handling, and how the component composes with native form semantics. |

### React coding-round practice

Practice implementing the behavior, not just the happy-path markup:

- **Autocomplete/search:** controlled input, debounce, loading/error/empty states, request cancellation or stale-result protection, keyboard navigation, and accessible suggestions.
- **Modal/dialog:** portal, Escape and backdrop behavior, focus placement/restoration, keyboard focus containment, and cleanup when closed.
- **Tabs or accordion:** clear controlled/uncontrolled API, correct keyboard interactions, semantic roles, and stable identity.
- **Paginated or infinite list:** URL/cache state, duplicate-request prevention, cancellation, loading more versus initial loading, and empty/error/retry states.
- **Multi-step form:** validation, preserving or intentionally discarding step state, back/forward behavior, submission pending/error/success states, and preventing duplicate submits.

In a senior interview, clarify requirements first, describe state ownership and edge cases, implement the smallest coherent API, then test interactions and accessibility. Explain what you would change for production scale (virtualization, caching, telemetry, and error recovery) without prematurely building it into a small exercise.
