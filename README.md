# Después te cuento

App Android nativa de cápsulas de tiempo personales. **Kotlin, Jetpack Compose y Room**. Sin cuentas, conexión a internet, anuncios, analítica ni subida de recuerdos.

## Fuente del proyecto
Descarga [`despues-te-cuento-android-source.zip`](despues-te-cuento-android-source.zip), descomprímelo y usa JDK 17 y Android SDK 35:

```sh
./gradlew testDebugUnitTest assembleDebug
```

El APK queda en `app/build/outputs/apk/debug/app-debug.apk`. GitHub Actions ejecuta pruebas y compilación en push, pull request y manualmente.

## APK pública
La compilación de prueba se publica en [Releases](https://github.com/izquierdowilliam112-wq/despues-te-cuento-android/releases/latest). Aún no se ha probado en un teléfono real.

## Privacidad
Textos, fotos y audios permanecen en el almacenamiento privado del teléfono. No hay permiso de Internet. Los avisos no muestran título ni contenido; Android puede retrasarlos. Las copias ZIP se crean por acción explícita; la restauración no reemplaza tus datos existentes.
