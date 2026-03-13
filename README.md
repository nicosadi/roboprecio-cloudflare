# RoboPrecio (Cloudflare Pages)

Proyecto listo para subir en Cloudflare Pages + Functions.

## Estructura
- `index.html` (frontend)
- `functions/api/compare.js`
- `functions/api/deals.js`
- `functions/lib/*`

## Deploy en Cloudflare
1. Subí esta carpeta a GitHub.
2. En Cloudflare Pages: **Create project** -> conectar repo.
3. Build settings:
   - Framework preset: `None`
   - Build command: *(vacío)*
   - Build output directory: `/`
4. Variables (Settings -> Environment variables):
   - `OPENAI_API_KEY` = tu key
   - `OPENAI_MODEL` = `gpt-4o-mini` (opcional)
5. Deploy.

## Endpoints
- `POST /api/compare` body `{ "query": "..." }`
- `GET /api/deals`

## Nota
Esta versión usa búsqueda web por modelo (no scraping Playwright). Para scraping duro por tienda, se agrega en una fase 2.
