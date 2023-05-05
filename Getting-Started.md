These are instructions to get the project running locally for development.

1. Clone the project locally.
   ```bash
   git clone https://github.com/Zhusufeng/auto-amigo-react.git
   ```
1. Get into the repo:
   ```bash
   cd auto-amigo-react
   ```
1. Download the packages.
   ```bash
   npm i
   ```
1. This uses a MySQL database. Create a database using Docker:
   ```bash
   docker create --name mysql_8.0_auto_amigo -p 3306:3306 -e MYSQL_ROOT_PASSWORD=your-password-here mysql:8.0
   ```
1. You will need to make sure you have installed the package, db-migrate, globally. (Do not use `sudo`).
   ```bash
   npm install -g db-migrate
   ```
1. Create a copy of example.env.local named .env. Fill out the file. <!-- TODO: mysql2 or db-migrate cannot find the env variables when inside of .env.local.  -->
1. Migrate the database up (to get the structure).
   ```bash
   db-migrate up
   ```
1. Seed the database.
   ```bash
   node db/seed.js
   ```
1. Run the project
   ```bash
   npm run dev
   ```
1. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result. You can start editing the page by modifying `pages/index.tsx`. The page auto-updates as you edit the file.