AI MUSIC STUDIO - PROYECTO ANDROID APK

Este paquete es un proyecto Android nativo (Java + WebView) que empaqueta la interfaz de AI Music Studio en una app instalable.

IMPORTANTE:
- Este entorno no tiene Android SDK ni Gradle instalados, por eso no puedo compilar ni adjuntar un APK binario real desde aquí.
- El proyecto incluye GitHub Actions para compilar automáticamente un APK debug.
- La app actual crea borradores de letras y guarda proyectos localmente. La generación de audio real (voz + instrumental) requiere configurar un backend/API musical en ⚙ dentro de la app.

CÓMO OBTENER EL APK SIN ANDROID STUDIO:
1. Crea una cuenta en github.com si no tienes.
2. Crea un repositorio nuevo llamado AI-Music-Studio.
3. Sube TODOS los archivos y carpetas de este ZIP al repositorio.
4. Abre la pestaña Actions.
5. Selecciona "Build Android APK" y pulsa "Run workflow" (o espera a que termine la compilación automática).
6. Abre la ejecución terminada y descarga el artefacto "AI-Music-Studio-debug-APK".
7. Descomprime el artefacto y abre app-debug.apk en tu Android. Permite instalar desde esa fuente si Android lo solicita.

PARA DESARROLLADORES:
También puedes compilar desde una computadora con JDK 17, Android SDK API 35 y Gradle 8.7:
    gradle assembleDebug
El APK queda en:
    app/build/outputs/apk/debug/app-debug.apk

No publiques claves privadas de APIs dentro del código de la app. Guárdalas en el backend.
