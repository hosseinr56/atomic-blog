# React Performance Optimization Playground

A React project built to practice component optimization techniques and understand React rendering behavior.

## Topics Covered

* React.memo
* useMemo
* useCallback
* Context API
* useContext
* useEffect
* Derived State
* Component Composition
* Prop Drilling
* Render Optimization

## Project Sections

### 1. Component Composition

A slow component rendering thousands of elements is passed as `children` to another component.

Concepts practiced:

* Composition pattern
* Isolating state
* Preventing unnecessary re-renders

### 2. React.memo

Used to prevent unnecessary component re-renders when props have not changed.

Example:

```jsx
const Archive = memo(function Archive() {
  ...
});
```

### 3. useMemo

Used to memoize objects and keep stable references between renders.

Example:

```jsx
const archiveOption = useMemo(() => {
  return {
    show: false,
    title: `Post archive in addition to ${posts.length} main posts`,
  };
}, [posts.length]);
```

### 4. useCallback

Used to memoize functions and prevent creating new function references on every render.

Example:

```jsx
const handleAddPost = useCallback((post) => {
  setPosts((posts) => [post, ...posts]);
}, []);
```

### 5. Context API

Implemented to eliminate Prop Drilling and share state across components.

Concepts practiced:

* createContext
* Context Provider
* useContext
* Custom Hooks

Example:

```jsx
const PostContext = createContext();
```

### 6. Context Optimization

The Context value is memoized using `useMemo`.

```jsx
const value = useMemo(() => {
  return {
    posts,
    onAddPost,
    onClearPosts,
    searchQuery,
    setSearchQuery,
  };
}, [posts, searchQuery]);
```

This helps reduce unnecessary re-renders of Context consumers.

### 7. useEffect

Used for:

* DOM side effects
* Dark mode toggling
* Synchronizing UI with application state

Example:

```jsx
useEffect(() => {
  document.documentElement.classList.toggle("fake-dark-mode");
}, [isFakeDark]);
```

## What I Learned

* How React re-renders components
* When React.memo is useful
* Difference between useMemo and useCallback
* Stable references and optimization
* Context API and Prop Drilling
* Component Composition pattern
* Managing side effects with useEffect

## Getting Started

Install dependencies:

```bash
npm install
```

Run the application:

```bash
npm start
```

Open:

```text
http://localhost:3000
```

in your browser.

## Purpose

This project was created as a learning playground for React performance optimization and modern React patterns.
