# Clash Elixir Tracker

Una aplicación móvil Android que rastrea el elixir del oponente en Clash Royale mediante superposición de pantalla y procesamiento de imágenes.

## Características

- **Barra de Elixir Flotante**: Muestra el elixir del rival en tiempo real sobre la app de Clash Royale
- **Detección Automática**: Detecta automáticamente cuando el rival juega cartas o usa habilidades especiales
- **Procesamiento OCR**: Utiliza ML Kit para leer el número de elixir de la pantalla
- **Detección de Cartas**: Identifica cartas jugadas mediante comparación de frames y template matching
- **Base de Datos Completa**: Incluye costos de elixir para todas las cartas de Clash Royale

## Requisitos

- Android 7.0 (API 24) o superior
- Permisos: Captura de pantalla, superposición de sistema, servicios en primer plano

## Instalación

1. Clona este repositorio
2. Abre el proyecto en Android Studio
3. Instala las dependencias (OpenCV, ML Kit)
4. Compila y instala el APK en tu dispositivo

## Uso

1. Abre la aplicación Clash Elixir Tracker
2. Otorga permisos de superposición y captura de pantalla
3. Abre Clash Royale
4. La barra de elixir aparecerá automáticamente sobre la pantalla del juego
5. La app detectará automáticamente las jugadas del rival y actualizará el contador

## Configuración Avanzada

- Accede a la pantalla de ajustes desde el botón "Settings" en la app principal
- Configura posiciones de detección de elixir y cartas según tu dispositivo
- Ajusta el intervalo de captura para optimizar rendimiento
- Las posiciones se guardan automáticamente y se adaptan a diferentes resoluciones de pantalla

## Mejoras Implementadas

- **Template Matching**: Placeholder implementado para detección de cartas con imágenes reales
- **Configuración de Posiciones**: Interfaz completa para ajustar áreas de detección
- **Soporte Multi-Resolución**: Posiciones relativas que se adaptan automáticamente
- **Interfaz de Usuario**: Pantalla de ajustes con controles deslizantes intuitivos
- **Optimización de Hilos**: Procesamiento mejorado en hilos separados para mejor rendimiento

## Arquitectura

- **MainActivity**: Maneja permisos y servicios
- **OverlayService**: Muestra la barra flotante de elixir
- **ScreenCaptureService**: Captura frames de pantalla continuamente
- **ImageProcessor**: Procesa imágenes con OCR y detección de cambios
- **CardDetector**: Detecta jugadas de cartas mediante comparación de frames
- **CardDatabase**: Base de datos con costos de cartas

## Tecnologías Utilizadas

- Kotlin
- Android SDK
- OpenCV para procesamiento de imágenes
- ML Kit para reconocimiento óptico de caracteres (OCR)
- MediaProjection API para captura de pantalla

## Limitaciones

- Requiere permisos avanzados del sistema
- Funciona mejor en dispositivos con buen rendimiento
- La detección puede necesitar ajustes según la resolución de pantalla
- Actualmente usa placeholders para template matching de cartas (requiere assets reales)

## Próximas Mejoras

- Implementar template matching real con imágenes de cartas
- Optimizar rendimiento con procesamiento en hilos separados
- Agregar configuración de posiciones de detección
- Soporte para diferentes resoluciones de pantalla
- Interfaz de usuario para ajustes
