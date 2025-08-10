# 📦 Package Manager Command Cheatsheet

This README contains frequently used commands for **npm**, **pnpm**, and **yarn** — covering both basic and advanced use cases for a Senior Engineer.

---

## **📌 npm Commands**
```bash
# Install dependencies
npm install

# Install specific package
npm install <package>

# Install specific package version
npm install <package>@<version>

# Install globally
npm install -g <package>

# Uninstall package
npm uninstall <package>

# Update all packages
npm update

# Update specific package
npm update <package>

# List installed packages
npm list
npm list -g --depth=0

# Run script from package.json
npm run <script>

# Check for outdated packages
npm outdated

# Clear npm cache
npm cache clean --force

# Init new project
npm init -y

# Audit packages for security issues
npm audit
npm audit fix
```

---

## **📌 pnpm Commands**
```bash
# Install dependencies
pnpm install

# Install specific package
pnpm add <package>

# Install specific package version
pnpm add <package>@<version>

# Install globally
pnpm add -g <package>

# Uninstall package
pnpm remove <package>

# Update all packages
pnpm update

# Update specific package
pnpm update <package>

# List installed packages
pnpm list
pnpm list -g --depth=0

# Run script from package.json
pnpm run <script>

# Check for outdated packages
pnpm outdated

# Clear pnpm store
pnpm store prune

# Init new project
pnpm init

# Audit packages for security issues
pnpm audit
```

---

## **📌 yarn Commands**
```bash
# Install dependencies
yarn install

# Install specific package
yarn add <package>

# Install specific package version
yarn add <package>@<version>

# Install globally
yarn global add <package>

# Uninstall package
yarn remove <package>

# Update all packages
yarn upgrade

# Update specific package
yarn upgrade <package>

# List installed packages
yarn list
yarn global list

# Run script from package.json
yarn run <script>

# Check for outdated packages
yarn outdated

# Clear yarn cache
yarn cache clean

# Init new project
yarn init -y

# Audit packages for security issues
yarn audit
```
# Npm-Yarn-Pnpm-cheatsheet
