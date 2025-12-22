# Casino Pokémon - Contributing Guide

## 🤝 Cómo Contribuir

¡Gracias por tu interés en contribuir! Este proyecto acepta contribuciones de la comunidad.

## 📋 Proceso de Contribución

1. **Fork** el repositorio
2. Crea una **rama** para tu feature (`git checkout -b feature/AmazingFeature`)
3. **Commit** tus cambios (`git commit -m 'feat: Add amazing feature'`)
4. **Push** a la rama (`git push origin feature/AmazingFeature`)
5. Abre un **Pull Request**

## 🎯 Guías de Estilo

### Commits (Conventional Commits)

```
feat: Nueva funcionalidad
fix: Corrección de bug
docs: Cambios en documentación
style: Formato, punto y coma faltantes, etc
refactor: Refactorización de código
test: Agregar tests
chore: Mantenimiento
```

### Código

- Usar **camelCase** para variables y métodos
- Usar **PascalCase** para componentes Vue
- Usar **UPPER_SNAKE_CASE** para constantes
- Comentar código complejo
- Mantener componentes pequeños y enfocados

### Vue Específico

- Un componente por archivo
- Props con validación de tipo
- Estilos `scoped` cuando sea posible
- Computed properties para lógica derivada
- Methods para lógica de eventos

## 🧪 Testing (Futuro)

```bash
npm run test:unit
npm run test:e2e
```

## ✅ Checklist antes de PR

- [ ] El código compila sin errores (`npm run build`)
- [ ] El código pasa el linter (`npm run lint`)
- [ ] La documentación está actualizada
- [ ] Los cambios son testeables localmente
- [ ] El commit message sigue Conventional Commits

## 🐛 Reportar Bugs

Usa GitHub Issues con la plantilla de bug:

**Describe el bug**
Descripción clara del problema

**Pasos para reproducir**

1. Ve a '...'
2. Click en '...'
3. Observa el error

**Comportamiento esperado**
Qué debería suceder

**Screenshots**
Si aplica, agrega capturas

**Entorno**

- OS: [e.g. Windows 10]
- Browser: [e.g. Chrome 96]
- Versión: [e.g. 1.0.0]

## 💡 Sugerir Features

Usa GitHub Issues con la plantilla de feature:

**¿Es tu feature relacionada a un problema?**
Descripción clara

**Describe la solución**
Cómo te gustaría que funcionara

**Alternativas consideradas**
Otras soluciones que evaluaste

**Contexto adicional**
Cualquier información relevante
