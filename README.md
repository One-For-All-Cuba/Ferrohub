# Ferromax · LorenzEmpre S.U.R.L.

Catálogo comercial Django con precios minoristas y mayoristas, HTMX y Alpine.js.

## Producción

- Dominio: https://ferromax.cu
- Administración personalizada: https://ferromax.cu/gestion/
- Acceso: https://ferromax.cu/gestion/acceso/
- Administración Django técnica: https://ferromax.cu/django-admin/

## Docker

```bash
docker compose up -d --build
docker compose logs -f
docker compose exec ferromax python manage.py createsuperuser
```

Persistencia: `./data` (SQLite) y `./media` (fotografías). Los archivos estáticos se sirven con WhiteNoise.
