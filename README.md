# Restful Restaurants

A restaurant review site made of a React front-end and an Express REST API. Users can view a list of saved restaurants, add to that list, star their favorite restaurants, and leave comments about these places.

## Motivation

This is an off-platform learning project about building a REST API that connects the front-end and back-end of a restaurant review site. The front-end and some API routes (the `/restaurants` endpoints) were provided as starter code. The focus of the project is to add the remaining routes needed to handle starred restaurants and comments:

- get a specific starred restaurant
- add a restaurant to the list of starred restaurants
- delete a restaurant from the list of starred restaurants
- update the comment of a starred restaurant

## Features

- List, view, add, rename and delete restaurants.
- Star a restaurant (a restaurant can only be starred once).
- Unstar a restaurant.
- Add or edit a comment on a starred restaurant, with the option to cancel an unsaved edit.
- Data is kept in in-memory arrays that simulate a database, so it resets whenever the back-end restarts.

## Tech/framework used

**Built with:**

- JavaScript (ES6+); CommonJS modules in the back-end, ES modules and JSX in the front-end
- [Node.js](https://nodejs.org/) (no version is pinned; developed with v22)
- [Express](https://expressjs.com/) `^4.18.2`
- [React](https://react.dev/) `^18.2.0` with [Create React App](https://create-react-app.dev/) (`react-scripts` `5.0.1`)
- [uuid](https://github.com/uuidjs/uuid) `^9.0.0` for generating ids
- [cors](https://github.com/expressjs/cors) `^2.8.5`, [morgan](https://github.com/expressjs/morgan) `^1.10.0`, [cookie-parser](https://github.com/expressjs/cookie-parser) `^1.4.6`, [debug](https://github.com/debug-js/debug) `^4.3.4`
- [nodemon](https://nodemon.io/) `^2.0.22` (development server)

**Tested with:**

- Jest via `react-scripts test`
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) `^13.4.0`, `@testing-library/jest-dom` `^5.16.5` and `@testing-library/user-event` `^13.5.0`

## Sequence diagram

Editing the comment of a starred restaurant:

```mermaid
sequenceDiagram
    actor User
    participant UI as React front-end
    participant API as Express API
    participant DB as STARRED_RESTAURANTS (in memory)

    User->>UI: Click "Edit Comment", type, click "Save Comment"
    UI->>API: PUT /restaurants/starred/:id { newComment }
    API->>DB: find starred restaurant by id
    alt not found
        API-->>UI: 404
        UI-->>User: alert("Updating failed")
    else found
        API->>DB: set comment = newComment
        API-->>UI: 200
        UI-->>User: show the saved comment
    end
```

## Code style

No linter or formatter is configured for the back-end. The front-end uses the default Create React App ESLint configuration (`react-app` and `react-app/jest`, set in `frontend/package.json`). Commits follow the [Conventional Commits](https://www.conventionalcommits.org/) format (`feat:`, `fix:`, `chore:`).

## Installation

1. Clone the repository and move into it.
2. Install the back-end dependencies:

   ```bash
   cd backend
   npm install
   ```

3. Install the front-end dependencies:

   ```bash
   cd ../frontend
   npm install
   ```

4. No environment configuration or database is needed.
5. Start the back-end first. It listens on port `3000`:

   ```bash
   cd ../backend
   npm start
   ```

6. In a second terminal, start the front-end:

   ```bash
   cd frontend
   npm start
   ```

   The front-end calls the API at `http://localhost:3000` (set in `frontend/src/api/index.js`). Because the back-end already uses port 3000, Create React App will ask to use another port, usually 3001. Accept it.

## Tests

The tests are in the front-end:

```bash
cd frontend
npm test
```

The only test in the repository is the default Create React App test (`frontend/src/App.test.js`), which looks for a "learn react" link and does not reflect this application. The back-end has no tests.

## Usage examples

Open the front-end in your browser (usually http://localhost:3001) to add, rename and star restaurants, and to edit comments on the starred ones.

You can also call the API directly:

```bash
# List all restaurants
curl http://localhost:3000/restaurants

# Star a restaurant (use an id from the list above)
curl -X POST http://localhost:3000/restaurants/starred \
  -H "Content-Type: application/json" \
  -d '{"id": "0b65fe74-03a9-4b37-ab09-1c8d23189273"}'

# Update the comment of a starred restaurant
curl -X PUT http://localhost:3000/restaurants/starred/<starred-id> \
  -H "Content-Type: application/json" \
  -d '{"newComment": "Great tacos"}'

# Unstar a restaurant
curl -X DELETE http://localhost:3000/restaurants/starred/<starred-id>
```

## API reference

No endpoint requires authentication. Base URL: `http://localhost:3000`.

### Restaurants

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| GET | `/restaurants` | None | List all restaurants. |
| GET | `/restaurants/:id` | None | Get a restaurant. Returns `404` if it does not exist. |
| POST | `/restaurants` | None | Add a restaurant. Body: `{ "name": string }`. Returns the new restaurant. |
| PUT | `/restaurants/:id` | None | Rename a restaurant. Body: `{ "newName": string }`. Returns `200`, or `404` if it does not exist. |
| DELETE | `/restaurants/:id` | None | Delete a restaurant. Returns `200`, or `404` if it does not exist. |

### Starred restaurants

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| GET | `/restaurants/starred` | None | List starred restaurants (`id`, `comment`, `name`). |
| GET | `/restaurants/starred/:id` | None | Get a starred restaurant. Returns `404` if it does not exist. |
| POST | `/restaurants/starred` | None | Star a restaurant. Body: `{ "id": string }` (the restaurant id). Returns `201` with `{ id, name }`, `404` if the restaurant does not exist, or `409` if it is already starred. |
| PUT | `/restaurants/starred/:id` | None | Set the comment. Body: `{ "newComment": string }`. Returns `200`, or `404` if it does not exist. |
| DELETE | `/restaurants/starred/:id` | None | Unstar a restaurant. Returns `204`, or `404` if it does not exist. |

## Environment variables

| Name | Required | Description |
| --- | --- | --- |
| `PORT` | Optional | Port the back-end listens on. Defaults to `3000`. The front-end expects the API on port 3000, so change `frontend/src/api/index.js` too if you set this. |

## License

The back-end `package.json` declares the ISC license. There is no `LICENSE` file in the repository.
