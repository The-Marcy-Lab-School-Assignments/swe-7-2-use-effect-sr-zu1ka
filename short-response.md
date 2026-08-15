# Short Response: useEffect, Fetching, and the Vite Proxy

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — useEffect and the Dependency Array

Explain what `useEffect` does and the role of the dependency array. In your answer, describe the difference in behavior between these three calls:

```js
useEffect(sideEffect);
useEffect(sideEffect, []);
useEffect(sideEffect, [currentUser]);
```

**Your answer:**

useEffect lets a React component run side-effect code, such as fetching data or updating something outside the component, after rendering. useEffect(sideEffect) runs the side effect after every render. useEffect(sideEffect, []) runs it only once after the component first renders because the dependency array is empty. useEffect(sideEffect, [currentUser]) runs the side effect after the first render and whenever currentUser changes.

---

## Question 2 — Why Not `async` Directly?

The code below throws an error. Explain why and what the correct workaround is?

```jsx
// This throws an error — why?
const loadData = async () => {
  const { data } = await loadData();
  setData(data);
};

useEffect(loadData, []);
```

**Your answer:**

## You should not pass an async function directly to useEffect because an async function always returns a Promise, while useEffect expects the function to return either nothing or a cleanup function. The workaround is to create an inner async function inside the useEffect and call it. This allows you to use await without making the effect function itself asynchronous. For example, useEffect(() => { const loadData = async () => { /_ fetch data _/ }; loadData(); }, []);

## Question 3 — Refetch After Write

Describe the **refetch-after-write** pattern. Why do we re-fetch the full list from the server after a POST, PATCH, or DELETE, rather than just updating the state array directly in the frontend?

**Your answer:**

The refetch-after-write pattern means that after creating, updating, or deleting data on the server, the frontend requests the updated full list from the server. This helps keep the frontend state synchronized with the server, which is the source of truth for the data. If we only update the state array directly, the frontend could become inconsistent with the server because the server may modify, validate, or reject the data. Refetching also ensures that the frontend displays the most current data after a POST, PATCH, or DELETE.

---

## Question 4 — Same-Origin vs. Cross-Origin and the Vite Proxy

In development, the React app runs on `http://localhost:5173` and the Express server runs on `http://localhost:8080`.

(a) If you write `fetch('/api/entries')` in your React code, what origin does the request go to (without a proxy)?

fetch('/api/entries') sends the request to the React app’s origin, http://localhost:5173/api/entries, because relative URLs use the current origin.

(b) What does the Vite proxy do, and how does it solve that problem?

The Vite proxy forwards requests starting with /api from port 5173 to the Express server on port 8080, so the React app can communicate with the backend without running into the browser’s cross-origin restrictions.

(c) Why don't we need the proxy in production?

We usually do not need the Vite proxy in production because the frontend and backend can be deployed under the same origin, or the production server can be configured to route /api requests directly to the backend.

**Your answer:**

---

## Question 5 — Bug Fix

The component below is supposed to fetch a list of posts when the user types a search query and hits Search. But it has a bug: every time any state in `App` updates (for any reason), the fetch fires again — even when the search query hasn't changed.

Identify the bug and explain why the original code causes this behavior. Then explain how you would fix it.

```jsx
const App = () => {
  const [query, setQuery] = useState("");
  const [posts, setPosts] = useState([]);
  const [count, setCount] = useState(0);

  // Bug is here
  useEffect(() => {
    const load = async () => {
      if (!query) return;
      const { data } = await searchPosts(query);
      setPosts(data);
    };
    load();
  });

  return (
    <>
      <button onClick={() => setCount((c) => c + 1)}>
        Clicked {count} times
      </button>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <button onClick={() => {}}>Search</button>
      <PostList posts={posts} />
    </>
  );
};
```

**Your answer:**

The bug is that the useEffect has no dependency array, so it runs after every render of the App component. When count changes, the component re-renders, causing the effect to run again and fetch the posts even though query did not change. The fix is to add query to the dependency array, like useEffect(() => { ... }, [query]), so the effect only runs when the query changes. If the goal is specifically to fetch only when the user clicks the Search button, the search action should instead trigger the fetch directly or use separate state for the submitted query.

---
