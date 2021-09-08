All styling across **all** forms need to be the same and use the same library. We need consistency, uniformity, and code tethering across all styling for forms.  

## CSS Library - Tailwind CSS

How To Install Tailwind

[https://tailwindcss.com/docs/guides/create-react-app](https://tailwindcss.com/docs/guides/create-react-app)

### Install Tailwind via npm

```markup
npm install -D tailwindcss@npm:@tailwindcss/postcss7-compat @tailwindcss/postcss7-compat postcss@^7 autoprefixer@^9
```

Since Create React App doesn't let you override the PostCSS configuration natively, we also need to install CRACO to be able to configure Tailwind:

`npm install @craco/craco`

Once it's installed, update your scripts in your package.json file to use craco instead of react-scripts for all scripts except eject:

```
  {
    // ...
    "scripts": {
-     "start": "react-scripts start",
-     "build": "react-scripts build",
-     "test": "react-scripts test",
+     "start": "craco start",
+     "build": "craco build",
+     "test": "craco test",
      "eject": "react-scripts eject"
    },
  }
```

Next, create a craco.config.js at the root of our project and add the tailwindcss and autoprefixer as PostCSS plugins:

```
// craco.config.js
module.exports = {
  style: {
    postcss: {
      plugins: [
        require('tailwindcss'),
        require('autoprefixer'),
      ],
    },
  },
}
```

### Creating Configuration File

Next, generate your tailwind.config.js file:

```markup
npx tailwindcss init
```

This will create a minimal tailwind.config.js file at the root of your project:

```
// tailwind.config.js
module.exports = {
  purge: [],
  darkMode: false, // or 'media' or 'class'
  theme: {
    extend: {},
  },
  variants: {
    extend: {},
  },
  plugins: [],
}
```

### **Configure Tailwind to remove unused styles in production**

In your `tailwind.config.js` file, configure the `purge` option with the paths to all of your components so Tailwind can tree-shake unused styles in production builds:

```markup
`// tailwind.config.js
  module.exports = {
-   purge: [],
+   purge: ['./src/**/*.{js,jsx,ts,tsx}', './public/index.html'],
    darkMode: false, // or 'media' or 'class'
    theme: {
      extend: {},
    },
    variants: {
      extend: {},
    },
    plugins: [],
  }`
```

Read our separate guide on **[optimizing for production](https://tailwindcss.com/docs/optimizing-for-production)** to learn more about tree-shaking unused styles for best performance.

### **Include Tailwind in your CSS**

Open the `./src/index.css` file that Create React App generates for you by default and use the `@tailwind` directive to include Tailwind's `base`, `components`, and `utilities` styles, replacing the original file contents:

`/* ./src/index.css */
@tailwind base;@tailwind components;@tailwind utilities;`

Tailwind will swap these directives out at build-time with all of the styles it generates based on your configured design system.

Read our documentation on **[adding base styles](https://tailwindcss.com/docs/adding-base-styles)**, **[extracting components](https://tailwindcss.com/docs/extracting-components)**, and **[adding new utilities](https://tailwindcss.com/docs/adding-new-utilities)** for best practices on extending Tailwind with your own custom CSS.

Finally, ensure your CSS file is being imported in your `./src/index.js` file:

```markup
import React from 'react';
  import ReactDOM from 'react-dom';
 import './index.css';
  import App from './App';
  import reportWebVitals from './reportWebVitals';

  ReactDOM.render(
    <React.StrictMode>
      <App />
    </React.StrictMode>,
    document.getElementById('root')
  );

  // ...
```