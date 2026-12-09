# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

uv run ledger balance
uv run ledger spending

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

TobiasVestlyBergh

## Running with Docker

Copy the environment file and choose a password in `.env`.

```bash
cp .env.example .env
```

Start the application:

```bash
docker compose up --build
```

- Frontend: http://localhost:8080
- API: http://localhost:8000

Import the sample transactions from the CSV file in a second terminal.
Replace YOUR_PASSWORD with the password in `.env`.

```bash
DATABASE_URL=postgresql://ledger:YOUR_PASSWORD@localhost:5432/ledger uv run ledger import
```

Stop the application:

```bash
docker compose down
```

The data is stored in the PostgreSQL volume and survives a restart.