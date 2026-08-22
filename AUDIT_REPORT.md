# Nota de auditoría breve — Filebrowser

**Tipo**: Config Docker Compose de Filebrowser (sin código propio). **Score: 30/100**

## Inventario
Compose con `filebrowser/filebrowser:latest` en :8147.

## Hallazgos
| Sev | Hallazgo |
|---|---|
| **P0** | `user: 0:0` + volumen `/:/srv` = **sistema de archivos COMPLETO del host accesible como root** desde el navegador. Si el puerto es alcanzable desde otra máquina, es compromiso total del host |
| P2 | Sin pin de versión; `/home/config` ruta hardcodeada |

## Acción inmediata sugerida
Montar solo directorios necesarios (ej. `./data:/srv`) y correr con usuario no-root, o al menos restringir el bind a `127.0.0.1:8147:80`.

*Generada por la auditoría integral ago-2026.*
