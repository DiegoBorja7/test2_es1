# 🚀 Checklist de Deploy Profesional

## ✅ Pre-Deploy

### Código

- [ ] ✅ Código funciona sin errores en local
- [ ] ✅ `npm run build` completa exitosamente
- [ ] ✅ No hay errores de ESLint
- [ ] ✅ Todos los componentes renderizan correctamente
- [ ] ✅ Props y eventos funcionan sin warnings

### Testing

- [ ] 🔄 Tests unitarios pasando (cuando se implementen)
- [ ] ✅ Pruebas manuales en Chrome, Firefox, Safari
- [ ] ✅ Responsive: Mobile, Tablet, Desktop
- [ ] ✅ Juego completo: 5 intentos, victoria/derrota

### Documentación

- [ ] ✅ README completo con badges
- [ ] ✅ CHANGELOG actualizado con v1.0.0
- [ ] ✅ CONTRIBUTING con guías claras
- [ ] ✅ LICENSE configurada (MIT)
- [ ] ✅ SECURITY con política de reportes

### Configuración

- [ ] ✅ `netlify.toml` con headers de seguridad
- [ ] ✅ `.gitignore` completo
- [ ] ✅ `package.json` con scripts correctos
- [ ] ✅ Variables de entorno documentadas (si aplica)

---

## 🏗️ Deploy en Netlify

### Opción 1: GitHub Integration (Recomendada) ⭐

#### Paso 1: Preparar Repositorio

```bash
# Verifica que estés en la rama correcta
git branch

# Verifica archivos para commit
git status

# Agrega todos los archivos profesionales
git add .

# Commit con conventional commit
git commit -m "feat: Add professional deployment config and open-source files

- Added netlify.toml with security headers and cache optimization
- Added CONTRIBUTING.md with code guidelines
- Added CHANGELOG.md following Keep a Changelog
- Added SECURITY.md with vulnerability reporting
- Added LICENSE (MIT)
- Added GitHub templates (PR, Issues)
- Enhanced .gitignore with comprehensive rules
- Added docs/ARCHITECTURE.md
- Added docs/screenshots/ with 4 images"

# Push a GitHub
git push origin master
```

#### Paso 2: Conectar a Netlify

