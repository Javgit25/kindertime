# 🏗️ ARQUITECTURA TÉCNICA COMPLETA - FASE 1
## Sistema de Control de Asistencia para Jardines Infantiles
### Versión 2.0 - Actualizada

---

## 📚 ÍNDICE
1. [Visión General del Sistema](#1-visión-general-del-sistema)
2. [Componentes Principales](#2-componentes-principales)
3. [Estructura de Base de Datos Completa](#3-estructura-de-base-de-datos-completa)
4. [Sistema de Autorizaciones (Control del Jardín)](#4-sistema-de-autorizaciones-control-del-jardín)
5. [Flujos de Trabajo Detallados](#5-flujos-de-trabajo-detallados)
6. [Stack Tecnológico](#6-stack-tecnológico)
7. [Seguridad y Permisos](#7-seguridad-y-permisos)
8. [Plan de Implementación Semanal](#8-plan-de-implementación-semanal)
9. [Requerimientos de Hardware](#9-requerimientos-de-hardware)

---

## 1. VISIÓN GENERAL DEL SISTEMA

### 1.1 Arquitectura de 4 Capas

```
┌─────────────────────────────────────────────────────┐
│                   SISTEMA COMPLETO                   │
├─────────────────────────────────────────────────────┤
│                                                     │
│  CAPA 4: App Padres (Flutter)                      │
│  ├─ Usuario: Padres y tutores autorizados          │
│  ├─ Dispositivo: Celular personal (Android/iOS)    │
│  └─ Función: Escanear QR y registrar hijo          │
│                                                     │
│  CAPA 3: Panel Web Administrativo (Next.js)        │
│  ├─ Usuario: Administradores del jardín            │
│  ├─ Dispositivo: Computadora de escritorio         │
│  └─ Función: Gestionar todo el sistema             │
│                                                     │
│  CAPA 2: App Tablet (Flutter)                      │
│  ├─ Usuario: Docentes (solo backup)                │
│  ├─ Dispositivo: Tablet fija en entrada            │
│  └─ Función: Mostrar QR + registro manual          │
│                                                     │
│  CAPA 1: Firebase (Backend)                        │
│  ├─ Servicios: Firestore, Auth, Storage, FCM       │
│  ├─ Función: Base de datos y lógica de servidor    │
│  └─ Actualización: Tiempo real para todos          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Flujo de Comunicación

```
    ┌──────────────┐
    │  App Padres  │
    │  (Celular)   │
    └──────┬───────┘
           │
           │ Escanea QR
           │ Registra hijo
           │
    ┌──────▼───────┐         ┌──────────────┐
    │   Firebase   │◄────────┤  Panel Web   │
    │   (Backend)  │────────►│  (Admin)     │
    └──────┬───────┘         └──────────────┘
           │
           │ Actualiza
           │ en tiempo real
           │
    ┌──────▼───────┐
    │  App Tablet  │
    │  (Entrada)   │
    └──────────────┘
```

**Explicación simple:**
- **Firebase** es el cerebro central que guarda todo
- **App Padres** y **Panel Web** piden y guardan información
- **App Tablet** muestra información y permite registro manual de emergencia
- Todo se actualiza en **tiempo real** (cuando algo cambia, todos lo ven instantáneamente)

---

## 2. COMPONENTES PRINCIPALES

### 2.1 App Móvil para Padres (Flutter)

**Propósito:** Que padres y tutores autorizados puedan registrar ingreso/egreso de los niños.

#### **Pantallas principales:**

##### 1. **Pantalla de Bienvenida / Login**
```
┌─────────────────────────────────────┐
│                                     │
│         🏫 Jardines Connect        │
│                                     │
│    Control de asistencia simple    │
│       y seguro para tu hijo        │
│                                     │
│  ┌───────────────────────────────┐ │
│  │   📱 REGISTRARME               │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │   🔑 YA TENGO CUENTA           │ │
│  └───────────────────────────────┘ │
│                                     │
└─────────────────────────────────────┘
```

##### 2. **Registro de Usuario**
```
┌─────────────────────────────────────┐
│  ← Volver        Registrarme        │
├─────────────────────────────────────┤
│                                     │
│  Tus datos:                         │
│                                     │
│  📧 Email                           │
│  [carlos@gmail.com            ]    │
│                                     │
│  🔒 Contraseña                      │
│  [**********                  ]    │
│                                     │
│  👤 Nombre                          │
│  [Carlos                      ]    │
│                                     │
│  👤 Apellido                        │
│  [Gómez                       ]    │
│                                     │
│  🆔 DNI                             │
│  [12345678                    ]    │
│                                     │
│  📱 Teléfono                        │
│  [+54 9 351 123-4567          ]    │
│                                     │
│  ┌───────────────────────────────┐ │
│  │      CREAR CUENTA             │ │
│  └───────────────────────────────┘ │
│                                     │
└─────────────────────────────────────┘
```

##### 3. **Vinculación Inicial (Primera vez)**
```
┌─────────────────────────────────────┐
│  Vinculá a tu hijo                  │
├─────────────────────────────────────┤
│                                     │
│  Para comenzar, escaneá el código   │
│  QR del jardín de tu hijo           │
│                                     │
│         ┌─────────────┐            │
│         │             │            │
│         │   CÁMARA    │            │
│         │   ACTIVA    │            │
│         │             │            │
│         └─────────────┘            │
│                                     │
│  Apuntá a la tablet del jardín     │
│  o al papel que te dieron          │
│                                     │
│  ────────────────────────────────── │
│                                     │
│  ¿Tenés código manual?              │
│  [Ingresar código]                  │
│                                     │
└─────────────────────────────────────┘
```

##### 4. **Después de escanear: Ingreso de código del niño**
```
┌─────────────────────────────────────┐
│  Jardín Sol Naciente               │
├─────────────────────────────────────┤
│                                     │
│  ✅ Jardín encontrado               │
│                                     │
│  Ahora ingresá el código            │
│  de tu hijo:                        │
│                                     │
│  🔢 Código del niño                 │
│  [1234                        ]    │
│                                     │
│  (Este código te lo dio el jardín   │
│   al inscribir a tu hijo)          │
│                                     │
│  ┌───────────────────────────────┐ │
│  │      VINCULAR                 │ │
│  └───────────────────────────────┘ │
│                                     │
└─────────────────────────────────────┘
```

##### 5. **Verificación y Confirmación**
```
┌─────────────────────────────────────┐
│  Verificá los datos                 │
├─────────────────────────────────────┤
│                                     │
│       ┌─────────────┐              │
│       │             │              │
│       │  Foto del   │              │
│       │    niño     │              │
│       │             │              │
│       └─────────────┘              │
│                                     │
│  👦 Juan Gómez                      │
│  🎂 4 años                          │
│  📍 Jardín Sol Naciente            │
│                                     │
│  ¿Este es tu hijo?                  │
│                                     │
│  ┌───────────────────────────────┐ │
│  │   ✅ SÍ, VINCULAR             │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │   ❌ No, reintentar           │ │
│  └───────────────────────────────┘ │
│                                     │
└─────────────────────────────────────┘
```

##### 6. **Pantalla Principal (Después de vincular)**
```
┌─────────────────────────────────────┐
│  🏠 Mis Hijos       🔔 ⚙️          │
├─────────────────────────────────────┤
│                                     │
│  ┌───────────────────────────────┐ │
│  │ 👦 Juan Gómez (4 años)       │ │
│  │ 📍 Jardín Sol Naciente       │ │
│  │                               │ │
│  │ 🟢 DENTRO desde 08:30        │ │
│  │ Ingreso: Hoy 08:30           │ │
│  │ Registrado por: Tú (Carlos)  │ │
│  │                               │ │
│  │ [📊 Ver historial]           │ │
│  │ [⚙️ Configuración]           │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │ 👧 Ana Gómez (6 años)        │ │
│  │ 📍 Jardín Luna Nueva         │ │
│  │                               │ │
│  │ 🔴 FUERA desde ayer 17:15    │ │
│  │ Egreso: Ayer 17:15           │ │
│  │ Retirado por: María (Madre)  │ │
│  │                               │ │
│  │ [📊 Ver historial]           │ │
│  │ [⚙️ Configuración]           │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │   📷 ESCANEAR QR DEL JARDÍN   │ │
│  └───────────────────────────────┘ │
│                                     │
└─────────────────────────────────────┘
```

##### 7. **Escaneo para Registrar (Uso diario)**
```
┌─────────────────────────────────────┐
│  ← Volver        Escanear QR        │
├─────────────────────────────────────┤
│                                     │
│         ┌─────────────┐            │
│         │             │            │
│         │   CÁMARA    │            │
│         │   ACTIVA    │            │
│         │             │            │
│         └─────────────┘            │
│                                     │
│  Apuntá al código QR de la tablet  │
│  del jardín                         │
│                                     │
│  💡 Tip: Mantené la cámara          │
│     estable para mejor lectura     │
│                                     │
└─────────────────────────────────────┘
```

##### 8. **Selección de Hijo (Después de escanear)**
```
┌─────────────────────────────────────┐
│  Jardín Sol Naciente                │
├─────────────────────────────────────┤
│                                     │
│  Seleccioná a tu hijo:              │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  👦  Juan Gómez (4 años)     │ │
│  │                               │ │
│  │  Estado actual: FUERA 🔴     │ │
│  │  Último egreso: Ayer 17:15   │ │
│  │                               │ │
│  │  ┌─────────────────────────┐ │ │
│  │  │  ⬆️ REGISTRAR INGRESO  │ │ │
│  │  └─────────────────────────┘ │ │
│  └───────────────────────────────┘ │
│                                     │
│  ℹ️ Ana no aparece porque está     │
│     en otro jardín                 │
│                                     │
└─────────────────────────────────────┘
```

##### 9. **Confirmación de Registro**
```
┌─────────────────────────────────────┐
│  ✅ Ingreso Registrado              │
├─────────────────────────────────────┤
│                                     │
│       ┌─────────────┐              │
│       │             │              │
│       │  Foto de    │              │
│       │    Juan     │              │
│       │             │              │
│       └─────────────┘              │
│                                     │
│  👦 Juan Gómez                      │
│  ⬆️ INGRESO                         │
│  🕐 08:30 hs                        │
│  📅 Miércoles 8 de enero           │
│                                     │
│  Registrado por: Carlos Gómez      │
│                                     │
│  ┌───────────────────────────────┐ │
│  │      VOLVER AL INICIO         │ │
│  └───────────────────────────────┘ │
│                                     │
└─────────────────────────────────────┘
```

##### 10. **Gestión de Adultos Autorizados**
```
┌─────────────────────────────────────┐
│  ← Volver    Adultos Autorizados    │
├─────────────────────────────────────┤
│                                     │
│  Personas autorizadas a retirar     │
│  a Juan del jardín:                 │
│                                     │
│  ✅ Carlos Gómez (Padre)            │
│     📱 App vinculada                │
│     DNI: 12345678                   │
│  ──────────────────────────────────  │
│                                     │
│  ✅ María López (Madre)             │
│     📱 App vinculada                │
│     DNI: 87654321                   │
│  ──────────────────────────────────  │
│                                     │
│  ✅ Roberto Fernández (Abuelo)      │
│     ❌ Sin app                      │
│     DNI: 11223344                   │
│  ──────────────────────────────────  │
│                                     │
│  ⏳ Juan Carlos Gómez (Tío)         │
│     Solicitud PENDIENTE             │
│     Esperando aprobación            │
│  ──────────────────────────────────  │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  ➕ Solicitar nueva autorización│ │
│  └───────────────────────────────┘ │
│                                     │
└─────────────────────────────────────┘
```

##### 11. **Solicitar Nueva Autorización**
```
┌─────────────────────────────────────┐
│  ← Volver   Nueva Autorización      │
├─────────────────────────────────────┤
│                                     │
│  Solicitá al jardín que autorice    │
│  a otra persona a retirar a Juan:   │
│                                     │
│  👤 Nombre                          │
│  [Juan Carlos                 ]    │
│                                     │
│  👤 Apellido                        │
│  [Gómez                       ]    │
│                                     │
│  🆔 DNI                             │
│  [99887766                    ]    │
│                                     │
│  👥 Relación con el niño            │
│  [Tío                         ▼]   │
│                                     │
│  📧 Email (opcional)                │
│  [juanc@gmail.com             ]    │
│                                     │
│  📱 Teléfono                        │
│  [+54 9 351 999-8877          ]    │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  ENVIAR SOLICITUD AL JARDÍN   │ │
│  └───────────────────────────────┘ │
│                                     │
│  ℹ️ El jardín revisará la          │
│     solicitud y te notificará      │
│                                     │
└─────────────────────────────────────┘
```

#### **Funcionalidades principales:**

1. **Registro y autenticación**
   - Login con email/contraseña
   - Registro de nuevo usuario
   - Recuperación de contraseña
   - Verificación de email

2. **Vinculación inicial**
   - Escaneo de QR del jardín
   - Ingreso de código del niño
   - Verificación de autorización
   - Vinculación automática

3. **Registro diario**
   - Escaneo rápido del QR
   - Selección de hijo (si tiene varios)
   - Registro automático de ingreso/egreso
   - Confirmación visual

4. **Gestión de hijos**
   - Ver estado actual (dentro/fuera)
   - Historial de asistencia
   - Múltiples hijos en múltiples jardines

5. **Gestión de autorizaciones**
   - Ver adultos autorizados
   - Solicitar nuevas autorizaciones
   - Ver estado de solicitudes pendientes

6. **Notificaciones**
   - Confirmación de registro
   - Aprobación de nuevas autorizaciones
   - Mensajes del jardín

---

### 2.2 App Tablet para Jardín (Flutter)

**Propósito:** Tablet fija en la entrada que muestra el QR del jardín y permite registro manual de emergencia.

#### **Pantallas principales:**

##### 1. **Pantalla Principal - QR Fijo**
```
┌─────────────────────────────────────┐
│  🏫 Jardín Sol Naciente   ⚙️       │
├─────────────────────────────────────┤
│                                     │
│    Escaneá este código con tu app  │
│         de Jardines Connect         │
│                                     │
│         ┌─────────────┐            │
│         │             │            │
│         │     QR      │            │
│         │   GIGANTE   │            │
│         │             │            │
│         │   JARDIN-   │            │
│         │     123     │            │
│         │             │            │
│         └─────────────┘            │
│                                     │
│  📍 Av. Colón 1234, Córdoba        │
│                                     │
│  ────────────────────────────────── │
│                                     │
│  👥 Niños en el jardín: 15          │
│  ⏰ Última actividad: hace 2 min    │
│                                     │
│  ────────────────────────────────── │
│                                     │
│  🆘 ¿Padre sin celular?             │
│  [Registrar manualmente]            │
│                                     │
└─────────────────────────────────────┘
```

##### 2. **Registro Manual - Input de Código**
```
┌─────────────────────────────────────┐
│  ← Volver   Registro Manual         │
├─────────────────────────────────────┤
│                                     │
│  Ingresá el código del niño:        │
│                                     │
│         ┌─────────────┐            │
│         │             │            │
│         │    1234     │            │
│         │             │            │
│         └─────────────┘            │
│                                     │
│   ┌───┐  ┌───┐  ┌───┐             │
│   │ 1 │  │ 2 │  │ 3 │             │
│   └───┘  └───┘  └───┘             │
│                                     │
│   ┌───┐  ┌───┐  ┌───┐             │
│   │ 4 │  │ 5 │  │ 6 │             │
│   └───┘  └───┘  └───┘             │
│                                     │
│   ┌───┐  ┌───┐  ┌───┐             │
│   │ 7 │  │ 8 │  │ 9 │             │
│   └───┘  └───┘  └───┘             │
│                                     │
│   ┌───┐  ┌───┐  ┌───┐             │
│   │ ← │  │ 0 │  │ ✓ │             │
│   └───┘  └───┘  └───┘             │
│                                     │
└─────────────────────────────────────┘
```

##### 3. **Verificación de Adultos Autorizados**
```
┌─────────────────────────────────────┐
│  Registro Manual                    │
├─────────────────────────────────────┤
│                                     │
│       ┌─────────────┐              │
│       │             │              │
│       │  Foto del   │              │
│       │    niño     │              │
│       │             │              │
│       └─────────────┘              │
│                                     │
│  👦 Juan Gómez (4 años)             │
│  🔴 Estado: FUERA                   │
│  Última actividad: Ayer 17:15      │
│                                     │
│  ────────────────────────────────── │
│                                     │
│  👥 Adultos autorizados:            │
│                                     │
│  ✅ Carlos Gómez (Padre)            │
│     DNI: 12345678                   │
│     [Ver DNI] [Seleccionar]        │
│  ──────────────────────────────────  │
│                                     │
│  ✅ María López (Madre)             │
│     DNI: 87654321                   │
│     [Ver DNI] [Seleccionar]        │
│  ──────────────────────────────────  │
│                                     │
│  ✅ Roberto Fernández (Abuelo)      │
│     DNI: 11223344                   │
│     [Ver DNI] [Seleccionar]        │
│                                     │
└─────────────────────────────────────┘
```

##### 4. **Ver DNI del Adulto**
```
┌─────────────────────────────────────┐
│  ← Volver   Verificar Identidad     │
├─────────────────────────────────────┤
│                                     │
│  Roberto Fernández (Abuelo)         │
│  DNI: 11223344                      │
│                                     │
│  ────────────────────────────────── │
│                                     │
│  Foto DNI registrada:               │
│                                     │
│       ┌─────────────┐              │
│       │             │              │
│       │  Foto del   │              │
│       │   DNI       │              │
│       │             │              │
│       └─────────────┘              │
│                                     │
│  Verificá que coincida con el       │
│  DNI que te muestra la persona      │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  ✅ COINCIDE - CONFIRMAR      │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  ❌ CANCELAR                  │ │
│  └───────────────────────────────┘ │
│                                     │
└─────────────────────────────────────┘
```

##### 5. **Confirmación de Registro Manual**
```
┌─────────────────────────────────────┐
│  Confirmar Registro                 │
├─────────────────────────────────────┤
│                                     │
│       ┌─────────────┐              │
│       │             │              │
│       │  Foto del   │              │
│       │    niño     │              │
│       │             │              │
│       └─────────────┘              │
│                                     │
│  👦 Juan Gómez                      │
│  ⬆️ INGRESO                         │
│  🕐 08:30 hs                        │
│                                     │
│  Retirado por:                      │
│  👴 Roberto Fernández (Abuelo)      │
│                                     │
│  ¿Confirmar registro?               │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  ✅ CONFIRMAR INGRESO         │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  ❌ CANCELAR                  │ │
│  └───────────────────────────────┘ │
│                                     │
└─────────────────────────────────────┘
```

#### **Funcionalidades principales:**

1. **Modo Kiosco**
   - Pantalla siempre encendida
   - QR visible permanentemente
   - Actualización en tiempo real de estadísticas

2. **Registro manual de emergencia**
   - Input de código numérico
   - Verificación de adultos autorizados
   - Visualización de DNI registrado
   - Confirmación de identidad

3. **Estadísticas en vivo**
   - Niños actualmente en el jardín
   - Última actividad registrada
   - Alertas visuales

4. **Configuración**
   - Login de docente (solo para acceder a config)
   - Sincronización con servidor
   - Modo offline

---

### 2.3 Panel Web Administrativo (Next.js)

**Propósito:** Herramienta completa para que el administrador del jardín gestione todo el sistema.

#### **Secciones principales:**

##### 1. **Dashboard (Página Principal)**
```
┌──────────────────────────────────────────────────────┐
│  🏫 Jardín Sol Naciente             Admin: María G.  │
├──────────────────────────────────────────────────────┤
│                                                      │
│  📊 RESUMEN DE HOY                                   │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐   │
│  │ 👦 Niños   │  │ ⬆️ Ingresos│  │ ⬇️ Egresos │   │
│  │ en jardín  │  │    hoy     │  │    hoy     │   │
│  │            │  │            │  │            │   │
│  │     15     │  │     23     │  │     8      │   │
│  └────────────┘  └────────────┘  └────────────┘   │
│                                                      │
│  ⏰ ACTIVIDAD RECIENTE                              │
│  ┌──────────────────────────────────────────────┐  │
│  │ 🟢 08:45 - Juan Pérez - INGRESO              │  │
│  │            Registrado por: Carlos Gómez      │  │
│  │                                               │  │
│  │ 🟢 08:50 - Ana López - INGRESO               │  │
│  │            Registrado por: María López       │  │
│  │                                               │  │
│  │ 🔴 09:00 - Pedro Ruiz - EGRESO               │  │
│  │            Retirado por: Roberto F. (Manual) │  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
│  🔔 NOTIFICACIONES PENDIENTES                       │
│  ┌──────────────────────────────────────────────┐  │
│  │ ⏳ 2 solicitudes de vinculación pendientes   │  │
│  │ ⏳ 1 solicitud de nueva autorización         │  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

##### 2. **Gestión de Niños**
```
┌──────────────────────────────────────────────────────┐
│  👦 Gestión de Niños                    [➕ Agregar] │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Buscar: [                     ] 🔍  Filtros: [Todos▼]│
│                                                      │
│  ┌──────────────────────────────────────────────┐  │
│  │ 👦 Juan Gómez (4 años)             🟢 DENTRO │  │
│  │ Código: 1234                                  │  │
│  │ Ingreso: 08:30 | Registrado por: Carlos G.   │  │
│  │                                               │  │
│  │ 👥 Adultos autorizados: 3                     │  │
│  │ [Ver detalles] [Editar] [Generar QR]        │  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
│  ┌──────────────────────────────────────────────┐  │
│  │ 👧 Ana López (5 años)              🔴 FUERA  │  │
│  │ Código: 5678                                  │  │
│  │ Último egreso: Ayer 17:15                     │  │
│  │                                               │  │
│  │ 👥 Adultos autorizados: 2                     │  │
│  │ [Ver detalles] [Editar] [Generar QR]        │  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
│  ┌──────────────────────────────────────────────┐  │
│  │ 👦 Pedro Ruiz (3 años)             🔴 FUERA  │  │
│  │ Código: 9012                                  │  │
│  │ Último egreso: Hoy 09:00                      │  │
│  │                                               │  │
│  │ 👥 Adultos autorizados: 4                     │  │
│  │ [Ver detalles] [Editar] [Generar QR]        │  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

##### 3. **Agregar Nuevo Niño**
```
┌──────────────────────────────────────────────────────┐
│  ← Volver          Agregar Nuevo Niño                │
├──────────────────────────────────────────────────────┤
│                                                      │
│  📋 DATOS DEL NIÑO                                   │
│                                                      │
│  👤 Nombre *                                         │
│  [Juan                                         ]    │
│                                                      │
│  👤 Apellido *                                       │
│  [Gómez                                        ]    │
│                                                      │
│  📅 Fecha de nacimiento *                            │
│  [15/05/2020                                   ]    │
│                                                      │
│  📸 Foto *                                           │
│  [Subir foto...]          [Vista previa]            │
│                                                      │
│  ────────────────────────────────────────────────    │
│                                                      │
│  👥 ADULTOS AUTORIZADOS (mínimo 1)                   │
│                                                      │
│  Adulto 1 (Principal):                               │
│  👤 Nombre: [Carlos                            ]    │
│  👤 Apellido: [Gómez                           ]    │
│  🆔 DNI: [12345678                             ]    │
│  📧 Email: [carlos@gmail.com                   ]    │
│  📱 Teléfono: [+54 9 351 123-4567              ]    │
│  👥 Relación: [Padre                           ▼]   │
│  📸 Foto DNI: [Subir frente] [Subir dorso]          │
│                                                      │
│  [➕ Agregar otro adulto autorizado]                │
│                                                      │
│  ────────────────────────────────────────────────    │
│                                                      │
│  ✅ Enviar invitación por email/SMS                  │
│                                                      │
│  ┌────────────────┐  ┌──────────────────┐          │
│  │    GUARDAR     │  │     CANCELAR     │          │
│  └────────────────┘  └──────────────────┘          │
│                                                      │
└──────────────────────────────────────────────────────┘
```

##### 4. **Ver Detalles del Niño**
```
┌──────────────────────────────────────────────────────┐
│  ← Volver          Juan Gómez                        │
├──────────────────────────────────────────────────────┤
│                                                      │
│       ┌─────────────┐                               │
│       │             │         👦 Juan Gómez         │
│       │  Foto del   │         🎂 4 años             │
│       │    niño     │         🔢 Código: 1234       │
│       │             │         🟢 Estado: DENTRO     │
│       └─────────────┘                               │
│                                                      │
│  [Editar datos] [Generar QR] [Desactivar]          │
│                                                      │
│  ────────────────────────────────────────────────    │
│                                                      │
│  👥 ADULTOS AUTORIZADOS                              │
│                                                      │
│  ✅ Carlos Gómez (Padre)                             │
│     📱 App vinculada | DNI: 12345678                │
│     [Ver DNI] [Revocar autorización]                │
│  ──────────────────────────────────────────────────  │
│                                                      │
│  ✅ María López (Madre)                              │
│     📱 App vinculada | DNI: 87654321                │
│     [Ver DNI] [Revocar autorización]                │
│  ──────────────────────────────────────────────────  │
│                                                      │
│  ✅ Roberto Fernández (Abuelo)                       │
│     ❌ Sin app | DNI: 11223344                      │
│     [Ver DNI] [Enviar invitación] [Revocar]        │
│  ──────────────────────────────────────────────────  │
│                                                      │
│  ⏳ Juan Carlos Gómez (Tío) - PENDIENTE              │
│     Solicitado por: Carlos Gómez el 05/01/2025     │
│     [Aprobar] [Solicitar presencial] [Rechazar]    │
│                                                      │
│  [➕ Agregar adulto autorizado manualmente]         │
│                                                      │
│  ────────────────────────────────────────────────    │
│                                                      │
│  📊 HISTORIAL DE ASISTENCIA                          │
│                                                      │
│  [Ver historial completo]                            │
│  [Descargar reporte mensual]                         │
│                                                      │
└──────────────────────────────────────────────────────┘
```

##### 5. **Solicitudes Pendientes**
```
┌──────────────────────────────────────────────────────┐
│  🔔 Solicitudes Pendientes                           │
├──────────────────────────────────────────────────────┤
│                                                      │
│  📱 SOLICITUDES DE VINCULACIÓN (2)                   │
│                                                      │
│  ┌──────────────────────────────────────────────┐  │
│  │ Solicitud #1                                  │  │
│  │ Fecha: 07/01/2025 14:30                       │  │
│  │                                               │  │
│  │ Padre: Laura Martínez                         │  │
│  │ DNI: 22334455                                 │  │
│  │ Email: laura@gmail.com                        │  │
│  │                                               │  │
│  │ Niño solicitado:                              │  │
│  │ Código ingresado: 3456                        │  │
│  │ Niño encontrado: Sofía Martínez (3 años)     │  │
│  │                                               │  │
│  │ ✅ Datos coinciden con registro               │  │
│  │                                               │  │
│  │ [Aprobar vinculación] [Rechazar]             │  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
│  ┌──────────────────────────────────────────────┐  │
│  │ Solicitud #2                                  │  │
│  │ Fecha: 08/01/2025 08:15                       │  │
│  │                                               │  │
│  │ Padre: Diego Fernández                        │  │
│  │ DNI: 33445566                                 │  │
│  │ Email: diego@gmail.com                        │  │
│  │                                               │  │
│  │ Niño solicitado:                              │  │
│  │ Código ingresado: 7890                        │  │
│  │ Niño encontrado: Lucas Fernández (5 años)    │  │
│  │                                               │  │
│  │ ⚠️ ALERTA: DNI no coincide con registro      │  │
│  │ DNI registrado: 33445567                      │  │
│  │                                               │  │
│  │ [Contactar padre] [Aprobar] [Rechazar]       │  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
│  👥 SOLICITUDES DE NUEVAS AUTORIZACIONES (1)         │
│                                                      │
│  ┌──────────────────────────────────────────────┐  │
│  │ Solicitud de nueva autorización               │  │
│  │ Fecha: 06/01/2025 16:45                       │  │
│  │                                               │  │
│  │ Para niño: Juan Gómez (4 años)                │  │
│  │ Solicitado por: Carlos Gómez (Padre)         │  │
│  │                                               │  │
│  │ Nueva persona:                                │  │
│  │ Nombre: Juan Carlos Gómez                     │  │
│  │ DNI: 99887766                                 │  │
│  │ Relación: Tío                                 │  │
│  │ Email: juanc@gmail.com                        │  │
│  │                                               │  │
│  │ Notas del padre:                              │  │
│  │ "Es mi hermano, a veces retira a Juan        │  │
│  │  cuando yo trabajo tarde"                     │  │
│  │                                               │  │
│  │ [Aprobar inmediatamente]                      │  │
│  │ [Solicitar que venga presencial con DNI]     │  │
│  │ [Rechazar solicitud]                          │  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

##### 6. **Registros en Tiempo Real**
```
┌──────────────────────────────────────────────────────┐
│  📋 Registros de Hoy                                 │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Filtros: [Todos▼] [Hoy▼] [Todo el día▼]     🔍    │
│                                                      │
│  ┌──────────────────────────────────────────────┐  │
│  │ Hora  │ Niño        │ Tipo    │ Registrado por││
│  ├──────────────────────────────────────────────┤  │
│  │ 08:30 │ Juan Gómez  │ ⬆️ Ingreso│ Carlos G.  ││  │
│  │       │             │          │ (App)      ││  │
│  ├──────────────────────────────────────────────┤  │
│  │ 08:45 │ Ana López   │ ⬆️ Ingreso│ María L.   ││  │
│  │       │             │          │ (App)      ││  │
│  ├──────────────────────────────────────────────┤  │
│  │ 09:00 │ Pedro Ruiz  │ ⬇️ Egreso │ Roberto F. ││  │
│  │       │             │          │ (Manual)   ││  │
│  ├──────────────────────────────────────────────┤  │
│  │ 09:15 │ Sofía M.    │ ⬆️ Ingreso│ Laura M.   ││  │
│  │       │             │          │ (App)      ││  │
│  ├──────────────────────────────────────────────┤  │
│  │ 09:30 │ Lucas F.    │ ⬆️ Ingreso│ Diego F.   ││  │
│  │       │             │          │ (App)      ││  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
│  [Descargar PDF] [Descargar Excel]                  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

##### 7. **Configuración del Jardín**
```
┌──────────────────────────────────────────────────────┐
│  ⚙️ Configuración del Jardín                         │
├──────────────────────────────────────────────────────┤
│                                                      │
│  🏫 INFORMACIÓN BÁSICA                               │
│                                                      │
│  Nombre del jardín                                   │
│  [Jardín Sol Naciente                          ]    │
│                                                      │
│  Dirección                                           │
│  [Av. Colón 1234, Córdoba                      ]    │
│                                                      │
│  Teléfono                                            │
│  [+54 351 234-5678                             ]    │
│                                                      │
│  Email                                               │
│  [info@jardinsol.com.ar                        ]    │
│                                                      │
│  Logo del jardín                                     │
│  [Subir logo...]              [Vista previa]        │
│                                                      │
│  ────────────────────────────────────────────────    │
│                                                      │
│  💰 CONFIGURACIÓN DE PRECIOS                         │
│                                                      │
│  Precio por hora                                     │
│  $ [1500                                       ]    │
│                                                      │
│  Tolerancia (minutos de gracia)                      │
│  [15                                           ]    │
│                                                      │
│  ────────────────────────────────────────────────    │
│                                                      │
│  📱 CÓDIGO QR DEL JARDÍN                             │
│                                                      │
│       ┌─────────────┐                               │
│       │             │                               │
│       │     QR      │    Código: JARDIN-123         │
│       │   ACTUAL    │                               │
│       │             │    Este es el QR que los      │
│       └─────────────┘    padres escanean            │
│                                                      │
│  [Regenerar QR] [Descargar QR en PDF]               │
│                                                      │
│  ────────────────────────────────────────────────    │
│                                                      │
│  📊 PLAN DE SUSCRIPCIÓN                              │
│                                                      │
│  Plan actual: BÁSICO                                 │
│  Hasta 30 niños: $20,000/mes                        │
│  Niños registrados: 18                               │
│                                                      │
│  [Cambiar plan] [Ver facturación]                   │
│                                                      │
│  ┌────────────────┐  ┌──────────────────┐          │
│  │  GUARDAR CAMBIOS│  │     CANCELAR     │          │
│  └────────────────┘  └──────────────────┘          │
│                                                      │
└──────────────────────────────────────────────────────┘
```

#### **Funcionalidades principales:**

1. **Dashboard**
   - Resumen en tiempo real
   - Actividad reciente
   - Notificaciones pendientes
   - Estadísticas del día

2. **Gestión de niños**
   - Lista completa de niños
   - Agregar/editar/desactivar
   - Generar códigos QR
   - Historial de asistencia

3. **Gestión de adultos autorizados**
   - Ver autorizados por niño
   - Aprobar/rechazar solicitudes
   - Revocar autorizaciones
   - Verificar identidad con DNI

4. **Registros**
   - Ver todos los registros en tiempo real
   - Filtrar por fecha, niño, tipo
   - Exportar a PDF/Excel
   - Auditoría completa

5. **Configuración**
   - Información del jardín
   - Precios y tolerancias
   - Código QR del jardín
   - Gestión de suscripción

---

## 3. ESTRUCTURA DE BASE DE DATOS COMPLETA

### 3.1 Firebase Firestore - Colecciones

```javascript
🗄️ FIREBASE FIRESTORE
│
├── 📁 jardines/
│   └── {jardinId}
│       ├── nombre: string
│       ├── direccion: string
│       ├── telefono: string
│       ├── email: string
│       ├── logo_url: string
│       ├── qr_code: string              // "JARDIN-SOL-NACIENTE-123"
│       ├── codigo_vinculacion: string   // "JARDIN-123"
│       ├── precio_por_hora: number      // 1500
│       ├── tolerancia_minutos: number   // 15
│       ├── plan: string                 // "basico" | "profesional" | "empresarial"
│       ├── activo: boolean
│       ├── fecha_creacion: Timestamp
│       └── ultima_actualizacion: Timestamp
│
├── 📁 ninos/
│   └── {ninoId}
│       ├── nombre: string
│       ├── apellido: string
│       ├── fecha_nacimiento: Date
│       ├── foto_url: string
│       ├── codigo_numerico: string      // "1234" (para registro manual)
│       ├── jardin_id: string
│       ├── estado_actual: string        // "dentro" | "fuera"
│       ├── ultimo_ingreso: Timestamp    // Último momento que entró
│       ├── ultimo_egreso: Timestamp     // Último momento que salió
│       ├── activo: boolean
│       ├── fecha_inscripcion: Timestamp
│       └── notas: string                // Alergias, info médica, etc
│
├── 📁 usuarios/
│   └── {userId}
│       ├── email: string
│       ├── nombre: string
│       ├── apellido: string
│       ├── dni: string
│       ├── telefono: string
│       ├── foto_perfil_url: string
│       ├── activo: boolean
│       └── fecha_registro: Timestamp
│
├── 📁 adultos_autorizados/
│   └── {autorizacionId}
│       ├── nino_id: string
│       ├── jardin_id: string
│       ├── nombre: string
│       ├── apellido: string
│       ├── dni: string
│       ├── relacion: string             // "padre" | "madre" | "abuelo" | "tio" | "otro"
│       ├── email: string | null
│       ├── telefono: string
│       ├── foto_dni_frente_url: string
│       ├── foto_dni_dorso_url: string
│       ├── vinculado_app: boolean       // true si descargó app y se registró
│       ├── usuario_id: string | null    // ID del usuario en la app (si tiene)
│       ├── fecha_autorizacion: Timestamp
│       ├── autorizado_por_jardin: boolean  // Siempre true
│       ├── activo: boolean
│       └── notas: string
│
├── 📁 vinculaciones/
│   └── {vinculacionId}
│       ├── usuario_id: string           // ID del usuario en la app
│       ├── nino_id: string
│       ├── jardin_id: string
│       ├── autorizacion_id: string      // Referencia a adultos_autorizados
│       ├── relacion: string             // "padre" | "madre" | etc
│       ├── fecha_vinculacion: Timestamp
│       └── activo: boolean
│
├── 📁 solicitudes_vinculacion/
│   └── {solicitudId}
│       ├── usuario_id: string           // Usuario que solicita
│       ├── jardin_id: string
│       ├── codigo_nino: string          // Código ingresado por el usuario
│       ├── nino_encontrado_id: string | null
│       ├── estado: string               // "pendiente" | "aprobada" | "rechazada"
│       ├── fecha_solicitud: Timestamp
│       ├── fecha_resolucion: Timestamp | null
│       ├── resuelto_por: string | null  // ID del admin que resolvió
│       └── notas_rechazo: string | null
│
├── 📁 solicitudes_autorizacion/
│   └── {solicitudId}
│       ├── nino_id: string
│       ├── jardin_id: string
│       ├── solicitante_usuario_id: string  // Quién solicita (padre existente)
│       ├── nueva_persona_nombre: string
│       ├── nueva_persona_apellido: string
│       ├── nueva_persona_dni: string
│       ├── nueva_persona_relacion: string
│       ├── nueva_persona_email: string | null
│       ├── nueva_persona_telefono: string
│       ├── notas_solicitante: string
│       ├── estado: string               // "pendiente" | "aprobada" | "rechazada" | "requiere_presencial"
│       ├── fecha_solicitud: Timestamp
│       ├── fecha_resolucion: Timestamp | null
│       ├── resuelto_por: string | null
│       └── notas_resolucion: string | null
│
├── 📁 registros/
│   └── {registroId}
│       ├── nino_id: string
│       ├── jardin_id: string
│       ├── tipo: string                 // "ingreso" | "egreso"
│       ├── fecha_hora: Timestamp
│       ├── registrado_por_usuario_id: string | null  // Si fue con app
│       ├── registrado_por_nombre: string             // Nombre de quien registró
│       ├── relacion: string                          // "padre" | "madre" | etc
│       ├── metodo: string               // "app" | "manual"
│       ├── verificado_por_empleado: string | null    // Si fue manual
│       ├── notas: string                // Observaciones opcionales
│       └── ubicacion_gps: GeoPoint | null            // Opcional
│
├── 📁 empleados/
│   └── {empleadoId}
│       ├── nombre: string
│       ├── apellido: string
│       ├── email: string
│       ├── jardin_id: string
│       ├── rol: string                  // "admin" | "docente" | "recepcion"
│       ├── activo: boolean
│       ├── fecha_contratacion: Timestamp
│       └── ultima_actividad: Timestamp
│
├── 📁 horas_mensuales/
│   └── {mesId}                          // Formato: "2025-01-nino_001"
│       ├── nino_id: string
│       ├── jardin_id: string
│       ├── mes: string                  // "2025-01"
│       ├── total_horas: number          // 147.5
│       ├── total_a_pagar: number        // 221250
│       ├── detalle_dias: array          // [{dia, horas, ingreso, egreso}...]
│       ├── calculado: boolean
│       └── fecha_calculo: Timestamp
│
└── 📁 notificaciones/
    └── {notificacionId}
        ├── usuario_id: string
        ├── tipo: string                 // "registro" | "autorizacion" | "mensaje" | etc
        ├── titulo: string
        ├── mensaje: string
        ├── leida: boolean
        ├── fecha_creacion: Timestamp
        └── data: object                 // Info adicional específica del tipo
```

### 3.2 Índices Compuestos Necesarios

Para optimizar las consultas, Firebase necesita índices compuestos:

```javascript
// Índice 1: Para buscar niños de un jardín
Collection: ninos
Fields:
- jardin_id (Ascending)
- activo (Ascending)
- apellido (Ascending)

// Índice 2: Para buscar registros de un día
Collection: registros
Fields:
- jardin_id (Ascending)
- fecha_hora (Descending)

// Índice 3: Para buscar adultos autorizados de un niño
Collection: adultos_autorizados
Fields:
- nino_id (Ascending)
- activo (Ascending)

// Índice 4: Para buscar vinculaciones de un usuario
Collection: vinculaciones
Fields:
- usuario_id (Ascending)
- activo (Ascending)

// Índice 5: Para solicitudes pendientes
Collection: solicitudes_vinculacion
Fields:
- jardin_id (Ascending)
- estado (Ascending)
- fecha_solicitud (Descending)
```

**Nota:** Firebase creará estos índices automáticamente cuando intentes hacer las consultas. Te mostrará un link para crearlos con un click.

---

## 4. SISTEMA DE AUTORIZACIONES (CONTROL DEL JARDÍN)

### 4.1 Principios de Seguridad

```
┌──────────────────────────────────────────────────────┐
│         CONTROL TOTAL DEL JARDÍN                     │
├──────────────────────────────────────────────────────┤
│                                                      │
│  1. Solo el JARDÍN puede autorizar adultos          │
│  2. Padres pueden SOLICITAR, no autorizar           │
│  3. Todo adulto debe tener DNI registrado           │
│  4. Verificación obligatoria en registro manual     │
│  5. Trazabilidad completa de cada acción            │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### 4.2 Flujo de Autorización Inicial

```
MOMENTO: Inscripción del niño en el jardín

┌─────────────────────────────────────────────────────┐
│  PASO 1: Admin registra al niño                     │
│  ├─ Nombre, apellido, fecha nacimiento              │
│  ├─ Foto del niño                                   │
│  └─ Sistema genera código único automático          │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  PASO 2: Admin registra adultos autorizados         │
│  ├─ Mínimo 1, recomendado 2-3                       │
│  ├─ Por cada adulto:                                │
│  │   ├─ Nombre, apellido, DNI                       │
│  │   ├─ Email, teléfono                             │
│  │   ├─ Relación con el niño                        │
│  │   └─ Foto DNI (frente y dorso)                   │
│  └─ Sistema guarda en colección adultos_autorizados │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  PASO 3: Sistema envía invitaciones                 │
│  ├─ Email/SMS a cada adulto con:                    │
│  │   ├─ Link para descargar app                     │
│  │   └─ Código de vinculación                       │
│  └─ Si no tiene email/teléfono:                     │
│      └─ Queda registrado solo para uso manual       │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  PASO 4: Adultos descargan app y se registran       │
│  ├─ Ingresan código de vinculación                  │
│  ├─ Sistema verifica:                               │
│  │   ├─ ¿Jardín existe? ✓                          │
│  │   ├─ ¿Niño existe? ✓                            │
│  │   ├─ ¿Adulto está pre-autorizado? ✓             │
│  │   └─ ¿Datos coinciden? ✓                        │
│  └─ Vinculación automática sin aprobación adicional │
└─────────────────────────────────────────────────────┘
```

### 4.3 Flujo de Nueva Autorización Post-Inscripción

```
MOMENTO: Padre quiere agregar un nuevo adulto autorizado

┌─────────────────────────────────────────────────────┐
│  PASO 1: Padre solicita desde app                   │
│  ├─ Abre su hijo → Adultos autorizados              │
│  ├─ Click "Solicitar nueva autorización"            │
│  ├─ Completa datos del nuevo adulto:                │
│  │   ├─ Nombre, apellido, DNI                       │
│  │   ├─ Relación, email, teléfono                   │
│  │   └─ Notas explicativas (opcional)               │
│  └─ Sistema crea documento en solicitudes_autorizacion │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  PASO 2: Jardín recibe notificación                 │
│  ├─ Panel web muestra solicitud pendiente           │
│  ├─ Admin revisa:                                   │
│  │   ├─ ¿Quién solicita? (Padre verificado)        │
│  │   ├─ ¿Para qué niño?                            │
│  │   └─ Datos del nuevo adulto                     │
│  └─ Admin decide:                                   │
│      ├─ Opción A: Aprobar inmediatamente            │
│      ├─ Opción B: Solicitar presencial con DNI      │
│      └─ Opción C: Rechazar                          │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  PASO 3A: Si aprueba inmediatamente                 │
│  ├─ Sistema crea documento en adultos_autorizados   │
│  ├─ Envía invitación al nuevo adulto                │
│  └─ Padre recibe notificación de aprobación         │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│  PASO 3B: Si requiere presencial                    │
│  ├─ Padre recibe notificación:                      │
│  │   "Debe venir con DNI para verificar"            │
│  ├─ Nuevo adulto va al jardín                       │
│  ├─ Admin toma foto de DNI                          │
│  ├─ Admin aprueba desde panel                       │
│  └─ Proceso continúa como 3A                        │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│  PASO 3C: Si rechaza                                │
│  ├─ Padre recibe notificación con motivo            │
│  └─ Solicitud archivada                             │
└─────────────────────────────────────────────────────┘
```

### 4.4 Revocación de Autorizaciones

```
QUIÉN PUEDE REVOCAR:

1. Jardín (siempre)
   ├─ Desde panel web
   ├─ Click "Revocar autorización"
   ├─ Confirma con motivo
   └─ Adulto pierde acceso inmediatamente

2. Padre (con aprobación del jardín)
   ├─ Desde app solicita revocación
   ├─ Jardín recibe notificación
   ├─ Admin aprueba/rechaza
   └─ Si aprueba, adulto pierde acceso

EFECTO DE REVOCACIÓN:
├─ Campo "activo" cambia a false
├─ Vinculación se desactiva
├─ App muestra "Acceso revocado"
├─ No puede registrar más
└─ Registros previos quedan para auditoría
```

---

## 5. FLUJOS DE TRABAJO DETALLADOS

### 5.1 Flujo Completo: Primer Uso (Padre nuevo)

```
┌────────────────────────────────────────────────────────┐
│  ESCENARIO: Carlos inscribe a Juan en el jardín        │
└────────────────────────────────────────────────────────┘

DÍA 1: Inscripción presencial
──────────────────────────────

JARDÍN (Panel Web):
1. Admin abre "Gestión de Niños" → "Agregar niño"
2. Completa datos de Juan:
   - Nombre: Juan
   - Apellido: Gómez
   - Fecha nacimiento: 15/05/2020
   - Sube foto del niño
3. Agrega adulto autorizado principal (Carlos):
   - Nombre: Carlos Gómez
   - DNI: 12345678
   - Email: carlos@gmail.com
   - Teléfono: +54 9 351 123-4567
   - Relación: Padre
   - Sube foto DNI frente y dorso
4. Agrega adulta autorizada secundaria (María):
   - Nombre: María López
   - DNI: 87654321
   - Email: maria@gmail.com
   - Teléfono: +54 9 351 765-4321
   - Relación: Madre
   - Sube foto DNI frente y dorso
5. Click "Guardar"

SISTEMA (Automático):
6. Genera código único para Juan: "1234"
7. Crea documento en colección "ninos"
8. Crea 2 documentos en "adultos_autorizados"
9. Envía email a carlos@gmail.com:
   "Tu hijo Juan está registrado.
    Descargá la app: [link]
    Código de vinculación: JARDIN-123-1234"
10. Envía email a maria@gmail.com:
    (Mismo mensaje)
11. Admin imprime código QR de Juan (opcional, backup)

──────────────────────────────

DÍA 1: Carlos configura su app
──────────────────────────────

CARLOS (App Móvil):
1. Recibe email con link
2. Click en link → Google Play/App Store
3. Descarga "Jardines Connect"
4. Abre app → Pantalla de bienvenida
5. Click "Registrarme"
6. Completa formulario:
   - Email: carlos@gmail.com
   - Contraseña: ********
   - Nombre: Carlos
   - Apellido: Gómez
   - DNI: 12345678
   - Teléfono: +54 9 351 123-4567
7. Click "Crear cuenta"

SISTEMA:
8. Firebase crea usuario en Authentication
9. Crea documento en colección "usuarios"
10. Envía código de verificación a email
11. Carlos ingresa código → Email verificado

CARLOS (Continúa):
12. App muestra: "Ahora vinculá a tu hijo"
13. Click "Escanear QR del jardín"
14. Abre cámara
15. Va al jardín y escanea QR de la tablet
    (O escanea QR del papel que le dieron)

SISTEMA:
16. Lee QR: "JARDIN-SOL-NACIENTE-123"
17. Busca jardín con código "JARDIN-123"
18. Encuentra "Jardín Sol Naciente"
19. App muestra: "Jardín encontrado ✓"
20. App pide: "Ingresá el código de tu hijo"

CARLOS:
21. Ingresa: 1234

SISTEMA:
22. Busca niño con código 1234 en ese jardín
23. Encuentra a Juan Gómez
24. Verifica en "adultos_autorizados":
    - ¿Existe adulto con DNI 12345678 autorizado para Juan? ✓
    - ¿Email coincide? ✓
25. App muestra foto y datos de Juan
26. App pregunta: "¿Este es tu hijo?"

CARLOS:
27. Click "Sí, vincular"

SISTEMA:
28. Crea documento en "vinculaciones":
    - usuario_id: carlos_user_001
    - nino_id: juan_001
    - jardin_id: jardin_123
    - autorizacion_id: auth_001
29. Actualiza "adultos_autorizados/auth_001":
    - vinculado_app: true
    - usuario_id: carlos_user_001
30. App muestra: "¡Listo! Ya podés registrar a Juan"
31. Redirige a pantalla principal

──────────────────────────────

DÍA 2: Primer registro (Lleva a Juan)
──────────────────────────────

CARLOS (Llegando al jardín):
1. Saca celular del bolsillo
2. Abre app "Jardines Connect"
3. Ya está en pantalla principal, ve:
   - Juan Gómez (4 años)
   - Estado: FUERA 🔴
4. Click en botón "ESCANEAR QR DEL JARDÍN"

SISTEMA:
5. Abre cámara

CARLOS:
6. Apunta a tablet en entrada del jardín
7. Escanea QR

SISTEMA:
8. Lee QR: "JARDIN-SOL-NACIENTE-123"
9. Identifica jardín: Sol Naciente
10. Busca hijos de Carlos en ese jardín
11. Encuentra a Juan
12. Verifica estado actual: "fuera"
13. Determina acción: INGRESO
14. App muestra:
    "Juan Gómez
     Estado: FUERA
     [REGISTRAR INGRESO]"

CARLOS:
15. Click "REGISTRAR INGRESO"

SISTEMA:
16. Crea documento en "registros":
    - nino_id: juan_001
    - tipo: "ingreso"
    - fecha_hora: 2025-01-09 08:30:00
    - registrado_por_usuario_id: carlos_user_001
    - registrado_por_nombre: "Carlos Gómez"
    - relacion: "padre"
    - metodo: "app"
17. Actualiza "ninos/juan_001":
    - estado_actual: "dentro"
    - ultimo_ingreso: 2025-01-09 08:30:00
18. App muestra confirmación:
    "✅ Ingreso registrado
     Juan Gómez
     08:30 hs"

PANEL WEB (Tiempo real):
19. Admin ve en pantalla:
    "Nueva actividad:
     🟢 08:30 - Juan Gómez - INGRESO
     Registrado por: Carlos Gómez (App)"

──────────────────────────────

TARDE: Carlos retira a Juan
──────────────────────────────

CARLOS:
1. Abre app (ya tiene Juan "DENTRO")
2. Click "ESCANEAR QR"
3. Escanea mismo QR del jardín

SISTEMA:
4. Identifica jardín
5. Encuentra a Juan
6. Verifica estado: "dentro"
7. Determina acción: EGRESO
8. App muestra:
    "Juan Gómez
     Estado: DENTRO desde 08:30
     [REGISTRAR EGRESO]"

CARLOS:
9. Click "REGISTRAR EGRESO"

SISTEMA:
10. Crea registro de egreso
11. Actualiza estado a "fuera"
12. Calcula horas del día: 8.5 horas
13. App muestra:
    "✅ Egreso registrado
     Juan Gómez
     17:00 hs
     Tiempo en jardín: 8h 30m"

──────────────────────────────

DÍA 3: María (madre) lo lleva
──────────────────────────────

MARÍA:
1. También recibió email con invitación
2. Descarga app igual que Carlos
3. Se registra con sus datos
4. Escanea QR y vincula a Juan
5. Ahora ella también puede registrarlo

RESULTADO:
- Tanto Carlos como María pueden registrar a Juan
- Sistema sabe quién registró cada vez
- Panel web muestra actividad de ambos
```

### 5.2 Flujo: Registro Manual (Abuelo sin celular)

```
┌────────────────────────────────────────────────────────┐
│  ESCENARIO: Abuelo Roberto retira a Juan sin celular   │
└────────────────────────────────────────────────────────┘

CONTEXTO:
- Roberto está registrado como adulto autorizado
- NO tiene celular / NO descargó app
- Debe usar registro manual

──────────────────────────────

ROBERTO (Llegando al jardín):
1. Llega a retirar a Juan a las 17:00
2. No tiene celular para escanear

DOCENTE (Tablet):
3. Ve que Roberto no tiene celular
4. Toma la tablet
5. Click "Registrar manualmente"
6. Aparece teclado numérico
7. Ingresa código de Juan: 1234

SISTEMA:
8. Busca niño con código 1234
9. Encuentra a Juan Gómez
10. Muestra en tablet:
    "Juan Gómez (4 años)
     Foto del niño
     Estado: DENTRO desde 08:30
     
     Adultos autorizados:
     ✅ Carlos Gómez (Padre) - DNI: 12345678
     ✅ María López (Madre) - DNI: 87654321
     ✅ Roberto Fernández (Abuelo) - DNI: 11223344"

DOCENTE:
11. Pregunta a Roberto: "¿Puede mostrarme su DNI?"

ROBERTO:
12. Muestra su DNI

DOCENTE:
13. Verifica:
    - Nombre en DNI: Roberto Fernández ✓
    - Número DNI: 11223344 ✓
    - Foto DNI vs persona ✓
14. Click en "Roberto Fernández" en la lista
15. Aparece foto de DNI registrada
16. Compara foto DNI registrada vs DNI físico ✓
17. Click "Confirmar egreso con Roberto Fernández"

SISTEMA:
18. Muestra confirmación:
    "¿Confirmar EGRESO de Juan Gómez
     retirado por Roberto Fernández?"
19. Docente click "Confirmar"
20. Crea documento en "registros":
    - nino_id: juan_001
    - tipo: "egreso"
    - fecha_hora: 2025-01-09 17:00:00
    - registrado_por_usuario_id: null (no tiene app)
    - registrado_por_nombre: "Roberto Fernández"
    - relacion: "abuelo"
    - metodo: "manual"
    - verificado_por_empleado: "docente_001"
21. Actualiza estado de Juan a "fuera"
22. Tablet muestra:
    "✅ Egreso registrado
     Juan Gómez retirado por Roberto Fernández
     17:00 hs"

PANEL WEB (Tiempo real):
23. Admin ve:
    "🔴 17:00 - Juan Gómez - EGRESO
     Retirado por: Roberto Fernández (Abuelo)
     Método: Manual - Verificado por: Docente María"

TRAZABILIDAD:
- Queda registrado quién retiró
- Queda registrado quién verificó identidad
- Se sabe que fue registro manual
- Auditoría completa del evento
```

### 5.3 Flujo: Solicitud de Nueva Autorización

```
┌────────────────────────────────────────────────────────┐
│  ESCENARIO: Carlos quiere autorizar a su hermano Juan  │
│             Carlos para que retire a Juan              │
└────────────────────────────────────────────────────────┘

──────────────────────────────

CARLOS (App Móvil):
1. Abre app
2. Ve a Juan en pantalla principal
3. Click en Juan → "Configuración"
4. Click "Adultos autorizados"
5. Ve lista actual:
   - Carlos Gómez (Padre) ✓
   - María López (Madre) ✓
   - Roberto Fernández (Abuelo) ✓
6. Click "Solicitar nueva autorización"
7. Completa formulario:
   - Nombre: Juan Carlos
   - Apellido: Gómez
   - DNI: 99887766
   - Relación: Tío
   - Email: juanc@gmail.com
   - Teléfono: +54 9 351 999-8877
   - Notas: "Es mi hermano, a veces retira a Juan
             cuando yo trabajo tarde"
8. Click "Enviar solicitud al jardín"

SISTEMA:
9. Crea documento en "solicitudes_autorizacion":
   - nino_id: juan_001
   - solicitante_usuario_id: carlos_user_001
   - nueva_persona_nombre: "Juan Carlos"
   - nueva_persona_apellido: "Gómez"
   - nueva_persona_dni: "99887766"
   - ... (resto de datos)
   - estado: "pendiente"
10. Envía notificación al panel web del jardín
11. App muestra a Carlos:
    "Solicitud enviada
     El jardín la revisará y te notificará"

──────────────────────────────

JARDÍN (Panel Web):
12. Admin ve notificación: "Nueva solicitud de autorización"
13. Click para ver detalles
14. Panel muestra:
    "Solicitud de nueva autorización
     Para niño: Juan Gómez (4 años)
     Solicitado por: Carlos Gómez (Padre verificado)
     
     Nueva persona:
     Nombre: Juan Carlos Gómez
     DNI: 99887766
     Relación: Tío
     Email: juanc@gmail.com
     Teléfono: +54 9 351 999-8877
     
     Notas del padre:
     'Es mi hermano, a veces retira a Juan
      cuando yo trabajo tarde'
     
     Opciones:
     [Aprobar inmediatamente]
     [Solicitar que venga presencial con DNI]
     [Rechazar solicitud]"

──────────────────────────────

CASO A: Admin aprueba inmediatamente
────────────────────────────────────

ADMIN:
15. Click "Aprobar inmediatamente"
16. Confirma

SISTEMA:
17. Crea documento en "adultos_autorizados":
    - nino_id: juan_001
    - nombre: "Juan Carlos"
    - apellido: "Gómez"
    - dni: "99887766"
    - relacion: "tio"
    - email: "juanc@gmail.com"
    - vinculado_app: false (aún no descargó app)
    - autorizado_por_jardin: true
18. Actualiza solicitud: estado = "aprobada"
19. Envía email a juanc@gmail.com:
    "Has sido autorizado a retirar a Juan Gómez
     del Jardín Sol Naciente.
     Descargá la app: [link]
     Código de vinculación: JARDIN-123-1234"
20. Envía notificación a Carlos:
    "✅ Solicitud aprobada
     Juan Carlos Gómez ya está autorizado"

CARLOS:
21. Ve notificación en app
22. Abre "Adultos autorizados"
23. Ahora ve:
    - Carlos Gómez (Padre) ✓
    - María López (Madre) ✓
    - Roberto Fernández (Abuelo) ✓
    - Juan Carlos Gómez (Tío) ✓ [Pendiente de activar app]

──────────────────────────────

CASO B: Admin requiere verificación presencial
───────────────────────────────────────────────

ADMIN:
15. Click "Solicitar que venga presencial con DNI"
16. Sistema actualiza solicitud: estado = "requiere_presencial"
17. Envía notificación a Carlos:
    "Tu solicitud está en revisión.
     Juan Carlos debe venir al jardín con su DNI
     para verificar identidad"

CARLOS:
18. Ve notificación
19. Le dice a Juan Carlos que vaya al jardín

JUAN CARLOS:
20. Va al jardín con DNI

ADMIN (En jardín):
21. Recibe a Juan Carlos
22. Pide su DNI
23. Verifica identidad
24. En panel web, abre la solicitud pendiente
25. Click "Aprobar" (ahora que verificó presencialmente)
26. Opción de subir foto de DNI directamente
27. Toma foto del DNI con webcam o sube desde archivo
28. Confirma aprobación

SISTEMA:
29. Proceso continúa como en Caso A
30. Adulto queda autorizado
31. Invitación enviada

──────────────────────────────

CASO C: Admin rechaza
──────────────────────

ADMIN:
15. Click "Rechazar solicitud"
16. Ingresa motivo: "No es familiar directo,
    necesitamos autorización notarial"
17. Confirma

SISTEMA:
18. Actualiza solicitud: estado = "rechazada"
19. Envía notificación a Carlos:
    "❌ Solicitud rechazada
     Motivo: No es familiar directo, necesitamos
     autorización notarial.
     Contactá al jardín para más información."

CARLOS:
20. Ve notificación
21. Puede contactar al jardín para aclarar
22. Puede enviar nueva solicitud con documentación
```

---

## 6. STACK TECNOLÓGICO

### 6.1 Frontend

#### **App Móvil (Padres y Tablet): Flutter**

**¿Qué es Flutter?**
Flutter es un framework de Google para crear aplicaciones móviles nativas para Android e iOS usando un solo código base.

**Características principales:**
- Lenguaje: Dart
- Hot Reload: Ver cambios instantáneamente sin recompilar
- Widgets: Componentes visuales prediseñados
- Rendimiento nativo: No es web empaquetada, es código nativo real

**Paquetes que usaremos:**

```yaml
# pubspec.yaml

dependencies:
  flutter:
    sdk: flutter
  
  # Firebase
  firebase_core: ^2.24.0              # Inicialización de Firebase
  firebase_auth: ^4.15.0              # Autenticación de usuarios
  cloud_firestore: ^4.13.0            # Base de datos
  firebase_storage: ^11.5.0           # Almacenamiento de archivos
  firebase_messaging: ^14.7.0         # Notificaciones push
  
  # Escaneo QR
  mobile_scanner: ^3.5.5              # Escanear códigos QR
  qr_flutter: ^4.1.0                  # Generar códigos QR
  
  # UI/UX
  cached_network_image: ^3.3.0        # Cargar y cachear imágenes
  image_picker: ^1.0.5                # Seleccionar fotos
  flutter_svg: ^2.0.9                 # Iconos SVG
  
  # Estado y navegación
  provider: ^6.1.1                    # Gestión de estado
  go_router: ^12.1.3                  # Navegación entre pantallas
  
  # Utilidades
  intl: ^0.18.1                       # Formatear fechas/horas
  url_launcher: ^6.2.2                # Abrir links externos
  shared_preferences: ^2.2.2          # Guardar datos locales
```

**Estructura del proyecto Flutter:**

```
jardin_connect_app/
├── lib/
│   ├── main.dart                      # Punto de entrada
│   │
│   ├── config/
│   │   ├── firebase_config.dart       # Configuración Firebase
│   │   ├── routes.dart                # Definición de rutas
│   │   └── theme.dart                 # Tema visual de la app
│   │
│   ├── models/
│   │   ├── usuario.dart               # Modelo de usuario
│   │   ├── nino.dart                  # Modelo de niño
│   │   ├── jardin.dart                # Modelo de jardín
│   │   ├── registro.dart              # Modelo de registro
│   │   ├── autorizacion.dart          # Modelo de autorización
│   │   └── notificacion.dart          # Modelo de notificación
│   │
│   ├── services/
│   │   ├── auth_service.dart          # Autenticación
│   │   ├── firestore_service.dart     # Consultas a Firestore
│   │   ├── storage_service.dart       # Subir/bajar archivos
│   │   ├── notification_service.dart  # Push notifications
│   │   └── qr_service.dart            # Lógica de QR
│   │
│   ├── providers/
│   │   ├── auth_provider.dart         # Estado de autenticación
│   │   ├── ninos_provider.dart        # Estado de niños
│   │   ├── registros_provider.dart    # Estado de registros
│   │   └── app_state_provider.dart    # Estado general
│   │
│   ├── screens/
│   │   ├── splash_screen.dart         # Pantalla de inicio
│   │   ├── onboarding_screen.dart     # Tutorial primera vez
│   │   │
│   │   ├── auth/
│   │   │   ├── login_screen.dart
│   │   │   ├── register_screen.dart
│   │   │   └── forgot_password_screen.dart
│   │   │
│   │   ├── vinculacion/
│   │   │   ├── scan_jardin_screen.dart
│   │   │   ├── ingresar_codigo_screen.dart
│   │   │   └── confirmar_nino_screen.dart
│   │   │
│   │   ├── home/
│   │   │   ├── home_screen.dart       # Pantalla principal
│   │   │   ├── nino_detail_screen.dart
│   │   │   └── historial_screen.dart
│   │   │
│   │   ├── registro/
│   │   │   ├── scan_qr_screen.dart    # Escanear para registrar
│   │   │   ├── seleccionar_hijo_screen.dart
│   │   │   └── confirmacion_screen.dart
│   │   │
│   │   └── configuracion/
│   │       ├── perfil_screen.dart
│   │       ├── autorizados_screen.dart
│   │       └── solicitar_autorizacion_screen.dart
│   │
│   ├── widgets/
│   │   ├── nino_card.dart             # Card de niño
│   │   ├── registro_item.dart         # Item de historial
│   │   ├── qr_scanner_widget.dart     # Widget escáner
│   │   ├── loading_overlay.dart       # Overlay de carga
│   │   └── custom_button.dart         # Botón personalizado
│   │
│   └── utils/
│       ├── constants.dart             # Constantes
│       ├── validators.dart            # Validaciones
│       └── helpers.dart               # Funciones auxiliares
│
├── assets/
│   ├── images/
│   │   ├── logo.png
│   │   └── placeholder_child.png
│   └── icons/
│       └── (iconos SVG)
│
├── android/                           # Configuración Android
├── ios/                               # Configuración iOS
└── pubspec.yaml                       # Dependencias
```

#### **Panel Web: Next.js + TypeScript**

**¿Qué es Next.js?**
Next.js es un framework de React que facilita la creación de aplicaciones web modernas con server-side rendering y optimizaciones automáticas.

**¿Qué es TypeScript?**
TypeScript es JavaScript con tipos estáticos, lo que significa que defines qué tipo de dato espera cada variable/función, reduciendo errores.

**Tecnologías que usaremos:**

```json
// package.json

{
  "dependencies": {
    "next": "^14.0.4",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "typescript": "^5.3.3",
    
    // Firebase
    "firebase": "^10.7.1",
    "firebase-admin": "^12.0.0",
    
    // UI
    "tailwindcss": "^3.4.0",
    "@headlessui/react": "^1.7.17",
    "@heroicons/react": "^2.1.1",
    "react-hot-toast": "^2.4.1",
    
    // Formularios
    "react-hook-form": "^7.49.2",
    "zod": "^3.22.4",
    
    // Tablas y gráficos
    "react-table": "^7.8.0",
    "recharts": "^2.10.3",
    
    // Utilidades
    "date-fns": "^3.0.0",
    "qrcode": "^1.5.3",
    "jspdf": "^2.5.1",
    "xlsx": "^0.18.5"
  }
}
```

**Estructura del proyecto Next.js:**

```
jardin-admin-panel/
├── src/
│   ├── app/                           # App Router (Next.js 13+)
│   │   ├── layout.tsx                 # Layout principal
│   │   ├── page.tsx                   # Dashboard (/)
│   │   │
│   │   ├── auth/
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   │
│   │   ├── ninos/
│   │   │   ├── page.tsx               # Lista de niños
│   │   │   ├── nuevo/
│   │   │   │   └── page.tsx           # Agregar niño
│   │   │   └── [ninoId]/
│   │   │       └── page.tsx           # Detalle de niño
│   │   │
│   │   ├── registros/
│   │   │   └── page.tsx               # Tabla de registros
│   │   │
│   │   ├── solicitudes/
│   │   │   └── page.tsx               # Solicitudes pendientes
│   │   │
│   │   └── configuracion/
│   │       └── page.tsx               # Configuración
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── Footer.tsx
│   │   │
│   │   ├── dashboard/
│   │   │   ├── StatsCard.tsx
│   │   │   ├── RecentActivity.tsx
│   │   │   └── PendingNotifications.tsx
│   │   │
│   │   ├── ninos/
│   │   │   ├── NinoCard.tsx
│   │   │   ├── NinoForm.tsx
│   │   │   ├── AdultosAutorizados.tsx
│   │   │   └── GenerarQR.tsx
│   │   │
│   │   ├── registros/
│   │   │   ├── RegistrosTable.tsx
│   │   │   └── FiltrosRegistros.tsx
│   │   │
│   │   ├── solicitudes/
│   │   │   ├── SolicitudCard.tsx
│   │   │   └── AprobarSolicitud.tsx
│   │   │
│   │   └── ui/
│   │       ├── Button.tsx
│   │       ├── Input.tsx
│   │       ├── Modal.tsx
│   │       ├── Table.tsx
│   │       └── Toast.tsx
│   │
│   ├── lib/
│   │   ├── firebase/
│   │   │   ├── config.ts              # Config de Firebase
│   │   │   ├── admin.ts               # Firebase Admin SDK
│   │   │   └── converters.ts          # Conversores Firestore
│   │   │
│   │   ├── services/
│   │   │   ├── ninos.service.ts
│   │   │   ├── registros.service.ts
│   │   │   ├── autorizaciones.service.ts
│   │   │   └── solicitudes.service.ts
│   │   │
│   │   └── utils/
│   │       ├── dates.ts               # Formatear fechas
│   │       ├── validators.ts          # Validaciones
│   │       └── pdf.ts                 # Generar PDFs
│   │
│   ├── types/
│   │   ├── jardin.ts
│   │   ├── nino.ts
│   │   ├── usuario.ts
│   │   ├── registro.ts
│   │   └── autorizacion.ts
│   │
│   └── hooks/
│       ├── useAuth.ts                 # Hook de autenticación
│       ├── useNinos.ts                # Hook de niños
│       └── useRegistros.ts            # Hook de registros
│
├── public/
│   ├── images/
│   └── icons/
│
├── .env.local                         # Variables de entorno
├── next.config.js                     # Config de Next.js
├── tailwind.config.js                 # Config de Tailwind
└── tsconfig.json                      # Config de TypeScript
```

### 6.2 Backend: Firebase

**Servicios de Firebase que usaremos:**

#### **1. Firebase Authentication**

Maneja el login y registro de usuarios.

```typescript
// Ejemplo de uso en código

import { auth } from '@/lib/firebase/config';
import { 
  signInWithEmailAndPassword,
  createUserWithEmailAndPassword,
  sendPasswordResetEmail
} from 'firebase/auth';

// Login
async function login(email: string, password: string) {
  try {
    const userCredential = await signInWithEmailAndPassword(
      auth, 
      email, 
      password
    );
    return userCredential.user;
  } catch (error) {
    console.error('Error en login:', error);
    throw error;
  }
}

// Registro
async function register(email: string, password: string) {
  try {
    const userCredential = await createUserWithEmailAndPassword(
      auth,
      email,
      password
    );
    return userCredential.user;
  } catch (error) {
    console.error('Error en registro:', error);
    throw error;
  }
}
```

#### **2. Cloud Firestore**

Base de datos NoSQL en tiempo real.

```typescript
// Ejemplo de operaciones CRUD

import { db } from '@/lib/firebase/config';
import { 
  collection,
  doc,
  addDoc,
  getDoc,
  getDocs,
  updateDoc,
  deleteDoc,
  query,
  where,
  orderBy,
  onSnapshot
} from 'firebase/firestore';

// Crear (Create)
async function crearNino(data: any) {
  const docRef = await addDoc(collection(db, 'ninos'), {
    ...data,
    fecha_inscripcion: new Date()
  });
  return docRef.id;
}

// Leer uno (Read)
async function obtenerNino(ninoId: string) {
  const docRef = doc(db, 'ninos', ninoId);
  const docSnap = await getDoc(docRef);
  
  if (docSnap.exists()) {
    return { id: docSnap.id, ...docSnap.data() };
  } else {
    throw new Error('Niño no encontrado');
  }
}

// Leer múltiples con filtro
async function obtenerNinosDelJardin(jardinId: string) {
  const q = query(
    collection(db, 'ninos'),
    where('jardin_id', '==', jardinId),
    where('activo', '==', true),
    orderBy('apellido', 'asc')
  );
  
  const querySnapshot = await getDocs(q);
  return querySnapshot.docs.map(doc => ({
    id: doc.id,
    ...doc.data()
  }));
}

// Actualizar (Update)
async function actualizarEstadoNino(ninoId: string, estado: string) {
  const docRef = doc(db, 'ninos', ninoId);
  await updateDoc(docRef, {
    estado_actual: estado,
    [`ultimo_${estado === 'dentro' ? 'ingreso' : 'egreso'}`]: new Date()
  });
}

// Escuchar cambios en tiempo real (Realtime)
function escucharRegistros(jardinId: string, callback: Function) {
  const q = query(
    collection(db, 'registros'),
    where('jardin_id', '==', jardinId),
    orderBy('fecha_hora', 'desc')
  );
  
  // Esta función se ejecuta cada vez que hay cambios
  const unsubscribe = onSnapshot(q, (snapshot) => {
    snapshot.docChanges().forEach((change) => {
      if (change.type === 'added') {
        callback({ type: 'nuevo', data: change.doc.data() });
      }
    });
  });
  
  // Retorna función para dejar de escuchar
  return unsubscribe;
}

// Uso:
const unsubscribe = escucharRegistros('jardin_123', (cambio) => {
  console.log('Nuevo registro:', cambio.data);
});

// Cuando ya no necesitas escuchar:
// unsubscribe();
```

#### **3. Firebase Storage**

Almacenamiento de archivos (fotos).

```typescript
// Ejemplo de subir/descargar archivos

import { storage } from '@/lib/firebase/config';
import { 
  ref,
  uploadBytes,
  getDownloadURL,
  deleteObject
} from 'firebase/storage';

// Subir foto de niño
async function subirFotoNino(ninoId: string, file: File) {
  // Crear referencia al archivo
  const storageRef = ref(storage, `ninos/${ninoId}/foto.jpg`);
  
  // Subir archivo
  const snapshot = await uploadBytes(storageRef, file);
  
  // Obtener URL descargable
  const downloadURL = await getDownloadURL(snapshot.ref);
  
  return downloadURL;
}

// Subir foto de DNI
async function subirDNI(autorizacionId: string, file: File, lado: 'frente' | 'dorso') {
  const storageRef = ref(
    storage, 
    `autorizaciones/${autorizacionId}/dni_${lado}.jpg`
  );
  
  const snapshot = await uploadBytes(storageRef, file);
  const downloadURL = await getDownloadURL(snapshot.ref);
  
  return downloadURL;
}

// Eliminar foto
async function eliminarFoto(url: string) {
  const storageRef = ref(storage, url);
  await deleteObject(storageRef);
}
```

#### **4. Firebase Cloud Messaging (FCM)**

Notificaciones push.

```typescript
// Ejemplo de envío de notificación

import { getMessaging, getToken } from 'firebase/messaging';

// Obtener token del dispositivo
async function obtenerTokenFCM() {
  const messaging = getMessaging();
  const token = await getToken(messaging, {
    vapidKey: 'TU_VAPID_KEY_AQUI'
  });
  return token;
}

// Enviar notificación (desde servidor con Admin SDK)
import admin from 'firebase-admin';

async function enviarNotificacion(userId: string, titulo: string, mensaje: string) {
  // Obtener token del usuario desde Firestore
  const userDoc = await admin.firestore()
    .collection('usuarios')
    .doc(userId)
    .get();
  
  const fcmToken = userDoc.data()?.fcm_token;
  
  if (!fcmToken) {
    throw new Error('Usuario sin token FCM');
  }
  
  // Enviar notificación
  const response = await admin.messaging().send({
    token: fcmToken,
    notification: {
      title: titulo,
      body: mensaje
    },
    data: {
      click_action: 'FLUTTER_NOTIFICATION_CLICK',
      // Datos adicionales
    }
  });
  
  return response;
}
```

#### **5. Cloud Functions**

Código que se ejecuta en el servidor automáticamente.

```typescript
// functions/src/index.ts

import * as functions from 'firebase-functions';
import * as admin from 'firebase-admin';

admin.initializeApp();

// Función que se ejecuta cuando se crea un registro
export const onNuevoRegistro = functions.firestore
  .document('registros/{registroId}')
  .onCreate(async (snapshot, context) => {
    const registro = snapshot.data();
    
    // Enviar notificación al padre
    const autorizacion = await admin.firestore()
      .collection('adultos_autorizados')
      .where('nino_id', '==', registro.nino_id)
      .where('vinculado_app', '==', true)
      .get();
    
    autorizacion.docs.forEach(async (doc) => {
      const adulto = doc.data();
      if (adulto.usuario_id) {
        await enviarNotificacion(
          adulto.usuario_id,
          registro.tipo === 'ingreso' ? 'Ingreso registrado' : 'Egreso registrado',
          `${registro.nino_nombre} ${registro.tipo === 'ingreso' ? 'ingresó' : 'egresó'} del jardín`
        );
      }
    });
  });

// Función programada: calcular horas mensuales
export const calcularHorasMensuales = functions.pubsub
  .schedule('0 0 1 * *') // Cada día 1 de cada mes a las 00:00
  .timeZone('America/Argentina/Buenos_Aires')
  .onRun(async (context) => {
    const mesAnterior = new Date();
    mesAnterior.setMonth(mesAnterior.getMonth() - 1);
    const mesStr = `${mesAnterior.getFullYear()}-${(mesAnterior.getMonth() + 1).toString().padStart(2, '0')}`;
    
    // Obtener todos los niños activos
    const ninosSnapshot = await admin.firestore()
      .collection('ninos')
      .where('activo', '==', true)
      .get();
    
    // Por cada niño, calcular sus horas
    for (const ninoDoc of ninosSnapshot.docs) {
      const ninoId = ninoDoc.id;
      const jardinId = ninoDoc.data().jardin_id;
      
      // Obtener registros del mes
      const inicioMes = new Date(mesAnterior.getFullYear(), mesAnterior.getMonth(), 1);
      const finMes = new Date(mesAnterior.getFullYear(), mesAnterior.getMonth() + 1, 0, 23, 59, 59);
      
      const registrosSnapshot = await admin.firestore()
        .collection('registros')
        .where('nino_id', '==', ninoId)
        .where('fecha_hora', '>=', inicioMes)
        .where('fecha_hora', '<=', finMes)
        .orderBy('fecha_hora', 'asc')
        .get();
      
      // Calcular horas
      let totalHoras = 0;
      const detalleDias: any[] = [];
      
      const registros = registrosSnapshot.docs.map(doc => doc.data());
      
      // Agrupar por día
      const registrosPorDia = registros.reduce((acc: any, reg: any) => {
        const dia = reg.fecha_hora.toDate().toISOString().split('T')[0];
        if (!acc[dia]) acc[dia] = [];
        acc[dia].push(reg);
        return acc;
      }, {});
      
      // Calcular horas por día
      Object.entries(registrosPorDia).forEach(([dia, regs]: [string, any]) => {
        const ingresos = regs.filter((r: any) => r.tipo === 'ingreso');
        const egresos = regs.filter((r: any) => r.tipo === 'egreso');
        
        let horasDia = 0;
        for (let i = 0; i < Math.min(ingresos.length, egresos.length); i++) {
          const ingreso = ingresos[i].fecha_hora.toDate();
          const egreso = egresos[i].fecha_hora.toDate();
          const diff = (egreso.getTime() - ingreso.getTime()) / (1000 * 60 * 60); // Horas
          horasDia += diff;
        }
        
        totalHoras += horasDia;
        detalleDias.push({
          dia,
          horas: horasDia,
          ingresos: ingresos.length,
          egresos: egresos.length
        });
      });
      
      // Obtener precio por hora del jardín
      const jardinDoc = await admin.firestore()
        .collection('jardines')
        .doc(jardinId)
        .get();
      
      const precioPorHora = jardinDoc.data()?.precio_por_hora || 0;
      const totalAPagar = totalHoras * precioPorHora;
      
      // Guardar resultado
      await admin.firestore()
        .collection('horas_mensuales')
        .doc(`${mesStr}-${ninoId}`)
        .set({
          nino_id: ninoId,
          jardin_id: jardinId,
          mes: mesStr,
          total_horas: totalHoras,
          total_a_pagar: totalAPagar,
          detalle_dias: detalleDias,
          calculado: true,
          fecha_calculo: admin.firestore.FieldValue.serverTimestamp()
        });
    }
    
    console.log('Cálculo mensual completado');
  });
```

### 6.3 Herramientas de Desarrollo

**1. Control de versiones:**
- Git (control de cambios)
- GitHub (repositorio en la nube)

**2. IDEs:**
- **Visual Studio Code** (recomendado para todo)
- Android Studio (opcional, solo si necesitas emulador Android)
- Xcode (opcional, solo para iOS en Mac)

**3. Extensiones recomendadas para VS Code:**
```
- Flutter
- Dart
- ES7+ React/Redux/React-Native snippets
- Tailwind CSS IntelliSense
- Firebase
- Prettier - Code formatter
- ESLint
```

**4. Testing:**
- Flutter: Widget tests integrados
- Next.js: Jest + React Testing Library
- Emuladores: Android Emulator, iOS Simulator

---

## 7. SEGURIDAD Y PERMISOS

### 7.1 Reglas de Firestore

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Helper functions
    function isAuthenticated() {
      return request.auth != null;
    }
    
    function isOwner(userId) {
      return isAuthenticated() && request.auth.uid == userId;
    }
    
    function isJardinAdmin(jardinId) {
      return isAuthenticated() && 
        exists(/databases/$(database)/documents/empleados/$(request.auth.uid)) &&
        get(/databases/$(database)/documents/empleados/$(request.auth.uid)).data.jardin_id == jardinId &&
        get(/databases/$(database)/documents/empleados/$(request.auth.uid)).data.rol == 'admin';
    }
    
    function isJardinEmpleado(jardinId) {
      return isAuthenticated() && 
        exists(/databases/$(database)/documents/empleados/$(request.auth.uid)) &&
        get(/databases/$(database)/documents/empleados/$(request.auth.uid)).data.jardin_id == jardinId;
    }
    
    function isAdultoAutorizado(ninoId) {
      return isAuthenticated() &&
        exists(/databases/$(database)/documents/vinculaciones/$(request.auth.uid + '_' + ninoId));
    }
    
    // Jardines
    match /jardines/{jardinId} {
      allow read: if isAuthenticated();
      allow write: if isJardinAdmin(jardinId);
    }
    
    // Niños
    match /ninos/{ninoId} {
      allow read: if isAuthenticated();
      allow create: if isJardinAdmin(resource.data.jardin_id);
      allow update: if isJardinAdmin(resource.data.jardin_id);
      allow delete: if false; // No se pueden eliminar, solo desactivar
    }
    
    // Usuarios
    match /usuarios/{userId} {
      allow read: if isAuthenticated();
      allow create: if isAuthenticated();
      allow update: if isOwner(userId);
      allow delete: if false;
    }
    
    // Adultos Autorizados
    match /adultos_autorizados/{autorizacionId} {
      allow read: if isAuthenticated();
      allow create: if isJardinAdmin(resource.data.jardin_id);
      allow update: if isJardinAdmin(resource.data.jardin_id);
      allow delete: if false;
    }
    
    // Vinculaciones
    match /vinculaciones/{vinculacionId} {
      allow read: if isAuthenticated();
      allow create: if isAuthenticated(); // Se valida en Cloud Function
      allow update: if false;
      allow delete: if isJardinAdmin(resource.data.jardin_id);
    }
    
    // Solicitudes de Vinculación
    match /solicitudes_vinculacion/{solicitudId} {
      allow read: if isAuthenticated();
      allow create: if isAuthenticated();
      allow update: if isJardinAdmin(resource.data.jardin_id);
      allow delete: if false;
    }
    
    // Solicitudes de Autorización
    match /solicitudes_autorizacion/{solicitudId} {
      allow read: if isAuthenticated();
      allow create: if isAuthenticated();
      allow update: if isJardinAdmin(resource.data.jardin_id);
      allow delete: if false;
    }
    
    // Registros
    match /registros/{registroId} {
      allow read: if isAuthenticated();
      allow create: if isAuthenticated() && (
        isJardinEmpleado(resource.data.jardin_id) ||
        isAdultoAutorizado(resource.data.nino_id)
      );
      allow update: if false;
      allow delete: if false;
    }
    
    // Empleados
    match /empleados/{empleadoId} {
      allow read: if isAuthenticated();
      allow write: if isJardinAdmin(resource.data.jardin_id);
    }
    
    // Horas Mensuales
    match /horas_mensuales/{mesId} {
      allow read: if isAuthenticated();
      allow write: if false; // Solo Cloud Functions pueden escribir
    }
    
    // Notificaciones
    match /notificaciones/{notificacionId} {
      allow read: if isOwner(resource.data.usuario_id);
      allow create: if isAuthenticated();
      allow update: if isOwner(resource.data.usuario_id);
      allow delete: if isOwner(resource.data.usuario_id);
    }
  }
}
```

### 7.2 Reglas de Storage

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    
    // Helper functions
    function isAuthenticated() {
      return request.auth != null;
    }
    
    function isImageFile() {
      return request.resource.contentType.matches('image/.*');
    }
    
    function isUnder5MB() {
      return request.resource.size < 5 * 1024 * 1024;
    }
    
    // Fotos de niños
    match /ninos/{ninoId}/{fileName} {
      allow read: if isAuthenticated();
      allow write: if isAuthenticated() && 
                     isImageFile() && 
                     isUnder5MB();
    }
    
    // Fotos de DNI
    match /autorizaciones/{autorizacionId}/{fileName} {
      allow read: if isAuthenticated();
      allow write: if isAuthenticated() && 
                     isImageFile() && 
                     isUnder5MB();
    }
    
    // Logos de jardines
    match /jardines/{jardinId}/{fileName} {
      allow read: if true; // Públicos
      allow write: if isAuthenticated() && 
                     isImageFile() && 
                     isUnder5MB();
    }
  }
}
```

---

## 8. PLAN DE IMPLEMENTACIÓN SEMANAL

### Semana 1: Setup y Base

**Día 1-2: Configuración Inicial**
- [ ] Crear proyecto Firebase en consola
- [ ] Configurar Firestore Database
- [ ] Configurar Authentication (Email/Password)
- [ ] Configurar Storage
- [ ] Implementar reglas de seguridad básicas
- [ ] Crear índices compuestos

**Día 3-4: Proyecto Flutter (App Padres)**
- [ ] Crear proyecto Flutter con comando `flutter create`
- [ ] Configurar Firebase en Flutter (Android e iOS)
- [ ] Instalar dependencias necesarias
- [ ] Crear estructura de carpetas
- [ ] Implementar theme y colores

**Día 5-7: Proyecto Next.js (Panel Web)**
- [ ] Crear proyecto Next.js con TypeScript
- [ ] Configurar Tailwind CSS
- [ ] Configurar Firebase en Next.js
- [ ] Crear layout básico (Navbar, Sidebar)
- [ ] Implementar sistema de rutas

---

### Semana 2: Autenticación y Registro

**Día 8-10: Auth en App Móvil**
- [ ] Pantalla de bienvenida
- [ ] Pantalla de login
- [ ] Pantalla de registro
- [ ] Implementar AuthService en Flutter
- [ ] Conectar con Firebase Auth
- [ ] Manejo de errores y validaciones

**Día 11-12: Auth en Panel Web**
- [ ] Página de login
- [ ] Implementar autenticación con Firebase
- [ ] Proteger rutas (middleware)
- [ ] Verificar rol de empleado

**Día 13-14: Vinculación Inicial**
- [ ] Pantalla de escaneo QR (primera vez)
- [ ] Implementar lector QR en Flutter
- [ ] Pantalla de ingresar código de niño
- [ ] Lógica de vinculación automática
- [ ] Pantalla de confirmación

---

### Semana 3: Registro de Niños y QR

**Día 15-17: Panel Web - Gestión de Niños**
- [ ] Página lista de niños
- [ ] Fetch de niños desde Firestore
- [ ] Implementar búsqueda y filtros
- [ ] Cards de niños con info

**Día 18-20: Panel Web - Agregar Niño**
- [ ] Formulario de nuevo niño
- [ ] Subir foto del niño
- [ ] Agregar adultos autorizados (mínimo 1)
- [ ] Subir fotos de DNI
- [ ] Guardar en Firestore
- [ ] Generar código numérico único

**Día 21: Generación de QR**
- [ ] Implementar generación de QR del jardín
- [ ] Diseño del QR con logo
- [ ] Descargar QR en PDF
- [ ] Mostrar QR en página de configuración

---

### Semana 4: Sistema de Registro (Core)

**Día 22-24: App Móvil - Escaneo Diario**
- [ ] Pantalla principal (lista de hijos)
- [ ] Botón "Escanear QR"
- [ ] Implementar escáner QR
- [ ] Detectar jardín escaneado
- [ ] Filtrar hijos por jardín

**Día 25-26: App Móvil - Registro**
- [ ] Pantalla selección de hijo
- [ ] Determinar acción (ingreso/egreso)
- [ ] Botón "Registrar Ingreso/Egreso"
- [ ] Guardar registro en Firestore
- [ ] Actualizar estado del niño

**Día 27-28: App Móvil - Confirmación**
- [ ] Pantalla de confirmación
- [ ] Mostrar foto y datos del niño
- [ ] Hora de registro
- [ ] Auto-redirigir a home

---

### Semana 5: Tablet, Backup Manual y Tiempo Real

**Día 29-31: App Tablet**
- [ ] Crear variante de la app para tablet
- [ ] Pantalla principal con QR gigante del jardín
- [ ] Estadísticas en vivo
- [ ] Botón "Registrar manualmente"

**Día 32-33: Registro Manual**
- [ ] Pantalla de input numérico
- [ ] Buscar niño por código
- [ ] Mostrar adultos autorizados
- [ ] Pantalla de verificación DNI
- [ ] Confirmar registro manual

**Día 34-35: Panel Web - Registros en Tiempo Real**
- [ ] Página de registros
- [ ] Tabla con datos
- [ ] Implementar onSnapshot para tiempo real
- [ ] Actualización automática sin refresh
- [ ] Filtros por fecha, niño, tipo

---

### Semana 6: Autorizaciones, Solicitudes y Pulido

**Día 36-37: Sistema de Solicitudes**
- [ ] App Móvil: Pantalla "Solicitar nueva autorización"
- [ ] Formulario de nueva persona
- [ ] Enviar solicitud a Firestore
- [ ] Panel Web: Página de solicitudes pendientes
- [ ] Aprobar/Rechazar/Solicitar presencial

**Día 38-39: Gestión de Autorizados**
- [ ] App Móvil: Ver adultos autorizados
- [ ] Estado de solicitudes
- [ ] Panel Web: Ver autorizados por niño
- [ ] Revocar autorizaciones
- [ ] Enviar invitaciones manuales

**Día 40-41: Notificaciones Push**
- [ ] Configurar FCM en Flutter
- [ ] Obtener tokens de dispositivos
- [ ] Cloud Function: enviar notificación al registrar
- [ ] Notificación al aprobar/rechazar solicitud
- [ ] Manejo de notificaciones en app

**Día 42: Testing Final y Deploy**
- [ ] Probar flujo completo end-to-end
- [ ] Probar en múltiples dispositivos
- [ ] Arreglar bugs encontrados
- [ ] Deploy del panel web (Vercel/Firebase Hosting)
- [ ] Generar APK release de la app
- [ ] Documentación final

---

## 9. REQUERIMIENTOS DE HARDWARE

### 9.1 Tablet para Jardín

**Recomendación: Samsung Galaxy Tab A9+**

**Especificaciones:**
- Pantalla: 11" (27.94 cm) - 1920 x 1200 píxeles
- Procesador: Qualcomm Snapdragon 695 5G
- RAM: 4 GB
- Almacenamiento: 64 GB
- Sistema: Android 13
- Batería: 7,040 mAh (todo el día)
- Precio: ~$150,000 ARS (USD 150)

**¿Por qué esta tablet?**
✅ Pantalla grande para QR visible
✅ Rendimiento fluido para la app
✅ Batería dura todo el día
✅ Precio accesible para escalar
✅ Android nativo (mismo SO de desarrollo)
✅ Disponible en Argentina

**Dónde comprar:**
- MercadoLibre (envío a Córdoba)
- Tiendas Samsung oficiales
- Frávega, Garbarino

**Alternativas:**

**Opción Económica: Lenovo Tab M10 Plus (3rd Gen)**
- Precio: ~$100,000 ARS (USD 100)
- Pantalla: 10.6"
- Buena para empezar con presupuesto ajustado

**Opción Premium: iPad 10ma Gen**
- Precio: ~$600,000 ARS (USD 600)
- Pantalla: 10.9" Retina
- Solo si querés lo más profesional posible
- Requiere cuenta de Apple Developer ($99 USD/año) para publicar app

### 9.2 Accesorios Necesarios

**1. Soporte para Tablet**
- Tipo: Soporte de mesa o pared
- Características: Brazo ajustable, rotación 360°
- Precio: $15,000 - $30,000 ARS
- Dónde: MercadoLibre

**2. Cable USB + Cargador**
- Cable USB-C largo (2-3 metros)
- Cargador de pared de 25W o más
- Precio: $5,000 ARS
- Para: Tablet enchufada 24/7

**3. Protector de Pantalla**
- Vidrio templado para la tablet
- Precio: $3,000 ARS
- Para: Proteger de rayones

**4. Funda Protectora**
- Funda de goma resistente
- Precio: $5,000 ARS
- Para: Proteger de golpes

**COSTO TOTAL POR JARDÍN:**
```
Tablet Samsung A9+:        $150,000
Soporte ajustable:         $ 20,000
Cable + cargador:          $  5,000
Protector + funda:         $  8,000
─────────────────────────────────────
TOTAL:                     $183,000 ARS
                           (~USD 180)
```

### 9.3 Celular de Prueba para Desarrollo

**Para desarrollar la app, necesitás:**

**Opción A: Celular Android que ya tengas**
- Cualquier celular Android 8.0 o superior
- Habilitar "Opciones de desarrollador"
- Conectar por USB y probar

**Opción B: Emulador Android**
- Gratis, viene con Android Studio
- Más lento que dispositivo real
- Consume mucha RAM de tu Mac

**Opción C: Comprar celular económico de prueba**
- Motorola Moto E13 o similar
- Precio: ~$80,000 ARS
- Solo si no tenés Android

---

## 🎯 RESUMEN EJECUTIVO

### ¿Qué vamos a construir?

Un sistema completo de control de asistencia para jardines infantiles con:

**3 Aplicaciones:**
1. App móvil para padres (Flutter)
2. App tablet para entrada del jardín (Flutter)
3. Panel web administrativo (Next.js)

**Backend:**
- Firebase (Firestore, Auth, Storage, FCM, Functions)

**Funcionalidades principales:**
✅ Registro de ingreso/egreso vía QR
✅ Backup manual con código numérico
✅ Sistema de autorizaciones controlado por el jardín
✅ Múltiples adultos autorizados por niño
✅ Múltiples hijos por adulto en múltiples jardines
✅ Actualización en tiempo real
✅ Cálculo automático de horas mensuales
✅ Notificaciones push
✅ Trazabilidad completa de cada acción

**Seguridad:**
✅ Solo el jardín autoriza adultos
✅ Verificación de DNI obligatoria
✅ Fotos de DNI registradas
✅ Auditoría de cada registro
✅ Revocación inmediata de accesos

**Timeline:** 6 semanas (42 días laborables)

**Costo de hardware por jardín:** ~$183,000 ARS

**Modelo de negocio:**
- Suscripción mensual escalonada:
  - Hasta 30 niños: $20,000/mes
  - 31-60 niños: $35,000/mes
  - 61+ niños: $50,000/mes

---

## 🚀 PRÓXIMOS PASOS

1. **Revisar este documento completo**
   - Asegurarte de entender cada sección
   - Anotar dudas para resolverlas

2. **Confirmar que estás de acuerdo**
   - Con la arquitectura propuesta
   - Con el flujo de autorizaciones
   - Con el plan de 6 semanas

3. **Preparar entorno de desarrollo**
   - Verificar versiones de Flutter y Node.js
   - Instalar dependencias faltantes
   - Configurar VS Code

4. **Crear proyecto Firebase**
   - Configurar cuenta de Google
   - Crear proyecto en Firebase Console
   - Habilitar servicios necesarios

5. **Empezar a programar**
   - Semana 1, Día 1: Setup inicial
   - Ir paso a paso según el plan

---

**¿Listo para empezar, Javier?** 💪🚀

Respondé estas preguntas finales:
1. ¿Entendiste todo el documento?
2. ¿Hay algo que no quedó claro?
3. ¿Estás de acuerdo con la arquitectura?
4. ¿Querés que empecemos con el setup?
