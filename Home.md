## Introduction

Welcome to the Adw Components React Wiki! This documentation provides detailed usage guides for each UI component, including implementation examples, Storybook links, and required dependencies. 

Each component's page covers available props, accessibility considerations, and integration with i18n (Spanish/English). 

Components are built with Tailwind CSS, clsx, Motion, i18next (translate aria attributes), Headless UI, and some require specific hooks. The CSS variables defined in `@/index.css` are also required.

**You can use the entries in this wiki, the demo code in this repo, or the storybook examples in each component's folder as a guide.**

## Alias

Some imports are done with an alias. To implement this alias, add the following to `vite.config.ts`:

```ts
export default defineConfig({
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
  // Rest of the code...
}
```

Also the following in `tsconfig.app.json` and `tsconfig.json`

```ts
"compilerOptions": {
  "baseUrl": ".",
  "paths": {
    "@/*": ["./src/*"],
  },
  // Rest of the code...
}
```