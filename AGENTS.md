# Contributor guide

`lib` (package name `mazey-lib`) is a static archive of browser libraries published at `https://i.mazey.net/lib/`. A public URL is the repository path under that host. Keep published paths stable, and change a file only when you mean to change what that URL serves.

The repository license is GPL-2.0 (`LICENSE`, `package.json`). Vendored files keep their own license headers. Font Awesome Free 5.15.4 records CC BY 4.0 for SVG and JavaScript icons and SIL OFL 1.1 for font files in `fontawesome/5.15.4/LICENSE.txt`.

## Key directories

| Path                  | What it contains                                                                            |
|:----------------------|:--------------------------------------------------------------------------------------------|
| `all.js`              | Browser bundle named by `package.json` `main`. Executing it injects a fixed set of CDN URLs.|
| `ping.html`           | Static health-check page. The status and timestamp are hard-coded HTML.                     |
| `<library>/<version>/`| Published browser build for one library version.                                            |
| `layer/`              | layer 3.2.0 script, mobile layer sources and output, and the default theme.                 |
| `layer-esm/1.0.9/`    | Prebuilt ESM, CommonJS, type declarations, and source maps for layer-esm 1.0.9.             |
| `layer-esm/examples/` | Example page and a committed webpack development bundle.                                    |
| `mip/`                | MIP browser runtime (`mip/js/mip.js`), companion scripts, and `mip/css/mip.css`.            |

`README.md` also links Confluence and Tiny. Those CSS and JavaScript URLs are under `i.mazey.net/style` and `i.mazey.net/polestar`. They are not files in this repository.

`mazey/latest/` and `mazey-wechat-launch-app/latest/` are regular directories. Each holds its own file. `mazey/latest/mazey.min.js` identifies itself as Mazey v4.7.13. `mazey-wechat-launch-app/latest/launch-app.min.js` identifies itself as v2.3.4. Each hash differs from the numbered builds in this checkout.

## Published libraries

Request a file at `https://i.mazey.net/lib/` plus its path from the repository root. `README.md` documents the public snippet for the libraries it lists.

