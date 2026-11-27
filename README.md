# The Outfit Mobile

Aplicación móvil de comercio electrónico para **The Outfit**, desarrollada con **React Native**, **Expo** y **Firebase**. Permite explorar el catálogo de prendas para mujer y hombre, buscar productos en tiempo real, filtrar por categorías/tallas/colores, gestionar favoritos, administrar la cesta de compras, realizar pedidos e iniciar sesión con correo electrónico o Google.

---

## Descarga directa (APK para Android)

Puedes descargar e instalar directamente el APK compilado de la aplicación en cualquier dispositivo Android desde el siguiente enlace:

- **Descargar APK:** https://expo.dev/artifacts/eas/l0cKe078fe9GjZ3arhHTLXgXNKabdBxqtGA1bj3lfaM.apk

> **Nota de instalación:** Abre el enlace desde tu dispositivo Android, descarga el archivo `.apk` y ábrelo para instalarlo (acepta el permiso de *Instalar aplicaciones desconocidas* si el sistema lo solicita).

---

## Requisitos previos

Antes de ejecutar el proyecto en un entorno de desarrollo local, asegúrate de tener instalado:

- [Node.js 20 LTS o superior](https://nodejs.org/)
- [Git](https://git-scm.com/)
- [Android Studio](https://developer.android.com/studio) (con **Android SDK**, **Platform-Tools** y un emulador configurado o dispositivo físico con depuración USB)

---

## Pasos para ejecutar el programa

### 1. Clonar el repositorio

En Windows se recomienda clonar el proyecto en una **ruta corta y sin espacios** (por ejemplo, `C:\o`) para evitar el límite de 260 caracteres durante la compilación nativa de Android:

```powershell
git clone https://github.com/jonatanooo/The-Outfit-Mobile.git C:\o
cd C:\o
```

### 2. Instalar dependencias

Instala los paquetes necesarios del proyecto:

```powershell
npm install
```

### 3. Configurar variables de entorno

Crea un archivo llamado `.env` en la raíz del proyecto con el identificador de cliente web para el inicio de sesión con Google:

```env
EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID=317665000506-7nh1dr5smdo6lpevda7gao8ki859gopf.apps.googleusercontent.com
```

### 4. Preparar el emulador o dispositivo Android

1. Abre **Android Studio** → **Device Manager** e inicia un emulador Android (por ejemplo, **Pixel 8**), o conecta un teléfono Android físico con **Depuración por USB** activada.
2. En tu terminal PowerShell, configura las variables de entorno de Android y el JDK incluido en Android Studio:

```powershell
$env:ANDROID_HOME="$env:LOCALAPPDATA\Android\Sdk"
$env:JAVA_HOME="C:\Program Files\Android\Android Studio\jbr"
$env:Path += ";$env:ANDROID_HOME\platform-tools"
```

3. Verifica que el dispositivo sea reconocido correctamente:

```powershell
adb devices
```

### 5. Compilar y ejecutar la aplicación (primera vez)

Ejecuta la compilación nativa de desarrollo e instálala automáticamente en el emulador o dispositivo conectado:

```powershell
npx expo run:android
```

> **Importante:** Se utiliza `npx expo run:android` (Development Build) porque la autenticación nativa con Google requiere módulos nativos que no vienen incluidos en Expo Go. La primera compilación puede tardar algunos minutos.

### 6. Iniciar el servidor en ejecuciones posteriores

Una vez que la app de desarrollo ya está instalada en el emulador o dispositivo, no necesitas volver a compilar (salvo que agregues nuevas librerías nativas). Basta con iniciar el servidor Metro:

```powershell
npx expo start --dev-client
```

Con el emulador abierto, presiona la tecla `a` en la terminal para abrir la aplicación. Si solo deseas iniciar el servidor estándar de Expo, también puedes usar `npm start` o `npx expo start`.

---

## Documentación adicional

Para consultar soluciones a errores comunes de entorno o detalles específicos de flujo, revisa la carpeta `docs/`:

- `docs/MANUAL_EJECUCION.md` — Guía detallada de configuración en Windows y solución de problemas frecuentes.
- `docs/CARRITO_Y_PAGOS.md` — Documentación del flujo de cesta, inventario y pasarela de pago.
