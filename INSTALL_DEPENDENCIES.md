# How to Install Dependencies for a New Project

This guide shows you how to install all dependencies for a new project using the same structure as this portfolio website.

## 🚀 Quick Start (Easiest Method)

### Option 1: Copy package.json and Install

1. **Copy the `package.json` file** from this project to your new project folder
2. **Update the project details** in `package.json`:
   - Change `name` to your project name
   - Change `description` to your project description
   - Change `author` to your name
3. **Open terminal/command prompt** in your new project folder
4. **Run the installation command**:

```bash
npm install
```

This will automatically install all 17 dev dependencies listed in `package.json`.

---

## 📦 Step-by-Step Installation Guide

### Step 1: Initialize Your New Project

```bash
# Navigate to your new project folder
cd path/to/your/new-project

# Initialize npm (if you don't have package.json yet)
npm init -y
```

### Step 2: Install All Dependencies

#### Method A: Install All at Once (Recommended)

Copy the `devDependencies` section from this project's `package.json` to your new project's `package.json`, then run:

```bash
npm install
```

#### Method B: Install Individually

If you prefer to install packages one by one or in groups:

```bash
# CSS Processing Tools
npm install --save-dev postcss postcss-cli autoprefixer cssnano

# CSS Purging
npm install --save-dev purgecss @fullhuman/postcss-purgecss

# JavaScript Tools
npm install --save-dev terser eslint

# CSS Linting & Formatting
npm install --save-dev stylelint stylelint-config-standard prettier

# Image Optimization
npm install --save-dev imagemin imagemin-cli imagemin-mozjpeg imagemin-pngquant imagemin-svgo

# Development Server
npm install --save-dev live-server
```

#### Method C: Single Command Installation

Copy and paste this entire command:

**For Windows (PowerShell/CMD):**
```bash
npm install --save-dev @fullhuman/postcss-purgecss autoprefixer cssnano eslint imagemin imagemin-cli imagemin-mozjpeg imagemin-pngquant imagemin-svgo live-server postcss postcss-cli prettier purgecss stylelint stylelint-config-standard terser
```

**For Linux/Mac (Terminal):**
```bash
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
```

### Step 3: Verify Installation

After installation, verify that all packages are installed:

```bash
# Check installed packages
npm list --depth=0

# Or check if node_modules folder exists
ls node_modules  # Linux/Mac
dir node_modules  # Windows
```

---

## 🔧 Complete package.json Template

If you're starting from scratch, here's a complete `package.json` template:

```json
{
  "name": "your-project-name",
  "version": "1.0.0",
  "description": "Your project description",
  "main": "Index.html",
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
  },
  "keywords": [
    "your",
    "keywords"
  ],
  "author": "Your Name",
  "license": "MIT",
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
  },
  "browserslist": [
    "> 1%",
    "last 2 versions",
    "not dead"
  ]
}
```

---

## 📋 Dependency List Breakdown

### Build & Optimization Tools
- **postcss** (^8.4.32) - CSS transformation tool
- **postcss-cli** (^10.1.0) - PostCSS command-line interface
- **autoprefixer** (^10.4.16) - Automatically adds vendor prefixes
- **cssnano** (^6.0.1) - CSS minification
- **purgecss** (^5.0.0) - Remove unused CSS
- **@fullhuman/postcss-purgecss** (^5.0.0) - PurgeCSS PostCSS plugin
- **terser** (^5.24.0) - JavaScript minification

### Code Quality Tools
- **eslint** (^8.55.0) - JavaScript linting
- **stylelint** (^15.11.0) - CSS linting
- **stylelint-config-standard** (^34.0.0) - Standard Stylelint config
- **prettier** (^3.1.1) - Code formatter

### Image Optimization
- **imagemin** (^8.0.1) - Image optimization
- **imagemin-cli** (^7.0.0) - ImageMin CLI
- **imagemin-mozjpeg** (^10.0.0) - JPEG optimization
- **imagemin-pngquant** (^9.0.2) - PNG optimization
- **imagemin-svgo** (^3.0.2) - SVG optimization

### Development Tools
- **live-server** (^1.2.2) - Development server with live reload

---

## ⚠️ Troubleshooting

### Issue: npm install fails

**Solution:**
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json  # Linux/Mac
rmdir /s node_modules & del package-lock.json  # Windows

# Try installing again
npm install
```

### Issue: Permission errors (Linux/Mac)

**Solution:**
```bash
# Don't use sudo with npm install
# Instead, fix npm permissions:
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
```

### Issue: Version conflicts

**Solution:**
```bash
# Install exact versions
npm install --save-dev --save-exact package-name@version

# Or update to latest compatible versions
npm update
```

### Issue: Missing peer dependencies

**Solution:**
```bash
# Install missing peer dependencies
npm install --save-dev missing-package-name
```

---

## ✅ Verification Checklist

After installation, verify everything works:

- [ ] `node_modules/` folder exists
- [ ] `package-lock.json` file created
- [ ] All 17 packages installed (check with `npm list --depth=0`)
- [ ] Can run `npm run dev` (starts development server)
- [ ] Can run `npm run build` (builds project)
- [ ] Can run `npm run lint:css` (CSS linting works)
- [ ] Can run `npm run lint:js` (JavaScript linting works)

---

## 🎯 Quick Reference Commands

```bash
# Install all dependencies
npm install

# Install a specific package
npm install --save-dev package-name

# Update all packages
npm update

# Check outdated packages
npm outdated

# View installed packages
npm list --depth=0

# Uninstall a package
npm uninstall package-name

# Install from package-lock.json (exact versions)
npm ci
```

---

## 📝 Notes

- All dependencies are **devDependencies** (only needed during development)
- No **dependencies** are required (no runtime dependencies)
- Use `npm ci` for production builds (faster, uses package-lock.json)
- Always commit `package-lock.json` to version control
- Never commit `node_modules/` folder (add to `.gitignore`)

---

## 🔗 Next Steps

After installing dependencies:

1. Copy configuration files (`.eslintrc.json`, `.stylelintrc.json`, etc.)
2. Create directory structure (`js/`, `styles/`, `Images/`)
3. Create source files (`Index.html`, `js/main.js`, `styles/styles.css`)
4. Run `npm run dev` to start development server
5. Run `npm run build` to build for production

For complete setup instructions, see `PROJECT_SETUP.md`.

