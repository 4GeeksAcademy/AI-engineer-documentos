# Guía de Personalización - Academia Brújula

Esta guía te ayudará a personalizar la página web según tus necesidades.

---

## 1. 🎨 CAMBIAR COLORES

### Ubicación: `styles.css` (líneas 10-20)

```css
:root {
    --primary-color: #667eea;      /* Azul principal - Cambiar aquí */
    --secondary-color: #764ba2;    /* Púrpura - Cambiar aquí */
    --accent-color: #f093fb;       /* Rosa - Cambiar aquí */
    --text-dark: #2d3748;          /* Texto oscuro */
    --text-light: #718096;         /* Texto gris */
    --bg-light: #f7fafc;           /* Fondo claro */
    --bg-white: #ffffff;           /* Blanco */
}
```

### Ejemplos de paletas profesionales:

**Opción 1 - Azul Corporativo:**
```css
--primary-color: #0066cc;
--secondary-color: #004799;
--accent-color: #0080ff;
```

**Opción 2 - Verde Tecnológico:**
```css
--primary-color: #10b981;
--secondary-color: #059669;
--accent-color: #34d399;
```

**Opción 3 - Naranja Energético:**
```css
--primary-color: #f97316;
--secondary-color: #ea580c;
--accent-color: #fb923c;
```

---

## 2. ✏️ CAMBIAR FUENTES

### Ubicación: `index.html` (líneas 23-25)

```html
<!-- Actual -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
```

### Ejemplos de Google Fonts:

**Opción 1 - Elegante:**
```html
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700&family=Cormorant+Garamond:wght@700&display=swap" rel="stylesheet">
```

Luego en `styles.css`:
```css
body { font-family: 'Montserrat', sans-serif; }
h1, h2, h3 { font-family: 'Cormorant Garamond', serif; }
```

**Opción 2 - Moderno:**
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&family=Space+Mono:wght@700&display=swap" rel="stylesheet">
```

---

## 3. 📝 REEMPLAZAR TEXTOS

### Nombre de la Academia

**En `index.html`:**
```html
<!-- Línea 50 -->
<h1>Academia Brújula</h1>  <!-- Cambiar aquí -->

<!-- Línea 72 - Hero -->
<h2>Tu Camino Hacia el Éxito Educativo</h2>  <!-- Cambiar título -->
<p>Descubre programas educativos innovadores...</p>  <!-- Cambiar descripción -->
```

### Sección Sobre Nosotros

```html
<!-- Línea 95 -->
<h3>¿Quiénes Somos?</h3>
<p>Academia Brújula es una institución educativa...</p>  <!-- Cambiar descripción -->

<!-- Línea 100 - Estadísticas -->
<ul class="about-highlights">
    <li>✓ Más de 10 años de experiencia</li>  <!-- Cambiar -->
    <li>✓ 5,000+ estudiantes graduados</li>   <!-- Cambiar -->
    <li>✓ 98% de satisfacción estudiantil</li>  <!-- Cambiar -->
</ul>
```

### Programas (Cursos)

```html
<!-- A partir de línea 123 -->
<article class="course-card">
    <div class="course-icon">📚</div>
    <h3>Programación Web</h3>  <!-- Nombre del curso -->
    <p>Aprende las tecnologías...</p>  <!-- Descripción -->
    <ul class="course-features">
        <li>Duración: 12 semanas</li>  <!-- Duración -->
        <li>Nivel: Principiante a Avanzado</li>  <!-- Nivel -->
        <li>Certificado incluido</li>  <!-- Característica -->
    </ul>
</article>
```

### Información de Contacto

```html
<!-- Línea 437 - Contacto -->
<h3>📍 Ubicación</h3>
<p>Calle Principal 123<br>  <!-- Cambiar dirección -->
   Ciudad, Estado 12345<br>
   País</p>

<h3>📞 Teléfono</h3>
<p><a href="tel:+1234567890">+1 (234) 567-890</a></p>  <!-- Cambiar teléfono -->

<h3>📧 Email</h3>
<p><a href="mailto:info@academiabrujula.com">info@academiabrujula.com</a></p>  <!-- Cambiar email -->
```

---

## 4. 🖼️ CAMBIAR IMÁGENES

### Reemplazar Placeholder

Actual:
```html
<img src="https://via.placeholder.com/400x300?text=Academia+Brujula" 
     alt="Equipo de Academia Brújula" loading="lazy">
```

Reemplazar con:
```html
<img src="./images/equipo.jpg" 
     alt="Equipo de Academia Brújula" loading="lazy">
