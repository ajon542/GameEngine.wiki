Scene rendering involves traversing the scene hierarchy, visiting and rendering each game object. The scene hierarchy is essentially a tree of game objects.

## Requirements
- A game object shall be translated with respect to it's parent.
- A game object shall be rotated with respect to it's parent.
- A game object shall be scaled with respect to it's parent.
- A game object transform shall be in its own local coordinate system.
- A game object model matrix shall not be modified.
- The scene hierarchy shall not be modified while it is being rendered.

## Use Cases
Setup scene with a game object 'A' with single child 'B'.
Translate 'A'. When scene is rendered, 'B' should translate, scale or rotate with respect to 'A'. The model matrix for 'B' should remain untouched.

## Open Questions
- Does the traversal/rendering order matter? (Pre/Post/In-fix)
