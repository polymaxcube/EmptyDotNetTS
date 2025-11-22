# EmptyDotnNetCoreTS

A lightweight starter template for building a 3D or 2D game engine using:

- ASP.NET Core
- TypeScript
- Webpack
- Gulp (optional asset pipeline)

This project provides a clean baseline similar to the structure of BabylonJS projects, allowing you to quickly start building rendering loops, physics, input systems, or a full custom game engine.

---

## 📂 Project Structure

```
EmptyDotNetCoreTS/
├── Properties/
├── scripts/
├── src/
│ └── (TypeScript source files)
├── wwwroot/
│ ├── dist/ # Webpack output
│ ├── index.html
│
├── gulpfile.js
├── package.json
├── package-lock.json
├── tsconfig.json
├── webpack.config.js
│
├── Program.cs
├── EmptyDotnetCoreTS.csproj
├── appsettings.json
├── appsettings.Development.json
│
├── .gitattributes
└── .gitignore
```


---

## 🚀 Features

- ASP.NET Core hosting environment
- TypeScript + Webpack bundling
- Development mode with watch/build
- Clean separation of source and output
- Suitable for custom WebGL engine development
- Friendly structure for integrating BabylonJS or Three.js

---

## 🛠 Installation

Requirements:

- Node.js (v16+)
- .NET SDK (7 or 8)

Install dependencies:
```
npm install
```

---

## 🧪 Development Mode

Run Webpack in watch mode and start ASP.NET Core:

```
npm run dev
```

Open in browser: 

```
http://localhost:5000
```


---

## 🏗 Production Build

Output goes to:

```
wwwroot/dist/
```

---

## 🧩 Adding Game Code

Place all TypeScript code inside:

```
src/
```

Example:

```
src/main.ts
```


Update the Webpack entry file in `webpack.config.js` if needed.

---

## 🎮 Suggested Integrations

- BabylonJS
- Three.js
- Cannon.js / Oimo.js (physics)
- GSAP / Anime.js (animations)

---

## 📝 License

MIT License




