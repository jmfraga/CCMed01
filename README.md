# Índice de Eventos Adversos · Sala de Infusión Oncológica

Herramienta interna del Cancer Center Tec 100 para consulta rápida de eventos adversos
de medicamentos oncológicos inyectables, con datos oficiales extraídos de las fichas
técnicas de CIMA (AEMPS).

## Contenido

- **88 medicamentos** oncológicos y de soporte
- **801 eventos adversos** únicos
- **2.382 entradas** medicamento↔evento, cada una con frecuencia MedDRA, System Organ
  Class y enlace directo a la ficha técnica oficial

## Despliegue en GitHub Pages

### Pasos (≈ 5 minutos)

1. **Crear un nuevo repositorio en GitHub**
   - Ir a https://github.com/new
   - Nombre sugerido: algo poco descriptivo para no facilitar búsquedas
     (ej. `cct100-ea-7k9x` o cualquier cadena aleatoria)
   - Visibilidad: **Public** (necesario para Pages gratuito)
   - **Sin** README, .gitignore ni licencia (los archivos ya están aquí)

2. **Subir los archivos**

   Opción A — Desde la interfaz web:
   - En el repo recién creado, clic en "uploading an existing file"
   - Arrastrar los tres archivos: `index.html`, `app.jsx`, `data.json`
   - Commit directamente a `main`

   Opción B — Desde la terminal:
   ```bash
   cd /ruta/a/los/archivos
   git init
   git add index.html app.jsx data.json README.md
   git commit -m "initial"
   git branch -M main
   git remote add origin https://github.com/<TU_USUARIO>/<NOMBRE_REPO>.git
   git push -u origin main
   ```

3. **Activar GitHub Pages**
   - En el repo: **Settings → Pages**
   - **Source**: Deploy from a branch
   - **Branch**: `main` / `/ (root)`
   - **Save**

4. **Esperar 1-2 minutos** y la URL aparecerá arriba:
   ```
   https://<TU_USUARIO>.github.io/<NOMBRE_REPO>/
   ```

5. **Compartir la URL solo internamente.** Anotar:
   `noindex,nofollow` está en el `<meta>` para que los buscadores no la indexen,
   pero el repo y el sitio son técnicamente públicos. Esta es **seguridad por
   oscuridad**, no acceso restringido real.

## Actualizar los datos

Cuando Cowork (u otra fuente) genere una nueva versión del JSON:

1. Reemplazar `data.json` en el repo (drag & drop en GitHub web)
2. Commit
3. La actualización está en vivo en ~30 segundos (el navegador puede cachear hasta 5 min)

No es necesario tocar `index.html` ni `app.jsx`.

## Estructura técnica

```
index.html   — shell con React 18 + Babel standalone desde CDN
app.jsx      — componente sin bundler, compila en el navegador
data.json    — datos oficiales de CIMA AEMPS (≈ 1 MB)
```

Sin `npm install`, sin `build`, sin `webpack`. Se cachea bien tras la primera carga.

## Limitación importante

Los datos provienen de fichas técnicas extraídas en una fecha concreta. **Cada decisión
clínica debe verificarse en la ficha técnica vigente del fabricante**, accesible mediante
el enlace directo a CIMA que aparece en cada medicamento.

## Fuentes regulatorias

- [CIMA (AEMPS)](https://cima.aemps.es/cima/publico/lista.html) — fuente primaria
- [DailyMed (FDA)](https://dailymed.nlm.nih.gov)
- [European Medicines Agency](https://www.ema.europa.eu)