1. Ve a [app.netlify.com](https://app.netlify.com)
2. Click en **"Add new site"** → **"Import an existing project"**
3. Selecciona **"GitHub"** y autoriza
4. Busca tu repositorio: `casino-pokemon` (o como lo hayas llamado)
5. Configura:
   - **Branch to deploy**: `master` (o `main`)
   - **Build command**: `npm run build` (autodetectado)
   - **Publish directory**: `dist` (autodetectado)
6. Click **"Deploy site"**

#### Paso 3: Personalizar URL

1. En el dashboard, ve a **"Site settings"** → **"Change site name"**
2. Elige un nombre: `casino-pokemon-diegoborja`
3. Tu URL será: `https://casino-pokemon-diegoborja.netlify.app`

---

### Opción 2: Drag & Drop (Rápido pero Manual)

#### Paso 1: Build Local

```bash
npm run build
```

#### Paso 2: Deploy

1. Ve a [app.netlify.com](https://app.netlify.com)
2. En el área de **"Drop your site folder here"**
3. Arrastra la carpeta **`dist/`** (NO la raíz del proyecto)
4. Espera 1-2 minutos

⚠️ **Desventaja**: No hay auto-deploy, debes re-subir manualmente cada cambio

---

### Opción 3: Netlify CLI (Para Expertos)

```bash
# Instalar CLI globalmente
npm install -g netlify-cli

# Login
netlify login

# Init (solo primera vez)
netlify init

# Deploy a producción
netlify deploy --prod
```

---

## 🔍 Post-Deploy Checklist

### Verificación Básica

- [ ] ✅ La app carga sin errores
- [ ] ✅ Todas las imágenes se ven (API externa funciona)
- [ ] ✅ Botón "Jugar" ejecuta llamadas API
- [ ] ✅ Puntaje se incrementa correctamente
- [ ] ✅ Victoria/derrota se muestra apropiadamente
- [ ] ✅ Botón "Jugar de nuevo" reinicia el juego

### Security Headers

Verifica con [securityheaders.com](https://securityheaders.com/):

```
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
```

### Performance

Verifica con [PageSpeed Insights](https://pagespeed.web.dev/):

- [ ] 🎯 Performance: > 90
- [ ] 🎯 Accessibility: > 90
- [ ] 🎯 Best Practices: > 90
- [ ] 🎯 SEO: > 90

### Responsive Testing

- [ ] ✅ iPhone (Safari iOS)
- [ ] ✅ Android (Chrome)
- [ ] ✅ Tablet (iPad)
- [ ] ✅ Desktop 1920x1080
- [ ] ✅ Desktop 1366x768

---

## 🛠️ Troubleshooting

### Error: "Page not found" en rutas

**Problema**: Netlify no encuentra rutas de SPA  
**Solución**: Verifica que `netlify.toml` tenga:

```toml
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Error: Build falla con "command not found"

**Problema**: Comando de build incorrecto  
**Solución**: En Netlify, verifica:

- Build command: `npm run build`
- Publish directory: `dist`

### Error: Assets no cargan (404)

**Problema**: Ruta base incorrecta  
**Solución**: En `vue.config.js`:

```javascript
module.exports = {
  publicPath: "/",
};
```

### Error: API CORS blocked

**Problema**: Netlify bloquea peticiones externas  
**Solución**: YesNo.wtf ya tiene CORS habilitado, verifica en DevTools Network

---

## 📊 Monitoring Post-Deploy

### Netlify Analytics (Opcional, $9/mes)

- Tráfico en tiempo real
- Páginas más visitadas
- Tiempo de carga promedio

### Google Analytics (Gratis)

1. Crea una cuenta en [analytics.google.com](https://analytics.google.com)
2. Obtén el Tracking ID: `G-XXXXXXXXXX`
3. Agrega al `<head>` de `public/index.html`:

```html
<script
  async
  src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"
></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag() {
    dataLayer.push(arguments);
  }
  gtag("js", new Date());
  gtag("config", "G-XXXXXXXXXX");
</script>
```

### Sentry (Gratis para hobby)

Tracking de errores en producción:

```bash
npm install @sentry/vue
```

---

## 🎯 Próximos Pasos

### Mejoras Recomendadas

1. **Custom Domain** ($10-15/año)

   - Compra en Namecheap, GoDaddy
   - Configura DNS en Netlify
   - Ejemplo: `casino-pokemon.dev`

2. **PWA (Progressive Web App)**

   - Instalable en móviles
   - Funciona offline
   - Ícono en home screen

3. **CI/CD Avanzado**

   - Tests automáticos pre-deploy
   - Lighthouse CI en cada commit
   - Deploy previews para PRs

4. **Feature Flags**
   - Activar/desactivar features sin redeploy
   - A/B testing
   - Ejemplo: LaunchDarkly, Unleash

---

## 📱 Compartir el Proyecto

### Para Portfolio

```markdown
## 🎰 Casino Pokémon

**Stack**: Vue.js 3, Netlify, YesNo API  
**Live**: https://casino-pokemon-diegoborja.netlify.app  
**Repo**: https://github.com/tu-usuario/casino-pokemon

- ✅ Arquitectura component-based con Vue 3
- ✅ Integración con API externa (YesNo.wtf)
- ✅ Sistema de puntuación dinámico
- ✅ UI/UX con colores tendencia 2025
- ✅ Deployment automatizado con Netlify
```

### Para LinkedIn

```
🚀 Nuevo proyecto desplegado!

Desarrollé un juego de casino con Vue.js que integra una API externa,
implementa sistema de puntuación dinámico y utiliza patrones modernos
de arquitectura component-based.

Tech Stack: Vue.js 3, Axios, Netlify
Features: State management, API integration, Responsive design

🔗 Live Demo: https://casino-pokemon-diegoborja.netlify.app
💻 Repo: https://github.com/tu-usuario/casino-pokemon

#VueJS #WebDevelopment #FrontendDev #Portfolio
```

---

## ✅ Deploy Completado

Cuando hayas terminado, marca:

- [ ] ✅ Deploy en Netlify exitoso
- [ ] ✅ URL personalizada configurada
- [ ] ✅ README actualizado con URL live
- [ ] ✅ Badge de Netlify Status agregado
- [ ] ✅ Screenshots subidos a docs/screenshots/
- [ ] ✅ Proyecto compartido en LinkedIn/Portfolio

---

**Última actualización**: 22 de Diciembre, 2025  
**Responsable**: Diego Borja
