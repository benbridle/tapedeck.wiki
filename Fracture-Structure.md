# Fracture Structure

## Fracture (class)

Base class for the Fracture TUI toolkit. Holds state for the TUI (viewport, windows) and controls input and rendering to the terminal.

## Screen

A fixed-size 2D array of ScreenCells, used to hold visual content. Formatting can be specified when drawing content to the screen, and formatting can also be applied to the entire screen at once.

Types that can be drawn to a screen:
- Characters
- Strings
- Screens

Interface:
- `draw(Point coords, Type obj, int format)`: Draw an object to the screen, optionally taking formatting information as OR'd bitmasks.
- `Screen(int x, int y)`: Create a screen of specified size. Must be >= 0.


## Window

A dynamically resizing surface for drawing visual content to. Users will typically only interact with Windows, not their underlying Screens. Contains a Screen to hold visual content, and position on screen is specified by a Rect. Has optional title, optional border, optional visibility. Title can be aligned left, center, or right, on the top or bottom. 

## Rect

Specifies a rectangle, used for representing the location and size of a Window. Has x and y of top-left corner, and a width and height.

If numbers are positive (standard rect behaviour):
- (x of left-edge, y of top edge, width, height)

If numbers are negative:
- (-x of left edge, -y of top edge, -x of right edge, -y of bottom edge)

### Screenspace Rect

A subclass that allows specifying the rect with regards to the parent Viewport. Allows for anchoring edges of the Rect to different sides of the Viewport when resizing. 

### Centered Rect

A subclass for specifying a Window that is always centered in the Viewport, good for dialogue boxes. The constructor takes a width, height, and optional offset as a Point. 

## ScreenCell

A container that holds a character and style information for that character. 