```

### Pasos:
1. Crea una carpeta `images` en la misma ubicación que `index.html`
2. Coloca tus imágenes allí
3. Actualiza las rutas en el HTML

---

## 5. 🔗 ACTUALIZAR REDES SOCIALES

### Ubicación: `index.html` (líneas 492-498)

```html
<div class="social-links">
    <a href="https://facebook.com/academiabrujula" target="_blank" rel="noopener noreferrer" aria-label="Facebook">f</a>
    <a href="https://twitter.com/academiabrujula" target="_blank" rel="noopener noreferrer" aria-label="Twitter">𝕏</a>
    <a href="https://linkedin.com/company/academia-brujula" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn">in</a>
    <a href="https://instagram.com/academiabrujula" target="_blank" rel="noopener noreferrer" aria-label="Instagram">📷</a>
</div>
```

Reemplaza las URLs con tus redes reales.

---

## 6. 🏢 ACTUALIZAR INFORMACIÓN SEO

### Meta Descripción

```html
<!-- Línea 7 -->
<meta name="description" content="Tu descripción aquí - máximo 160 caracteres">
```

### Open Graph

```html
<!-- Líneas 15-18 -->
<meta property="og:title" content="Tu título aquí">
<meta property="og:description" content="Tu descripción aquí">
<meta property="og:type" content="website">
<meta property="og:image" content="https://tudominio.com/imagen.jpg">
```

### Schema.org JSON-LD

```html
<!-- Líneas 507+ -->
<script type="application/ld+json">
{
    "@context": "https://schema.org",
    "@type": "EducationalOrganization",
    "name": "Academia Brújula",  <!-- Cambiar -->
    "url": "https://academiabrujula.com",  <!-- Cambiar a tu dominio -->
    "contactPoint": {
        "telephone": "+1-234-567-890",  <!-- Cambiar -->
        "email": "info@academiabrujula.com"  <!-- Cambiar -->
    },
    "address": {
        "streetAddress": "Calle Principal 123",  <!-- Cambiar -->
        "addressLocality": "Ciudad",
        "addressRegion": "Estado",
        "postalCode": "12345",
        "addressCountry": "País"
    }
}
</script>
```

---

## 7. 🎯 AGREGAR NUEVO CURSO

### Ubicación: `index.html` (línea 123+)

Duplica este código y personaliza:

```html
<article class="course-card">
    <div class="course-icon">📚</div>  <!-- Cambiar emoji -->
    <h3>Nombre del Curso</h3>
    <p>Descripción breve del curso.</p>
    <ul class="course-features">
        <li>Duración: X semanas</li>
        <li>Nivel: Básico/Intermedio/Avanzado</li>
        <li>Característica especial</li>
    </ul>
    <a href="#contacto" class="btn btn-small">Más Información</a>
</article>
```

---

## 8. 🎨 AGREGAR NUEVA SECCIÓN

### Plantilla básica:

```html
<section id="nombre-seccion" class="nombre-seccion">
    <div class="container">
        <h2>Título de la Sección</h2>
        <p class="section-subtitle">Subtítulo opcional</p>
        <!-- Contenido aquí -->
    </div>
</section>
```

### Agregar estilos en `styles.css`:

```css
#nombre-seccion {
    padding: 80px 0;
    background: var(--bg-white);
}

.nombre-seccion h2 {
    color: var(--text-dark);
}
```

---

## 9. 📱 AJUSTAR BREAKPOINTS RESPONSIVE

Ubicación: `styles.css` (líneas 1116+)

```css
/* Tablet */
@media (max-width: 768px) {
    section {
        padding: 50px 0;  /* Cambiar espaciado */
    }
}

/* Móvil */
@media (max-width: 480px) {
    section {
        padding: 40px 0;  /* Cambiar espaciado */
    }
}
```

---

## 10. ⚡ OPTIMIZACIONES FINALES

### Crear sitemap.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://academiabrujula.com/</loc>
    <lastmod>2026-12-10</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://academiabrujula.com/#cursos</loc>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://academiabrujula.com/#contacto</loc>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

### Crear robots.txt

```
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /private/

Sitemap: https://academiabrujula.com/sitemap.xml
```

---

## ✅ Checklist de Personalización

- [ ] Cambiar colores a tu paleta
- [ ] Actualizar nombre de la academia
- [ ] Agregar información correcta de contacto
- [ ] Reemplazar imágenes placeholder
- [ ] Actualizar URLs de redes sociales
- [ ] Personalizar descripción SEO
- [ ] Actualizar datos de Schema.org
- [ ] Agregar o editar cursos
- [ ] Cambiar testimonios reales
- [ ] Conectar formulario a tu email
- [ ] Testear en móvil y desktop
- [ ] Configurar Google Analytics
- [ ] Desplegar en hosting

---

## 🚀 Próximos Pasos

1. **Dominio**: Compra un dominio (godaddy.com, namecheap.com, etc.)
2. **Hosting**: Despliega en Netlify, Vercel o tu servidor
3. **Email**: Configura el formulario de contacto
4. **Analytics**: Agrega Google Analytics para métricas
5. **SEO**: Envía sitemap a Google Search Console
6. **Monitoreo**: Implementa monitoreo de uptime

¡Tu página está lista para personalizar! 🎉
