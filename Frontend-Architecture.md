Basic representation of the components involved on the APP

```mermaid
graph 
subgraph "Context Diagram" 
    User(User) -- Interacts --> App[React/Redux/Router App]
    App -- Fetches Data --> API[API Services]
end
subgraph "Container Diagram" 
    Browser[Internet Browser]
    App -- Runs In --> Browser
    React -- Part of --> App
    Redux -- Part of --> App
    Router -- Part of --> App
    API -- Interacts With --> App
end
subgraph "Component Diagram"
    UserInterface[UI Components #React#]
    Actions[Actions #Redux#]
    Reducers[Reducers #Redux#]
    Store[Store #Redux#]
    Middleware[Middleware/Thunks #Redux#]
    Routes[Route Configuration #Router#]
    UserInterface -- Dispatch --> Actions
    Actions -- Processed By --> Reducers
    Reducers -- Update --> Store
    Store -- Triggers UI Render --> UserInterface
    Middleware -- Handles Async Actions --> Actions
    UserInterface -- Matches --> Routes
end
subgraph "Code Diagram"
    SpecificComponent[Specific React Component]
    SpecificAction[Specific Action #Redux#]
    SpecificReducer[Specific Reducer #Redux#]
    SpecificRoute[Specific Route #Router#]
    SpecificComponent -- Dispatches --> SpecificAction
    SpecificAction -- Processed By --> SpecificReducer
    SpecificReducer -- Updates --> Store
    SpecificComponent -- Matches --> SpecificRoute
end
```