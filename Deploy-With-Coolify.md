deployment menggunakan coolify
1. add project (production)
2. add database - save - start
3. add application - public repository
4. input repository url (HTTPS) - check - all default (include nixpacks) - change port to 8000 - continue
5. go to environment variables - turn on developer view - copy ur lokal .env to Production Environment Variables - save
6. go to database environment- copy Postgres URL (depend on ur database)
7. go to repository environment - change all db config with Postgres URL
* DB_CONNECTION=pgsql
* DB_DATABASE=prepostgres
* DB_HOST=suffixhashcode
* DB_PASSWORD=prefixhashcode
* DB_PORT=5432
* DB_USERNAME=postgres
* `postgres://prepostgres:prefixhashcode@suffixhashcode:5432/postgres`
8. Save all environment variables
9. Dploy

CI/CD (Automate Deploy commit changes)
10. go to webhook- input ur GitHub webhook secret & copy - copy the GitHub section too - save
11. login ur GitHub - go to repo - setting - webhook - add webhook - From coolify, GitHub for Payload URL & webhook secret for secret - content type application/json -add webhook

Scheduled Task
* Name
* `Update status reservasi`
* Command
* `php artisan schedule:run`
* Frequency
* `* * * * *`
* Container name
* `app`
