[Under construction]

_The content is for v0.1.0_

So, I'm using React and I need some sort of state management (for the sake of practice, I guess). Here's what this app should be able to do at this stage and its state management requirements:

### Major components in the game:
- **a Canvas**: the graphic presentation for the game data. In theory, it just takes whatever in the state, and render the graph, at its own pace.
- **a CanvasOperationCapture... thing** (it doesn't exist yet :see_no_evil:): for handling mouse events on the Canvas.
- **a Map**: the map which marks the status of different objects visible in the game (ants, food, etc)
- **a Lab**: the controller for setting up Simulator options and starts the game.
- **a Reporter**: Display game output, mostly generated from the Simulator, and some info in text format.
- **a Simulator**: it's not a UI component, but the workflow for updating the ants and the map. It will frequently update the map state. (What will happen if we run 10000 iterations with 1000 ants?)
- **a Wiki**: a displaying component for how-to-plays and game facts.

In general, v0.1.0 is a very simple single page app :smiley:. No data communication to back-end or outside. It has several components, and they do share some common state. For example, the variables in the Simulator can be setup in the Lab. The state for the ants' location is used in both Canvas and Simulator. But nothing too crazy yet. Of course, some states are for a single components only, such as flags for displaying certain types of messages in the Reporter. We also see the potential scenario where the state might be updated by 2 synchronous operations. Say CanvasOperationCapture will spawn an ant when you click on the area and immediately add it into the simulation procedure. I'm curious to see if I need to do something special for that.

So here is what we have implemented for v0.1.0:

### React Context for sharing state and dispatch
"Context is designed to share data that can be considered “global” for a tree of React components." Context provides accessibility to its stored data by wrapping a child component (usually towards the top level of the app component, if it's a simple enough app) using a `<Context.Provider>`. Then any child / grand-child / grand-grand-...-grand-child component inside that wrap can use the context data by `useContext(someContext)`.
So we decided to use this Context thing to store the state and make it accessible everywhere in the app, and to store the dispatch so that the state can be updated from any component. To do so:

1) First we need 2 contexts for app's state and dispatch. We `createContext` to create a context with a type and a initial value.
- For state:
```
export const AppStateContext = createContext<AppState | undefined>(
  initialAppState
);
```
- For dispatch(❔ actually,can someone explain to me why we need a global dispatch context... or I'll come back and check if I understand this later...):
```
export const AppDispatchContext = React.createContext<AppDispatch | undefined>(
  undefined
);
```


2) Then we write a custom Hook. Other components will use this hook to access the context data (What is a "custom Hook"? ... "A custom Hook is a JavaScript function whose name starts with "use" and that may call other Hooks." ... What is a Hook?... read the later section)
- For state:
```
export const useAppState = () => {
  const context = useContext(AppStateContext);
  if (context === undefined) {
    throw new Error("useAppState must be used within a AppStateProvider");
  }
  return context;
};
```
Now in any component we can do something like `const { lab } = useAppState();` to get the `lab` state inside that context.

- For dispatch
```
export function useAppDispatch(): AppDispatch {
  const context = useContext(AppDispatchContext);
  if (context === undefined) {
    throw new Error("useAppDispatch must be used within a AppDispatchProvider");
  }
  return context;
}
```


3) Then ...........TBC................
```
const AppProviders: React.ComponentType = ({ children }) => {

  const [state, dispatch] = useReducer(appReducer, initialAppState);

  return (
    <AppStateContext.Provider value={state}>
      <AppDispatchContext.Provider value={dispatch}>
        {children}
      </AppDispatchContext.Provider>
    </AppStateContext.Provider>
  );
};

export default AppProviders;
```

[code here tbc]

### React Hooks for subscribing and updating the state
[code here tbc]

### [TBC] for better state/action/reducer code maintenance




***
https://medium.com/javascript-scene/do-react-hooks-replace-redux-210bab340672