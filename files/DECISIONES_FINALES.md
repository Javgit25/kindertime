# 📋 DECISIONES FINALES DEL PROYECTO
## Sistema de Control de Asistencia para Jardines Infantiles

**Fecha:** 10 de enero de 2026  
**Proyecto:** Jardines Connect  
**Emprendedor:** Javier - Córdoba, Argentina

---

## 🎯 MODELO DE NEGOCIO

### Plan de Suscripción: **POR NIÑO**

```
💰 PRECIO: $5,000 ARS por niño registrado (mensual)

EJEMPLOS:
- Jardín con 10 niños → $50,000/mes
- Jardín con 23 niños → $115,000/mes
- Jardín con 50 niños → $250,000/mes

VENTAJAS:
✅ Más justo para jardines pequeños
✅ Más fácil de implementar técnicamente
✅ Escalable sin límites
✅ Transparente para el jardín
✅ Fácil de vender y explicar
```

### Facturación a Padres

El jardín puede trasladar este costo directamente a los padres:
- $5,000/mes por niño = $167/día aprox.
- Se suma a la cuota mensual del jardín

---

## 🔐 SISTEMA DE AUTORIZACIONES

### Control Total del Jardín ✅

```
QUIÉN AUTORIZA:
✅ Solo el JARDÍN puede autorizar adultos
✅ Padres pueden SOLICITAR, no autorizar directamente
✅ Verificación de DNI obligatoria
✅ Foto de DNI registrada

PROCESO:
1. Inscripción presencial → Jardín registra adultos autorizados
2. Nuevas autorizaciones → Padre solicita, jardín aprueba
3. Verificación manual → Docente verifica DNI físico vs registrado
4. Revocación → Jardín puede revocar en cualquier momento
```

---

## 👩‍🏫 SISTEMA DE DOCENTES

### Login al Inicio del Turno ✅

```
FUNCIONAMIENTO:
1. Docentes pre-cargados en panel admin
2. Cada docente tiene PIN de 4 dígitos
3. Al iniciar turno: Selecciona nombre + Ingresa PIN
4. Sesión activa todo el día
5. Al registrar manualmente: Sistema sabe quién verificó

VENTAJAS:
✅ Trazabilidad completa de cada acción
✅ Seguridad (tablet protegida)
✅ Una sola autenticación por día
✅ Auditoría: "Verificado por: Docente María"
```

**Registro en Firestore:**
```javascript
{
  tipo: "egreso",
  registrado_por_nombre: "Roberto Fernández (Abuelo)",
  metodo: "manual",
  verificado_por_empleado: "docente_maria_001",
  verificado_por_nombre: "María García"
}
```

---

## 📱 PLATAFORMAS

### iOS + Android (Ambas) ✅

```
APPS:
1. APP PADRES
   ✅ iOS (App Store)
   ✅ Android (Google Play)
   
2. APP TABLET
   ✅ iOS para iPad
   ✅ Android para tablets Android

3. PANEL WEB
   ✅ Next.js (cualquier navegador)

DESARROLLO:
📱 Flutter → Un código, dos plataformas
📱 Testing en iPhone + Emulador Android
📱 Tablet final: iPad 10ma generación
```

### Market Share Argentina

```
Android: ~75-80% de usuarios
iOS: ~20-25% de usuarios

CONCLUSIÓN: Necesitamos AMBAS plataformas para
llegar al 100% del mercado.
```

---

## 💻 HARDWARE

### Tablet para Jardín

**Modelo:** iPad 10ma generación (2022)

**Especificaciones:**
- Pantalla: 10.9" Liquid Retina
- Chip: A14 Bionic
- Almacenamiento: 64 GB
- Conectividad: Wi-Fi
- Precio: ~$600,000 ARS

**Accesorios:**
- Soporte ajustable de mesa/pared: $20,000
- Cable USB-C largo + cargador: $5,000
- Protector + funda: $8,000

**Total por jardín:** ~$633,000 ARS

### Celular de Desarrollo

**Modelo:** iPhone (el que ya tenés)

Para testing durante el desarrollo.

---

## 💰 COSTOS DE PUBLICACIÓN

### Primer Año

```
APPLE DEVELOPER:
- Costo: $99 USD/año
- ~$100,000 ARS/año
- Necesario para: App Store + testing en dispositivos reales

GOOGLE PLAY CONSOLE:
- Costo: $25 USD (pago único)
- ~$25,000 ARS
- Necesario para: Google Play Store

TOTAL AÑO 1: $124 USD (~$125,000 ARS)
```

