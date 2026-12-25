# TaskFlow — قائمة المهام

A small, responsive task list app with a dark interface, built with plain HTML, CSS and JavaScript. The UI is in Arabic (RTL).

## What it does
- Add tasks and mark them as done
- Delete tasks and clear the list
- Reorder tasks by drag and drop
- Keeps everything in the browser via `localStorage`, so the list survives a reload
- Dark, animated design; the layout adapts to phone widths

## Stack
- HTML5, CSS3, vanilla JavaScript
- No build step, no framework, no dependencies

## Run it
Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Files
- `index.html` — markup and layout
- `style.css` — theme, layout and animations
- `script.js` — task state, drag and drop, localStorage
