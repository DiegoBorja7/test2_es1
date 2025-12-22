# 🎰 Casino Pokémon - Juego de Slots YES/NO

<div align="center">

![Vue.js](https://img.shields.io/badge/Vue.js-3.2.13-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-1.13.2-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
[![Netlify Status](https://api.netlify.com/api/v1/badges/deployed/deploy-status?style=for-the-badge)](https://yesnoapp-uce-web.netlify.app/)

**Juego de casino interactivo con mecánicas de slots y API aleatoria**

[📖 Documentación](#-tabla-de-contenidos) • [🎮 Cómo Jugar](#-guía-de-uso) • [💻 Instalación](#-instalación-y-configuración) • [🚀 Demo Live](https://yesnoapp-uce-web.netlify.app/)

</div>

---

## 📋 Tabla de Contenidos

- [🎯 Descripción General](#-descripción-general)
- [📸 Vista Previa](#-vista-previa)
- [✨ Características Principales](#-características-principales)
- [🛠️ Stack Tecnológico](#️-stack-tecnológico)
- [📁 Estructura del Proyecto](#-estructura-del-proyecto)
- [🏗️ Arquitectura de Componentes](#️-arquitectura-de-componentes)
- [🔌 Integración con API Externa](#-integración-con-api-externa)
- [🎨 Sistema de Diseño UI/UX](#-sistema-de-diseño-uiux)
- [🚀 Instalación y Configuración](#-instalación-y-configuración)
- [📖 Guía de Uso](#-guía-de-uso)
- [🔄 Patrones de Diseño](#-patrones-de-diseño)
- [🧪 Decisiones Técnicas](#-decisiones-técnicas)
- [🎓 Conceptos Clave de Vue](#-conceptos-clave-de-vue)
- [🐛 Troubleshooting](#-troubleshooting)
- [🔮 Mejoras Futuras](#-mejoras-futuras)
- [📊 Métricas del Proyecto](#-métricas-del-proyecto)
- [👨‍💻 Autor](#-autor)

---

## 🎯 Descripción General

**Casino Pokémon** es una aplicación web interactiva tipo casino que simula una máquina tragamonedas utilizando la API YesNo.wtf para generar respuestas aleatorias (YES/NO/MAYBE). El jugador tiene 5 intentos para alcanzar 10 puntos y ganar un premio virtual de $1,000.00. La aplicación combina elementos de gamificación con una interfaz moderna y responsiva.

### Propósito del Proyecto

Este proyecto fue desarrollado como parte de la evaluación sumativa final de Programación Web, demostrando competencias en:

- Desarrollo de aplicaciones SPA con Vue 3
- Integración con APIs REST externas
- Manejo de estado reactivo y eventos
- Implementación de lógica de juego con validaciones
- Diseño UI/UX moderno con animaciones CSS

---

## 📸 Vista Previa

### 🌐 Demo en Vivo

**🚀 [Probar la Aplicación en Vivo](https://yesnoapp-uce-web.netlify.app/)** [![Netlify](https://img.shields.io/badge/Netlify-Deployed-00C7B7?style=flat-square&logo=netlify)](https://yesnoapp-uce-web.netlify.app/)

La aplicación está desplegada en Netlify y completamente funcional. Puedes probar todas las funcionalidades:

- ✅ Jugar con 5 intentos
- ✅ Ver imágenes aleatorias desde la API
- ✅ Sistema de puntuación en tiempo real
- ✅ Mensajes de victoria/derrota
- ✅ Reiniciar el juego
- ✅ Interfaz responsive

---

### 🖼️ Interfaz de la Aplicación

<div align="center">

#### 🎮 Vista Inicial del Juego

![Vista Principal](docs/screenshots/vista-inicial.png)
_Interfaz inicial con puntaje e intento en 0, tres imágenes de Pokémon por defecto_

#### 🎲 Jugando - Imágenes Cargadas

![Juego en Acción](docs/screenshots/jugando.png)
_Respuestas YES/NO/MAYBE cargadas desde la API YesNo.wtf con imágenes GIF aleatorias_

#### 🏆 Pantalla de Victoria

![Victoria](docs/screenshots/victoria.png)
_Mensaje de felicitación al alcanzar 10+ puntos con premio de $1,000_

#### 😢 Pantalla de Derrota

![Derrota](docs/screenshots/derrota.png)
_Mensaje de juego terminado al agotar los 5 intentos sin alcanzar 10 puntos_

</div>

---

## ✨ Características Principales

### Mecánicas de Juego

- ✅ **Sistema de Intentos Limitados**: El jugador dispone de exactamente 5 intentos para acumular puntos
- ✅ **Objetivo de Victoria**: Alcanzar 10 o más puntos antes de agotar los intentos
- ✅ **Sistema de Puntuación Dinámica**:
  - 3 respuestas "YES" = 5 puntos
  - 2 respuestas "YES" = 2 puntos
  - 1 respuesta "YES" = 1 punto
  - 0 respuestas "YES" = 0 puntos
- ✅ **Estados de Finalización**:
  - **Victoria**: Al alcanzar ≥10 puntos (muestra mensaje de felicitación y premio)
  - **Derrota**: Al completar 5 intentos sin alcanzar 10 puntos

### Funcionalidades Técnicas

- ✅ **Integración con API Externa**: Consumo de YesNo API para generar respuestas aleatorias con imágenes GIF
- ✅ **Sistema de Reinicio Completo**: Botón "Jugar de nuevo" que resetea el estado del juego mediante re-montaje de componentes
- ✅ **Visualización Dinámica**: Actualización en tiempo real de imágenes y respuestas desde la API
- ✅ **Arquitectura Reactiva**: Manejo de estado mediante Vue 3 Composition API

---

## 🛠️ Stack Tecnológico

### Core

| Tecnología  | Versión | Propósito                                   |
| ----------- | ------- | ------------------------------------------- |
| **Vue.js**  | 3.2.13  | Framework progresivo para UI reactivas      |
| **Axios**   | 1.13.2  | Cliente HTTP para consumo de APIs REST      |
| **Vue CLI** | 5.0.0   | Herramienta de construcción y desarrollo    |
| **Core-js** | 3.8.3   | Polyfills de JavaScript para compatibilidad |

### DevTools

- **Babel**: Transpilador de JavaScript (ES6+ → ES5)
- **Webpack** (integrado en Vue CLI): Empaquetador de módulos
- **Node.js & npm**: Entorno de ejecución y gestor de paquetes

### API Externa

- **YesNo.wtf API**: Generador de respuestas aleatorias YES/NO/MAYBE con imágenes GIF

---

## 📁 Estructura del Proyecto

```
test2_es1/
├── public/
│   └── index.html                 # HTML base de la SPA
├── src/
│   ├── assets/                    # Recursos estáticos (imágenes, fuentes)
│   ├── clients/
│   │   └── YesNoApi.js           # Cliente API con patrón Facade
│   ├── components/
│   │   ├── Card.vue              # Componente principal del juego
│   │   ├── Image.vue             # Componente de visualización de imágenes
│   │   └── Guion.vue             # Pantalla de finalización del juego
│   ├── view/
│   │   └── CasinoView.vue        # Vista contenedora (gestión de estado)
│   ├── App.vue                    # Componente raíz de la aplicación
│   └── main.js                    # Punto de entrada de la aplicación
├── babel.config.js                # Configuración de Babel
├── jsconfig.json                  # Configuración de JavaScript
├── vue.config.js                  # Configuración de Vue CLI
├── package.json                   # Dependencias y scripts
└── README.md                      # Documentación del proyecto
```

## 🏗️ Arquitectura de Componentes

### Jerarquía de Componentes

```
App.vue
└── CasinoView.vue (Container/Smart Component)
    ├── Card.vue (Presentational Component)
    │   └── Image.vue × 3 (Presentational Component)
    └── Guion.vue (Presentational Component)
```

### Descripción Detallada de Componentes

#### 1. **App.vue** (Componente Raíz)

**Responsabilidad**: Configuración global y contenedor principal de la aplicación

**Características**:

- Define el contenedor principal con estilos globales
- Aplica gradiente de fondo con colores tendencia 2025:
  - Mocha Mousse (#A67B5B) - Pantone Color of the Year 2025
  - Apricot Crush (#E8B4B8)
  - Digital Lavender (#C3B5E8)
  - Sky Blue (#89CFF0)
- Reseteo de estilos CSS globales (`margin: 0`, `padding: 0`, `box-sizing: border-box`)
- Layout centrado con Flexbox (vertical y horizontalmente)

#### 2. **CasinoView.vue** (Smart Component)

**Responsabilidad**: Gestión de estado centralizado y orquestación de componentes hijos

**Estado Local**:

```javascript
data() {
  return {
    puntaje: 0,        // Puntuación acumulada del jugador
    intento: 0,        // Contador de intentos realizados
    gameKey: 0         // Clave para forzar re-montaje de componentes
  }
}
```

**Computed Properties**:

- `juegoTerminado`: Retorna `true` cuando `puntaje >= 10 || intento >= 5`

**Métodos**:

- `sumarPuntaje(puntos)`: Incrementa el puntaje con los puntos recibidos
- `reiniciarJuego()`: Resetea el estado completo del juego

**Patrón de Comunicación**:

- **Props Down**: `puntaje`, `intento`, `juegoTerminado` → Card/Guion
- **Events Up**: `incrementar-puntaje`, `incrementar-intento`, `reiniciar-juego`

#### 3. **Card.vue** (Componente Principal del Juego)

**Responsabilidad**: Interfaz de juego, consumo de API y cálculo de puntuación

**Props**: `puntaje`, `intento`, `juegoTerminado`

**Métodos Principales**:

- `jugar()`: Consume la API 3 veces y actualiza las imágenes
- `calcularPuntaje()`: Cuenta respuestas "YES" y emite puntos al padre

**Lógica de Scoring**:

```javascript
3 YES = 5 puntos
2 YES = 2 puntos
1 YES = 1 punto
0 YES = 0 puntos
```

#### 4. **Image.vue** (Componente de Presentación)

**Responsabilidad**: Visualización individual de imagen GIF con etiqueta de texto

**Props**: `src` (URL de imagen), `texto` (respuesta YES/NO/MAYBE)

**Estilos**: 120×120px, hover scale(1.05), text-overflow ellipsis

#### 5. **Guion.vue** (Pantalla de Finalización)

**Responsabilidad**: Mostrar resultado final y permitir reinicio del juego

**Renderizado Condicional**:

- Mensaje de victoria: `puntaje >= 10`
- Mensaje de derrota: `intento >= 5 && puntaje < 10`

## 🔌 Integración con API Externa

### YesNo API Client (YesNoApi.js)

**URL Base**: `https://yesno.wtf/api/`

**Patrón de Diseño**: Facade Pattern

**Respuesta de la API**:

```json
{
  "answer": "yes",
  "forced": false,
  "image": "https://yesno.wtf/assets/yes/2.gif"
}
```

**Ventajas del Patrón Facade**:

- Abstracción de la implementación de Axios
- Facilita cambios futuros de librería HTTP
- Centraliza el manejo de errores

## 🎨 Sistema de Diseño UI/UX

### Paleta de Colores

**Gradiente de Fondo Principal** (Tendencia 2025):

```css
linear-gradient(135deg,
  #A67B5B 0%,    /* Mocha Mousse */
  #E8B4B8 35%,   /* Apricot Crush */
  #C3B5E8 70%,   /* Digital Lavender */
  #89CFF0 100%   /* Sky Blue */
)
```

**Gradientes de Componentes**:

- **Primario**: `#667eea → #764ba2` (Púrpura vibrante)
- **Victoria**: `#667eea → #764ba2`
- **Derrota**: `#f093fb → #f5576c` (Rosa-rojo)

### Tipografía

- **Font Family**: `'Segoe UI', Tahoma, Geneva, Verdana, sans-serif`
- **Tamaños**: 13px (texto imágenes) → 26px (títulos)
- **Weights**: 600-700 (semibold-bold)

### Animaciones

- **slideIn**: Entrada de Guion desde abajo con fade (0.5s)
- **fadeIn**: Aparición de mensajes con escala (0.6s)
- **Hover Effects**: translateY, scale, box-shadow transitions

## 🚀 Instalación y Configuración

### Prerrequisitos

```bash
Node.js >= 14.x
npm >= 6.x
```

### Instalación de Dependencias

```bash
# Clonar el repositorio
git clone <repository-url>
cd test2_es1

# Instalar dependencias
npm install

# Instalar dependencias
npm install
```

### Scripts Disponibles

**Modo Desarrollo**:

```bash
npm run serve
```

- Levanta servidor de desarrollo en `http://localhost:8080`
- Hot Module Replacement (HMR) activado

**Build de Producción**:

```bash
npm run build
```

- Genera archivos optimizados en `/dist`
- Minificación de HTML, CSS y JavaScript

## 📖 Guía de Uso

### Flujo de Juego Completo

1. **Inicio**: Pantalla de Card con puntaje e intento en 0
2. **Jugando**: Click en "Jugar" → API genera 3 respuestas → Puntos se calculan automáticamente
3. **Victoria**: Al alcanzar 10+ puntos → Mensaje de felicitación + premio $1,000
4. **Derrota**: Al agotar 5 intentos sin 10 puntos → Mensaje de derrota + puntaje final
5. **Reinicio**: Click en "Jugar de nuevo" → Reseteo completo del juego

### Escenarios de Puntuación

**Victoria Rápida**:

```
Intento 1: YES, YES, YES → +5 puntos (Total: 5)
Intento 2: YES, YES, YES → +5 puntos (Total: 10) ✅ VICTORIA
```

**Derrota**:

```
Intento 1: YES, NO, NO → +1 punto (Total: 1)
Intento 2: NO, MAYBE, NO → +0 puntos (Total: 1)
Intento 3: YES, YES, NO → +2 puntos (Total: 3)
Intento 4: YES, NO, MAYBE → +1 punto (Total: 4)
Intento 5: YES, YES, NO → +2 puntos (Total: 6) ❌ DERROTA
```

## 🔄 Patrones de Diseño Implementados

### 1. Props Down, Events Up (Vue Pattern)

- **Props descendentes**: Estado fluye de padre (CasinoView) a hijos (Card, Guion)
- **Eventos ascendentes**: Acciones fluyen de hijos a padre mediante `$emit`

### 2. Facade Pattern (YesNoApi.js)

- Abstracción del cliente HTTP Axios
- Interfaz simplificada para consumir la API
- Facilita testing y cambios de implementación

### 3. Component Re-mounting con `:key`

- Fuerza destrucción y recreación de componentes
- Garantiza estado fresco al reiniciar el juego
- Evita persistencia de datos no deseados

### 4. Computed Properties para Lógica Derivada

- `juegoTerminado` se calcula automáticamente
- Single Source of Truth
- Reactivo a cambios en dependencias

---

## 🎓 Conceptos Clave de Vue

### Reactividad en Vue

Vue detecta cambios en `data()` y actualiza el DOM automáticamente.

```javascript
// Cambio en data
this.imagenes[0].texto = "YES";

// Vue automáticamente:
// 1. Detecta el cambio
// 2. Re-renderiza el componente Image
// 3. Actualiza el DOM eficientemente con Virtual DOM
```

### Computed Properties

Se cachean y solo recalculan cuando sus dependencias cambian.

```javascript
computed: {
  juegoTerminado() {
    // Se recalcula solo cuando puntaje o intento cambian
    return this.puntaje >= 10 || this.intento >= 5;
  }
}
```

**Ventaja**: No se ejecuta en cada render, solo cuando `puntaje` o `intento` cambian.

### Component Events (`$emit`)

Comunicación de hijo a padre mediante eventos personalizados.

```javascript
// En Card.vue (hijo)
this.$emit('incrementar-puntaje', puntos);

// En CasinoView.vue (padre)
@incrementar-puntaje="sumarPuntaje"
```

### Component Re-mounting con `:key`

```vue
<Card :key="gameKey" />
```

Cambiar la `key` fuerza a Vue a destruir y recrear el componente desde cero.

```javascript
reiniciarJuego() {
  this.gameKey++; // Nueva key = nuevo componente
}
```

### Async/Await Pattern

```javascript
async jugar() {
  const respuesta = await YesNoAPI();
  // Código se ejecuta secuencialmente después de resolver la promesa
  this.imagenes[0].imagen = respuesta.image;
}
```

Alternativa más legible que promesas con `.then()`.

---

## 🐛 Troubleshooting

### Error: "Cannot read property 'image' of undefined"

**Causa**: La API no respondió correctamente o la estructura de datos cambió.

**Solución**: Agregar validación en el método `jugar()`:

```javascript
async jugar() {
  const respuesta = await YesNoAPI();
  if (respuesta && respuesta.image && respuesta.answer) {
    this.imagenes[i].imagen = respuesta.image;
    this.imagenes[i].texto = respuesta.answer.toUpperCase();
  }
}
```

### El juego no se reinicia correctamente

**Causa**: El componente Card mantiene el estado anterior.

**Verificar**:

1. `gameKey` se incrementa en `reiniciarJuego()`
2. El componente Card tiene `:key="gameKey"` en el template

```vue
<Card :key="gameKey" ... />
```

### El botón "Jugar" no se deshabilita después de terminar

**Causa**: La prop `juegoTerminado` no se pasa correctamente.

**Verificar**:

```vue
<!-- En CasinoView.vue -->
<Card :juegoTerminado="juegoTerminado" />
```

```vue
<!-- En Card.vue -->
<button :disabled="juegoTerminado">Jugar</button>
```

### Las imágenes no cargan

**Posibles causas**:

1. **CORS**: La API bloquea peticiones desde localhost
   - **Solución**: Usar proxy en `vue.config.js` o esperar deployment
2. **URL inválida**: La API devuelve URL malformada
   - **Solución**: Agregar validación de URL antes de asignar

### Error: "Module not found: Error: Can't resolve 'http'"

**Causa**: Webpack 5 no incluye polyfills de Node.js automáticamente.

**Solución**: Ya configurado en el proyecto, pero si aparece:

```javascript
// vue.config.js
module.exports = {
  configureWebpack: {
    resolve: {
      fallback: {
        http: false,
        https: false,
      },
    },
  },
};
```

### El computed `juegoTerminado` no se actualiza

**Causa**: No está accediendo correctamente a `this.puntaje` o `this.intento`.

**Verificar** que las props están declaradas:

```javascript
props: {
  puntaje: Number,
  intento: Number
}
```

Y el computed las referencia correctamente:

```javascript
computed: {
  juegoTerminado() {
    return this.puntaje >= 10 || this.intento >= 5;
  }
}
```

---

## 🧪 Decisiones Técnicas

### Llamadas Secuenciales a la API

**Implementación actual**: 3 llamadas await en loop secuencial

- ✅ Código más simple y mantenible
- ✅ Visualización progresiva de resultados
- ❌ Tiempo de espera ~3x (3 segundos si cada llamada tarda 1s)

**Alternativa no implementada**: Promise.all() para paralelizar

- ✅ Reduce tiempo a ~1 segundo
- ❌ Mayor complejidad en manejo de errores

### Props Inmutables

- Props son read-only en componentes hijos
- Emisión de eventos para modificar estado en padre
- Previene bugs por mutación directa

## 🔮 Mejoras Futuras

### Optimizaciones de Rendimiento

- Implementar llamadas paralelas con Promise.all()
- Agregar estado de loading con spinner
- Precarga de imágenes antes de mostrarlas
- Lazy loading de componentes

### Funcionalidades Adicionales

- Sistema de niveles de dificultad (Fácil, Normal, Difícil)
- Historial de partidas con LocalStorage
- Sistema de sonido (efectos y música)
- Modo oscuro
- Estadísticas del jugador
- Tabla de líderes
- Compartir resultados en redes sociales

### Mejoras de Arquitectura

- Vuex/Pinia para estado global
- Vue Router para múltiples vistas
- Composables para lógica reutilizable
- Testing unitario con Jest/Vitest
- Testing E2E con Cypress

### Mejoras de UX

- Animaciones de transición entre imágenes
- Feedback táctil en dispositivos móviles
- Indicador de progreso visual
- Tooltips explicativos
- Confirmación antes de salir durante una partida

## 📊 Métricas del Proyecto

### Tamaño

- **Producción**: ~150-200 KB (minificado + gzipped)
- **Componentes**: 5
- **Líneas de código**: ~600-700

### Dependencias

- **Producción**: 3 paquetes (Vue, Axios, Core-js)
- **Desarrollo**: 2 paquetes (Vue CLI plugins)

## 🤝 Contribución

### Estándares de Código

- **Componentes**: PascalCase (`Card.vue`)
- **Métodos/variables**: camelCase (`calcularPuntaje`)
- **Constantes**: UPPER_SNAKE_CASE (`YES_NO_API_URL`)

### Estructura de Commits

```
feat: Agregar nueva funcionalidad
fix: Corregir bug
style: Cambios de estilos
refactor: Refactorización de código
docs: Actualizar documentación
```

## 📄 Licencia

Este proyecto fue desarrollado con fines educativos.

---

## 👨‍💻 Autor

**Diego Borja**

- GitHub: [@DiegoBorja7](https://github.com/DiegoBorja7)
- Proyecto: Evaluación Sumativa Final - Programación Web
- Año: 2025

---

<div align="center">

**⭐ Si este proyecto te fue útil, considera darle una estrella en GitHub ⭐**

Hecho con ❤️ y Vue.js

**Versión**: 1.0.0 • **Última Actualización**: 22 de Diciembre, 2025 • **Estado**: ✅ Producción

</div>
