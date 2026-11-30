# 🌱 Yapu Aroma — Aplicación móvil

**Agricultura digital para la gestión productiva y económica de familias productoras del altiplano boliviano.**

![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-SDK_54-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Offline first](https://img.shields.io/badge/Arquitectura-Offline--first-2E7D32)

## ¿Qué es Yapu Aroma?

Yapu Aroma es una aplicación móvil orientada a productores agropecuarios, diseñada para facilitar el registro de siembras, la gestión de parcelas y el análisis de los costos de producción de quinua, papa y hortalizas.

Surge en el contexto del proyecto universitario de cooperación agropecuaria a familias productoras de Sica Sica y Patacamaya, Bolivia, vinculado a la Universidad Mayor de San Andrés (UMSA).

Su enfoque **offline-first** permite registrar información localmente en zonas con conectividad limitada y sincronizarla cuando se recupera el acceso a internet. Anteriormente, el proyecto fue denominado AgroConecta durante su desarrollo.

## 🎬 Videos del proyecto

Conoce el proyecto de cooperación agropecuaria y la propuesta tecnológica Yapu Aroma a través de los siguientes recursos audiovisuales.

### Presentación del proyecto

[![Ver video de presentación del proyecto en YouTube](https://img.youtube.com/vi/j8GqMQWbbYE/hqdefault.jpg)](https://youtu.be/j8GqMQWbbYE?si=Q2RZXBFE4lO6kQgS)

[▶ Ver presentación del proyecto en YouTube](https://youtu.be/j8GqMQWbbYE?si=Q2RZXBFE4lO6kQgS)

### Videotutoriales de Yapu Aroma

| Recurso | Video |
| --- | --- |
| Videotutorial 1 | [▶ Ver tutorial en YouTube Shorts](https://youtube.com/shorts/KCSW5Yrjh_A?si=PxXhEpKsmlOPUcEp) |
| Videotutorial 2 | [▶ Ver tutorial en YouTube Shorts](https://youtube.com/shorts/Vc0Q782yOVw?si=VZbFBkWHvdef1IWN) |

## Funcionalidades

| Módulo | Descripción |
| --- | --- |
| Registro de productores | Perfil y datos del productor |
| Gestión de parcelas | Registro de siembras, superficies, fechas y cultivos |
| Geolocalización | Ubicación asociada a parcelas |
| Fotografías | Registro visual de siembra |
| Calculadora de costos | Gastos por cultivo, fase y categoría |
| Producción | Registro de cantidades obtenidas y precios de venta |
| Resultados | Ingresos, ganancia, margen y punto de equilibrio |
| Escenarios | Simulación económica pesimista, base y optimista |
| Reportes | Generación y compartición de reportes PDF |
| Trabajo sin conexión | Persistencia local con SQLite y sincronización posterior |
| Autenticación | Sesión local, inicio de sesión remoto y soporte biométrico |

Las funcionalidades descritas corresponden al código existente. El comportamiento en dispositivos y la sincronización de extremo a extremo deben comprobarse mediante pruebas.

## Rubros agrícolas

- **Quinua:** variedades y categorías de costos específicas del cultivo.
- **Papa:** registro de variedades, labores y costos de producción.
- **Hortalizas:** registro de cultivos y gastos adaptados al rubro.

## Apoyo a la toma de decisiones

La aplicación incorpora cálculos deterministas para facilitar la evaluación económica de una campaña agrícola.

| Indicador | Cálculo |
| --- | --- |
| Costo total | Suma de gastos registrados |
| Costo unitario | Costo total / cantidad producida |
| Ingreso estimado | Cantidad producida × precio de venta |
| Ganancia neta estimada | Ingresos − costos |
| Margen de ganancia | Ganancia / ingresos × 100 |
| Punto de equilibrio | Costo total / precio unitario |

Los escenarios actuales simulan una variación del ingreso del −30 % y +30 % manteniendo los costos constantes. Las estimaciones dependen de la calidad de los datos ingresados y no constituyen predicciones de inteligencia artificial.

## Arquitectura offline-first

```mermaid
flowchart TD
    A["Productor"] --> B["Aplicación móvil / Expo"]
    B --> C[("SQLite local")]
    C --> D["Registros pendientes"]
    D --> E{"¿Conectividad disponible?"}
    E -->|No| F["Conservar datos y reintentar"]
    F --> D
    E -->|Sí| G["Servicio de sincronización"]
    G --> H["API REST Yapu Aroma"]
    H --> I[("PostgreSQL")]
    H --> J["Confirmación de sincronización"]
    J --> C
```

La arquitectura separa las pantallas y funcionalidades de la lógica de persistencia, los repositorios y los servicios de red. El código maneja identificadores locales y remotos, estados de sincronización y mecanismos de reconexión.

## Tecnologías

| Tecnología | Uso |
| --- | --- |
| React Native / Expo SDK 54 | Desarrollo móvil |
| TypeScript / JavaScript | Lenguajes de implementación |
| Expo Router | Navegación por archivos |
| Expo SQLite | Persistencia local |
| NetInfo | Detección de conectividad |
| Supabase | Integración con servicios de nube |
| Cloudinary | Integración de imágenes |
| Expo Location / Image Picker | Ubicación y fotografías |
| Expo Print / Sharing | Reportes PDF |
| Expo Local Authentication | Desbloqueo biométrico |

## Estructura del repositorio

```text
app/                              # Rutas y pantallas
src/
  core/
    database/                     # SQLite y migraciones
    network/                      # Cliente HTTP y API
    supabase/                     # Integración con Supabase
    sync/                         # Sincronización automática
  features/
    auth/
    calculadoraCostos/
    dashboard/
    lotes/
    perfil/
    registroSiembra/
    reportes/
    resultados/
  modules/                        # Repositorios y lógica de datos
  services/                       # Servicios de API y sincronización
app.json                          # Configuración Expo
eas.json                          # Configuración EAS
package.json
```

## Instalación local

### Requisitos

- Node.js LTS compatible con Expo SDK 54 (22 recomendado).
- npm y Git.
- Expo Go compatible o una compilación de desarrollo.
- Android Studio o dispositivo Android para pruebas nativas; para el simulador iOS se requiere macOS y Xcode.
- Acceso a una API de desarrollo Yapu Aroma para probar las funciones remotas.

```bash
git clone https://github.com/MaxPawer123/Proyecto-YapuAroma-Movil.git
cd Proyecto-YapuAroma-Movil
npm install
```

### Configuración

Crea un archivo local `.env` con la URL de tu API de desarrollo:

```dotenv
EXPO_PUBLIC_API_URL=https://tu-api-de-desarrollo.example
```

Si se necesita la integración directa con Supabase, el código admite `EXPO_PUBLIC_SUPABASE_URL` y `EXPO_PUBLIC_SUPABASE_ANON_KEY`, siempre con una clave pública de cliente y políticas de acceso apropiadas.

Las variables `EXPO_PUBLIC_*` son visibles en la aplicación distribuida. Nunca incluyas claves privadas, claves service role, contraseñas de base de datos ni secretos JWT en el cliente móvil.

### Ejecutar

```bash
npx expo start
```

También puedes utilizar:

```bash
npm run android
npm run ios
npm run lint
```

La ejecución web está disponible como script de desarrollo, pero las funciones nativas deben verificarse en dispositivos compatibles.

## Versión

La configuración actual de Expo declara el nombre visible **Yapu Aroma** y la versión **1.0.8**. Los identificadores internos históricos se mantienen por compatibilidad hasta que se planifique una migración de identidad de la aplicación.

## Hoja de ruta

- Consolidar sincronización y resolución de conflictos.
- Reforzar la seguridad y el almacenamiento de sesión.
- Centralizar fórmulas económicas y añadir pruebas automatizadas.
- Incorporar indicadores por hectárea y mejorar la experiencia de reportes.
- Validar usabilidad y funcionamiento offline con productores.

## Contexto académico y social

Proyecto de agricultura digital orientado a facilitar la gestión de información productiva, el análisis económico y la transferencia de conocimiento en comunidades rurales. Universidad Mayor de San Andrés (UMSA), Bolivia.

El backend complementario administra la persistencia remota y la API REST. Su acceso se gestiona de forma independiente.

---
**Yapu Aroma · Tecnología al servicio del campo boliviano.**
