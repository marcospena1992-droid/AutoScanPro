# AutoScan Pro Android — prototipo inicial

Aplicación nativa Android (Kotlin + Jetpack Compose) para conexión TCP a adaptadores ELM327 WiFi.

## Incluye en esta primera base
- Pantalla de conexión con IP y puerto configurables (valores iniciales habituales: `192.168.0.10:35000`; varían según el adaptador).
- Inicialización ELM327 con ATZ, ATE0, ATL0, ATS0, ATH0 y ATSP0.
- Lectura OBD2 genérica de RPM, temperatura de refrigerante, velocidad, MAP, temperatura de admisión, carga, acelerador, voltaje ECU y PIDs genéricos EGR.
- Lectura de códigos DTC modo 03 y solicitud de borrado modo 04.
- Panel inicial de sensores y registro de eventos de sesión.

## Abrir y compilar
1. Abrir la carpeta `AutoScanPro` en Android Studio (Giraffe o posterior; recomendado Ladybug o posterior).
2. Instalar Android SDK 35 y JDK 17.
3. Sincronizar Gradle y ejecutar en un teléfono Android.

## Conexión del adaptador
1. Con el vehículo detenido, conectar el ELM327 al puerto OBD2.
2. Poner el contacto según las instrucciones del vehículo/adaptador.
3. Conectar el teléfono a la red WiFi emitida por el ELM327.
4. En la app, probar IP/puerto indicados por el fabricante. `192.168.0.10` y `35000` son solo valores iniciales frecuentes, no universales.

## Limitaciones conocidas / siguientes tareas
- Esta base aún no es un producto validado ni un APK firmado.
- El historial es de sesión y se debe migrar a Room/SQLite para persistencia.
- Se debe mejorar el manejo de respuestas multi-ECU, CAN headers, timeouts, adaptadores ELM327 clonados y pérdida de red.
- El DPF del Mokka 1.5 diésel suele requerir PIDs/servicios específicos del fabricante; no se deben inventar valores ni asumir que el PID genérico está disponible. La siguiente fase debe identificar ECU, protocolo y parámetros compatibles con el vehículo real.
- La lectura genérica de EGR (PIDs 2C/2D) solo funciona si la ECU los soporta.
- Borrar DTC usa OBD2 Mode 04 y puede borrar datos congelados/monitores; mostrar confirmación y guardar códigos antes de implementarlo en producción.
- Antes de usar en carretera, validar en banco/estacionado y no mostrar datos estimados como datos reales.

## Compilación automática del APK con GitHub Actions
1. Sube el contenido de esta carpeta a un repositorio GitHub (rama `main` o `master`).
2. Abre la pestaña **Actions** del repositorio.
3. Ejecuta **Build AutoScan Pro APK** con **Run workflow** (o espera a que compile al hacer push).
4. Cuando termine correctamente, abre la ejecución y descarga el artefacto **AutoScanPro-debug-apk**.
5. Dentro del ZIP descargado estará `app-debug.apk`, que puedes transferir e instalar en Android.

El APK de depuración sirve para pruebas. Para distribuir una versión pública se debe generar y proteger una clave de firma de release.
