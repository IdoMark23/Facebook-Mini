# Facebook Mini

Facebook Mini is a collaborative C#/.NET course project focused on readability, maintainability, and scalability. The application uses Facebook profiles, feeds, and galleries as a setting for solving common engineering problems, including dependencies on an external API, repeated UI construction, and synchronization between commands and UI state.

## Design patterns

Each pattern addresses a specific problem in the code. The original class and sequence diagrams from the two exercises show the classes involved and how they interact.

| Exercise | Pattern | Problem and solution | Diagrams |
| --- | --- | --- | --- |
| 2 | Facade | Give the UI one entry point for profile, feed, and gallery data through `IFacebookAppLogic`. | [Class](umlDiagrams/Facade/class-diagram.png) · [Sequence](umlDiagrams/Facade/sequence-diagram.png) |
| 2 | Builder | Reuse a common sequence of steps to build different screens. `PageComposer` runs those steps through `IPageBuilder`. | [Class](umlDiagrams/Builder/class-diagram.png) · [Sequence](umlDiagrams/Builder/sequence-diagram.png) |
| 2 | Adapter | Contain the dependency on the Facebook SDK. `FacebookPostAdapter` maps SDK posts to the app's `IPostData` model. | [Class](umlDiagrams/Adapter/class-diagram.png) · [Sequence](umlDiagrams/Adapter/sequence-diagram.png) |
| 3 | Command | Separate click handling from what each menu action does. `SmartButton` invokes an `ICommand`. | [Class](umlDiagrams/Command/class-diagram.png) · [Sequence](umlDiagrams/Command/sequence-diagram.png) |
| 3 | Observer | Keep buttons in sync with command state. `CommandObserverForButton` listens for changes and updates the button. | [Class](umlDiagrams/Observer/class-diagram.png) · [Sequence](umlDiagrams/Observer/sequence-diagram.png) |
| 3 | Strategy | Reuse the same command class for different actions. `CommandWithDelegate` gets its behavior from an injected `Action`. | [Class](umlDiagrams/Strategy/class-diagram.png) · [Sequence](umlDiagrams/Strategy/sequence-diagram.png) |
