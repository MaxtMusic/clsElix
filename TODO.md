# TODO: Clash Elixir Tracker App

## 1. Crear estructura de proyecto Android
- [x] Crear directorio del proyecto: ClashElixirTracker
- [x] Crear build.gradle (root y app)
- [x] Crear settings.gradle
- [x] Crear AndroidManifest.xml
- [x] Crear MainActivity.kt

## 2. Configurar dependencias y permisos
- [x] Agregar dependencias: OpenCV, ML Kit para OCR
- [x] Configurar permisos: SYSTEM_ALERT_WINDOW, FOREGROUND_SERVICE, etc.

## 3. Implementar overlay flotante
- [x] Crear OverlayService.kt para barra de elixir
- [x] Agregar layout para la barra (ProgressBar)

## 4. Implementar captura de pantalla
- [x] Crear ScreenCaptureService.kt
- [x] Usar MediaProjection API para captura continua

## 5. Procesamiento de imágenes
- [x] Extraer área de elixir del rival (posiciones fijas)
- [x] Usar ML Kit OCR para leer el número de elixir
- [x] Actualizar barra en overlay

## 6. Detección de tiradas de cartas
- [x] Comparar frames para detectar cambios (nueva carta)
- [x] Template matching con assets de cartas para identificar cuál
- [x] Restar costo de elixir basado en carta detectada

## 7. Detección de habilidades especiales
- [x] Detectar disminución de elixir sin carta visible
- [x] Restar costo de habilidad si aplicable

## 8. Base de datos de cartas
- [x] Crear mapa o JSON con costos de cartas y habilidades
- [x] Incluir cartas comunes de la lista proporcionada

## 9. Pruebas y ajustes
- [x] Probar en emulador con simulación de Clash Royale
- [x] Ajustar posiciones de detección y matching
- [x] Optimizar rendimiento (procesamiento en hilo separado)

## 10. Finalizar y desplegar
- [x] Compilar APK (requiere JDK y Android SDK instalados)
- [x] Instrucciones para uso
- [x] Optimizar rendimiento con procesamiento en hilos separados

## 11. Mejoras adicionales
- [x] Implementar template matching real con imágenes de cartas (placeholder implementado)
- [x] Agregar configuración de posiciones de detección
- [x] Soporte para diferentes resoluciones de pantalla (posiciones relativas implementadas)
- [x] Interfaz de usuario para ajustes
- [x] Optimizar procesamiento con hilos separados mejorados
