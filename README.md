# mia-core-mezzio

# Como Instalar Swagger UI
1. Copiar carpeta public/swagger en el proyecto Mezzio.
2. Cambiar URL de la API en index.html
3. Agregar handler en app.yaml
```yaml
# Serve a directory as a static resource.
- url: /swagger
  static_dir: public/swagger
```
4. Generar archivo swagger.json
```bash
./vendor/bin/openapi --format json --output public/swagger/swagger.json src config vendor/agencycoda
```
5. Reemplazar URL del archivo en el swagger/index.html
## Branches

| Branch | PHP | Composer constraint |
|---|---|---|
| `main` | 8.5 | `dev-main` |
| `php84` | 8.4 | `dev-php84` |
| `v3` | 8.3 | `v3.x-dev` |
| `v2` | 7.3+ | `v2.x-dev` |
| `php73` | 7.3+ | `dev-php73` |
