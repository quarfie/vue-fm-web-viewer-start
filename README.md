# Your App Name Here

**Made with vue-fm-web-viewer-start**

## Getting Started (New Project)

Recommended workflow: create a new repository from this template first, then clone that new repository locally.

1. In GitHub, open this repository and click **Use this template**.
2. Create a new repository for your app (name, owner, visibility).
3. In VS Code, open a new window and run **Clone Git Repository...**.
4. Choose **Clone from GitHub** and select your newly created app repository.
5. Open the cloned folder in VS Code.
6. Run:

```bash
npm install
npm run dev
```

7. (Optional but recommended) Verify `origin` points to your new app repo:

```bash
git remote -v
```

8. Replace `Your App Name Here` in this file and `.github/copilot-instructions.md`
9. Verify that install updated the app name in `package.json` to a sanitized version of the current folder name.
10. Set the real `readyScript` in `src/main.js`
11. Confirm `setup(json)` payload keys and update docs to match
12. Replace placeholder values in **App Notes**
13. Remove this Getting Started section.

## App Notes (customize this section for your app)

- App name: _TBD_
- Purpose: _1-2 sentence summary of what this web viewer does_
- FileMaker ready script (`readyScript`): _e.g. `JS My App Load`_
- FileMaker -> Web entry point: `setup(json)`
- Setup payload shape: _list required + optional keys_
- Known constraints: _layout assumptions, privileges, env requirements_

---

## fm-web-viewer-start Template Reference (keep)

This repository is a starter template for building **FileMaker Web Viewer apps**
using **Vue 3**, **Vite**, and **TailwindCSS**.

The app is designed to build into a **single self-contained HTML file**
(inline JS + CSS) that can be stored in a FileMaker record and loaded via a Web Viewer.

### Goals

- Simple, predictable structure
- Clean separation between FileMaker and JavaScript
- No runtime dependencies or CDN requirements
- Easy browser-based development
- Reliable behavior inside FileMaker Web Viewers

---

### Development Workflow

#### Run in browser or FileMaker (development)

```bash
npm install
npm run dev
```

Then open in a browser or FileMaker web viewer:

```
http://localhost:5173
```

When running in a browser **without FileMaker**, the app:

- Detects that the FileMaker object is missing
- Loads development data from `src/devModel.json`
- Allows full UI development without FileMaker running

---

#### Build for FileMaker (production)

```bash
npm run build
```

Output:

```
dist/index.html
```

This file contains **all JS and CSS inlined** and is suitable for:

- storing in a FileMaker field
- loading directly into a Web Viewer

---

### Project Structure

```
src/
├─ main.js        # App entry point
├─ App.vue        # Root component
├─ model.js       # Shared reactive data model
├─ fm.js          # FileMaker bridge (all integration logic)
├─ devModel.json  # Browser-only development data
└─ assets/
   └─ main.css    # Tailwind entry (@import 'tailwindcss')
```

---

### FileMaker Integration

#### Web → FileMaker

Use:

```js
import { fmPerform } from '@/fm'

fmPerform('My FileMaker Script', param)
```

- `param` may be string, object, array, number, boolean, `null`, or `undefined`
- Objects/arrays are JSON-stringified automatically
- Calls are queued while FileMaker availability is being probed
- If startup times out, the bridge logs and drops queued `fmPerform` calls

When you need the script's result, use `fmPerformAsync` (FileMaker Pro 26.1 or later).

```js
import { fmPerformAsync } from '@/fm'

const result = await fmPerformAsync('My FileMaker Script', param)
```

The promise resolves with the raw `Exit Script` result. Parse it with `JSON.parse(result)` only
when the script returns JSON. Parameters follow the same serialization rules as `fmPerform`.
The optional third argument accepts FileMaker's `option` and `timeoutMs`, for example
`{ timeoutMs: 10000 }`. This timeout applies once the native call is dispatched.

Both helpers dispatch queued calls in invocation order. An async call rejects if the startup
probe times out or the host lacks `PerformScriptAsync`. Native errors, including any FileMaker
error code, reach the caller's `catch` handler.

---

#### FileMaker → Web

The template exposes a default entry point:

```js
window.setup(json)
```

- Exposed automatically during app startup
- Expected parameter: JSON object
- Parsed data is merged into the shared reactive `model`

FileMaker scripts should call `setup(json)` to initialize or refresh data.

#### Post-setup Callback (`onSetup`)

Use `onSetup` when you need code to run after each successful `setup()` call.

```js
import { onSetup } from '@/fm'

onSetup((data) => {
  // data is the parsed payload passed to setup()
  // model is already merged and reactive here
})
```

- Useful for post-initialization logic that depends on FileMaker data
- The current implementation stores one callback (new registration replaces previous)

---

#### Initialization

On startup, the web app queues a call to a FileMaker "load" script so FileMaker knows the web viewer is ready and can respond by calling setup(json).

The script name is configured in main.js: `fmBootstrap({ readyScript: 'JS My App Load' })`

The FileMaker detection timeout is also configurable:

```js
fmBootstrap({
  readyScript: 'JS My App Load',
  timeoutMs: 1500,
})
```

- `timeoutMs` defaults to `1500`
- If timeout is reached in development, `devModel.json` is loaded
- If timeout is reached in production, `model.error` is set and bridge calls fail fast

---

### Shared Data Model

- All incoming data from FileMaker is merged into `model`
- `model` is a Vue `reactive()` object
- Components can import and use it directly:

```js
import { model } from '@/model'
```

---

### Development Data (`devModel.json`)

- Used only when running in a web browser **without FileMaker**
- Allows UI development without a FileMaker file open
- Never loaded in production builds

---

### Design Conventions

- Keep `main.js` minimal
- All FileMaker-related logic lives in `fm.js`
- Components should not access `window.FileMaker` directly
- Prefer clarity over abstraction
- Avoid dynamic Tailwind class names unless safelisted

### Icons

- Use `unplugin-icons` for all icons
- Preferred icon set: `material-symbols`
- Browse icon sets at https://icon-sets.iconify.design

---

### Notes

- JavaScript only (no TypeScript)
- Vue 3 Composition API
- TailwindCSS v4
- Single-file output via `vite-plugin-singlefile`

For AI-assisted development guidance and project-specific conventions,
see `AGENTS.md`.
