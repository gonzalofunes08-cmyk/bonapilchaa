# Bona Pilcha · Stock y caja

App de stock y caja en un solo archivo (`index.html`), sin build ni dependencias.

## Subir a GitHub
1. Crear un repositorio nuevo (privado recomendado) en github.com.
2. Subir `index.html`, `vercel.json`, `.gitignore` y `README.md`.

## Desplegar en Vercel
1. En vercel.com: Add New → Project → importar el repositorio.
2. Framework Preset: **Other**. Dejar Build Command y Output Directory vacíos.
3. Deploy. Cada cambio que se suba a `main` se publica solo.

## Importante
- Los datos locales se guardan en el navegador, atados al dominio. Usar siempre el mismo dominio (idealmente uno propio) para no perderlos.
- Antes de actualizar `index.html`, descargar un respaldo en Ajustes → Descargar respaldo.
- Nunca subir archivos `respaldo-*.json` al repositorio (tienen ventas y costos): ya están en `.gitignore`.
- Firebase: con reglas abiertas cualquiera con la URL puede leer y escribir. Para producción usar el modo con correo y contraseña.
