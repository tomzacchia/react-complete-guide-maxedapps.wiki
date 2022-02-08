# Table of Contents

## React Basics and Working With Components
   * [Component composition for shared properties between non-related children](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/6e0e1fb6165cd902165fdc1f39927a35b76094d3/src/components/Card.js#L4)
   * [How JSX works in depth](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/6e0e1fb6165cd902165fdc1f39927a35b76094d3/src/App.js#L32)

## React State And Working With Events
   * [Adding event listeners](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/c074cf9a9989f67ce65f4eea8e948524b6a8ef55/src/components/Expenses/ExpenseItem.js#L22)
   * [How Component functions are executed](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/c074cf9a9989f67ce65f4eea8e948524b6a8ef55/src/components/Expenses/ExpenseItem.js#L6)
   * [Intro to useState and updating state](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/a05e603ead3c4da4a0012be1c94b98085db5c98d/src/components/Expenses/ExpenseItem.js#L7)
   * [UseState in Depth](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/f5b055207e9c318a63bf21ae8c53248065e97465/src/components/Expenses/ExpenseItem.js#L7)
   * [Handling multiple state](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/902f3b56bd9ee82a06daee0ece6edf173d52ef05/src/components/NewExpense/ExpenseForm.js#L12)
   * [Updating state that depends on previous state](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/daebaeb0314c342c6cff434bacb6a8d6f076d8d2/src/components/NewExpense/ExpenseForm.js#L14)
   * [Controlled Components: using value attribute](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/6d7fef537ab049bfd2ae3626f37495a13593c940/src/components/NewExpense/ExpenseForm.js#L35)

## Conditional Rendering
   * [Use of AND Operator - &&](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/fbb5b4ae25432d8a1cc767fa03c9d36445952215/src/components/Expenses/ExpenseItemsContainer.js#L28)

## Styling React Components
   * [How to use CSS Modules](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/dc5d333477bb739e5a9add117821b8ee5c378b5b/src/components/UI/Button/Button.js#L4)
   * [Using name import](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/bf632d153dd01d6f6d3666211058459a7cc60ba0/src/components/CourseGoals/CourseInput/CourseInput.js#L29)
   * [Using media queries with CSS Modules](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/bf632d153dd01d6f6d3666211058459a7cc60ba0/src/components/UI/Button/Button.module.css#L23)

## Fragments, Portals & `Refs`
   * [Using Fragments to avoid `div` hell](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/85b8f60dfdc7bdd88dd9afbe7381f04b54e2e731/src/components/Users/AddUser.js#L48)
   * [Portals](#portals)
   * [Refs](#refs)


## useEffect, Reducers and Context API
* [useEffect uncommon use case - form validation](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/9a513247eca0a349558d7555f8298036a186a6d2/src/components/Login/Login.js#L14)
* [useReducer in code](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/a49155d496be93b0e5516b5cb9b9c37391cdfbfe/src/components/Login/Login.js)
* [useReducer - Form Input Example](https://github.com/tomzacchia/react-complete-guide-maxedapps/wiki/useReducer-Example---Form-Input-and-Validation)

## React Optimizations
* [React Diffs Example](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/772e568785fc99010e0e55c03f67c2befb19b49a/src/App.js#L7)
* [React Diffs with Child Components](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/0ba556b9daa3e1a0ed9ae8394fe3568ef73ae8ef/src/App.js#L20)
* [React.memo()](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/8aa39013526ad4d4c5e922c4294566850590ae5f/src/components/Demo/demo.js#L8)
* [useCallback to prevent re-assigning functions on re-evaluation](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/dd7ddb2a83d1f788cf55a5d6ff1be9b2b32590ba/src/App.js#L9)
* [useCallback and function closures](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/2121e7f7c8000d5526cf69063f864073637932cd/src/App.js#L10)

## React and Making HTTP Requests
* [Important note on useEffect and functions that change state](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/d7212c2fe188807f94cc9a30411608b4deb5c48f/src/App.js#L44)

## Custom Hooks
* [Considerations For useCallback to Prevent Infinite Loops](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/689bb7767e1afc59d2d87dd5b6cd874bede1feb1/src/App.js#L12)


***

### Portals

1. Inside of `index.html` we specify containers for the components we want to portal
```html
    <div id="backdrop-root"></div>
    <div id="overlay-root"></div>
```

2. Use ```js ReactDOM.createPortal() ``` API to render children into an existing DOM node, i.e `<div id="backdrop-root"></div>`
```js
      {ReactDOM.createPortal(
        <Backdrop onConfirm={props.onConfirm} />, // 1st Arg: Component
        document.getElementById("backdrop-root") // 2nd Arg: existing DOM node
      )}
```

[Portals description](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/4f36d03c39135e67d444e2d653d42f200fb33df7/src/components/UI/ErrorModal.js#L32)


***

### Refs

1. ```js useRef()``` hook
```js
   const nameInputRef = useRef();
```

2. Accessing `Refs'` value during event handling
```js     
   const enteredName = nameInputRef.current.value;
```

3. Updating `Refs'` state. NOTE: should rarely be done except in some use cases
```js     
    nameInputRef.current.value = ""; 
```

[Refs Description](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/f1422411f0c1532ad13cb175625bca0c150e2a01/src/components/Users/AddUser.js#L11)

***

### useEffect

Data fetching, setting up a subscription and manually changing the DOM in React components are side effects. There are two kinds of side effects in React components: those that require cleanup, and those that do not. Our callback functions are executed after **initial mounting** and if values referenced in dependencies array change between component re-renders.

> `useEffect` behaves like `componentDidMount`, `componentDidUpdate` and `componentWillUnmount` combined

**Effects without Cleanup**

Network request and logging are common side effects that don't require cleanup. We run them and forget about them. 

```js
  useEffect(() => {
    document.title = `You clicked ${count} times`;
  });
``` 

`What does useEffect do?` We tell React that our component needs to do something after render. The function we pass in, anonymous in this case, will be referred to as our `effect`. By placing `useEffect` inside of our component we have access to the component's local memory via Javascript's closures.
 
**Effect with Cleanup**

If our effect returns a function, React will run it during clean up. This allows us to add and remove subscriptions in the same effect. 

**When does React clean up an effect?** React cleans up effects from the previous render before running the effects for the current render. This behaviour helps avoid bugs of referencing stale data. This behaviour is similar to `componentDidUpdate`. [reactjs documentation](https://reactjs.org/docs/hooks-effect.html#explanation-why-effects-run-on-each-update)

```js
  useEffect(() => {
    function handleStatusChange(status) {
      setIsOnline(status.isOnline);
    }
    ChatAPI.subscribeToFriendStatus(props.friend.id, handleStatusChange);
    // Specify how to clean up after this effect:
    return function cleanup() {
      ChatAPI.unsubscribeFromFriendStatus(props.friend.id, handleStatusChange);
    };
  });
```

**Tips**

1. Use multiple effects to separate concerns

2. React can *skip* executing an effect if certain values haven't changed between re-renders. Include all props and state that are used by the effect into the dependency array as to avoid referencing stale values. Empty arrays `[]` executes and cleans up once.
