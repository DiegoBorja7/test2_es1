# Changelog

Todos los cambios notables en este proyecto serán documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
y este proyecto adhiere a [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-12-22

### ✨ Added

- Sistema de juego tipo casino con 5 intentos
- Integración con YesNo.wtf API para respuestas aleatorias
- Sistema de puntuación (3 YES=5pts, 2 YES=2pts, 1 YES=1pt)
- Pantallas de victoria y derrota
- Botón "Jugar de nuevo" con reinicio completo del estado
- Interfaz moderna con gradiente de colores tendencia 2025
- Animaciones CSS (slideIn, fadeIn, hover effects)
- Componentes Vue modulares (Card, Image, Guion, CasinoView)
- Patrón Facade para cliente API
- Props/Events pattern para comunicación entre componentes
- Documentación completa en README
- Configuración de deployment para Netlify

### 🎨 Styled

- Diseño responsivo con max-width 950px
- Gradiente de fondo (Mocha Mousse → Sky Blue)
- Imágenes Pokémon con efectos hover
- Botones con gradientes y transiciones suaves
- Mensajes de victoria/derrota con colores distintivos

### 📝 Documentation

- README profesional con badges y tabla de contenidos
- Sección de arquitectura de componentes
- Guía de instalación paso a paso
- Decisiones técnicas documentadas
- Troubleshooting guide
- Contributing guide
- Changelog siguiendo Keep a Changelog

### 🔧 Configuration

- Babel config para transpilación ES6+
- Vue CLI 5.0 setup
- Axios para HTTP requests
- Netlify deployment config con security headers
- Git ignore para node_modules y dist

---

## [Unreleased]

### 🔮 Planificado

- [ ] Llamadas paralelas a la API con Promise.all()
- [ ] Estado de loading con spinner
- [ ] Sistema de niveles (Fácil, Normal, Difícil)
- [ ] LocalStorage para historial de partidas
- [ ] Efectos de sonido
- [ ] Testing unitario con Jest
- [ ] Testing E2E con Cypress
- [ ] PWA support
- [ ] Modo oscuro

---

## Formato de Versiones

### [X.Y.Z] - YYYY-MM-DD

**X (Major)**: Cambios incompatibles con versiones anteriores  
**Y (Minor)**: Nueva funcionalidad compatible  
**Z (Patch)**: Correcciones de bugs compatibles

### Tipos de Cambios

- `Added` - Nuevas funcionalidades
- `Changed` - Cambios en funcionalidades existentes
- `Deprecated` - Funcionalidades obsoletas (se removerán)
- `Removed` - Funcionalidades removidas
- `Fixed` - Correcciones de bugs
- `Security` - Vulnerabilidades corregidas
