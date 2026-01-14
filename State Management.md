# State Management

## 1. Fundamentals

### 1.1 State Management Definition

> Deciding **when** to craete pieces of state, what **types** of state are necessary, **where** to place each piece of state, and how data **flows** through the app.

#### 1.1.1 Types of State

> **We should always start with local state.**

##### Local State

- State needed **only by one or few components**.
- State that is defined in a component and **only that componen and child components** have access to it (by passing via props).

##### Gloabl State

- State that **many components** might need.
- **Shared** state that is accessible to **every component** in the entire application.

#### 1.1.2 When and Where?

##### When?

Decision tree for deciding when to create a state in the component.

> **Need to store data?** -> Will data change at some point?

```JS
Will data change at some point? {

    Can be computed from existing state/props? {

        Derive State (Computed)

    } else {

        Should it re-render component? {

            Place a new piece of state in component

        } else {

            Ref (useRef, more on this later)

        }
    }

} else {

    Use Regular const variable
}
```

##### Where?

Process for deciding between a local state vs a global state.

```JS
Only used by this component? {
    Leave in component
} else {
    Also used by a child component? {
        Pass to child via props.
    } else {
        Used by one or a few sibling components? {
            Lift state up to first common parent.
        } else {
            Probably Global State
        }
    }
}
```

> Important React Concept: **Lifting state up**.
