# To do list

Add tasks and keep a running count of them, with an error message when the input is empty.

**Demo:** https://amrahmed111.github.io/TO-DO_List_APP/

## Features

- Add a task from the input field
- Tasks render as a list with a live count
- Empty input shows an error instead of adding a blank task
- Bootstrap for the base styles

## Stack

HTML, CSS and vanilla JavaScript (`index.html`, `style.css`, `main.js`). No build step.

## Run locally

```bash
git clone https://github.com/AmrAhmed111/TO-DO_List_APP.git
cd TO-DO_List_APP
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Next step

Tasks live in memory only, so a refresh clears them. Saving to `localStorage` would be the first improvement.
