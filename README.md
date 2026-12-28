# Facebook Mini

A C# Windows Forms desktop application co-developed by **Ido Mark** and **Naveh Tzvaig** for a software design patterns course. It uses the Facebook Graph API to display a profile and feed and includes tools for tagging posts, taking notes, and browsing gallery items.

## Design patterns

These are the class and sequence diagrams submitted with the two exercises. Exercise 2 covers how the app retrieves data and builds screens. Exercise 3 covers how the side menu triggers actions and updates its buttons.

| Exercise | Pattern | What it does in the app | Diagrams |
| --- | --- | --- | --- |
| 2 | Facade | `IFacebookAppLogic` gives the UI a single interface for profile, feed, and gallery data. | [Class](umlDiagrams/Facade/class-diagram.png) · [Sequence](umlDiagrams/Facade/sequence-diagram.png) |
| 2 | Builder | `PageComposer` runs the same build steps for the profile, feed, and tag analytics screens. | [Class](umlDiagrams/Builder/class-diagram.png) · [Sequence](umlDiagrams/Builder/sequence-diagram.png) |
| 2 | Adapter | `FacebookPostAdapter` converts a Facebook SDK post into the app's `IPostData` model. | [Class](umlDiagrams/Adapter/class-diagram.png) · [Sequence](umlDiagrams/Adapter/sequence-diagram.png) |
| 3 | Command | `SmartButton` invokes an `ICommand` for a side-menu action. | [Class](umlDiagrams/Command/class-diagram.png) · [Sequence](umlDiagrams/Command/sequence-diagram.png) |
| 3 | Observer | `CommandObserverForButton` listens for command state changes and updates the button. | [Class](umlDiagrams/Observer/class-diagram.png) · [Sequence](umlDiagrams/Observer/sequence-diagram.png) |
| 3 | Strategy | `CommandWithDelegate` gets its behavior from an injected `Action`. | [Class](umlDiagrams/Strategy/class-diagram.png) · [Sequence](umlDiagrams/Strategy/sequence-diagram.png) |

## Build on Windows

1. Install Visual Studio with the **.NET desktop development** workload and the **.NET Framework 4.7.2 targeting pack**.
2. Open `FacebookMini.sln`, restore NuGet packages, and select the **x64** configuration.
3. Build the solution and set `FacebookMini` as the startup project.

Live sign-in requires a Facebook app ID and the appropriate Graph API permissions. For the optional quick-connect button, set `FACEBOOK_MINI_ACCESS_TOKEN` locally before launching the app.
