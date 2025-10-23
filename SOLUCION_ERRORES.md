# Solución de Errores - FET Donaciones Frontend

## 🔧 Pasos para Solucionar Errores

### 1. Limpiar e Instalar Dependencias

```bash
# Eliminar node_modules y package-lock.json
rm -rf node_modules package-lock.json

# En Windows PowerShell:
Remove-Item -Recurse -Force node_modules, package-lock.json

# Reinstalar dependencias
npm install
```

### 2. Verificar Versión de Node.js

El proyecto requiere Node.js 18 o superior. Verifica tu versión:

```bash
node --version
```

Si tienes una versión anterior, actualiza Node.js desde [nodejs.org](https://nodejs.org/)

### 3. Configurar Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto:

```env
VITE_API_URL=http://localhost:8000/api
VITE_APP_NAME=FET Donaciones
VITE_APP_VERSION=1.0.0
VITE_ENVIRONMENT=development
```

### 4. Ejecutar el Proyecto

```bash
npm run dev
```

### 5. Si Persisten los Errores

#### Error de TypeScript:
```bash
npm run build
```

#### Error de ESLint:
```bash
npm run lint
```

#### Error de Dependencias:
```bash
npm audit fix
```

## 🐛 Errores Comunes y Soluciones

### Error: "Cannot find module"
- **Causa**: Dependencias no instaladas correctamente
- **Solución**: Ejecutar `npm install`

### Error: "Port already in use"
- **Causa**: Puerto 5173 ya está en uso
- **Solución**: Cambiar puerto en `vite.config.ts` o cerrar otros procesos

### Error: "Module not found"
- **Causa**: Import incorrecto o archivo faltante
- **Solución**: Verificar rutas de importación

### Error: "TypeScript compilation failed"
- **Causa**: Configuración de TypeScript incorrecta
- **Solución**: Verificar `tsconfig.app.json`

## 📋 Checklist de Verificación

- [ ] Node.js 18+ instalado
- [ ] Dependencias instaladas (`npm install`)
- [ ] Archivo `.env` creado
- [ ] Backend Django ejecutándose en puerto 8000
- [ ] No hay errores de TypeScript
- [ ] No hay errores de ESLint

## 🚀 Comandos Útiles

```bash
# Desarrollo
npm run dev

# Construcción
npm run build

# Linting
npm run lint

# Previsualización
npm run preview

# Limpiar caché
npm run dev -- --force
```

## 📞 Soporte

Si los errores persisten, verifica:

1. **Logs del navegador**: Abre DevTools (F12) y revisa la consola
2. **Logs del terminal**: Revisa los mensajes de error en la terminal
3. **Archivos de configuración**: Verifica que todos los archivos de config estén correctos

---

**Nota**: Este proyecto está configurado para trabajar con React 18, TypeScript 5.2, y Vite 5.0.8 para máxima compatibilidad.
