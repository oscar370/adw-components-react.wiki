## Introduction

Welcome to the Adw Components React Wiki! This documentation provides detailed usage guides for each UI component, including implementation examples and required dependencies. 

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

> You can review the wiki entries for the components you are interested in to find out the exact dependencies.

### Configure TailwindCSS

Add the plugin to your `vite.config.ts`:

```ts
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

> Use the following guide for more details: https://tailwindcss.com/docs/installation/using-vite

### Import i18next and CSS file

Add the path to the i18next configuration and CSS file in your `main.tsx`, for example:

```tsx
import "./index.css";
import "./lib/i18next/index.ts";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

### Storybook

Each component includes a `.stories.tsx` file. These are for documentation purposes and can be safely deleted if you are not using Storybook in your project.

If you want to keep and use them, check the documentation for installing Storybook: https://storybook.js.org/docs