### Años Siguientes

```
RENOVACIÓN ANUAL:
- Apple Developer: $99 USD/año
- Google Play: $0 (ya pagado)

TOTAL ANUAL: $99 USD (~$100,000 ARS)
```

---

## 🗄️ BASE DE DATOS

### Firestore - Estructura Principal

```javascript
jardines/
├── plan: "por_nino"
├── precio_por_nino: 5000
└── precio_por_hora: 1500 (para facturar a padres)

ninos/
├── codigo_numerico: "1234" (backup manual)
└── jardin_id: "jardin_123"

adultos_autorizados/
├── autorizado_por_jardin: true (SIEMPRE)
├── foto_dni_frente_url: "https://..."
├── foto_dni_dorso_url: "https://..."
└── vinculado_app: boolean

empleados/
├── pin: "1234" (para login en tablet)
├── rol: "docente" | "admin"
└── jardin_id: "jardin_123"

registros/
├── metodo: "app" | "manual"
├── registrado_por_usuario_id: string (si fue con app)
├── verificado_por_empleado: string (si fue manual)
└── verificado_por_nombre: string (ej: "María García")
```

---

## 🔄 FLUJOS PRINCIPALES

### 1. Flujo de Registro Diario (Principal)

```
PADRE CON CELULAR:
1. Abre app → Escanea QR de tablet
2. Selecciona su hijo
3. Registra ingreso/egreso
4. Sistema guarda: quién, cuándo, qué método

SISTEMA GUARDA:
- registrado_por_usuario_id: "carlos_001"
- registrado_por_nombre: "Carlos Gómez"
- metodo: "app"
```

### 2. Flujo de Backup Manual

```
ADULTO SIN CELULAR (ej: Abuelo):
1. Docente en tablet → "Registrar manualmente"
2. Ingresa código del niño: 1234
3. Sistema muestra adultos autorizados con DNI
4. Docente verifica identidad con DNI físico
5. Confirma registro

SISTEMA GUARDA:
- registrado_por_nombre: "Roberto Fernández (Abuelo)"
- metodo: "manual"
- verificado_por_empleado: "docente_maria_001"
- verificado_por_nombre: "María García"
```

### 3. Flujo de Nueva Autorización

```
1. PADRE SOLICITA (desde app):
   - Ingresa datos de nueva persona
   - Envía solicitud al jardín

2. JARDÍN REVISA (panel web):
   - Ve solicitud pendiente
   - Opciones:
     A) Aprobar inmediatamente
     B) Solicitar presencial con DNI
     C) Rechazar

3. SI APRUEBA:
   - Sistema crea adulto autorizado
   - Envía invitación por email/SMS
   - Adulto puede usar app o método manual
```

---

## 📅 TIMELINE DE DESARROLLO

### 6 Semanas (42 días laborables)

```
SEMANA 1: Setup + Base
├─ Configuración Firebase
├─ Estructura proyectos Flutter y Next.js
└─ Pantallas de autenticación

SEMANA 2: Vinculación y Auth
├─ Sistema de registro padres
├─ Escaneo QR inicial
├─ Vinculación con niños
└─ Sistema de docentes

SEMANA 3: Gestión de Niños (Admin)
├─ Panel web: Lista de niños
├─ Agregar niño con autorizados
├─ Generación de QR del jardín
└─ Gestión de adultos autorizados

SEMANA 4: Sistema de Registro Core
├─ App Padres: Escaneo diario
├─ Registro de ingreso/egreso
├─ Confirmaciones
└─ Actualización en tiempo real

SEMANA 5: Tablet + Backup Manual
├─ App Tablet con QR fijo
├─ Login de docentes
├─ Registro manual con código
├─ Verificación de DNI
└─ Panel web: Registros en tiempo real

SEMANA 6: Pulido + Deploy
├─ Sistema de solicitudes
├─ Notificaciones push
├─ Testing completo
├─ Deploy y APK/IPA
└─ Documentación
```

---

## 🎯 FUNCIONALIDADES FASE 1

### Core Features ✅

