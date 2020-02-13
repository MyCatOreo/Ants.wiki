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

So here is what I have implemented for v0.1.0:

### React Context for sharing state and dispatch
[code here tbc]

### React Hooks for subscribing and updating the state
[code here tbc]

### [TBC] for better state/action/reducer code maintenance


***
https://medium.com/javascript-scene/do-react-hooks-replace-redux-210bab340672