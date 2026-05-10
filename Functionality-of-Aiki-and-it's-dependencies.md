## Functionality
 
*Based on the Sprint 1 branch.*
 
---
 
### Settings
| <img width="640" height="493" alt="image" src="https://github.com/user-attachments/assets/bc78d671-a106-402b-b409-b390a43a4082" />    | <img width="640" height="820" alt="image" src="https://github.com/user-attachments/assets/0c8e05f9-e642-4250-965b-ee85d03f42be" /> |
|---|---|

 
- **Privacy screen**
  - Field for submitting email
- **Register e-mail**
  - Remove Email — takes you to privacy screen
- **Setting multiple time wasting sites**
  - Sites on which the user will be prompted to learn
- **Setting a single learning site**
  - Will redirect the user away from the time waster to this site
- **Daily learning goal**
  - Minutes and seconds inputs
- **Operating hours**
  - Interval in which the extension will be operational
- **Other settings**
  - Color themes
- **Statistics** — non-functional
---
 
### Extension Window

| Screenshot | Features |
|---|---|
| <img width="271" height="405" alt="image" src="https://github.com/user-attachments/assets/8fe549b7-6ed3-46af-b446-203162db0837" /> | **Settings button** — takes you to the settings page <br> **Aiki on/off toggle** <br> **Daily goal timer** <br> &nbsp;&nbsp;- Sliding progress bar <br> &nbsp;&nbsp;- Current progress bar |

---
 
### Injected Window / Overlay
<img width="475" height="263" alt="image" src="https://github.com/user-attachments/assets/1d1b4a17-cbb2-4785-9e3f-2be98dc8ade5" />
 
The redirect window appears when a user enters a time-wasting site.
- **Stay here** — lets the user access their time-wasting site
- **Redirect** — takes the user to their designated learning site


| <img width="337" height="185" alt="image" src="https://github.com/user-attachments/assets/7760e336-6e46-4f26-81f9-43ff8991b879" /> **Goal not complete** | <img width="338" height="196" alt="image" src="https://github.com/user-attachments/assets/7ecde23e-e6f9-4a8c-ad82-12854f152d84" /> **Goal complete** |
|---|---|

The injected window lets the user track their daily goal in real time, based on the values defined in settings. It has two states:
 

The window can also be minimised, showing a compact progress indicator in both states.
|
<img width="179" height="83" alt="image" src="https://github.com/user-attachments/assets/a779671f-98c3-451b-b2fd-4eac42f8eaa0" /> Injected window minimized - Goal note complete | <img width="196" height="87" alt="image" src="https://github.com/user-attachments/assets/1f65547f-6d90-4521-ab55-712b560c9989" /> Injected window minimized - Goal complete |
|---|---|
---
 
## Dependencies


 
### Production Dependencies
 
These libraries are compiled into the final extension.
 
| Dependency | Purpose | Where it is used |
|---|---|---|
| `svelte` | The core UI framework used to build the extension's popup and settings pages. | Used throughout pages (e.g., `App.svelte`, `Popup.svelte`, `Settings.svelte`). |
| `svelte-fa` | A Svelte component for rendering FontAwesome icons. | Used in UI components to display icons, such as in `SetTimeWastingSites.svelte`. |
| `@fortawesome/free-solid-svg-icons` | The actual icon pack (Solid style) used by `svelte-fa`. | Imported alongside `svelte-fa` in components like `SetTimeWastingSites.svelte` (e.g., `faTrashAlt`, `faGlobe`). |
| `@zerodevx/svelte-toast` | A toast notification library for Svelte. | Used to show success/error messages, such as when adding/removing sites in `SetTimeWastingSites.svelte`. |
| `parse-domain` | A utility for splitting URLs into subdomains, domains, and TLDs. | Likely used in `utilities.js` (inferred) to implement the `parseUrl` function used in `SetTimeWastingSites.svelte`. |
| `parse` | The Parse Platform JavaScript SDK (Backend-as-a-Service). | Likely used in services or util to handle backend data storage and user management (inferred from `generateBack4AppConfig.js`). |
 
---
 
### Build & Development Dependencies
 
These tools are used to compile the code but are not part of the runtime extension.
 
| Dependency | Purpose | Where it is used |
|---|---|---|
| `rollup` | The module bundler that compiles the Svelte and JavaScript code into the final extension files. | Configuration is located in `rollup.config.js`. |
| `rollup-plugin-svelte` | A Rollup plugin to compile Svelte components. | Used in `rollup.config.js`. |
| `rollup-plugin-css-only` | A Rollup plugin that extracts CSS into a separate file. | Used in `rollup.config.js` to generate `bundle.css`. |
| `rollup-plugin-terser` | A Rollup plugin to minify the generated JavaScript bundles. | Used in `rollup.config.js` for production builds. |
| `@rollup/plugin-commonjs` | Converts CommonJS modules (like many npm packages) to ES6 so Rollup can bundle them. | Used in `rollup.config.js`. |
| `@rollup/plugin-node-resolve` | Locates third-party modules in `node_modules` so Rollup can bundle them. | Used in `rollup.config.js`. |
| `sirv-cli` | A lightweight generic dev server. | Used in the `package.json` scripts (specifically `start`) to serve the app locally during development. |
| `archiver` | A library for creating zip/tar archives. | Likely used in build scripts (e.g., `buildChrome.js`) to package the extension for the store. |
| `fs-extra` | An extension of the standard `fs` (file system) module with extra methods. | Used in build scripts like `buildChrome.js` or `buildFirefox.js` to modify files during the build process. |
| `dotenv` | Loads environment variables from a `.env` file. | Used in `generateBack4AppConfig.js` to inject API keys during the build. |