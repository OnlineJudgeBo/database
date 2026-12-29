# database

[English](README.md) · Español

Esquema SQL (MariaDB/MySQL) del [juez virtual Patito](https://github.com/OnlineJudgeBo/patito-client-web), tal como estaba en junio de 2024. `backup.sql` solo crea las tablas (usuarios, problemas, concursos, envíos, rankings...); no trae datos.

**Está desactualizado.** El esquema actual, con las tablas nuevas (cursos, exámenes, horarios, puntaje por subtareas) y datos de ejemplo, está en [`patito-production-deploy/db/init`](https://github.com/OnlineJudgeBo/patito-production-deploy/tree/main/db/init). Usa ese para una instalación nueva.

```bash
mariadb -u root -p jol < backup.sql
```
