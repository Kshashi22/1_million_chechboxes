

## Svelte + TypeScript + Vite Setup

This starter template is designed to help you quickly begin building applications using Svelte with TypeScript powered by Vite. It keeps things minimal while still ensuring a smooth development experience.

---

## Recommended IDE Setup

For the best experience, use:

* Visual Studio Code (VS Code)
* Svelte extension for proper syntax highlighting, IntelliSense, and tooling support

---

## Looking for an Official Svelte Framework?

You can explore SvelteKit, the official framework built on top of Vite.

It offers:

* A serverless-first architecture
* Easy deployment across platforms
* Built-in support for TypeScript, SCSS, and Less
* Extendable integrations like mdsvex, GraphQL, PostCSS, Tailwind CSS, etc.

---

## Technical Considerations

### Why choose this instead of SvelteKit?

* SvelteKit includes its own routing system, which may not suit everyone’s needs.
* It is a full framework rather than a simple Vite-based setup.
* This template stays lightweight and focuses only on the essentials for Vite + TypeScript + Svelte.
* It ensures fast HMR (Hot Module Replacement) and good IntelliSense support.
* It’s ideal for beginners who want to learn without the complexity of a full framework.

👉 Bonus: The project structure is aligned with SvelteKit, making future migration easier if needed.

---

### Why use `global.d.ts` instead of `compilerOptions.types`?

* Using `compilerOptions.types` restricts TypeScript to only the listed types.
* Triple-slash references allow TypeScript to:

  * Use all available types in the workspace
  * Add support for Svelte and Vite types without limiting others

This approach keeps type handling flexible and more developer-friendly.

---

### Why include `.vscode/extensions.json`?

* Instead of just suggesting extensions in documentation, this file:

  * Automatically prompts users in VS Code to install recommended extensions
* This improves onboarding and ensures a consistent development setup.

---

### Why is `allowJs` enabled?

* Setting `allowJs: false` blocks `.js` files but **does not stop JavaScript usage inside `.svelte` files**
* It would also force `checkJs: false`, leading to:

  * Poor type-checking
  * Inconsistent code quality

Keeping `allowJs: true`:

* Supports mixed TypeScript + JavaScript projects
* Maintains better overall type-checking

---

### Why isn’t HMR preserving component state?

HMR (Hot Module Replacement) can sometimes behave unpredictably when preserving state.

Because of this:

* State preservation is disabled by default in Svelte HMR tools
* This avoids confusing or inconsistent behavior during development



If you want, I can also convert this into **README format**, **presentation slides**, or **exam notes** 👍
