# Instalación de obeliOmed

obeliOmed se instala como un conjunto de plugins sobre **FacturaScripts** (versión ≥ 2025.71).

## Requisitos del servidor

| Componente | Mínimo | Recomendado |
|---|---|---|
| PHP | 8.1 | 8.2+ |
| MySQL | 8.0 | 8.0.30+ |
| Servidor web | Apache 2.4 / Nginx 1.22 | Nginx 1.24 |
| RAM | 512 MB | 2 GB |
| Disco | 5 GB | 20 GB SSD |

## Paso 1 — Instalar FacturaScripts

Descarga FacturaScripts desde [facturascripts.com/descargar](https://facturascripts.com/descargar) y sigue la guía de instalación oficial. Durante la instalación, configura la base de datos MySQL con permisos `CREATE`, `ALTER`, `INSERT`, `UPDATE`, `DELETE`.

## Paso 2 — Activar plugins

1. Accede a `/facturas/Admin/Plugins`.
2. Activa en este orden: `OftalmolBase` → `ObelioHelp` → `ObelioTheme` → plugins clínicos adicionales.
3. Ejecuta el deploy: `/facturas/Deploy`.

## Paso 3 — Variables de entorno obligatorias

```php
define('OBELIO_DOCS_KEK', 'clave-maestra-cifrado-32-bytes-hex'); // ObelioDocs
define('OBELIO_AUDIT_SALT', 'salt-para-hashes-auditoria');        // ObelioAudit
```

!!! warning "Seguridad"
    `OBELIO_DOCS_KEK` protege documentos médicos cifrados. Guárdala en un gestor de secretos — nunca en el repositorio.

## Verificación

Tras el deploy deberías ver las tablas `oft_patients` y `obelio_help_*` creadas, el menú lateral con los módulos activos y el botón `?` de ayuda en el header.

!!! tip "Docker"
    El repositorio [obeliOmed/docker-stack](https://github.com/obeliOmed/docker-stack) incluye `docker-compose.yml` listo para usar con PHP 8.2 + MySQL 8 + Nginx.
