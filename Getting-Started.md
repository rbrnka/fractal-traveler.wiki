Visit https://fractal.brnka.com/

or deploy your own:

### Prerequisites
- Node.js (v12 or later)
- npm (or yarn)

### Installation
1. `git clone https://github.com/yourusername/fractal-traveler.git`
2. `cd fractal-traveler`
3. `npm install`

### Usage
- `npm run start` to start localhost webserver and run the app (`localhost:8080`)
- `npm run build` for production build (minified files, FTP deploy without maps using .env configuration)
- `npm run dev-nowatch` for local build without watch mode (incl. source maps)
- `npm run dev-watch` for local build with watch mode (incl. source maps)
- `npm run test` to run test suites
- `jsdoc -r ./src/ ./README.md -d ./doc/ ` to build documentation