# Project Summary

## Overview of Languages, Frameworks, and Main Libraries Used
This project is primarily built using TypeScript and Rust. The frontend is developed with React (as indicated by the `.tsx` files) and utilizes Vite as the build tool. The backend is developed with Rust, leveraging the Tauri framework for building cross-platform applications. The project also utilizes various libraries and frameworks such as:

- **TypeScript**: For type-safe JavaScript development.
- **React**: For building user interfaces.
- **Vite**: As a modern frontend build tool.
- **Tauri**: For building desktop applications with web technologies.
- **Rust**: For backend development.

## Purpose of the Project
The project aims to create a cross-platform application that likely serves as a dashboard or management tool, given the presence of multiple pages like `DashboardPage`, `LogPage`, and `SettingsPage`. It also includes components for proxy handling, suggesting functionality related to API management or network communication.

## List of Build/Configuration/Project Files
- `/package.json`: Configuration file for npm dependencies and scripts.
- `/pnpm-lock.yaml`: Lockfile for pnpm package manager, ensuring consistent installations.
- `/pnpm-workspace.yaml`: Configuration for managing multiple packages in a pnpm workspace.
- `/src-tauri/Cargo.toml`: Manifest file for Rust project dependencies and settings.
- `/src-tauri/Cargo.lock`: Lockfile for Rust dependencies.
- `/src-tauri/build.rs`: Build script for configuring the Rust project.
- `/src-tauri/src-tauri/tauri.conf.json`: Configuration file for Tauri application settings.
- `/tsconfig.json`: TypeScript configuration file.
- `/tsconfig.node.json`: TypeScript configuration file for Node.js.

## Source Files Location
The source files can be found in the following directories:
- `/src`: Contains the main source files for the frontend application.
  - `/src/components`: Contains React components.
  - `/src/i18n`: Contains internationalization files.
  - `/src/lib`: Contains utility functions and libraries.
  - `/src/pages`: Contains different pages of the application.
- `/src-tauri/src`: Contains the Rust source files for the backend.
  - `/src-tauri/src/commands`: Contains command implementations.
  - `/src-tauri/src/database`: Contains database-related files.
  - `/src-tauri/src/proxy`: Contains proxy-related files.

## Documentation Files Location
Documentation files are located in the root directory:
- `/GUIDE.md`: General guide for the project.
- `/GUIDE_CN.md`: Chinese version of the guide.
- `/PLAN.md`: Project planning document.
- `/README.md`: Main README file providing an overview of the project.
- `/README_CN.md`: Chinese version of the README file.
