# Conéctate - Sitio Web Oficial

Sitio web profesional para Conéctate, empresa especializada en experiencias de senderismo y montañismo en Cuernavaca y CDMX.

## Características

- Diseño minimalista y elegante
- Carousel/Banner fluido y optimizado con imágenes de destinos
- Galería interactiva con 47+ imágenes de experiencias
- Componentes modulares para fácil mantenimiento
- Responsive design (móvil, tablet, desktop)
- Optimización de rendimiento con lazy loading
- SEO optimizado

## Tecnologías

- Astro 5
- Tailwind CSS 4
- Fuentes: Jost (texto) y Reem Kufi (títulos)
- Color principal: #0E1525

## Estructura del Proyecto

```
conectate/
├── public/
│   ├── carousel/          # Imágenes para el banner principal
│   ├── gallery/           # Imágenes para la galería
│   └── LogoConectate.jpeg
├── src/
│   ├── components/
│   │   ├── Header.astro      # Navegación principal
│   │   ├── Hero.astro        # Banner con carousel
│   │   ├── About.astro       # Información de la empresa
│   │   ├── Services.astro    # Rutas y servicios
│   │   ├── Gallery.astro     # Galería de imágenes
│   │   ├── Testimonials.astro # Opiniones de clientes
│   │   ├── Contact.astro     # Información de contacto
│   │   └── Footer.astro      # Pie de página
│   └── pages/
│       ├── index.astro       # Página principal
│       └── global.css        # Estilos globales
└── package.json
```

## Secciones del Sitio

1. **Hero/Banner**: Carousel automático con 5 imágenes de destinos principales
2. **Acerca de**: Información sobre Conéctate y sus valores
3. **Nuestras Rutas**: Catálogo de 6 rutas principales con niveles de dificultad
4. **Galería**: 47 imágenes de experiencias y destinos
5. **Testimonios**: Opiniones verificadas de clientes (4.9/5 en TripAdvisor)
6. **Contacto**: Información de contacto y enlaces a redes sociales

## Comandos

| Command           | Action                                        |
| :---------------- | :-------------------------------------------- |
| `npm install`     | Instala dependencias                          |
| `npm run dev`     | Inicia servidor de desarrollo en localhost:4321|
| `npm run build`   | Construye el sitio para producción           |
| `npm run preview` | Vista previa del sitio de producción         |

## Optimizaciones Implementadas

- Lazy loading en imágenes (excepto las primeras del viewport)
- Componentes separados para mejor tree-shaking
- Smooth scroll nativo
- Animaciones CSS optimizadas
- Modal de galería con navegación por teclado
- Menu responsive con hamburger en móvil

## Información de Contacto

- Email: conectate.ct@gmail.com
- Facebook: [@conectate.ct](https://www.facebook.com/conectate.ct)
- Instagram: [@conectate.ct](https://www.instagram.com/conectate.ct)
- TikTok: [@conectate.ct](https://www.tiktok.com/@conectate.ct)
- TripAdvisor: [Ver reseñas](https://www.tripadvisor.com/Attraction_Review-g2550249-d24122765-Reviews-Conectate-Jiutepec_Central_Mexico_and_Gulf_Coast.html)

## Notas de Desarrollo

- Proyecto construido con Astro para máximo rendimiento
- Sin emojis, solo íconos SVG para profesionalismo
- Diseño basado en el color corporativo #0E1525
- Optimizado para SEO con meta tags apropiados
- Accesibilidad implementada con ARIA labels

## Licencia

© 2026 Conéctate. Todos los derechos reservados.
