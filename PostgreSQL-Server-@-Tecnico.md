### Configure the app to use PostgreSQL Server @ Tecnico

We will set the `DATABASE_URL` to use the database from Tecnico. Note that you need to replace `istID` and `pgpass` using your information.

If using Fly.io

   ```bash
   flyctl secrets set DATABASE_URL='postgres://istID:pgpass@db.tecnico.ulisboa.pt/istID'
   ```

If using Heroku

   ```bash
   heroku config:set DATABASE_URL='postgres://istID:pgpass@db.tecnico.ulisboa.pt/istID'
   ```

Ref: https://si.tecnico.ulisboa.pt/en/servicos/servidores-e-dados/bases-de-dados/postgresql/