| Library                   | Path                                                 | Integration note                                                                                                         |
|:--------------------------|:-----------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------|
| Axios 1.4.0               | `axios/1.4.0/axios.min.js`                           | Browser build.                                                                                                           |
| Bootstrap 3.4.1           | `bootstrap/3.4.1/`                                   | CSS, theme, Glyphicons, and JS. The JS build expects jQuery.                                                             |
| Bootstrap 5.3.8           | `bootstrap/5.3.8/`                                   | CSS variants and JS.                                                                                                     |
| Bootstrap 5.3.9           | `bootstrap/5.3.9/`                                   | CSS variants and JS. `README.md` loads `js/bootstrap.bundle.min.js`.                                                     |
| Bootstrap Icons 1.13.2    | `bootstrap-icons/1.13.2/font/bootstrap-icons.min.css`| Icon font. The CSS loads `font/fonts/bootstrap-icons.woff2` and `bootstrap-icons.woff` by relative URL.                  |
| Font Awesome Free 5.15.4  | `fontawesome/5.15.4/`                                | CSS, JS, Less, Sass, SVG, sprites, and webfonts. `README.md` loads `css/all.css`.                                        |
| html5shiv 3.7.3           | `html5shiv/3.7.3/html5shiv.min.js`                   | IE HTML5 support, loaded from an IE conditional comment in `README.md`.                                                  |
| jQuery 1.9.1, 2.1.1, 3.1.1| `jquery/<version>/jquery.min.js`                     | `jquery/2.1.1/` also contains `jquery.min.map`.                                                                          |
| layer 3.2.0               | `layer/layer.js`                                     | Standalone script. See [Load layer](#load-layer).                                                                        |
| layer mobile 2.0          | `layer/mobile/layer.js`                              | Minified output. Load `layer/mobile/need/layer.css` separately.                                                          |
| layer-esm 1.0.9           | `layer-esm/1.0.9/index.mjs`                          | ESM entry. CommonJS entry is `index.cjs`. Types are `index.d.ts`.                                                        |
| Lodash 4.17.21            | `lodash/4.17.21/lodash.min.js`                       | Browser build.                                                                                                           |
| Mazey                     | `mazey/<version>/mazey.min.js`                       | Directories 3.5.1, 3.6.6, 3.9.5, 3.10.0, 3.12.3, 3.12.4, 4.0.1, and 4.7.6, plus `mazey/latest/`. `all.js` loads 3.6.6.   |
| mazey-wechat-launch-app   | `mazey-wechat-launch-app/<version>/launch-app.min.js`| Numbered builds 1.1.2, 2.2.0, and 2.2.5, plus `latest/`.                                                                 |
| MIP                       | `mip/js/mip.js`                                      | Sets `window._mipStartTiming` and can attach through CommonJS, AMD, or a browser global. Companion scripts sit beside it.|
| React 19.3.1              | `react/19.3.1/react.production.min.js`               | Production browser build. Load `react-dom.production.min.js` after it. `ReactDOM.createRoot` is on that global.          |
| Respond.js 1.4.2          | `respond/1.4.2/respond.min.js`                       | IE CSS3 media-query support.                                                                                             |
| Sea.js 3.0.0              | `sea/3.0.0/sea.min.js`                               | CMD loader. It fetches modules by URL at runtime.                                                                        |
| js-sha1 0.6.0             | `encode/js-sha1/0.6.0/sha1.min.js`                   | SHA-1 helper.                                                                                                            |
| Swiper 9.3.2              | `swiper/9.3.2/`                                      | `swiper.min.css` and `swiper.min.js`.                                                                                    |
| Swiper 14.5.0             | `swiper/14.5.0/`                                     | Bundle build stored as `swiper.min.css` and `swiper.min.js`. The script sets the `Swiper` global.                        |
| vConsole 3.15.0           | `vconsole/3.15.0/vconsole.min.js`                    | Exposes `window.VConsole`. Construct it after the script loads.                                                          |
| vConsole 3.15.1           | `vconsole/3.15.1/vconsole.min.js`                    | vConsole 3.15.1 browser build. It exposes `window.VConsole`.                                                             |
| Vue 2.6.12                | `vue/2.6.12/vue.min.js`                              | Vue 2 browser build. `all.js` loads this file.                                                                           |
| Vue 2.7.16                | `vue/2.7.16/vue.min.js`                              | Vue 2.7 full production build. It sets the `Vue` global and includes the template compiler.                              |
| Vue 3.5.48                | `vue/3.5.48/vue.global.prod.js`                      | Stable Vue 3 full production build. It sets the `Vue` global and includes the template compiler.                         |
| Vuex 3.0.1                | `vuex/3.0.1/vuex.min.js`                             | Load Vue on the same page before using Vuex.                                                                             |
| Zepto                     | `zepto/default/zepto.min.js`                         | Default build. The directory name is `default`.                                                                          |

## Entry points

| Entry                                     | When you use it                                                             |
|:------------------------------------------|:----------------------------------------------------------------------------|
| `https://i.mazey.net/lib/<path>`          | Load one published file. The path matches the repository.                   |
| `all.js`                                  | Load the fixed CDN set in one script tag. `package.json` points `main` here.|
| `layer/layer.js`                          | Open the classic layer dialog after jQuery is on the page.                  |
| `layer/mobile/layer.js`                   | Open the mobile layer. Include the mobile CSS yourself.                     |
| `layer-esm/1.0.9/index.mjs` or `index.cjs`| Import layer-esm from ESM or CommonJS.                                      |
| `layer-esm/examples/index.html`           | Open the layer-esm demo in a browser.                                       |
| `ping.html`                               | Read the static health-check page.                                          |

`README.md` links hosted Mazey docs at `https://i.mazey.net/mazey/docs/index.html`. That URL is outside this repository. This repository does not store Mazey HTML docs.

## Startup flow

This repository has no start script and no server process. Publish the repository root as static files, or run the minify scripts below when you change a layer mobile source.

### Serve the files

1. Clone the repository:

   ```bash
   git clone https://github.com/chengchuu/lib.git
   ```

2. Serve the repository root over HTTP or HTTPS with a static file server.
3. Request `ping.html` and a library path such as `jquery/2.1.1/jquery.min.js`.
4. Expect `ping.html` to show the hard-coded status `OK` and the hard-coded timestamp in the page. The page does not probe other files.

`all.js`, `layer-esm/examples/index.html`, and the snippets in `README.md` use protocol-relative URLs (`//i.mazey.net/...`). Open those pages through `http:` or `https:`. A `file:` URL does not resolve them.

### Run all.js

When a browser executes `all.js`, the bundle applies the embedded core-js 3.29.1 polyfills and then injects these resources. Stylesheets start immediately. Scripts other than the jQuery callback also start immediately.

1. `//i.mazey.net/lib/fontawesome/5.15.4/css/all.css`
2. `//i.mazey.net/lib/bootstrap/3.4.1/css/bootstrap.min.css`
3. `//i.mazey.net/lib/jquery/2.1.1/jquery.min.js`
4. After jQuery resolves, `//i.mazey.net/lib/bootstrap/3.4.1/js/bootstrap.min.js` and `//i.mazey.net/lib/layer/layer.js`
5. `//i.mazey.net/lib/lodash/4.17.21/lodash.min.js`
6. `//i.mazey.net/lib/vue/2.6.12/vue.min.js`
7. `//i.mazey.net/lib/html5shiv/3.7.3/html5shiv.min.js`
8. `//i.mazey.net/lib/respond/1.4.2/respond.min.js`
9. `//i.mazey.net/lib/mazey/3.6.6/mazey.min.js`

The jQuery callback starts Bootstrap JS and layer in the same function, without chaining those two loaders. The bundle header refers to `cdn.js.LICENSE.txt`, which is absent from this repository. No webpack config or npm script in this repository rebuilds `all.js`.

`README.md` documents this Nginx fallback for three archived CDN names. The configuration is not a file in the repository:

```text
location ~* ^\/cdn\/(jquery-2\.1\.1\.min\.js|bootstrap-3\.4\.1\/js\/bootstrap\.min\.js|vue-2\.6\.12\.min\.js)$ {
    try_files $uri /archived-cdn/$1 /lib/all.js;
}
```

Those three archived names are absent from this checkout. When Nginx cannot find the request URI or `/archived-cdn/$1`, it serves `/lib/all.js`.

### Load layer

`layer/layer.js` selects the first loader that matches, in this order:

1. When `layui.define` exists, it registers a Layui module that depends on jQuery and loads CSS through Layui.
2. When `define.amd` exists, it defines an AMD module that depends on jQuery and calls `jQuery` on the page. The factory ignores the AMD callback argument.
3. Otherwise it uses `window.jQuery` and calls `ready()`.

On the standalone path, `ready()` inserts `theme/default/layer.css?v=3.2.0` next to the script URL. For `layer/layer.js`, that file is `layer/theme/default/layer.css`. The CSS references images in that directory, including `icon.png` and `loading-1.gif`.

`layer/mobile/layer.ori.js` leaves the stylesheet URL commented out, and the comment says to include `layer.css` separately. Load `layer/mobile/need/layer.css` from the page.

### Load layer-esm

Import `layer-esm/1.0.9/index.mjs` or `index.cjs`. The package throws `layer-esm requires a browser-like document.` when `document` is missing. The first call injects one `<style id="layer-esm-style">` element. Later calls reuse it.

`layer-esm/examples/index.html` loads Bootstrap 5.3.8 CSS from `i.mazey.net` and deferred `index.js`. That script is a webpack development bundle (`eval` devtool). Its module map names `mazey@4.11.1` and `./src/core/layer.ts`. This repository does not contain that source tree or a script that rebuilds the example.

## Configuration files

| File                   | Role                                                                                                                          |
|:-----------------------|:------------------------------------------------------------------------------------------------------------------------------|
| `package.json`         | Names the package `mazey-lib`, sets `main` to `all.js`, and defines three minify scripts. It does not set `engines`.          |
| `pnpm-lock.yaml`       | pnpm lockfile, `lockfileVersion` 9.0. It locks `terser` 5.50.0 and `uglifycss` 0.0.29.                                        |
| `terser.config.json`   | Passes `"compress": true` and `"mangle": true` to the Terser scripts.                                                         |
| `.gitignore`           | Ignores `node_modules/`, `dist/`, `x/`, `package-lock.json`, coverage reports, `.env.local`, `.env.*.local`, and local caches.|
| `README.md`            | Public URLs, HTML snippets, the Nginx fallback, and the documented Node.js version.                                           |

`README.md` lists Node.js v14.21.3 under Development Environment. There is no `.nvmrc`. This checkout does not contain `node_modules`, so that Node.js version was not used to install dependencies while this guide was written.

## Build pipeline

Most files are already the published build. Commit those artifacts directly. The npm scripts minify only the mobile layer and a local Nginx helper.

| Script                | Command behavior                                                                               |
|:----------------------|:-----------------------------------------------------------------------------------------------|
| `min:layer.mobile.js` | Runs Terser on `layer/mobile/layer.ori.js` and writes `layer/mobile/layer.js`.                 |
| `min:layer.mobile.css`| Runs `uglifycss` on `layer/mobile/need/layer.ori.css` and writes `layer/mobile/need/layer.css`.|
| `min:nginx.js`        | Runs Terser on `x/nginx/nginx.js` and writes `x/nginx/nginx.min.js`.                           |

`x/` is gitignored and is absent from a fresh clone. Run `min:nginx.js` only in a checkout that already contains `x/nginx/nginx.js`.

Regenerate the mobile layer after you edit an `.ori` source:

1. Install dependencies from the repository root. Use pnpm so the install follows `pnpm-lock.yaml`.
2. Run the script that matches each `.ori` source you edited:

   ```bash
   pnpm install
   pnpm run min:layer.mobile.js
   pnpm run min:layer.mobile.css
   ```

3. Commit the `.ori` source and the generated file together.

The CSS script redirects shell output to `layer/mobile/need/layer.css`. It does not read `terser.config.json`. Both JavaScript scripts pass `--config-file terser.config.json`.

No script builds `all.js`, the numbered library builds, `layer/layer.js`, `layer-esm/1.0.9/`, or `layer-esm/examples/index.js`. Replace those files with the upstream or package build you intend to publish.

`react/19.3.1/react.production.min.js` bundles `react@19.3.1`. `react/19.3.1/react-dom.production.min.js` bundles `react-dom@19.3.1` and `scheduler@0.28.0`. React 19 does not publish UMD files. The ReactDOM file reads the `React` global, so load the React file first. This repository has no script that rebuilds those two files.

## Data flow

Libraries in sibling directories do not import one another. A page loads the files it needs. These are the flows that do cross files.

### Request a static file

1. The browser requests `https://i.mazey.net/lib/<path>`.
2. The web server maps that path to `<path>` in this repository.
3. The response is the file on disk. The repository does not transform it at request time.

Sea.js is the exception inside a single file: after `sea/3.0.0/sea.min.js` loads, it resolves module IDs and inserts further `<script>` tags for those URLs. It does not reference a manifest in this repository.

### Load the all.js bundle

`all.js` does not export the libraries it downloads. It inserts `<link>` and `<script>` nodes. jQuery is the only ordering constraint inside the bundle: Bootstrap 3.4.1 JS and `layer/layer.js` start after the jQuery script resolves. Lodash, Vue, html5shiv, Respond.js, and Mazey 3.6.6 start in parallel with jQuery.

Vue 3, Vuex, Axios, Swiper, Zepto, Sea.js, vConsole, layer-esm, MIP, React, Bootstrap Icons, and mazey-wechat-launch-app are not part of this chain. Load them with their own script tags when a page needs them.

### Open a layer dialog

Classic layer reads options from the caller, depends on jQuery for DOM work, and appends dialog nodes to the document. Its CSS and images come from `layer/theme/default/` on the standalone path.

layer-esm keeps instances in a `Map` inside the module. `open` merges the built-in defaults, the object last passed to `config`, and the call options, then appends the shade and dialog to `document.body`. `close` runs the instance cleanup, restores a captured DOM node to its original parent when the dialog moved one, removes the nodes, and deletes the map entry. Styles stay in the injected style element. The module does not request `layer/theme/`.

The example page fills `.container`, then calls the bundled layer functions from clicks on `[data-demo]` buttons. A welcome `msg` runs after the buttons are bound.

## Validation

`package.json` does not define a test script. The repository has no `test/` directory and no `.github/` workflow.

After you change a published file:

1. Serve the repository root over HTTP.
2. Request the changed path and confirm the response body is the file you committed.
3. When the change is a mobile-layer minify, confirm the command exits 0 and the output path in the [Build pipeline](#build-pipeline) table was rewritten.
4. When the change affects `all.js`, load `all.js` over HTTP and confirm the browser requests the nine URLs in [Run all.js](#run-alljs).
5. When the change affects `layer-esm/examples/index.html` or its script, open the example page, click a `data-demo` button, and confirm a dialog appears.

Update the public snippet in `README.md` when you add a path that pages should copy.

## Change rules

- Add a new library version as a new `<library>/<version>/` directory. Leave older version directories in place.
- Update `mazey/latest/` or `mazey-wechat-launch-app/latest/` only when that alias should serve the new build. Copy the file into `latest/`. Do not replace a numbered directory to move the alias.
- Edit `layer/mobile/layer.ori.js` and `layer/mobile/need/layer.ori.css`. Regenerate `layer.js` and `layer.css` with the scripts above. Keep the source and the output in the same change.
- Keep license banners at the top of vendored files.
- Preserve the Layui, AMD, and standalone branches in `layer/layer.js`.
- Leave `all.js` load order unchanged unless you intend to change the fallback document described in `README.md`.
- Do not commit `node_modules/`, `dist/`, `x/`, or `package-lock.json`.
- Record a new public URL in `README.md` with the same link and HTML snippet pattern already used for that library.
- Do not add `mazey/docs/`. Hosted Mazey documentation stays outside this repository, at the URL in `README.md`.
