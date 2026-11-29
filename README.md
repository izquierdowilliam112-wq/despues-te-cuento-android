# Después te cuento

App Android nativa de cápsulas de tiempo personales. Kotlin, Jetpack Compose y Room. Sin cuentas ni conexión: textos, respuestas y adjuntos quedan en el almacenamiento privado del teléfono.

## Fuente y compilación
Descarga el [código fuente v1.0.1](despues-te-cuento-android-source-v1.0.1a.zip), descomprímelo y usa JDK 17 + Android SDK 35:

```sh
./gradlew testDebugUnitTest assembleDebug
```

El APK de depuración queda en `app/build/outputs/apk/debug/app-debug.apk`. GitHub Actions ejecuta pruebas y compilación en cada cambio a `main`, pull request o ejecución manual.

## MVP
- Crear, editar y borrar cápsulas con fecha en calendario o accesos de 1 semana, 1 mes y 1 año.
- Foto con vista previa y nota de voz con reproducción, disponibles después del desbloqueo.
- Respuesta separada a «¿Qué pasó en realidad?»; etiquetas, series, creación de 12 cápsulas mensuales y recorrido comparativo de las entradas ya desbloqueadas.
- «Sorpréndeme», avisos opcionales sin información privada, exportación individual a `.txt`, copia/restauración ZIP con adjuntos y tema oscuro.

## Privacidad y límites
No requiere permiso de Internet. Las notificaciones no incluyen contenido y Android puede retrasarlas. La copia individual `.txt` no contiene fotos ni audios; la copia ZIP sí. Las series mensuales crean 12 cápsulas desde la fecha seleccionada. Los datos se pueden perder al desinstalar: guarda una copia ZIP fuera del teléfono. Restaurar es aditivo. La APK de CI es de depuración y aún no se ha probado en un teléfono físico.
