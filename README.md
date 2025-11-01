# OneClickDZ API Node.js Usage

Express.js + TypeScript app for testing OneClickDZ API.

## Installation

```bash
npm install
```

## Configuration

Create a `.env` file:

```env
# Database Configuration
MONGODB_URI=mongodb://localhost:27017/baridi-payments

# Server Configuration
PORT=3000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
```

## Install the new dependencies and start the server:

```bash
npm install
npm run dev
```

## Usage

### Development
```bash
npm run dev
```

### Production
```bash
npm run build
npm start
```