{
  "name": "earnix-telegram-app",
  "version": "1.0.0",
  "private": true,
  "description": "Earnix (ENX) Telegram tap-to-earn Mini App",
  "main": "server.js",
  "engines": {
    "node": ">=20"
  },
  "scripts": {
    "start": "node server.js",
    "db:init": "node database.js",
    "check": "node --check server.js && node --check database.js"
  },
  "dependencies": {
    "express": "^4.21.2",
    "pg": "^8.13.1"
  }
}
