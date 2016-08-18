The user interface to the game engine is essential to making development of games as easy as possible. Taking on the design and implementation of the user interface is going to be a huge part of this project.

Rolling my own UI is out of the question for one main reason, I'm simply not interested in doing such a thing. Using a UI that is more cross-platform is an option, however, will bring added development time while trying to test and verify functionality across platforms. While having a cross platform game engine editor is a huge plus, it is not really the goal of this game engine. The other alternative is, using DirectX instead of OpenGL/Tk, which may have a better integration with the WPF stuff. Anyway...

Some of the immediate things to address would be having the ability to:
- Move objects around the scene.
- Save and load scenes.
- Inspect and set game object properties after selecting it (position, scale, rotation etc).
- Display assets in a window/tab.

The user interface (if one can call it that) currently sucks! Maximal time has been spent on it and is no more than a tab switching monstrosity. Trying to figure out the interaction of WPF and OpenGLControl has sucked a huge amount of time from this project, and it is still causing issues. That being said, the only real issue is going to be with the OpenGLControl and getting it to work when switching tabs. Once this is resolved, the rest of the UI will be business as normal.

### Use Cases
- Add game object through Menu
- Add game object through Hierarchy (right-click mouse and context menu)
- Delete game object though Hierarchy
