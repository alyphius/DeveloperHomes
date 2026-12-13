# DeveloperHomes

DeveloperHomes is a developer community platform built with Node.js, Express, MySQL, HTML, CSS, and JavaScript.

## Features
- User registration and login
- User profiles
- Project sharing
- Community posts and comments
- Code snippet management
- Admin dashboard
- Role-based access control
- Responsive design

## Technologies
- Node.js and Express
- MySQL
- HTML, CSS, JavaScript
- bcryptjs and express-session

## Installation

1. Install dependencies:

```bash
npm install
```

2. Import `database/schema.sql` into MySQL.

3. Create a `.env` file with your database credentials and `SESSION_SECRET`.

4. Create the owner account:

```bash
node create-owner.js
```

5. Start the application:

```bash
npm start
```

6. Open `http://localhost:3000`.

## API Health Check

`http://localhost:3000/api/health`

## License

No license file is currently included.