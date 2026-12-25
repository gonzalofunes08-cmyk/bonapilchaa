# Bona Pilcha · Stock y caja

App de stock y caja en un solo archivo (`index.html`), sin build ni dependencias.

## Desplegar
1. Subir estos archivos a un repositorio de GitHub (privado recomendado).
2. En vercel.com: Add New → Project → importar el repositorio.
3. Framework Preset: Other. Build Command y Output Directory vacíos. Deploy.

## Importante
- Los datos locales viven en el navegador, atados al dominio: usar siempre el mismo.
- Antes de actualizar `index.html`, descargar un respaldo en Ajustes.
- No subir archivos `respaldo-*.json` al repositorio.
- Con reglas abiertas en Firebase, cualquiera con la URL puede leer y escribir.
