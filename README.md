# App GIRA — Sistema integral de reciclaje y Recipuntos

Aplicación web (HTML + Tailwind + JavaScript) empaquetada como app Android con **Capacitor 8**.

## Integrantes
- Nombre Apellido

## Objetivo del sistema
Fomentar el reciclaje registrando entregas de materiales, otorgando Recipuntos y permitiendo canjear recompensas. Incluye paneles para ciudadano, operador y administrador (34 casos de uso).

## Estructura
- `www/` — la app (index.html, tailwind.css, fuentes locales; funciona sin internet)
- `android/` — proyecto Android generado por Capacitor
- `capacitor.config.json` — ID del paquete (`ec.gira.recicla`) y nombre de la app
- `.github/workflows/build-apk.yml` — construye el APK automáticamente en GitHub

## Cómo obtener el APK

### Opción A: GitHub Actions (sin instalar nada)
1. Sube este proyecto a un repositorio de GitHub (rama `main`).
2. Entra a la pestaña **Actions** → **Construir APK** → espera a que termine (unos 5 a 8 minutos).
3. Abre la ejecución y descarga el artefacto **app-gira-apk** (contiene `app-debug.apk`).
4. Pásalo al celular e instálalo (activa "instalar apps de orígenes desconocidos").

### Opción B: Android Studio
1. Instala Node 22+, Java 21 y Android Studio.
2. En la carpeta del proyecto: `npm install` y `npm run sync`.
3. `npm run open` abre Android Studio → **Build → Build APK(s)**.
4. El archivo queda en `android/app/build/outputs/apk/debug/app-debug.apk`.

## Si modificas la app
Edita `www/index.html`, luego ejecuta `npm run sync` (regenera el CSS y copia los cambios a Android).

## Notas
- Los datos se guardan en el almacenamiento local del dispositivo (sin nube).
- Los comprobantes e informes se exportan con el menú de compartir de Android.
- Es un APK de depuración, válido para instalar y presentar. Para Play Store hace falta firmarlo.

## Fecha
18 de diciembre de 2026
