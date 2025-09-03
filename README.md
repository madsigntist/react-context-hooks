# React Context, Hooks, and Reducers Fundamentals

This project is a hands-on exploration of key React concepts: Context API, Hooks, and Reducers. It contains three separate apps, each demonstrating different aspects of state management and component communication in React.

## Project Structure

- **booklist/**: Demonstrates Context API and Reducer for managing a book list.
- **contextapp/**: Explores multiple contexts (Auth, Book, Theme) and context composition, with custom hooks for toggling themes and authentication.
- **hooksreactapp/**: Focuses on using React Hooks (`useState`, `useEffect`, `useContext`) for managing a song list.

## Key Concepts

### 1. Context API
- Provides a way to pass data through the component tree without having to pass props down manually at every level.
- Used for global state like theme, authentication, or shared data (e.g., book list).

### 2. Reducers
- The `useReducer` hook is used for complex state logic and state transitions.
- In `booklist`, the reducer manages actions like adding or removing books.

### 3. Hooks
- `useState` for local state management.
- `useEffect` for side effects (e.g., fetching data, updating document title).
- `useContext` for consuming context values.
- Custom hooks for reusable logic (e.g., theme toggling).

## How to Run

1. Navigate to any app folder (e.g., `booklist/`).
2. Install dependencies:
   ```powershell
   npm install
   ```
3. Start the development server:
   ```powershell
   npm start
   ```
4. Open your browser to `http://localhost:3000` to view the app.

## Learning Outcomes
- Understand how to set up and use React Context for global state.
- Learn to manage state transitions with reducers.
- Use hooks for state, effects, and context consumption.
- Structure React apps for scalability and maintainability.

## Folder Overview

- `public/`: Static assets and HTML template.
- `src/`: Main source code.
  - `components/`: Reusable UI components.
  - `context/` or `contexts/`: Context providers and logic.
  - `reducers/`: Reducer functions for state management.

## Customization
Feel free to extend the apps, add new features, or refactor components to deepen your understanding of React fundamentals.

---

Created for educational purposes to master React Context, Hooks, and Reducers.
