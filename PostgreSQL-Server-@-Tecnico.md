### Connect to PostgreSQL Server @ Tecnico

The database server is running on db.tecnico.ulisboa.pt

You can access the PostgreSQL Server via any computer with an internet connection. To do so, you need to have the PostgreSQL `psql` client installed in your computer (or on the workspace) and specify the hostname db.tecnico.ulisboa.pt

$ psql -h db.tecnico.ulisboa.pt -U istxxxxxx

Password for user istxxxxxx: (password generated with the psql_reset command)

To get your password generated follow the [instructions](https://si.tecnico.ulisboa.pt/en/servicos/servidores-e-dados/bases-de-dados/postgresql/)

### Set the app to PostgreSQL Server @ Tecnico

We will set the `DATABASE_URL` to use the database from Tecnico. Note that you need to replace `istID` and `pgpass` using your information.

If using Fly.io

   ```bash
   flyctl secrets set DATABASE_URL='postgres://istID:pgpass@db.tecnico.ulisboa.pt/istID'
   ```

If using Heroku

   ```bash
   heroku config:set DATABASE_URL='postgres://istID:pgpass@db.tecnico.ulisboa.pt/istID'
   ```
