# GitHub Users Browser (Spartans React Task)

A React and Redux-Saga app that lists GitHub users, searches for a user by username and shows a selected user's public repositories using the GitHub REST API. Built in October 2020 as a React.js task.

![React](https://img.shields.io/badge/React-16.13-61DAFB?logo=react&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-4-764ABC?logo=redux&logoColor=white)
![Redux-Saga](https://img.shields.io/badge/Redux--Saga-1.1-999999?logo=reduxsaga&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4.5-7952B3?logo=bootstrap&logoColor=white)

## Features

- Home page that loads the first 20 GitHub users.
- Search by exact username (button or Enter key) and a reset button.
- User cards with avatar; clicking a card opens that user's repositories (up to 10).
- Repository cards with name, description, license, clone URL, stars, watchers, forks and creation date.
- Loading spinner, API error messages (status code and message) and a 404 page.
- Lazy-loaded routes with `React.lazy` and `Suspense`.

## Tech stack

| Area | Technologies |
| --- | --- |
| UI | React 16.13 (Create React App 3.4), Reactstrap 8, Bootstrap 4.5, animate.css 4, react-icons, CSS Modules |
| State | Redux 4, React Redux 7, Redux-Saga 1.1 |
| Routing and data | React Router 5, Axios (GitHub REST API v3) |

## Getting started

Prerequisites: Node.js with npm.

```bash
git clone https://github.com/Danilo3110/spartans-react-task.git
cd spartans-react-task
npm install
npm start       # development server on http://localhost:3000 (PORT is set in .env)
```

Production build:

```bash
npm run build
```

The app calls the GitHub API without authentication, so GitHub's rate limit for unauthenticated requests applies.

## Project structure

```text
src/
  api/          Axios wrapper for https://api.github.com
  components/   Loading, Page404, RepoCard, Search, UserCard, Functions (date formatting, error handling)
  containers/   DefaultLayout (search and user list), UsersContainer, ReposContainer
  store/        Redux actions, reducers and sagas
  App.js        Routes: /, /repos, /404
```

## Background

Built in October 2020 as a React.js task. Kept as a record of earlier work and not actively maintained.

## License

No license has been specified; all rights reserved by the author.
