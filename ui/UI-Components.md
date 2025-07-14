# UI Components: Modularity for a Responsive Interface

## Why Create UI Components?

When building a graphical interface from scratch, it's tempting to hardcode everything: directly checking mouse coordinates for each button, drawing every text field manually, etc. But as the interface grows (more than one button, multiple fields, more complex interactions), this approach quickly becomes unmanageable.

Creating **UI components** allows you to:

* **Encapsulate** the logic and state of each element (e.g., a text field keeps its cursor, content, and focus),
* **Factorize** rendering and interaction logic,
* **Isolate** bugs and make testing easier,
* And most importantly, **standardize** behavior across the entire interface.

Each component is therefore a dedicated structure, with its own event callbacks, rendering code, and internal logic. You can then create, display, and interact with many UI elements in a consistent and maintainable way.

## Core Principles

### 1. **Mouse Coordinates**

Every graphical component starts with this. Each element must know whether the mouse is "over" it or not. This boils down to a simple bounding box check:

```c
if (mouse_x >= x && mouse_x <= x + width &&
    mouse_y >= y && mouse_y <= y + height)
```

A button, for example, only needs this check plus handling of **mouse down** and **mouse up** events to know whether it’s being clicked.

### 2. **Events**

The MLX handles events like `mouse_down`, `mouse_up`, `mouse_move`, `keyboard_input`, etc. Each component implements only the callbacks it actually needs:

| Component    | mouse\_down | mouse\_up | mouse\_move | keyboard\_input |
| ------------ | ----------- | --------- | ----------- | --------------- |
| Button       | ✅           | ✅         | ❌           | ❌               |
| Slider       | ✅           | ✅         | ✅           | ❌               |
| Float input  | ✅           | ❌         | ❌           | ✅               |
| Text input   | ✅           | ❌         | ❌           | ✅               |
| Color picker | ✅           | ❌         | ✅           | ❌               |
| List select  | ✅           | ❌         | ❌           | ❌               |

The goal is to call the correct function of each component at every frame based on the current event. For example:

```c
button_mouse_up(&btn, mouse_x, mouse_y);
slider_mouse_move(&slider, mouse_x, mouse_y);
```

Each function then updates the internal state of the component (active, selected, modified value...) and/or triggers an action (callback, color change, redraw, etc.).

## A Component = State + Behavior

Each component has its own dedicated structure, typically in this form:

```c
typedef struct s_button {
    int  x;
    int  y;
    int  width;
    int  height;
    bool is_pressed;
    void (*on_click)(void*);
    void *userdata;
} t_button;
```

Or for a text input field:

```c
typedef struct s_text_input {
    int  x;
    int  y;
    int  width;
    int  height;
    char *value;
    int cursor_pos;
    bool is_focused;
} t_text_input;
```

Everything is **self-contained** in the structure: no external variables, no scattered logic. Each structure manages its own rendering and input.

## Conclusion

Even if UI component logic might seem trivial (checking coordinates, drawing a rectangle, reading a key), wrapping each element into an **autonomous component** makes the system:

* more maintainable,
* more scalable,
* and above all, more robust as the interface grows in complexity.

Whether it’s for an editor menu, a 3D engine UI, or an in-game interface, a well-structured component system is essential to avoid falling into unmanageable spaghetti code.

## Final Thought

If I had to start everything over from scratch, there's one major feature I would add: a **hierarchical system for components**.

Right now, I often end up with deeply nested `if` statements in both the event handling and rendering logic — for example, checking whether the current tab is "material" or "object", or whether the selected object is a sphere, cylinder, cone, etc. Depending on these conditions, I need to show different UI elements and handle different events.

A flexible, tree-like structure for components would have been a much better approach. Each component could contain children, and the rendering or event logic would naturally follow the component hierarchy. But implementing something like that has to be done from the very beginning — once the architecture is in place, retrofitting it is messy and not worth the overhead.

In short: even for a small custom UI, **thinking in terms of hierarchy and modularity from the start pays off** in the long run.
