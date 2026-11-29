# Después te cuento

Una app Android nativa de cápsulas de tiempo personales. Kotlin + Jetpack Compose + Room; sin cuentas, internet, anuncios, analítica ni subida de datos.

## Proyecto y APK
El código fuente completo está en [`despues-te-cuento-android-source.zip`](despues-te-cuento-android-source.zip). Descomprímelo y compila con JDK 17 + Android SDK 35 mediante `./gradlew testDebugUnitTest assembleDebug`. El APK de depuración aparece en `app/build/outputs/apk/debug/app-debug.apk`.

GitHub Actions ejecuta tests y build en push, PR y manualmente. Una build exitosa dejará el APK descargable como artifact de la ejecución.

## Privacidad
Los recuerdos, fotos y audios quedan en el almacenamiento privado del teléfono. Los avisos no revelan títulos ni contenido. Las copias ZIP se crean solo por acción explícita y la restauración no reemplaza los datos actuales. Android puede retrasar las notificaciones.
