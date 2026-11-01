# Libertà Finanziaria — Hub (bio-link)

Landing page estática (GitHub Pages) que funciona como **hub propio** del canal
*Libertà Finanziaria*. Es el destino de todos los enlaces que el pipeline publica
en YouTube/X (clicables) y del "link nella bio" de TikTok/Meta.

## Por qué existe
Los pagos de plataforma (TikTok Creator Rewards, YPP) son inalcanzables en 7 días
con 9 suscriptores. La vía real de monetizar rápido es **afiliación + lista propia**.
Este hub es el embudo: concentra la audiencia, entrega la guía gratuita y aloja los
enlaces de afiliado, de modo que se pueden cambiar **sin regenerar ningún vídeo**.

## Archivos
- `index.html` — landing (hero, guía en 3 puntos, redes, libros, CTA).
- `privacy.html` — informativa privacy (GDPR).
- `terms.html` — términos y disclaimer financiero.

## Qué falta configurar (5 minutos)
1. **Tag de Amazon Associates**: en `index.html`, reemplaza `TUO-TAG-21` por tu tag
   real (ej. `libertafin-21`) en los 3 enlaces de libros.
2. **Enlaces de afiliado de comparadores** (Awin / Tradedoubler / Amazon): cuando
   tengas las URLs aprobadas, avísame y las añado como sección "Strumenti".
3. **Email de contacto**: está en `privacy.html` y `terms.html`
   (`sgarciacruz407@gmail.com`); cámbialo si usas otro.

## Publicar
```bash
cd liberta-hub
git init && git add . && git commit -m "Landing hub Liberta Finanziaria"
gh repo create liberta-finanziaria-hub --public --source=. --push
gh api repos/:owner/liberta-finanziaria-hub/pages -f source[branch]=main -f source[path]=/
```
Queda en `https://<usuario>.github.io/liberta-finanziaria-hub/`.

## Conectar con el pipeline
En `backend/.env`:
```
PUBLIC_HUB_URL=https://<usuario>.github.io/liberta-finanziaria-hub/
AFFILIATE_LINKS_JSON={"comparatore":"https://...","conto":"https://...","libri":"https://..."}
COMMENT_KEYWORD=GUIDA
```
Los enlaces se inyectan en el momento de publicar (ver
`backend/app/modules/monetization/affiliate.py`).
