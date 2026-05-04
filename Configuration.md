# Development Environment: Legacy Support on Apple Silicon
## Overview
This repository contains a legacy Node.js project (React v15, Webpack v4). Due to the project's age and dependencies on older binaries (e.g., Electron v1.8.7), special configuration is required to run this on ***Apple Silicon (ARM64)*** hardware.

Prerequisites
- Hardware: Apple Silicon (***M1/M2/M3/M4/M5 series***).  

- System: Rosetta 2 must be installed on macOS.

- Environment: Node.js (Current project running v25.8.2).  

## Installation Guide
1\. Enable Intel Emulation

The project utilizes legacy binaries that do not have native ARM64 support. You must use the `arch` command to run the terminal in x86_64 mode.  

```Bash
# Enter an Intel-emulated Zsh shell
arch -x86_64 zsh

# Verify architecture (should return i386 or x86_64)
arch
```
2\. Clean Install

To prevent "Metadata fetch" errors and architecture mismatches from previous failed attempts, perform a clean sweep of the environment.

```Bash
# Remove existing artifacts
rm -rf node_modules package-lock.json
```
3\. Dependency Resolution

This project contains upstream dependency conflicts (notably `axios` and `axios-mock-adapter`). Furthermore, older Electron install scripts will fail on ARM64 kernels.

To resolve this, run the installation with specific flags:

```Bash
npm install --legacy-peer-deps --ignore-scripts
```
- `--legacy-peer-deps`: Ignores strict peer dependency conflicts to allow the tree to resolve.  

- `--ignore-scripts`: Prevents the execution of post-install scripts that attempt to download non-existent ARM64 binaries for legacy packages.

## Local Development
After a successful installation, verify the presence of the `express` module:

```Bash
ls node_modules/express
```
To start the development server, ensure you are still within the x86_64 shell:

```Bash
node server.js
```
Troubleshooting
- Missing Module 'express': This typically occurs if `npm install` crashed prematurely due to an Electron 404 error. Ensure you use the `--ignore-scripts` flag.

- ERRESOLVE: If the dependency tree fails to build, verify you have deleted the `package-lock.json` and are using the `--legacy-peer-deps` flag.  
