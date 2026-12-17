# 3D To-Do List Web App (Vanilla JavaScript)

A front-end only To-Do list built with plain HTML, CSS and JavaScript (no frameworks, no libraries) with a 3D look and a colour chooser.

## Features
- Add tasks with the **Add task** button or the **Enter** key; empty input shows an error
- Mark a task complete (checkbox or click the text) - strikethrough, and the card "sinks" down
- Remove any task with its **Remove** button (flip-out animation)
- Live counter ("2 of 4 completed") and an empty-state message
- **3D design:** card tilts toward the mouse, layered depth, pressable 3D buttons, cards that flip in/out, spinning CSS cubes
- **Colour chooser:** 6 preset colours + a custom colour picker; the whole app (background, buttons, title, cubes, checkboxes) changes colour, and the choice is remembered after refresh
- Responsive, keyboard focus styles, respects "reduce motion" settings

## Screenshots
| Empty state | Validation error |
|---|---|
| ![Empty](1-empty.png) | ![Error](2-error.png) |

| Added + completed | After removing a task |
|---|---|
| ![Completed](3-added-and-completed.png) | ![Removed](4-after-remove.png) |

| Violet theme | Orange theme |
|---|---|
| ![Violet](5-theme-violet.png) | ![Orange](6-theme-orange.png) |

## Project structure
```
todo-list-app/
├── index.html      # structure: form, list, colour swatches, cubes
├── style.css       # layout, 3D effects, colour variables
├── script.js       # all the logic
├── README.md
└── 1-empty.png ... 6-theme-orange.png   # screenshots
```

## How to run
1. Open the folder in VS Code.
2. Right-click `index.html` -> **Open with Live Server** (or double-click it to open in Chrome). Use a recent Chrome/Edge/Firefox (the colour shading uses `color-mix()`).

## How it works
**To-do logic**
1. Elements are selected with `document.getElementById`.
2. **Add:** a `submit` listener calls `event.preventDefault()`, validates, then builds an `<li>` with `createElement` and `appendChild`.
3. **Complete:** a `change` listener runs `classList.toggle("completed")`.
4. **Remove:** adds a `removing` class (flip-out animation); on `animationend` the `<li>` is removed with `li.remove()`.
5. **Event delegation:** one click listener on the `<ul>` handles every Remove button, including tasks added later.
6. `updateUI()` refreshes the counter and empty message after every change.

**3D effects (CSS)**
- `perspective` on `body` gives the page depth; `transform-style: preserve-3d` on the card lets its children sit at different depths with `translateZ`.
- 3D buttons: a solid "side" `box-shadow` that shrinks with `translateY` on `:active`, so they look pressed.
- Cubes: 6 `div` faces, each rotated and pushed out with `translateZ`, then spun with `@keyframes`.
- Tilt: a `mousemove` listener turns the mouse position into small `rotateX`/`rotateY` values.

**Colours**
- One CSS variable, `--accent`, drives every colour. `setColor()` in JS updates it, so everything changes together. Darker/lighter shades are derived with `color-mix()`. The choice is saved in `localStorage`.

## Testing done
Added tasks (button and Enter), tried an empty task, completed/un-completed, removed tasks, switched colours and reloaded (colour persisted). Counter updates each time with no page reload and no console errors.

## Key concepts
DOM, event listeners, event delegation, ES6 (`const`/`let`, `textContent`), dynamic UI, CSS variables, CSS 3D transforms.

## Interview questions
**1. How do you select elements in the DOM?**
`getElementById`, `querySelector` (first match, CSS selector), `querySelectorAll` (all matches), `getElementsByClassName`. This project uses `getElementById` and `querySelector`/`querySelectorAll`.

**2. What are event listeners?**
Functions registered with `element.addEventListener("click", fn)` that run when that event happens. Several listeners can be added to one element, and they can be removed with `removeEventListener`.

**3. Explain event delegation.**
Attach one listener to a parent and use `event.target` to find which child was clicked. It works because events bubble up. Benefit: fewer listeners, and it works for elements added later. Used here on the task `<ul>`.

**4. How do you prevent default behavior in JS?**
`event.preventDefault()`. Here it stops the form from reloading the page on submit. (Different from `stopPropagation()`, which stops bubbling.)

**5. Difference between var, let and const?**
`var` is function-scoped, hoisted as `undefined`, and can be redeclared. `let` is block-scoped, can be reassigned, and is in the temporal dead zone before its declaration. `const` is block-scoped and cannot be reassigned (objects/arrays declared with it can still be mutated).

**6. How do bubbling and capturing work?**
An event travels in three phases: capturing (window down to the target), target, then bubbling (target back up to window). Listeners run in the bubbling phase by default; pass `true` (or `{ capture: true }`) as the third argument to listen during capturing.

**7. How do you add and remove classes?**
`el.classList.add("x")`, `el.classList.remove("x")`, `el.classList.toggle("x")`, `el.classList.contains("x")`. This project toggles `completed`.

**8. What is a closure?**
A function that remembers the variables from the scope where it was created, even after that outer function has finished. Example: a counter function returning an inner function that increments a private `count`.

**9. Explain arrow functions.**
Shorter syntax: `(a, b) => a + b`. They have no own `this` (they use the surrounding one), no `arguments` object, and cannot be used as constructors.

**10. Difference between == and ===?**
`==` compares after type coercion (`"5" == 5` is `true`). `===` compares value and type with no coercion (`"5" === 5` is `false`). Prefer `===`.

## Author
Naved - GitHub: [naved45](https://github.com/naved45)
"# naved45.github.io" 
