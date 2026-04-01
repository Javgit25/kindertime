# 🛠️ GUÍA DE SETUP - ENTORNO DE DESARROLLO
## Sistema de Control de Asistencia para Jardines Infantiles

---

## 📋 ÍNDICE
1. [Verificación Inicial](#1-verificación-inicial)
2. [Instalación de Xcode](#2-instalación-de-xcode)
3. [Instalación de Flutter](#3-instalación-de-flutter)
4. [Instalación de Node.js](#4-instalación-de-nodejs)
5. [Configuración de VS Code](#5-configuración-de-vs-code)
6. [Creación de Cuenta Apple Developer](#6-creación-de-cuenta-apple-developer)
7. [Creación de Cuenta Google Play Console](#7-creación-de-cuenta-google-play-console)
8. [Configuración de Firebase](#8-configuración-de-firebase)
9. [Testing del Entorno](#9-testing-del-entorno)
10. [Próximos Pasos](#10-próximos-pasos)

---

## 1. VERIFICACIÓN INICIAL

### 1.1 Información de tu Mac

Primero necesitamos saber qué versión de macOS tenés.

**Paso 1:** Click en  (menú Apple) → Acerca de esta Mac

**Anota:**
- Versión de macOS: _______________ (Ej: Sonoma 14.2)
- Chip: _______________ (Intel o Apple Silicon M1/M2/M3)
- Memoria RAM: _______________ (Ej: 8 GB, 16 GB)

**Requisitos mínimos:**
- ✅ macOS 12.0 (Monterey) o superior
- ✅ 8 GB RAM mínimo (16 GB recomendado)
- ✅ 30 GB de espacio libre en disco

### 1.2 ¿Qué vamos a instalar?

```
┌─────────────────────────────────────────┐
│  TU MAC                                 │
├─────────────────────────────────────────┤
│                                         │
│  ✅ Xcode (para iOS)                    │
│  ✅ Command Line Tools                  │
│  ✅ Flutter SDK                         │
│  ✅ Node.js + npm                       │
│  ✅ Visual Studio Code                  │
│  ✅ Extensiones de VS Code              │
│  ✅ Android Studio (emulador)           │
│  ✅ Homebrew (gestor de paquetes)       │
│                                         │
└─────────────────────────────────────────┘
```

---

## 2. INSTALACIÓN DE XCODE

### 2.1 ¿Qué es Xcode?

Xcode es el IDE oficial de Apple para desarrollar apps de iOS/macOS. Lo necesitamos para:
- Compilar la app para iPhone/iPad
- Usar el simulador de iOS
- Probar en tu iPhone real
- Subir la app a App Store

### 2.2 Instalación

**Método 1: Desde App Store (Recomendado)**

1. Abre **App Store** en tu Mac
2. Busca **"Xcode"**
3. Click **"Obtener"** o **"Descargar"**
4. **IMPORTANTE:** Es una descarga GRANDE (~15 GB)
5. **TIEMPO:** Tarda 1-2 horas dependiendo de tu internet
6. Tomá un café ☕

**Mientras descarga Xcode, seguí con los siguientes pasos en otra terminal.**

### 2.3 Instalación de Command Line Tools

Abre **Terminal** (búscala en Spotlight con Cmd + Espacio)

```bash
# Instalar Command Line Tools
xcode-select --install
```

Te aparecerá una ventana emergente:
- Click **"Instalar"**
- Acepta los términos
- Espera 5-10 minutos

### 2.4 Verificación de Xcode

**Una vez que Xcode termine de descargar:**

```bash
# Verificar que Xcode está instalado
xcode-select -p

# Debería mostrar algo como:
# /Applications/Xcode.app/Contents/Developer
```

**Abrir Xcode por primera vez:**

1. Abre **Xcode** desde Aplicaciones
2. Acepta el acuerdo de licencia
3. Xcode instalará componentes adicionales
4. **Espera 10-15 minutos** (primera vez)
5. Cuando termine, cierra Xcode

### 2.5 Configurar simulador de iOS

```bash
# Abrir Simulador
open -a Simulator

# Si funciona, deberías ver un iPhone virtual
# Ciérralo por ahora
```

---

## 3. INSTALACIÓN DE FLUTTER

### 3.1 ¿Qué es Flutter?

Flutter es el framework que usaremos para crear las apps móviles. Con Flutter escribís el código una vez y funciona en Android e iOS.

### 3.2 Instalación vía Homebrew

**Paso 1: Instalar Homebrew (si no lo tenés)**

```bash
# Verificar si tenés Homebrew
brew --version

# Si no lo tenés, instalarlo:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

**Paso 2: Instalar Flutter**

```bash
# Instalar Flutter
brew install --cask flutter

# Esto tarda 5-10 minutos
```

**Paso 3: Agregar Flutter al PATH**

```bash
# Abre tu archivo de configuración de shell
# Si usas zsh (default en Mac moderno):
nano ~/.zshrc

# Si usas bash:
nano ~/.bash_profile
```

**Agrega esta línea al final del archivo:**

```bash
export PATH="$PATH:/opt/homebrew/bin/flutter/bin"
```

**Guarda:**
- Ctrl + O (escribir)
- Enter (confirmar)
- Ctrl + X (salir)

**Recarga la configuración:**

```bash
source ~/.zshrc
# o
source ~/.bash_profile
```

### 3.3 Verificación de Flutter

```bash
# Verificar versión de Flutter
flutter --version

# Debería mostrar algo como:
# Flutter 3.16.0 • channel stable

# Verificar que todo está OK
flutter doctor
```

### 3.4 Entender flutter doctor

El comando `flutter doctor` te muestra el estado de tu instalación:

```
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.16.0, on macOS 14.2)
[✓] Xcode - develop for iOS and macOS (Xcode 15.1)
[✓] Chrome - develop for the web
[✓] Android Studio (version 2023.1)
[✓] VS Code (version 1.85)
[✓] Connected device (1 available)
[✓] Network resources

• No issues found!
```

**Símbolos:**
- ✓ = Perfecto, todo bien
- ! = Advertencia, puede funcionar pero no es ideal
- ✗ = Error, necesitás arreglarlo

**Posibles advertencias (no te preocupes por ahora):**
- Android toolchain → Lo instalamos después
- Android Studio → Opcional para iOS, necesario para Android
- CocoaPods → Flutter lo instala automáticamente cuando lo necesita

### 3.5 Aceptar licencias

```bash
# Aceptar licencias de Android (si las pide)
flutter doctor --android-licenses

# Responde 'y' (yes) a todas
```

---

## 4. INSTALACIÓN DE NODE.JS

### 4.1 ¿Qué es Node.js?

Node.js es el runtime de JavaScript que necesitamos para:
- Ejecutar Next.js (Panel Web)
- Usar npm (gestor de paquetes)
- Firebase CLI
- Herramientas de desarrollo web

### 4.2 Instalación vía Homebrew

```bash
# Instalar Node.js (incluye npm)
brew install node

# Verificar instalación
node --version
# Debería mostrar: v20.x.x o superior

npm --version
# Debería mostrar: 10.x.x o superior
```

### 4.3 Instalar pnpm (opcional pero recomendado)

pnpm es más rápido que npm y usa menos espacio.

```bash
# Instalar pnpm globalmente
npm install -g pnpm

# Verificar
pnpm --version
```

### 4.4 Instalar Firebase CLI

```bash
# Instalar Firebase Tools
npm install -g firebase-tools

# Verificar
firebase --version

# Login en Firebase (lo haremos después)
# firebase login
```

---

## 5. CONFIGURACIÓN DE VS CODE

### 5.1 Instalación de Visual Studio Code

**Descarga VS Code:**
1. Ve a https://code.visualstudio.com/
2. Click **"Download for Mac"**
3. Abre el archivo `.dmg` descargado
4. Arrastra **Visual Studio Code** a **Aplicaciones**
5. Abre VS Code desde Aplicaciones

### 5.2 Instalar extensiones esenciales

**Método 1: Desde VS Code**

1. Abre VS Code
2. Click en el ícono de **Extensiones** (cuadrado con 4 cuadraditos)
3. Busca e instala estas extensiones:

```
EXTENSIONES OBLIGATORIAS:
✅ Flutter (por Dart Code)
✅ Dart (por Dart Code)
✅ ES7+ React/Redux/React-Native snippets
✅ Prettier - Code formatter
✅ ESLint

EXTENSIONES RECOMENDADAS:
✅ Tailwind CSS IntelliSense
✅ Firebase
✅ GitLens
✅ Error Lens
✅ Material Icon Theme
✅ GitHub Copilot (opcional, $10/mes)
```

**Método 2: Desde terminal**

```bash
# Instalar extensiones desde terminal
code --install-extension Dart-Code.flutter
code --install-extension Dart-Code.dart-code
code --install-extension dsznajder.es7-react-js-snippets
code --install-extension esbenp.prettier-vscode
code --install-extension dbaeumer.vscode-eslint
code --install-extension bradlc.vscode-tailwindcss
code --install-extension toba.vsfire
```

### 5.3 Configuración de VS Code

**Abrir settings.json:**

1. Cmd + Shift + P
2. Escribe: "Preferences: Open User Settings (JSON)"
3. Enter

**Agrega esta configuración:**

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "[dart]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "Dart-Code.dart-code",
    "editor.selectionHighlight": false,
    "editor.suggest.snippetsPreventQuickSuggestions": false,
    "editor.suggestSelection": "first",
    "editor.tabCompletion": "onlySnippets",
    "editor.wordBasedSuggestions": false
  },
  "dart.flutterSdkPath": "/opt/homebrew/Caskroom/flutter",
  "terminal.integrated.defaultProfile.osx": "zsh"
}
```

**Guarda el archivo:** Cmd + S

### 5.4 Configurar Flutter en VS Code

```bash
# Desde terminal en VS Code (Ctrl + `)
flutter doctor

# Si todo está OK, verifica que VS Code detecta Flutter:
# Cmd + Shift + P → "Flutter: Doctor"
```

---

## 6. CREACIÓN DE CUENTA APPLE DEVELOPER

### 6.1 ¿Por qué necesitás esto?

Para publicar apps en App Store y probar en dispositivos iOS reales (tu iPhone/iPad).

### 6.2 Creación de cuenta

**Paso 1: Apple ID**

1. Ya tenés Apple ID (el de tu Mac/iPhone)
2. Ve a https://appleid.apple.com
3. Verifica que tu cuenta esté activa

**Paso 2: Inscripción en Apple Developer Program**

1. Ve a https://developer.apple.com/programs/
2. Click **"Enroll"**
3. Login con tu Apple ID
4. Selecciona **"Individual"** (no empresa)
5. Completa el formulario:
   - Nombre completo
   - Dirección
   - Teléfono
6. **Método de pago:**
   - $99 USD/año
   - Tarjeta de crédito internacional
7. Acepta términos y condiciones
8. Click **"Purchase"**

**IMPORTANTE:**
- Tarda 24-48 horas en activarse
- Recibirás email de confirmación
- Solo después podés testear en dispositivos reales

**Por ahora puedes seguir con el simulador.**

### 6.3 Verificación

Una vez aprobada tu cuenta:

```bash
# En Xcode, ve a:
# Xcode → Settings → Accounts → Click + → Add Apple ID
# Ingresa tu Apple ID del developer program
```

---

## 7. CREACIÓN DE CUENTA GOOGLE PLAY CONSOLE

### 7.1 ¿Por qué necesitás esto?

Para publicar apps en Google Play Store (Android).

### 7.2 Creación de cuenta

**Paso 1: Cuenta de Google**

1. Ya tenés cuenta de Google
2. Ve a https://play.google.com/console

**Paso 2: Registro como desarrollador**

1. Click **"Crear cuenta"**
2. Selecciona **"Personal"** (no organización)
3. Acepta acuerdo de distribución para desarrolladores
4. **Pago único:**
   - $25 USD (una sola vez)
   - Tarjeta de crédito
5. Completa información:
   - Nombre del desarrollador: "Tu Nombre" o "Jardines Connect"
   - Email de contacto
   - Sitio web (opcional por ahora)
   - Categoría: Educación

**IMPORTANTE:**
- Es un pago ÚNICO, no anual como Apple
- Tarda 24-48 horas en verificar identidad
- Puedes seguir desarrollando mientras tanto

---

## 8. CONFIGURACIÓN DE FIREBASE

### 8.1 Crear proyecto Firebase

**Paso 1: Firebase Console**

1. Ve a https://console.firebase.google.com
2. Click **"Agregar proyecto"** o **"Create a project"**
3. Nombre del proyecto: `jardin-connect`
4. Click **"Continuar"**
5. Google Analytics: Activa (recomendado)
6. Cuenta de Analytics: Default Account
7. Click **"Crear proyecto"**
8. Espera 30 segundos
9. Click **"Continuar"**

### 8.2 Configurar Authentication

1. En el menú lateral: **Authentication**
2. Click **"Comenzar"** o **"Get started"**
3. Click en **"Email/Password"**
4. Activa el toggle
5. Click **"Guardar"**

### 8.3 Configurar Firestore

1. En el menú lateral: **Firestore Database**
2. Click **"Crear base de datos"**
3. Modo: **"Producción"** (cambiaremos las reglas después)
4. Ubicación: **"us-central1"** (o la más cercana)
5. Click **"Habilitar"**
6. Espera 1 minuto

### 8.4 Configurar Storage

1. En el menú lateral: **Storage**
2. Click **"Comenzar"**
3. Modo: **"Producción"**
4. Ubicación: **"us-central1"**
5. Click **"Listo"**

### 8.5 Configurar Cloud Messaging (Notificaciones)

1. En el menú lateral: **Cloud Messaging**
2. Ya está habilitado por default
3. No necesitas hacer nada más por ahora

### 8.6 Agregar app iOS

1. En Project Overview, click en ícono de **iOS** (manzana)
2. Bundle ID: `com.jardinconnect.app` (lo cambiaremos después)
3. Nickname: "Jardín Connect iOS"
4. App Store ID: (dejar vacío por ahora)
5. Click **"Registrar app"**
6. **Descargar GoogleService-Info.plist**
   - Guarda este archivo, lo necesitaremos después
7. Click **"Siguiente"** → **"Siguiente"** → **"Continuar a la consola"**

### 8.7 Agregar app Android

1. En Project Overview, click en ícono de **Android**
2. Package name: `com.jardinconnect.app`
3. Nickname: "Jardín Connect Android"
4. SHA-1: (lo generamos después)
5. Click **"Registrar app"**
6. **Descargar google-services.json**
   - Guarda este archivo
7. Click **"Siguiente"** → **"Siguiente"** → **"Continuar a la consola"**

### 8.8 Instalar Firebase CLI

```bash
# Ya lo instalamos antes, pero verificamos
firebase --version

# Login en Firebase
firebase login

# Esto abrirá el navegador
# Login con tu cuenta de Google
# Autoriza la aplicación
```

---

## 9. TESTING DEL ENTORNO

### 9.1 Test de Flutter

**Crear app de prueba:**

```bash
# Crear carpeta para proyectos
mkdir ~/proyectos
cd ~/proyectos

# Crear app Flutter de prueba
flutter create test_app

# Entrar a la carpeta
cd test_app

# Abrir en VS Code
code .
```

**En VS Code:**

1. Abre el archivo `lib/main.dart`
2. En la esquina inferior derecha, click donde dice el dispositivo
3. Selecciona **"iPhone 15 Pro (simulator)"**
4. Presiona **F5** o click en **Run → Start Debugging**

**¿Qué debería pasar?**
- Se abre el simulador de iPhone
- Se compila la app (primera vez tarda 3-5 minutos)
- Aparece una app con contador

**Si funciona:** ✅ Flutter está OK

### 9.2 Test de Node.js

```bash
# Crear carpeta de prueba
cd ~/proyectos
mkdir test_nextjs
cd test_nextjs

# Crear app Next.js de prueba
npx create-next-app@latest . --typescript --tailwind --app --no-src-dir --import-alias "@/*"

# Responde:
# - Would you like to use TypeScript? → Yes
# - Would you like to use ESLint? → Yes
# - Would you like to use Tailwind CSS? → Yes
# - Would you like to use `src/` directory? → No
# - Would you like to use App Router? → Yes
# - Would you like to customize the default import alias? → No

# Ejecutar servidor de desarrollo
npm run dev
```

**Abre el navegador:**
- Ve a http://localhost:3000
- Deberías ver la página de inicio de Next.js

**Si funciona:** ✅ Node.js y Next.js están OK

**Detener servidor:** Ctrl + C en la terminal

### 9.3 Test de iPhone Real

**Conecta tu iPhone:**

1. Conecta iPhone a tu Mac con cable
2. En iPhone: Confía en la computadora
3. En VS Code, en el selector de dispositivos debería aparecer tu iPhone
4. Selecciona tu iPhone
5. Presiona F5

**Si pide código de firma:**
- Xcode → Settings → Accounts
- Selecciona tu Apple ID
- En el proyecto, ve a Signing & Capabilities
- Team: Selecciona tu equipo (tu nombre)
- Bundle Identifier: Cámbialo a algo único

**Si funciona:** ✅ Podés deployar en iPhone real

### 9.4 Verificación final

```bash
# Ejecutar diagnóstico completo
flutter doctor -v

# TODO debería estar con ✓ excepto:
# - Android toolchain (lo instalamos después si querés)
# - Android Studio (opcional)
```

**Checklist:**

```
✅ Flutter instalado y funcionando
✅ Xcode instalado
✅ Simulador iOS funcionando
✅ iPhone real detectado
✅ Node.js instalado
✅ VS Code configurado
✅ Firebase proyecto creado
✅ Apple Developer en proceso
✅ Google Play Console en proceso
```

---

## 10. PRÓXIMOS PASOS

### 10.1 Mientras esperás las cuentas de developer

Podés empezar a desarrollar usando:
- ✅ Simulador de iOS (no necesita cuenta)
- ✅ Web browser (Next.js)
- ✅ Firebase (ya está configurado)

### 10.2 Cuando se active Apple Developer

```bash
# Configurar certificados
# Lo haremos juntos cuando llegue la aprobación
```

### 10.3 Cuando se active Google Play Console

```bash
# Generar SHA-1 para Android
# Lo haremos juntos cuando llegue la aprobación
```

### 10.4 Orden de desarrollo propuesto

```
SEMANA 1:
├─ Día 1-2: Setup (ESTO) ✅
├─ Día 3-4: Crear estructura del proyecto Flutter
├─ Día 5-6: Pantallas de autenticación
└─ Día 7: Primera integración con Firebase

SEMANA 2:
├─ Día 8-9: Sistema de vinculación
├─ Día 10-12: Escaneo de QR
└─ Día 13-14: Registro de ingreso/egreso
```

---

## 🎯 RESUMEN DE COMANDOS ÚTILES

### Verificación rápida

```bash
# Ver versiones instaladas
flutter --version
node --version
npm --version
firebase --version
xcode-select -p

# Diagnóstico completo
flutter doctor -v
```

### Crear proyectos

```bash
# Nuevo proyecto Flutter
flutter create nombre_proyecto

# Nuevo proyecto Next.js
npx create-next-app@latest nombre_proyecto --typescript --tailwind --app
```

### Ejecutar proyectos

```bash
# Flutter (en carpeta del proyecto)
flutter run

# Next.js (en carpeta del proyecto)
npm run dev
```

### Limpiar problemas

```bash
# Flutter: limpiar cache
flutter clean
flutter pub get

# Next.js: reinstalar dependencias
rm -rf node_modules package-lock.json
npm install
```

---

## ❓ TROUBLESHOOTING COMÚN

### Problema: "flutter: command not found"

```bash
# Agregar Flutter al PATH
export PATH="$PATH:/opt/homebrew/bin/flutter/bin"

# Agregar permanentemente a ~/.zshrc
echo 'export PATH="$PATH:/opt/homebrew/bin/flutter/bin"' >> ~/.zshrc
source ~/.zshrc
```

### Problema: Xcode no está instalado correctamente

```bash
# Reinstalar command line tools
sudo rm -rf /Library/Developer/CommandLineTools
xcode-select --install
```

### Problema: CocoaPods no funciona

```bash
# Reinstalar CocoaPods
sudo gem install cocoapods

# Actualizar repos
pod repo update
```

### Problema: Simulador iOS no arranca

```bash
# Resetear simulador
xcrun simctl erase all

# Reiniciar simulador
killall Simulator
open -a Simulator
```

### Problema: Puerto 3000 ocupado (Next.js)

```bash
# Matar proceso en puerto 3000
lsof -ti:3000 | xargs kill -9

# O usar otro puerto
npm run dev -- -p 3001
```

---

## 📞 SOPORTE

Si algo no funciona, anota:
1. El comando que ejecutaste
2. El error completo que apareció
3. La versión de macOS
4. Capturas de pantalla

Y me lo pasás para ayudarte a resolverlo.

---

## ✅ CHECKLIST FINAL

Antes de empezar a programar, verifica que:

```
INSTALACIONES:
□ Xcode instalado y funcionando
□ Flutter instalado (flutter --version funciona)
□ Node.js instalado (node --version funciona)
□ VS Code instalado con extensiones
□ Homebrew instalado

CUENTAS:
□ Proyecto Firebase creado
□ Apple Developer en proceso (o aprobado)
□ Google Play Console en proceso (o aprobado)

TESTING:
□ Simulador iOS funciona
□ iPhone conectado y detectado
□ App de prueba Flutter corrió exitosamente
□ App de prueba Next.js corrió exitosamente

ARCHIVOS GUARDADOS:
□ GoogleService-Info.plist descargado
□ google-services.json descargado
```

---

## 🚀 LISTO PARA EMPEZAR

Una vez que todo esté ✅, podemos empezar con:

**SEMANA 1 - DÍA 3:**
- Crear proyecto real "jardin_connect_app"
- Estructura de carpetas
- Configuración de Firebase
- Primera pantalla

---

**¿Listo para verificar tu entorno? Empezá con el Paso 1 y vamos paso a paso** 💪

Cualquier error que encuentres, me avisás y lo solucionamos juntos.
