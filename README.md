# Car_Vista

Car browsing app with an interactive 3D viewer. React + Tailwind front end, Node + Express + Sequelize API with migrations and seeders.

## Stack
- Frontend — React (Vite), Tailwind CSS
- Backend — Node.js, Express, Sequelize (models, migrations, seeders, repository/service layer)
- 3D — glTF car models (sample: Porsche 911 Turbo 996, license included in-repo)

## Structure
- `client/` — Vite + React app
- `server/` — Express API

## Running locally
1. `cd server && npm install` — configure `config/config.json` for your database
2. `cd client && npm install`
3. Run both, open the client

## License
MIT — see [LICENSE](LICENSE).
