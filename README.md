# Express Server Template 🚀 (TypeScript Ready)

A simple and reusable Express.js server template with full TypeScript configuration to kickstart your backend projects without writing the basic setup every time.

## Features

* ⚡ Minimal Express server setup with TypeScript
* 📁 Clean and scalable project structure
* 🌐 Ready-to-use HTTP server
* 🔧 Fully configured TypeScript environment
* 🔄 Hot reload with Nodemon / ts-node-dev
* 🚀 Perfect for starting modern Node.js backend projects

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
```

### 2. Navigate to the project

```bash
cd <your-repo-name>
```

### 3. Install dependencies

```bash
npm install
```

### 4. Run the server

#### Development (with hot reload)

```bash
npm run dev
```

#### Production build

```bash
npm run build
npm start
```

## Project Structure

```text
.
├── src
│   └── server.ts
├── dist
├── package.json
├── tsconfig.json
├── nodemon.json
└── README.md
```

## TypeScript Configuration

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "rootDir": "./src",
    "outDir": "./dist",
    "esModuleInterop": true,
    "strict": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true
  },
  "include": ["src"],
  "exclude": ["node_modules"]
}
```

### nodemon.json

```json
{
  "watch": ["src"],
  "ext": "ts",
  "exec": "ts-node ./src/server.ts"
}
```

## Example Server (src/server.ts)

```ts
import express, { Request, Response } from "express";

const app = express();
const PORT = 3000;

app.get("/", (req: Request, res: Response) => {
  res.send("Hello ji....");
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

## Example Response

Open your browser and visit:

```
http://localhost:3000
```

Example output:

```text
Hello ji....
```

## Customize

Use this template as the starting point for:

* REST APIs
* Authentication systems
* CRUD applications
* Full-stack MERN backends
* Any Express.js project with TypeScript

## Tech Stack

* Node.js
* Express.js
* TypeScript

## Contributing

Feel free to fork this repository, improve it, and submit a pull request.

## License

This project is licensed under the MIT License.

---

⭐ If you found this template useful, consider giving the repository a star!
