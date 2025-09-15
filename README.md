# 🚀 Orbatek - Landing Page Modelo

Una landing page moderna y profesional desarrollada como modelo para consultoras web, construida con las últimas tecnologías web.

## 📋 Descripción del Proyecto

**Orbatek** es una landing page modelo que demuestra las mejores prácticas en desarrollo web moderno. Este proyecto sirve como plantilla para consultoras web que buscan una presencia digital profesional y atractiva.

### 🎯 Características Principales

- **Diseño Responsivo**: Adaptable a todos los dispositivos y tamaños de pantalla
- **Performance Optimizada**: Carga rápida y experiencia de usuario fluida
- **SEO Friendly**: Estructura optimizada para motores de búsqueda
- **Accesibilidad**: Cumple con estándares de accesibilidad web
- **Animaciones Suaves**: Interacciones elegantes con GSAP
- **Formularios Inteligentes**: Sistema de contacto avanzado

## 🛠️ Stack Tecnológico

### Frontend
- **[Astro](https://astro.build/)** - Framework web moderno para sitios estáticos
- **[TypeScript](https://www.typescriptlang.org/)** - Tipado estático para JavaScript
- **[Tailwind CSS](https://tailwindcss.com/)** - Framework CSS utility-first
- **[GSAP](https://greensock.com/gsap/)** - Biblioteca de animaciones de alto rendimiento

### Herramientas de Desarrollo
- **[Vite](https://vitejs.dev/)** - Build tool ultra rápido
- **[ESLint](https://eslint.org/)** - Linter para código JavaScript/TypeScript
- **[Prettier](https://prettier.io/)** - Formateador de código

### Iconos y Assets
- **[Lucide](https://lucide.dev/)** - Iconos SVG modernos y consistentes
- **Imágenes Optimizadas**: Formato WebP y responsive images

## 🏗️ Estructura del Proyecto

```
/
├── public/                 # Assets estáticos
│   ├── images/            # Imágenes optimizadas
│   ├── icons/             # Favicons y iconos
│   └── robots.txt         # Configuración SEO
├── src/
│   ├── components/        # Componentes reutilizables
│   │   ├── Header/        # Navegación principal
│   │   ├── Footer/        # Pie de página
│   │   ├── main/          # Componentes principales
│   │   └── Nav/           # Sistema de navegación
│   ├── layouts/           # Plantillas de página
│   ├── pages/             # Páginas del sitio
│   │   ├── information/   # Páginas informativas
│   │   └── legal/         # Páginas legales
│   └── styles/            # Estilos globales
├── astro.config.mjs       # Configuración de Astro
├── tailwind.config.mjs    # Configuración de Tailwind
└── package.json           # Dependencias del proyecto
```

## 🚀 Instalación y Desarrollo

### Prerrequisitos
- Node.js 18+ 
- npm o yarn

### Instalación
```bash
# Clonar el repositorio
git clone https://github.com/Jcarroda/Orbatek-landing.git
cd Orbatek-landing

# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev
```

### Comandos Disponibles

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Inicia servidor de desarrollo en `localhost:4321` |
| `npm run build` | Construye el sitio para producción |
| `npm run preview` | Previsualiza la build localmente |
| `npm run astro` | Ejecuta comandos de Astro CLI |

## 📱 Secciones de la Landing

### 🏠 Inicio
- Hero section con call-to-action
- Presentación de la empresa
- Servicios destacados

### 🛠️ Servicios
- **WebSay**: Plataforma completa para sitios web
- **Booking**: Sistema de reservas integrado
- Comparativa de productos
- Casos de uso detallados

### 🎨 Proyectos
- Galería interactiva de proyectos
- Categorías: E-commerce, Corporativo, Landing Pages, SaaS
- Modal con detalles expandidos
- Enlaces a repositorios GitHub

### 📞 Contacto
- Formulario inteligente con validación
- Integración con redes sociales
- Información de contacto
- Mapa de ubicación

## 🎨 Personalización

### Colores y Tema
El diseño utiliza una paleta de colores profesional:
- **Azul principal**: `#003f69`
- **Amarillo de acento**: `#FFD700`
- **Grises neutros**: Para textos y fondos

### Componentes Modulares
Todos los componentes están diseñados para ser fácilmente modificables:
- Configuración centralizada de colores
- Variables CSS personalizables
- Componentes reutilizables

## 📈 Optimizaciones de Performance

- **Lazy Loading**: Imágenes y componentes se cargan bajo demanda
- **Code Splitting**: JavaScript dividido en chunks optimizados
- **Image Optimization**: Compresión automática de imágenes
- **CSS Purging**: Eliminación de estilos no utilizados
- **Minificación**: Código minificado para producción

## 🔧 Configuración de Deploy

### Vercel (Recomendado)
```bash
# Instalar Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

### Netlify
```bash
# Build del proyecto
npm run build

# Subir carpeta dist/ a Netlify
```

### GitHub Pages
```bash
# Configurar GitHub Actions
# El proyecto incluye workflow automático
```

## 📄 Páginas Legales

El proyecto incluye páginas modelo para:
- Política de Privacidad
- Términos de Servicio
- Política de Cookies

## 🤝 Contribuciones

Este es un proyecto modelo, pero las contribuciones son bienvenidas:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo la Licencia MIT. Ver `LICENSE` para más detalles.

## 👨‍💻 Desarrollador

**Jcarroda** - [GitHub](https://github.com/Jcarroda)

## 🙏 Agradecimientos

- [Astro Team](https://astro.build/) por el increíble framework
- [Tailwind CSS](https://tailwindcss.com/) por el sistema de diseño
- [GSAP](https://greensock.com/) por las animaciones fluidas
- [Lucide](https://lucide.dev/) por los iconos elegantes

---

⭐ **¿Te gusta este proyecto?** ¡Dale una estrella en GitHub!

📧 **¿Tienes preguntas?** Abre un issue o contacta al desarrollador.