# react-c9book

React frontend for **c9book**, a personal notes app: sign up, log in, and add/edit/delete your own notes. Backend API: [react-c9book-backend](https://github.com/c9hariom/react-c9book-backend).

## Stack
React (Create React App), React Router, Context API for state, Bootstrap-style UI.

## Run locally
1. Start the backend (see its README) on `http://localhost:5000`.
2. Then:
```bash
npm install
npm start   # http://localhost:3000
```
The API host is hardcoded in `src/context/notes/NoteState.js`, `Login.js` and `Signup.js`.
