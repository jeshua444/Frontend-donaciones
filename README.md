# FET Donaciones - Frontend

Plataforma de crowdfunding universitario para la Fundación Escuela Tecnológica de Neiva (FET).

## 🚀 Características

- **Autenticación completa**: Login, registro y gestión de perfiles
- **Gestión de campañas**: Crear, editar y visualizar campañas de donación
- **Sistema de donaciones**: Proceso de donación integrado con pagos
- **Dashboard personalizado**: Estadísticas y gestión para usuarios
- **Diseño responsive**: Optimizado para móviles y desktop
- **UI moderna**: Componentes reutilizables con Tailwind CSS

## 🛠️ Tecnologías

- **React 19** - Framework principal
- **TypeScript** - Tipado estático
- **Vite** - Herramienta de construcción
- **Tailwind CSS** - Framework de estilos
- **React Router** - Navegación
- **React Hook Form** - Manejo de formularios
- **TanStack Query** - Gestión de estado del servidor
- **Lucide React** - Iconos
- **Axios** - Cliente HTTP

## 📦 Instalación

1. **Clonar el repositorio**
   ```bash
   git clone <repository-url>
   cd Frontend-donaciones-main
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Configurar variables de entorno**
   ```bash
   # Crear archivo .env
   VITE_API_URL=http://localhost:8000/api
   VITE_APP_NAME=FET Donaciones
   VITE_APP_VERSION=1.0.0
   VITE_ENVIRONMENT=development
   ```

4. **Ejecutar en modo desarrollo**
   ```bash
   npm run dev
   ```

5. **Abrir en el navegador**
   ```
   http://localhost:5173
   ```

## 🏗️ Estructura del Proyecto

```
src/
├── components/          # Componentes reutilizables
│   ├── ui/             # Componentes de UI base
│   └── layout/         # Componentes de layout
├── context/            # Contextos de React
├── hooks/              # Hooks personalizados
├── pages/              # Páginas de la aplicación
│   ├── auth/           # Páginas de autenticación
│   └── campaigns/      # Páginas de campañas
├── services/           # Servicios de API
├── types/              # Definiciones de TypeScript
├── utils/              # Utilidades
└── App.tsx             # Componente principal
```

## 🔧 Scripts Disponibles

- `npm run dev` - Ejecutar en modo desarrollo
- `npm run build` - Construir para producción
- `npm run preview` - Previsualizar build de producción
- `npm run lint` - Ejecutar linter

## 🌐 API Backend

Este frontend está diseñado para trabajar con el backend Django REST Framework. Asegúrate de que el backend esté ejecutándose en `http://localhost:8000`.

### Endpoints principales:
- `POST /api/users/login/` - Iniciar sesión
- `POST /api/users/register/` - Registrarse
- `GET /api/users/profile/` - Obtener perfil
- `GET /api/campaigns/` - Listar campañas
- `GET /api/campaigns/{id}/` - Detalle de campaña
- `POST /api/donations/` - Crear donación

## 🎨 Diseño

El diseño sigue los colores institucionales de FET:
- **Verde principal**: #22c55e
- **Verde secundario**: #16a34a
- **Verde claro**: #f0fdf4

## 📱 Responsive Design

La aplicación está optimizada para:
- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px+

## 🔐 Autenticación

El sistema utiliza JWT (JSON Web Tokens) para la autenticación:
- Tokens de acceso almacenados en localStorage
- Renovación automática de tokens
- Redirección automática al login cuando expiran

## 🚀 Despliegue

### Build para producción:
```bash
npm run build
```

### Variables de entorno para producción:
```bash
VITE_API_URL=https://api.fet-donaciones.com/api
VITE_ENVIRONMENT=production
```

## 🤝 Contribución

1. Fork el proyecto
2. Crear una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 📞 Soporte

Para soporte técnico, contacta al equipo de desarrollo de FET.

---

**FET Donaciones** - Haciendo la diferencia en la educación superior 🎓💚