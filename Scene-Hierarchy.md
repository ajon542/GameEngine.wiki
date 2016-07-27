The scene hierarchy is essentially a tree of game objects.

## Requirements
- A child game object shall be translated with respect to it's parent.
- A child game object shall be rotated with respect to it's parent.
- A child game object shall be scaled with respect to it's parent.
- A game object transform shall be in its own local coordinate system.

## Use Cases
Setup scene with a game object 'A' with single child 'B'.
Translate 'A'. When scene is rendered, 'B' should translate, scale or rotate with respect to 'A'. The model matrix for 'B' should remain untouched.

