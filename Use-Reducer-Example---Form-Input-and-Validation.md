[example in code]()

### With useState()

Supposed we have a form control that is an input field that accepts text. Our user interacts with the input field to enter their email address. A simple validation that we can perform is to check if the entered email address includes an `@`. Managing this state via useState can look like the following:

```js
  const [enteredEmail, setEnteredEmail] = useState("");
 
  ...

    // handler for listening to keypress event
    const emailChangeHandler = (event) => {
       setEnteredEmail(event.target.value);
    };

    // handler that triggers for onBlur event (User deselects text input)
    const validateEmailHandler = () => {
       setEmailIsValid(setEmailIsValid.includes("@"));
    };
```

**Problem** ```js setEmailIsValid()``` relies on the most current state of ```js enteredEmail```. In some rare cases it is possible that stale state is passed to our state updating method, ```js setEmailIsValid()```. This problem is further exacerbated if one piece of state relies on 2 or more other different component states.

### Solution: useReducer()

With ```js useReducer()``` our reducer will guarantee that we are referencing the latest values of state when an action is dispatched.

1. **useReducer()**

```js
  const [emailState, dispatchEmail] = useReducer(emailReducer, {
    value: "",
    isValid: null,
  });
```

2. **Set up reducer function**
```js
function emailReducer(state, action) {
  switch (action.type) {
    case "USER_EMAIL_INPUT":
      return { value: action.payload, isValid: action.payload.includes("@") };
    case "INPUT_BLUR":
      // NOTE: state.value is guaranteed to be fresh
      return { ...state, isValid: state.value.includes("@") };
    default:
      return { value: "", isValid: false };
  }
}
```

3. **Dispatching Actions**
```js
  const emailChangeHandler = (event) => {
    dispatchEmail({ type: "USER_EMAIL_INPUT", payload: event.target.value });
  };

  const validateEmailHandler = () => {
    // here we don't care about a payload, we want to check validity of most recent email value
    dispatchEmail({ type: "INPUT_BLUR" });
  };
```