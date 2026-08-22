# Plan de acción — Filebrowser
- [x] **P0 (S)**: cambiado `/:/srv` por `./data:/srv` dedicado y `user: 1000:1000` no-root. **Ejecutado ago-2026, testeado**: healthy, uid=1000, login HTTP 200
- [x] Eliminado el compose viejo duplicado (`docker-compose.yaml`) que causaba ambigüedad; añadidos `settings.json` versionado y `.gitignore` de datos. **Ejecutado ago-2026**
- [x] Pin de versión `v2.63.23`; verificado que NO acepta admin/admin (genera password aleatorio al iniciar). **Ejecutado ago-2026**
- [ ] Opcional: bind `127.0.0.1:8147:80` + proxy HTTPS vía Caddy si se expone públicamente (comentario incluido en compose) (P1, S)

