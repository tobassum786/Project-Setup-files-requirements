# Project Structure Setup Guide

This document outlines everything needed to replicate this project structure for a new project.

## 📋 Prerequisites

- **Node.js** (v14 or higher recommended)
- **npm** (comes with Node.js) or **yarn**
- **Git** (for version control)

## 📁 Required Files & Structure

### Core Configuration Files

1. **package.json** - Node.js dependencies and scripts
2. **package-lock.json** - Locked dependency versions (auto-generated)
3. **.gitignore** - Git ignore rules
4. **README.md** - Project documentation

### Build Configuration Files

5. **webpack.config.js** - Webpack bundler configuration
6. **postcss.config.js** - PostCSS configuration (CSS processing)
7. **purgecss.config.js** - PurgeCSS configuration (CSS purging)
8. **build.js** - Main build script
9. **build-simple.js** - Simplified build script (optional)
10. **build-standalone.js** - Standalone build script (optional)
11. **build.bat** - Windows batch build script (optional)
12. **deploy.sh** - Deployment script (optional)

### Code Quality Configuration Files

13. **.eslintrc.json** - ESLint configuration (JavaScript linting)
14. **.stylelintrc.json** - Stylelint configuration (CSS linting)
15. **.prettierrc** - Prettier configuration (code formatting)

### Source Files Structure

```
project-root/
├── Index.html          # Main HTML file
├── js/
│   └── main.js        # Main JavaScript file
├── styles/
│   └── styles.css     # Main stylesheet
├── Images/            # Image assets directory
│   ├── blog images/
│   ├── favicon/
│   ├── projects/
│   └── web__assest/
└── scripts/
    └── optimize-images.js  # Image optimization script
```

### Generated/Build Files (not committed)

