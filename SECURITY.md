# Security Policy

## 🔒 Reportar Vulnerabilidades de Seguridad

La seguridad es una prioridad. Si descubres una vulnerabilidad, por favor repórtala de manera responsable.

### 📧 Cómo Reportar

**NO abras un issue público** para vulnerabilidades de seguridad.

En su lugar, envía un email a: [tu-email@example.com]

Incluye:

- Descripción detallada de la vulnerabilidad
- Pasos para reproducir
- Impacto potencial
- Sugerencias de mitigación (si las tienes)

### ⏱️ Tiempo de Respuesta

- Acuse de recibo: **24-48 horas**
- Evaluación inicial: **3-5 días**
- Fix planificado: **7-14 días** (según severidad)

### 🎖️ Reconocimiento

Si tu reporte es válido:

- Te mencionaremos en el CHANGELOG (si lo deseas)
- Publicaremos el fix con crédito apropiado

## ✅ Versiones Soportadas

| Versión | Soporte         |
| ------- | --------------- |
| 1.0.x   | ✅ Soportada    |
| < 1.0   | ❌ No soportada |

## 🛡️ Mejores Prácticas de Seguridad

### Para Usuarios

- **Mantén dependencias actualizadas**: Ejecuta `npm audit` regularmente
- **Revisa actualizaciones**: Sigue los releases en GitHub
- **Usa HTTPS**: Siempre accede a la app en producción vía HTTPS

### Para Desarrolladores

- **Validación de inputs**: Siempre valida datos del usuario
- **Sanitización**: Escapa contenido antes de renderizar HTML
- **Dependencias**: Usa `npm audit fix` antes de cada deploy
- **Secrets**: NUNCA commitees API keys o credenciales
- **Headers de seguridad**: Configurados en `netlify.toml`

## 🔐 Configuraciones de Seguridad

### Headers HTTP (netlify.toml)

```toml
X-Frame-Options = "DENY"                          # Previene clickjacking
X-Content-Type-Options = "nosniff"                # Previene MIME sniffing
X-XSS-Protection = "1; mode=block"                # Protección XSS legacy
Referrer-Policy = "strict-origin-when-cross-origin"
```

### Content Security Policy (CSP)

Actualmente deshabilitado por compatibilidad con APIs externas.
Para habilitarlo, edita `netlify.toml`:

```toml
Content-Security-Policy = "default-src 'self'; img-src 'self' https:; ..."
```

## 📚 Recursos

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [npm Security Best Practices](https://docs.npmjs.com/packages-and-modules/securing-your-code)
- [Vue.js Security](https://vuejs.org/guide/best-practices/security.html)

## 🔄 Actualizaciones de Seguridad

Publicaremos parches de seguridad como:

- Releases tagged (v1.0.1, v1.0.2, etc.)
- Documentados en CHANGELOG
- Anunciados en GitHub Releases

---

**Última actualización**: 22 de Diciembre, 2025
