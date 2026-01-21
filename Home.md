## Introduction

Welcome to the Adw Components React Wiki! This documentation provides detailed usage guides for each UI component, including implementation examples, Storybook links, and required dependencies. 

Each component's page covers available props, accessibility considerations, and integration with i18n (Spanish/English). 

Components are built with Tailwind CSS, clsx, Motion, i18next (translate aria attributes), Headless UI, and some require specific hooks. The CSS variables defined in `@/index.css` are also required.

**You can use the entries in this wiki, the demo code in this repo, or the storybook examples in each component's folder as a guide.**

## Install

The cleanest way to integrate these files into your project is by using `degit`. This will download the files without the Git history, allowing you to start from scratch.

### Clone files

```bash
npx degit oscar370/adw-components-react-core src
```

> If you already have an src folder, you can use the `--force` argument. This will delete duplicate files, so use it with caution.

### Install dependencies

```bash
// or npm i
pnpm add @headlessui/react clsx i18next i18next-browser-languagedetector lucide-react motion react-i18next react-router-dom tailwindcss @tailwindcss/vite
```

### Configure TailwindCSS

Add the plugin to your `vite.config.ts`:

```ts
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

> Use the following guide for more details: https://tailwindcss.com/docs/installation/using-vite

### Alias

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

### Storybook

Each component includes a `.stories.tsx` file. These are for documentation purposes and can be safely deleted if you are not using Storybook in your project.

If you want to keep and use them, check the documentation for installing Storybook: https://storybook.js.org/docs