- **dist/** - Build output directory (generated)
- **node_modules/** - Dependencies (generated)
- **styles/styles.purged.css** - Purged CSS (generated)

## 📦 Required npm Dependencies

### DevDependencies (from package.json)

```json
{
  "devDependencies": {
    "@fullhuman/postcss-purgecss": "^5.0.0",
    "autoprefixer": "^10.4.16",
    "cssnano": "^6.0.1",
    "eslint": "^8.55.0",
    "imagemin": "^8.0.1",
    "imagemin-cli": "^7.0.0",
    "imagemin-mozjpeg": "^10.0.0",
    "imagemin-pngquant": "^9.0.2",
    "imagemin-svgo": "^3.0.2",
    "live-server": "^1.2.2",
    "postcss": "^8.4.32",
    "postcss-cli": "^10.1.0",
    "prettier": "^3.1.1",
    "purgecss": "^5.0.0",
    "stylelint": "^15.11.0",
    "stylelint-config-standard": "^34.0.0",
    "terser": "^5.24.0"
  }
}
```

### Additional Webpack Dependencies (if using webpack.config.js)

- `webpack` - Module bundler
- `webpack-cli` - Webpack CLI
- `mini-css-extract-plugin` - Extract CSS to files
- `css-minimizer-webpack-plugin` - CSS minification
- `terser-webpack-plugin` - JavaScript minification
- `purgecss-webpack-plugin` - PurgeCSS webpack plugin
- `css-loader` - CSS loader for webpack
- `postcss-loader` - PostCSS loader
- `babel-loader` - Babel loader for JS transpilation
- `@babel/core` - Babel core
- `@babel/preset-env` - Babel preset
- `glob` - File pattern matching

## 🚀 Setup Steps

### 1. Initialize Project

```bash
# Create new directory
mkdir my-new-project
cd my-new-project

# Initialize npm project
npm init -y

# Initialize git repository
git init
```

### 2. Install Dependencies

```bash
# Install all dev dependencies
npm install --save-dev \
  @fullhuman/postcss-purgecss \
  autoprefixer \
  cssnano \
  eslint \
  imagemin \
  imagemin-cli \
  imagemin-mozjpeg \
  imagemin-pngquant \
  imagemin-svgo \
  live-server \
  postcss \
  postcss-cli \
  prettier \
  purgecss \
  stylelint \
  stylelint-config-standard \
  terser

# If using webpack, also install:
npm install --save-dev \
  webpack \
  webpack-cli \
  mini-css-extract-plugin \
  css-minimizer-webpack-plugin \
  terser-webpack-plugin \
  purgecss-webpack-plugin \
  css-loader \
  postcss-loader \
  babel-loader \
  @babel/core \
  @babel/preset-env \
  glob
```

### 3. Create Directory Structure

```bash
# Create source directories
mkdir -p js styles Images scripts

# Create subdirectories for images
mkdir -p Images/blog\ images Images/favicon Images/projects Images/web__assest
```

### 4. Copy Configuration Files

Copy these configuration files from this project:
- `.eslintrc.json`
- `.stylelintrc.json`
- `.prettierrc`
- `.gitignore`
- `webpack.config.js` (if using webpack)
- `postcss.config.js`
- `purgecss.config.js`
- `build.js`
- `package.json` (update name, description, author)

### 5. Update package.json

Update the following fields in `package.json`:
- `name` - Your project name
- `description` - Project description
- `author` - Your name
- `main` - Entry point (usually `Index.html`)
- `scripts` - Keep the same scripts or customize

### 6. Create Source Files

- Create `Index.html` - Your main HTML file
- Create `js/main.js` - Your main JavaScript file
- Create `styles/styles.css` - Your main stylesheet
- Add images to `Images/` directory

### 7. Create Build Scripts

- Copy `build.js` and customize if needed
- Copy `scripts/optimize-images.js` if using image optimization

## 🔧 Configuration File Templates

### .eslintrc.json
```json
{
  "env": {
    "browser": true,
    "es2021": true,
    "node": true
  },
  "extends": ["eslint:recommended"],
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module"
  },
  "rules": {
    "indent": ["error", 2],
    "linebreak-style": ["error", "unix"],
    "quotes": ["error", "single"],
    "semi": ["error", "always"],
    "no-unused-vars": "warn",
    "no-console": "warn",
    "prefer-const": "error",
    "no-var": "error"
  },
  "globals": {
    "document": "readonly",
    "window": "readonly",
    "console": "readonly"
  }
}
```

### .stylelintrc.json
```json
{
  "extends": "stylelint-config-standard",
  "rules": {
    "indentation": 2,
    "string-quotes": "single",
    "no-duplicate-selectors": true,
    "color-hex-case": "lower",
    "color-hex-length": "short"
  }
}
```

### .prettierrc
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "bracketSpacing": true,
  "arrowParens": "avoid",
  "endOfLine": "lf"
}
```

### .gitignore
```
node_modules/
dist/
build/
*.min.js
*.min.css
styles/styles.purged.css
.env
.DS_Store
*.log
```

## 📝 npm Scripts Reference

```json
{
  "scripts": {
    "build": "node build.js",
    "build:simple": "node build-simple.js",
    "build:css": "purgecss --config purgecss.config.js",
    "build:js": "terser js/main.js -o dist/js/main.min.js --compress --mangle",
    "dev": "live-server --port=3000",
    "optimize-images": "node scripts/optimize-images.js",
    "lint:css": "stylelint styles/*.css",
    "lint:js": "eslint js/*.js",
    "csslint": "npm run lint:css",
    "format": "prettier --write .",
    "setup": "npm run csslint && npm run optimize-images",
    "clean": "rm -rf dist/ && rm -f styles/styles.purged.css",
    "preview": "npm run build && live-server dist --port=3001",
    "preview:simple": "npm run build:simple && live-server dist --port=3001"
  }
}
```

## ✅ Verification Checklist

- [ ] Node.js and npm installed
- [ ] All dependencies installed (`npm install`)
- [ ] All configuration files created
- [ ] Directory structure created
- [ ] Source files (HTML, CSS, JS) created
- [ ] `.gitignore` configured
- [ ] Build script works (`npm run build`)
- [ ] Dev server works (`npm run dev`)
- [ ] Linting works (`npm run lint:css`, `npm run lint:js`)
- [ ] Formatting works (`npm run format`)

## 🎯 Quick Start Command

```bash
# One command to set up everything (after copying config files)
npm install && npm run setup
```

## 📚 Additional Resources

- [PostCSS Documentation](https://postcss.org/)
- [PurgeCSS Documentation](https://purgecss.com/)
- [ESLint Documentation](https://eslint.org/)
- [Stylelint Documentation](https://stylelint.io/)
- [Prettier Documentation](https://prettier.io/)
- [Webpack Documentation](https://webpack.js.org/)

