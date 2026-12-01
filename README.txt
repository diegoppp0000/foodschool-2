# FoodSchool — proyecto demostrativo

## Qué incluye
- Aplicación móvil adaptable con vista de estudiante y administración.
- Menú con precios, stock y selección de productos.
- Confirmación de pedidos y selección de horario de retiro.
- Seguimiento de estados: recibido, preparación, listo, entregado y cancelado.
- Panel del casino, administración básica de productos y estadísticas.
- Recomendaciones sencillas calculadas desde los pedidos guardados localmente.

## Importante
Esta es una **versión demostrativa**. Los datos quedan guardados en el dispositivo/navegador donde se usa la app. No hay sincronización entre teléfonos, inicio de sesión real, pagos, notificaciones push ni conexión a un servicio externo de IA. El asistente de demanda usa estadísticas locales, no un modelo de IA entrenado. El menú y los precios son ejemplos editables.

## Probar sin Android Studio
Abre `web/index.html` en un navegador. Para instalarla como aplicación web (PWA), publica la carpeta `web` en un hosting HTTPS y abre el enlace en Chrome Android; usa el menú del navegador > **Instalar aplicación** o **Agregar a pantalla principal**.

## Generar un APK con Android Studio
1. Instala Android Studio y el SDK de Android (API 35).
2. Abre la carpeta `android` como proyecto existente.
3. Espera a que Gradle sincronice. Se requiere conexión a internet la primera vez para descargar el plugin de Android Gradle.
4. Selecciona **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio generará el APK en `app/build/outputs/apk/debug/app-debug.apk`.

## Antes de usar en el colegio
Soliciten autorización del establecimiento. Para uso real se necesita backend/base de datos segura, cuentas y permisos por rol, protección de datos de estudiantes, notificaciones y un servicio de IA conectado. No ingresar datos personales reales en esta demo.


## Generar el APK en la nube (sin Android Studio)
1. Inicia sesión o crea una cuenta en GitHub desde el navegador.
2. Crea un repositorio nuevo y sube el contenido de esta carpeta, incluida la carpeta oculta `.github`.
3. En la pestaña **Actions**, espera que termine el flujo **Build FoodSchool APK** (se ejecuta automáticamente al subir a la rama `main`).
4. Abre la ejecución terminada y descarga el artefacto **FoodSchool-APK**.
5. Extrae el ZIP descargado en el teléfono y abre `app-debug.apk` para instalarlo.

La compilación se realiza en los servidores de GitHub. No necesitas Android Studio, pero sí una cuenta de GitHub y subir el proyecto. El APK es de depuración para pruebas escolares, no una versión publicada en Google Play.
