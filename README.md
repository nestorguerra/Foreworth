# Foreworth · Informe del Comité — FARO-IA Corporate 2030

Informe web de una sola página (scrollytelling) con el análisis de impacto de la IA sobre Foreworth (2026–2030), elaborado con la metodología **FARO-IA Corporate 2030 (v4)** de NCompany.

- **Autor:** Néstor Guerra · NCompany · 26 de junio de 2026
- **Versión:** v1.0
- **Estado:** pre-discovery (sin línea base financiera interna). Todas las cifras son *output de modelo* con banda P10–P90; **no son guidance ni recomendación de inversión.**

---

## ⚠️ Confidencialidad — léelo antes de publicar

Este informe contiene análisis estratégico y datos de un cliente. **GitHub Pages en un repositorio público hace el contenido accesible por URL para cualquiera.**

- La copia incluye `noindex` y `robots.txt` para evitar que aparezca en buscadores, pero **eso no impide el acceso directo** si alguien conoce la URL.
- Si la confidencialidad importa, usa un **repositorio privado con Pages** (requiere GitHub Pro / Team / Enterprise) o un hosting con control de acceso.

---

## Contenido del paquete

```
.
├── index.html      ← el informe completo (HTML + CSS + JS, autocontenido)
├── .nojekyll        ← desactiva el procesado Jekyll de GitHub Pages
└── robots.txt       ← desincentiva la indexación por buscadores
```

No hay dependencias que instalar. La tipografía (EB Garamond) se carga desde Google Fonts vía CDN; con conexión, funciona sin más.

---

## Publicar en GitHub Pages

### Opción A — Interfaz web de GitHub (sin línea de comandos)

1. Crea un repositorio nuevo en GitHub (p. ej. `foreworth-informe-comite`).
2. **Add file → Upload files** y arrastra `index.html`, `.nojekyll` y `robots.txt`.
   - Si el `.nojekyll` no aparece al arrastrar (algunos sistemas ocultan los archivos que empiezan por punto), créalo con **Add file → Create new file**, nómbralo `.nojekyll` y déjalo vacío.
3. **Commit changes.**
4. **Settings → Pages → Build and deployment:**
   - *Source:* **Deploy from a branch**
   - *Branch:* `main` · carpeta `/ (root)` → **Save**
5. Espera 1–2 minutos. La URL será:
   `https://<tu-usuario>.github.io/<nombre-del-repo>/`

### Opción B — Línea de comandos (git)

```bash
cd foreworth-informe-comite
git init
git add .
git commit -m "Informe del Comité Foreworth · FARO-IA v4 · v1.0"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/<nombre-del-repo>.git
git push -u origin main
```

Luego activa Pages en **Settings → Pages** como en el paso 4 de la opción A.

---

## Notas

- **Dominio propio (opcional):** en *Settings → Pages → Custom domain* puedes apuntar un dominio de NCompany; añade un archivo `CNAME` con el dominio si lo haces.
- **Actualizar el informe:** sustituye `index.html` por la nueva versión y vuelve a hacer commit; Pages se redespliega solo.
- **Fuente de verdad:** todas las cifras de la web salen de un único objeto `DATA` dentro de `index.html`. Para re-anclar el sustrato o ajustar forecasts, edita ese objeto y nada más.
