# Deploy — ExMachina PM

Hospedado en **GitHub Pages** (repo `alancruzcreai/exmachina-pm`, rama `main`, raíz `/`).
URL final: **https://pm.exmachina.work** · URL de respaldo: https://alancruzcreai.github.io/exmachina-pm/

## DNS (una sola vez, en Porkbun)

En el panel de Porkbun → exmachina.work → DNS Records, agrega:

| Type  | Host | Answer / Value          | TTL |
|-------|------|-------------------------|-----|
| CNAME | `pm` | `alancruzcreai.github.io` | 600 |

- El registro específico `pm` tiene prioridad sobre el wildcard `*` que Porkbun deja por defecto (parking), así que no hay que borrar nada.
- Tras propagar (minutos), GitHub provisiona HTTPS (Let's Encrypt) automáticamente. Luego se puede activar "Enforce HTTPS" en Settings → Pages.

## Actualizar el contenido

El sitio es un solo archivo autocontenido (`index.html`, con las fuentes embebidas como `@font-face` data:URI — cero peticiones externas, compatible con el CSP de hosts estáticos).

La fuente editable vive en `Downloads/exmachina-pm/index.html` (versión standalone con `<link>` de Google Fonts). Para regenerar el archivo de deploy y publicar:

```bash
# 1) regenerar fuentes embebidas (solo si cambian las tipografías)
python3 scratchpad/inline_fonts.py
# 2) reconstruir el archivo autocontenido
python3 scratchpad/build_deploy.py
# 3) copiar al repo del sitio y publicar
cp Downloads/exmachina-pm/deploy/index.html Downloads/exmachina-pm/site/index.html
cd Downloads/exmachina-pm/site && git add -A && git commit -m "update" && git push
```

GitHub Pages reconstruye solo tras el push.
