# react

Production browser builds of stable React 19.3.1.

- `19.3.1/react.production.min.js` sets the `React` global.
- `19.3.1/react-dom.production.min.js` sets the `ReactDOM` global. Load it after the React file. `createRoot` and `hydrateRoot` are on `ReactDOM`.

React 19 does not publish UMD files. These bundles come from the official `react@19.3.1` and `react-dom@19.3.1` production builds. The ReactDOM file includes `scheduler@0.28.0` and reads the `React` global.
