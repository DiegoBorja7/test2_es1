# 🎰 Casino Pokémon - Estructura del Proyecto

## 📁 Arquitectura de Carpetas

```
test2_es1/
├── .github/                        # Templates para GitHub
│   ├── ISSUE_TEMPLATE/            # Templates de issues
│   │   ├── bug_report.md          # Template para reportar bugs
│   │   └── feature_request.md     # Template para solicitar features
│   └── PULL_REQUEST_TEMPLATE.md   # Template para PRs
│
├── docs/                          # Documentación del proyecto
│   ├── screenshots/               # Capturas de pantalla
│   │   ├── vista-inicial.png      # Pantalla inicial
│   │   ├── jugando.png            # Durante el juego
│   │   ├── victoria.png           # Pantalla de victoria
│   │   └── derrota.png            # Pantalla de derrota
│   └── ARCHITECTURE.md            # Este archivo
│
├── public/                        # Archivos públicos estáticos
│   ├── index.html                 # HTML principal
│   └── favicon.ico                # Ícono de la app
│
├── src/                           # Código fuente
│   ├── assets/                    # Assets estáticos
│   │   └── logo.png               # Logo (si existe)
│   │
│   ├── components/                # Componentes presentacionales
│   │   ├── Card.vue               # Tarjeta del juego (Smart Component)
│   │   ├── Guion.vue              # Pantallas de victoria/derrota
│   │   └── Image.vue              # Componente de imagen individual
│   │
│   ├── view/                      # Vistas/Páginas
│   │   └── CasinoView.vue         # Vista principal (Container Component)
│   │
│   ├── services/                  # Servicios de API
│   │   └── YesNoApi.js            # Cliente de la API YesNo.wtf
│   │
│   ├── App.vue                    # Componente raíz
│   └── main.js                    # Entry point de Vue
│
├── .gitignore                     # Archivos ignorados por Git
├── babel.config.js                # Configuración de Babel
├── jsconfig.json                  # Configuración de JavaScript
├── vue.config.js                  # Configuración de Vue CLI
├── package.json                   # Dependencias y scripts
│
├── netlify.toml                   # Configuración de Netlify
├── CHANGELOG.md                   # Registro de cambios
├── CONTRIBUTING.md                # Guía de contribución
├── LICENSE                        # Licencia MIT
├── SECURITY.md                    # Política de seguridad
└── README.md                      # Documentación principal
```

## 🏗️ Patrones Arquitectónicos

### 1. Component-Based Architecture

```
┌─────────────────────────────────────┐
│           App.vue                    │
│         (Root Component)             │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│       CasinoView.vue                 │
│     (Container Component)            │
│  • Maneja estado global              │
│  • Props down, Events up             │
└──────────┬────────────┬──────────────┘
           │            │
           ▼            ▼
    ┌──────────┐  ┌──────────┐
    │ Card.vue │  │ Guion.vue│
    │(Smart)   │  │(Dumb)    │
    └────┬─────┘  └──────────┘
         │
         ▼
    ┌──────────┐
    │Image.vue │
    │(Dumb)    │
    └──────────┘
```

### 2. Flujo de Datos (Flux-like)

```
┌───────────────────────────────────────────┐
│         CasinoView (Estado)               │
│  data: { puntaje, intento, gameKey }      │
└─────────┬─────────────────────┬───────────┘
          │ Props ↓             │ Events ↑
          │                     │
    ┌─────▼─────┐         ┌─────┴──────────┐
    │ Card.vue  │         │ incrementar-   │
    │           │─────────│ puntaje        │
    │ jugar()   │         │ incrementar-   │
    │           │─────────│ intento        │
    └───────────┘         └────────────────┘
```

### 3. Service Layer Pattern

```
┌──────────────────────────────────┐
│         Card.vue                  │
│      (UI Component)               │
└────────────┬─────────────────────┘
             │ Usa
             ▼
┌──────────────────────────────────┐
│       YesNoApi.js                 │
│    (Facade Pattern)               │
│  • Encapsula Axios                │
│  • Maneja errores                 │
└────────────┬─────────────────────┘
             │ HTTP Request
             ▼
┌──────────────────────────────────┐
│      API Externa                  │
│    https://yesno.wtf/api          │
└──────────────────────────────────┘
```

## 🔄 Ciclo de Vida del Juego

