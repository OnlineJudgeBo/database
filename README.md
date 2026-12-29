# database

English · [Español](README.es.md)

SQL schema (MariaDB/MySQL) of the [Patito online judge](https://github.com/OnlineJudgeBo/patito-client-web), as it was in June 2024. `backup.sql` only creates the tables (users, problems, contests, submissions, rankings...); it has no data.

**It is out of date.** The current schema, with the newer tables (courses, exams, schedules, subtask scoring) and sample data, is in [`patito-production-deploy/db/init`](https://github.com/OnlineJudgeBo/patito-production-deploy/tree/main/db/init). Use that one for a new installation.

```bash
mariadb -u root -p jol < backup.sql
```
