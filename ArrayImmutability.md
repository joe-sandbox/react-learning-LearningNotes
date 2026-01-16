# Why React needs a new Array?

Example:

```JSX
  function handleAddItem(item) {
    setItems((items) => [...items, item]);
  }
```

# Short answer

> Immutability is required for correctness, and
> the cost is usually negligible compared to the benefits.
>
> React does **not** copy the objects inside the array - only the array structure.

# Mental model to remember (very important)

> State updates create new references, not new data

# Why Does React need a new Array?

React uses referential equality (===) to detect changes.

```JS
oldArray === newArray // false → change detected
```

If you mutated the array:

```JS
items.push(item);
setItems(items);
```

Then

```JS
oldArray === newArray // true 😬
```

React thinks **nothing changed** → UI may not update.

# Why immutability matters more than performance

New reference = update
Same reference = skip

## 1️⃣ Change detection

React does shallow comparisons, not deep ones.

```JS
Object.is(prevState, nextState)
```

New reference = update
Same reference = skip

## 2️⃣ Predictability

Immutable updates guarantee:

- No accidental shared mutations
- No weird bugs across renders
- Time-travel debugging works

## 3️⃣ Concurrent rendering safety

Modern React can:

- Pause renders
- Restart renders
- Render the same state multiple times

Mutating shared state breaks these guarantees.

# Is this actually slow?

In practice: **almost never**.

Why?

- Copying an array of 100–10,000 references is extremely fast
- Rendering the DOM is orders of magnitude slower
- Network, layout, and painting dominate performance

If this were slow, React wouldn’t exist 😉

# When it can matter

There are cases where this becomes relevant:

❗ Very large datasets (100k+ items)

❗ Very frequent updates (animations, real-time feeds)

❗ Mobile / low-power devices

In those cases, solutions include:
• Normalizing data
• Pagination / windowing (e.g. react-window)
• Structural sharing libraries

### Source: ChatGPT
