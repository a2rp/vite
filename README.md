# Vite Notes

![vite notes overview](screenshot.png)

A practical, beginner-friendly course for learning Vite from project setup through configuration, plugins, production builds, deployment, and advanced integrations. It focuses on understanding the workflow, not memorizing configuration values.

> **Progress:** 34 of 34 lessons completed. Completed lessons include explanations, examples, exercises, challenges, answers, and references.
> **Audit:** Every lesson includes exercises, challenges with answer guidance, and references.

## Who this is for

These notes are for learners who know basic HTML, CSS, and JavaScript and want to build or maintain modern frontend projects. You do not need prior Vite experience. Basic terminal use, ES module imports, and package-manager familiarity are useful; the setup lessons introduce the project workflow gradually.

## What you will learn

- Create and run Vite projects, understand the source tree, and use the CLI confidently.
- Work with HTML, JavaScript/TypeScript, CSS, assets, framework plugins, and environment variables.
- Configure the development server, module resolution, plugins, dependency optimization, and builds.
- Publish static sites and libraries, integrate with backends, and understand SSR workflows.
- Diagnose common issues, improve performance, and upgrade projects safely.

## How to study

1. Read lessons in order the first time; later, use the contents list as a reference.
2. Type examples into a small project instead of only reading them.
3. Attempt each exercise before opening its answer, then change one value and observe the result.
4. Check documentation for your installed Vite version when an option or default may have changed.
5. Keep secrets on a server. Any variable exposed to browser code must be treated as public.

## Prerequisites and setup

Install a supported Node.js version and a package manager, then create a project using the official Vite guide. A typical project provides scripts such as `dev`, `build`, and `preview`; inspect `package.json` because templates and scripts vary. Do not copy version-specific configuration blindly from an old tutorial.

```sh
npm create vite@latest
cd your-project
npm install
npm run dev
npm run build
npm run preview
```

## Course contents

| Lesson | Topic | Status |
| --- | --- | --- |
| [Vite Overview and Development Model](lessons/001-vite-overview-and-development-model.md) | Vite Overview and Development Model | Complete |
| [Prerequisites and Project Setup](lessons/002-prerequisites-and-project-setup.md) | Prerequisites and Project Setup | Complete |
| [Project Structure and the HTML Entry](lessons/003-project-structure-and-html-entry.md) | Project Structure and the HTML Entry | Complete |
| [CLI Commands and npm Scripts](lessons/004-cli-commands-and-npm-scripts.md) | CLI Commands and npm Scripts | Complete |
| [Development Server and Hot Module Replacement](lessons/005-development-server-and-hot-module-replacement.md) | Development Server and Hot Module Replacement | Complete |
| [JavaScript Modules and TypeScript](lessons/006-javascript-modules-and-typescript.md) | JavaScript Modules and TypeScript | Complete |
| [CSS Imports and Preprocessors](lessons/007-css-imports-and-preprocessors.md) | CSS Imports and Preprocessors | Complete |
| [Static Assets and the Public Directory](lessons/008-static-assets-and-public-directory.md) | Static Assets and the Public Directory | Complete |
| [Frameworks, JSX, and Official Plugins](lessons/009-frameworks-jsx-and-official-plugins.md) | Frameworks, JSX, and Official Plugins | Complete |
| [Dependencies and Package Managers](lessons/010-dependencies-and-package-managers.md) | Dependencies and Package Managers | Complete |
| [Vite Configuration Fundamentals](lessons/011-vite-configuration-fundamentals.md) | Vite Configuration Fundamentals | Complete |
| [Modes, Environment Variables, and Secrets](lessons/012-modes-environment-variables-and-secrets.md) | Modes, Environment Variables, and Secrets | Complete |
| [Path Aliases and Module Resolution](lessons/013-path-aliases-and-module-resolution.md) | Path Aliases and Module Resolution | Complete |
| [Server Options, Proxy, and HTTPS](lessons/014-server-options-proxy-and-https.md) | Server Options, Proxy, and HTTPS | Complete |
| [Multi-Page Applications](lessons/015-multi-page-applications.md) | Multi-Page Applications | Complete |
| [Plugin System and Plugin Authoring](lessons/016-plugin-system-and-plugin-authoring.md) | Plugin System and Plugin Authoring | Complete |
| [Dependency Optimization and Caching](lessons/017-dependency-optimization-and-caching.md) | Dependency Optimization and Caching | Complete |
| [Production Build and Output Options](lessons/018-production-build-and-output-options.md) | Production Build and Output Options | Complete |
| [Assets, Code Splitting, and Preloading](lessons/019-assets-code-splitting-and-preloading.md) | Assets, Code Splitting, and Preloading | Complete |
| [Library Mode and Publishing Packages](lessons/020-library-mode-and-publishing-packages.md) | Library Mode and Publishing Packages | Complete |
| [Web Workers and Worker Builds](lessons/021-web-workers-and-worker-builds.md) | Web Workers and Worker Builds | Complete |
| [Server-Side Rendering Fundamentals](lessons/022-server-side-rendering-fundamentals.md) | Server-Side Rendering Fundamentals | Complete |
| [Backend Integration and Build Manifest](lessons/023-backend-integration-and-build-manifest.md) | Backend Integration and Build Manifest | Complete |
| [Previewing and Deploying Vite Apps](lessons/024-previewing-and-deploying-vite-apps.md) | Previewing and Deploying Vite Apps | Complete |
| [Base Paths and Static Hosting](lessons/025-base-paths-and-static-hosting.md) | Base Paths and Static Hosting | Complete |
| [Performance and Build Optimization](lessons/026-performance-and-build-optimization.md) | Performance and Build Optimization | Complete |
| [Testing and Tooling Integration](lessons/027-testing-and-tooling-integration.md) | Testing and Tooling Integration | Complete |
| [Monorepos and Workspaces](lessons/028-monorepos-and-workspaces.md) | Monorepos and Workspaces | Complete |
| [Accessibility, Security, and Content Security Policy](lessons/029-accessibility-security-and-content-security-policy.md) | Accessibility, Security, and Content Security Policy | Complete |
| [Debugging and Common Troubleshooting](lessons/030-debugging-and-common-troubleshooting.md) | Debugging and Common Troubleshooting | Complete |
| [Migration and Upgrade Guidance](lessons/031-migration-and-upgrade-guidance.md) | Migration and Upgrade Guidance | Complete |
| [JavaScript API and Programmatic Usage](lessons/032-javascript-api-and-programmatic-usage.md) | JavaScript API and Programmatic Usage | Complete |
| [Advanced Recipes and Capstone Project](lessons/033-advanced-recipes-and-capstone-project.md) | Advanced Recipes and Capstone Project | Complete |
| [Glossary and Reference Checklists](lessons/034-glossary-and-reference-checklists.md) | Glossary and Reference Checklists | Complete |

## Version awareness

Vite evolves, and plugin compatibility or defaults can change between major versions. Examples teach concepts; confirm exact options against the docs for the version in `package.json`. Version-sensitive behavior is called out where it matters.

## References

- [Official Vite Guide](https://vite.dev/guide/)
- [Official Vite Configuration Reference](https://vite.dev/config/)
- [MDN Web Docs](https://developer.mozilla.org/) for browser, HTML, CSS, and JavaScript fundamentals
- [Node.js documentation](https://nodejs.org/docs/latest/api/) for runtime details