```
ESENCIALES (MVP):
✅ Registro de ingreso/egreso con QR
✅ Backup manual con código
✅ Gestión de niños y autorizados
✅ Sistema de autorizaciones controlado por jardín
✅ Panel admin completo
✅ App tablet con login docente
✅ Tiempo real en todo el sistema
✅ Multi-jardín (cada jardín independiente)

IMPORTANTES:
✅ Notificaciones push básicas
✅ Historial de registros
✅ Solicitudes de nuevas autorizaciones
✅ Verificación de DNI

NICE TO HAVE (Fase 2):
⏸️ Cálculo automático de horas mensuales
⏸️ Facturación automática
⏸️ Mensajería jardín ↔ padres
⏸️ Sistema de calificaciones
⏸️ Mapa de jardines
```

---

## 🔐 SEGURIDAD

### Reglas de Firestore

```javascript
✅ Solo empleados autenticados pueden ver registros
✅ Solo admins pueden modificar configuración
✅ Solo personas pre-autorizadas pueden registrar niños
✅ Usuarios solo ven sus propios hijos
✅ Fotos de DNI solo visibles para jardín
✅ Auditoría completa de cada acción
```

---

## 💡 DIFERENCIADORES CLAVE

### ¿Por qué este sistema es mejor?

```
1. CONTROL DEL JARDÍN ✅
   - Jardín autoriza, no los padres
   - Verificación de identidad obligatoria
   - Trazabilidad completa

2. BACKUP CONFIABLE ✅
   - Funciona sin celular
   - Código numérico simple
   - Verificación de docente

3. MULTI-PLATAFORMA ✅
   - iOS + Android
   - Un solo código
   - Llega a todo el mercado

4. TIEMPO REAL ✅
   - Admin ve todo instantáneamente
   - No hay retrasos
   - Sincronización automática

5. ESCALABLE ✅
   - Multi-jardín desde día 1
   - Precio justo por niño
   - Sin límites de crecimiento
```

---

## 📈 PROYECCIONES

### Primer Año

```
OBJETIVO: 30-50 jardines

ESCENARIO CONSERVADOR (30 jardines, 20 niños promedio):
30 jardines × 20 niños × $5,000 = $3,000,000/mes
× 12 meses = $36,000,000/año

ESCENARIO OPTIMISTA (50 jardines, 25 niños promedio):
50 jardines × 25 niños × $5,000 = $6,250,000/mes
× 12 meses = $75,000,000/año

COSTOS ANUALES:
- Apple Developer: $100,000
- Firebase (estimado): $200,000
- Servidor/hosting: $100,000
- Total: $400,000/año

MARGEN: 98%+ 🚀
```

---

## ✅ CHECKLIST PRE-DESARROLLO

```
DECISIONES:
✅ Modelo de negocio definido ($5000/niño)
✅ Arquitectura técnica completa
✅ Plataformas elegidas (iOS + Android)
✅ Hardware seleccionado (iPad 10ma gen)
✅ Stack tecnológico definido (Flutter + Next.js + Firebase)
✅ Sistema de seguridad diseñado

CUENTAS:
□ Apple Developer (en proceso)
□ Google Play Console (en proceso)
□ Firebase proyecto creado (pendiente)

DESARROLLO:
□ Entorno de desarrollo configurado
□ Xcode instalado
□ Flutter instalado
□ Node.js instalado
□ VS Code configurado
```

---

## 🚀 PRÓXIMOS PASOS INMEDIATOS

### HOY:

1. **Leer guía de setup** (GUIA_SETUP_ENTORNO.md)
2. **Verificar tu Mac** (versión macOS, espacio disco)
3. **Empezar instalaciones** (Xcode primero, tarda mucho)

### MAÑANA:

1. **Completar instalaciones**
2. **Crear cuentas developer**
3. **Configurar Firebase**

### SIGUIENTE SEMANA:

1. **Primera línea de código** 💪
2. **Estructura del proyecto**
3. **Login de padres**

---

## 📞 CONTACTO Y SOPORTE

**Desarrollador:** Javier  
**Ubicación:** Córdoba, Argentina  
**Stack:** Flutter + Next.js + Firebase  
**Timeline:** 6 semanas  
**Inicio:** Enero 2026  

---

## 🎯 OBJETIVO FINAL

**Crear un sistema profesional, escalable y seguro de control de asistencia que:**
- ✅ Simplifique la gestión diaria de jardines
- ✅ De tranquilidad a los padres
- ✅ Genere ingresos recurrentes sostenibles
- ✅ Escale a cientos de jardines en Argentina

---

**¡TODO LISTO PARA EMPEZAR! 🚀**

---

*Este documento refleja todas las decisiones tomadas hasta el 10 de enero de 2026. Cualquier cambio futuro debe documentarse y actualizarse aquí.*
