
![fractal-2026-01-22_19-40-42](https://github.com/user-attachments/assets/6cd67de3-64a9-4cee-93f1-f3237eeaaeb9)

# Prerequisites
- Node.js (v12 or later)
- npm (or yarn)

# Installation
1. `git clone https://github.com/rbrnka/fractal-traveler.git`
2. `cd fractal-traveler`
3. `npm install`

# Usage
- `npm run start` to serve via local webserver and run the app (`localhost:8080`)
- `npm run build` for production build (minified files, FTP deploy without maps using .env configuration)
- `npm run dev-nowatch` for local build without watch mode (incl. source maps)
- `npm run dev-watch` for local build with watch mode (incl. source maps)
- `npm run test` to run test suites
- `npm run docs` to generate JSDoc documentation
- `npm run palette-editor` to serve palette editor via npx (`localhost:3030`)
> Check `package.json` for all build configurations

# Config files
- src/config/*
- src/global/constants.js

- Full documentation is available [here](https://fractal.brnka.com/docs/).
- Also, check out open [issues](https://github.com/rbrnka/fractal-traveler/issues) and feel free to chime in!