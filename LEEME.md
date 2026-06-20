# 🌌 Bóveda — Guía desde cero para crear tu APK (versión corregida)

Esta guía está pensada para hacerlo **todo desde el teléfono**, evitando los errores comunes. Sigue los pasos **en orden** y sin saltarte ninguno.

Lo nuevo de esta versión:
- ✅ Pide correctamente el permiso de ubicación (usa el GPS nativo).
- ✅ No tienes que subir carpetas (lo más difícil desde el móvil). Subes archivos sueltos.
- ✅ El sistema arma todo solo durante la compilación.

---

## ⚠️ ANTES DE EMPEZAR: descomprime el ZIP

1. En tu teléfono, busca el archivo `boveda-flat.zip` que descargaste (en la carpeta Descargas).
2. Mantén pulsado → **"Extraer"** o **"Descomprimir"**.
   - Si tu teléfono no tiene esa opción, instala la app gratis **"ZArchiver"** y úsala para extraer.
3. Se creará una carpeta llamada `boveda-flat` con todos los archivos sueltos dentro.

> 🚫 **NO subas el ZIP a GitHub.** GitHub no lo descomprime. Tienes que subir los archivos ya extraídos.

---

## PASO 1 — Crear el repositorio nuevo

1. Abre el navegador y entra a **https://github.com/new**
   (inicia sesión si te lo pide).
2. En **"Repository name"** escribe: `boveda` (o el nombre que quieras).
3. Déjalo en **Public**. No marques nada más.
4. Toca **"Create repository"**.

---

## PASO 2 — Subir los archivos de la app (sueltos)

> Aquí está el truco: **NO** hay carpeta `www` que subir. Subes todo suelto.

1. En tu repositorio nuevo, toca **"uploading an existing file"** (o **"Add file" → "Upload files"**).
2. Toca **"choose your files"**.
3. Entra a la carpeta `boveda-flat` que extrajiste.
4. Selecciona **estos 9 archivos** (toca cada uno para marcarlo):
   - `index.html`
   - `app.js`
   - `constellations.js`
   - `figures.js`
   - `engine-adapter.js`
   - `astronomy.browser.min.js`
   - `package.json`
   - `capacitor.config.json`
   - `icon.png`
5. Confírmalo. Espera a que aparezcan todos en la lista.
6. Abajo toca **"Commit changes"** → **"Commit changes"**.

> ✅ Importante: estos archivos deben quedar en la **raíz** del repositorio (la pantalla principal de "Code"), NO dentro de ninguna carpeta.

---

## PASO 3 — Crear el archivo de compilación

Este es el que ordena compilar. Hay que crearlo con su ruta exacta.

1. En tu repositorio, toca **"Add file" → "Create new file"**.
2. En el campo del nombre, escribe **exactamente** esto (con las dos barras `/`):
   ```
   .github/workflows/build.yml
   ```
   Al escribir cada `/`, GitHub crea las carpetas solo.
3. En el área de texto grande, **pega todo el contenido** del archivo `build.yml`
   (lo tienes en el ZIP, dentro de la carpeta `.github/workflows`. Ábrelo con un
   editor de texto, selecciona todo y copia).
4. Abajo toca **"Commit changes"** → **"Commit changes"**.

> 📌 El punto al inicio de `.github` es obligatorio. No le pongas espacios.

---

## PASO 4 — Esperar la compilación

En cuanto guardas el `build.yml`, la compilación arranca sola.

1. Toca la pestaña **"Actions"**.
2. Verás una tarea con un círculo amarillo girando 🟡.
3. Espera **2 a 4 minutos**. Puedes salir y volver.
4. Cuando termine bien → círculo **verde** ✅.

> Si sale rojo ❌: toca la tarea, luego el recuadro "build", busca el paso con la
> ⊗ roja y mándame una captura. Te digo qué corregir.

---

## PASO 5 — Descargar la APK

1. Toca la tarea **verde** ✅.
2. Baja hasta **"Artifacts"** (al final de esa página).
3. Toca **"Boveda-APK"**. Se descarga un `.zip`.
4. Extráelo con tu gestor de archivos. Dentro está **`app-debug.apk`**.

---

## PASO 6 — Instalar

1. Toca `app-debug.apk`.
2. Si Android avisa de "orígenes desconocidos": toca **Configuración** →
   activa **"Permitir de esta fuente"** → vuelve → **Instalar**.
3. Abre **Bóveda** desde tus apps.

---

## PASO 7 — Primera vez que la abres

1. Toca **"Abrir el cielo"**.
2. **Ahora SÍ aparecerá el cuadro pidiendo permiso de ubicación.** Toca **"Permitir"**
   (mientras usas la app).
3. Calibra la brújula: mueve el teléfono dibujando un **8** en el aire, dos o tres veces.
4. Levanta el teléfono hacia el cielo, como si tomaras una foto del astro.
5. Cuando apuntes a una constelación famosa, se dibujará con su figura y su mito.
6. **Toca la pantalla** para congelar y leer con calma. Toca otra vez para reanudar.

---

## Si la ubicación sigue sin pedirse

Ve a: mantén pulsado el icono de Bóveda → **Información de la app** → **Permisos**.
Ahora debería aparecer **"Ubicación"**. Actívala en **"Permitir solo con la app en uso"**.

---

## Si quieres cambiar algo después

Edita cualquier archivo en GitHub y haz "Commit changes". La APK se recompila sola.
Espera el verde en Actions y descarga la versión nueva.

¡Disfruta el cielo! 🌟
