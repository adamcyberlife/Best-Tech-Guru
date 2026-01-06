# Deploying to Windows Server

This application is built with Node.js, Express, and React. To deploy it on a Windows Server, follow these steps:

## Prerequisites

1.  **Node.js**: Install the latest LTS version of Node.js from [nodejs.org](https://nodejs.org/).
2.  **Git**: Install Git for Windows from [git-scm.com](https://git-scm.com/).
3.  **PostgreSQL** (Optional): If you're using the database features, install PostgreSQL.

## Steps to Deploy

### 1. Get the Code
Download your project as a ZIP from Replit and extract it on your Windows Server, or use Git to clone it.

### 2. Install Dependencies
Open PowerShell or Command Prompt in the project folder and run:
```bash
npm install
```

### 3. Build the Application
Run the build script to compile the frontend and backend:
```bash
npm run build
```
This will create a `dist` folder containing the production-ready code.

### 4. Configure Environment Variables
Create a `.env` file in the root directory (or set them in Windows Environment Variables):
```env
PORT=5000
NODE_ENV=production
# If using a database:
# DATABASE_URL=postgres://user:password@localhost:5432/dbname
```

### 5. Start the Server
You can start the app directly:
```bash
npm start
```

### 6. (Recommended) Use a Process Manager
To keep the app running after you close the terminal, use `pm2`:
```bash
npm install -g pm2
pm2 start dist/index.cjs --name "my-app"
pm2 save
pm2 startup
```

### 7. IIS Reverse Proxy (Optional)
If you want to use a standard domain (e.g., `http://myapp.com`), install the **Application Request Routing (ARR)** and **URL Rewrite** modules for IIS to set up a reverse proxy to `http://localhost:5000`.
