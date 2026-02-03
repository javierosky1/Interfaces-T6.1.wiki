# Guía de despliegue

## Web
Para desplegar la aplicación en formato web se debe ejecutar el siguiente comando de flutter (el contenido entre corchetes es opcional):

```
flutter build web [--release]
```

Esto generará los archivos necesarios para subir la aplicación a un sitio de hosting de aplicaciones estáticas como Vercel.

La carpeta predeterminada de salida es `build\web`

## Android
### APK
Para desplegar la aplicación en dispositivos Android hay que ejecutar el siguiente comando de flutter (el contenido entre corchetes es opcional):
```
flutter build apk [--release]
```

Esto generará una APK instalable en dispositivos Android.

La carpeta predeterminada de salida es `build\app\outputs\flutter-apk`
