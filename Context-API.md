![useContext Example](https://github.com/tomzacchia/react-complete-guide-maxedapps/blob/staging/images/useContext%20Example.png)

**Problem** State or state handlers of a child component is needed in another component that does not share the same component tree, i.e `<Cart />` needs access to products in order to display a quantity count or to calculate the total cost in the cart. Rather than `prop drilling` a handler or state from the root of our application down to where it is needed in a component we can make use of contexts. This is particularly useful when we notice that we have components that only make use of props by passing them into children components.

### 1. React.createContext

```js const MyContext = React.createContext(defaultValue);```

Returns an instance of a Context object. When our subscribes to this Context object it will get current context value from the closest matching `Provider` above it in the tree.

**Note** defaultValue is optional due to the fact that it is only used if a component has no matching `Provider` in tree. This can be useful for testing `Components` in isolation without any wrapping. However even if we have to write a bit more code we would have more confidence by explicitly defining the `Provider` of the context. Additionally passing `defaultValue` into `React.createContext` is useful for destructuring. [see Stackoverflow article](https://stackoverflow.com/questions/49949099/react-createcontext-point-of-defaultvalue)

```js 
const { count } = React.useContext(CountStateContext)
```

### 2. Context.Provider

```js 
<MyContext.Provider value={/* some value */}>
```

The `Context` object comes with a `Provider` component that allows consuming components to subscribe to context changes. We use the `value` prop, which will be passed to consuming components.

**NOTE** Whenever `Provider`'s value prop changes all consumers will re-render. React compares references of objects to determine when to re-render as such it is possible to trigger unnecessary renders in consumers.

```js 
<MyContext.Provider value={{something: 'something'}}>
```

Consumers will re-render every time the `Provider` re-renders because ```js{something: 'something'} === {something: 'something'}``` equates to ```jsfalse```. [Medium article](https://medium.com/@jvcjunior/reference-identity-in-javascript-react-performance-12a8354addad).

### 3. `useContext` hook

```js
   import { useContext } from 'react';
   function MyComponent() {
     const value = useContext(Context);
     return <span>{value}</span>;
   }
```

The hook returns the value of the `Context` object passed in as an argument.


### [Example in code](https://github.com/tomzacchia/react-complete-guide-maxedapps/commit/e26102e3569d96a3b270d9809c6149a73e71ec32)
### [Consuming via useContext hook](https://github.com/tomzacchia/react-complete-guide-maxedapps/commit/1317c01cd9d489a797e63ecfaa62813950884d11)