```
┌─────────────────┐
│  INICIO         │
│  puntaje: 0     │
│  intento: 0     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  JUGANDO        │◄──────┐
│  • Hacer 3 API  │       │
│    calls        │       │
│  • Calcular     │       │
│    puntos       │       │
└────────┬────────┘       │
         │                │
         ▼                │
┌─────────────────┐       │
│  VERIFICAR      │       │
│  ¿Terminó?      │       │
└────────┬────────┘       │
         │                │
    ┌────┴────┐           │
    │         │           │
   SÍ        NO───────────┘
    │
    ▼
┌─────────────────┐
│  FIN            │
│  • Victoria     │
│    (≥10 pts)    │
│  • Derrota      │
│    (5 intentos) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  REINICIAR      │
│  gameKey++      │
└─────────────────┘
```

## 🎨 Sistema de Diseño

### Paleta de Colores (2025 Trends)

```css
/* Gradiente Principal */
background: linear-gradient(
  135deg,
  #a67b5b 0%,
  /* Mocha Mousse */ #e8b4b8 35%,
  /* Apricot Crush */ #c3b5e8 70%,
  /* Digital Lavender */ #89cff0 100% /* Sky Blue */
);

/* Colores de Acentos */
--primary: #4169e1; /* Botón Jugar */
--success: #10b981; /* Victoria */
--danger: #ef4444; /* Derrota */
--text-light: #f3f4f6; /* Texto claro */
```

### Tipografía

```css
--font-primary: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
--font-size-xs: 14px;
--font-size-sm: 16px;
--font-size-base: 18px;
--font-size-lg: 22px;
--font-size-xl: 32px;
--font-size-2xl: 52px;
```

### Espaciado

```css
--spacing-xs: 8px;
--spacing-sm: 12px;
--spacing-base: 20px;
--spacing-lg: 40px;
--spacing-xl: 50px;
```

## 📊 Flujo de Estado

### Estado Global (CasinoView)

```javascript
{
  puntaje: Number,    // 0 - ∞
  intento: Number,    // 0 - 5
  gameKey: Number     // Incrementa en cada reset
}
```

### Estado Local (Card)

```javascript
{
  imagenes: Array<Object>  // [{ src, texto }]
}
```

### Props Flow

```
CasinoView
    ├─> Card
    │     ├─> puntaje (Number)
    │     ├─> intento (Number)
    │     └─> key (Number) [gameKey]
    │
    └─> Guion
          ├─> puntaje (Number)
          └─> intento (Number)

Card
    └─> Image × 3
          ├─> src (String)
          └─> texto (String)
```

### Events Flow

```
Card
    ├─> @incrementar-puntaje(puntos)  → CasinoView.sumarPuntaje()
    └─> @incrementar-intento          → CasinoView.intento++

Guion
    └─> @reiniciar-juego              → CasinoView.reiniciarJuego()
```

## 🔐 Seguridad

### Headers HTTP (netlify.toml)

```toml
X-Frame-Options = "DENY"
X-Content-Type-Options = "nosniff"
X-XSS-Protection = "1; mode=block"
Referrer-Policy = "strict-origin-when-cross-origin"
```

### CORS

- La API YesNo.wtf permite CORS desde cualquier origen
- No requiere configuración adicional

## ⚡ Performance

### Optimizaciones Implementadas

1. **Cache de Assets Estáticos**

   ```toml
   Cache-Control = "public, max-age=31536000, immutable"
   ```

2. **Lazy Loading**

   - Componentes cargados bajo demanda con `v-if`

3. **Component Key Strategy**
   - `gameKey` fuerza re-render eficiente

### Métricas Objetivo

- **First Contentful Paint**: < 1.5s
- **Time to Interactive**: < 3.5s
- **Lighthouse Score**: > 90

## 🧪 Testing Strategy

### Estructura de Tests (Futuro)

```
tests/
├── unit/
│   ├── components/
│   │   ├── Card.spec.js
│   │   ├── Image.spec.js
│   │   └── Guion.spec.js
│   └── services/
│       └── YesNoApi.spec.js
├── integration/
│   └── game-flow.spec.js
└── e2e/
    └── casino.spec.js
```

### Test Coverage Target

- Unit Tests: > 80%
- Integration Tests: > 60%
- E2E Tests: Flujos críticos

## 🚀 Deployment Pipeline

```
┌─────────────┐
│   GitHub    │
│   (Push)    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Netlify   │
│   (CI/CD)   │
│  • Install  │
│  • Build    │
│  • Test     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Deploy    │
│  Production │
└─────────────┘
```

## 📚 Recursos

- [Vue.js Docs](https://vuejs.org/)
- [Netlify Docs](https://docs.netlify.com/)
- [YesNo API](https://yesno.wtf/)
- [Keep a Changelog](https://keepachangelog.com/)
- [Conventional Commits](https://www.conventionalcommits.org/)

---

**Última actualización**: 22 de Diciembre, 2025  
**Versión del proyecto**: 1.0.0
