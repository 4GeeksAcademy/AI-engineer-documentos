# 📑 Índice y Guía de Archivos - Academia Brújula

## 📂 Estructura del Proyecto

```
4geeks/
├── index.html              # Página web principal
├── styles.css              # Estilos CSS3
├── script.js               # Interactividad JavaScript
├── README.md               # Documentación principal
├── INDICE.md               # Este archivo
├── FORMULARIO_GUIA.md      # Guía para conectar formulario
└── PERSONALIZACION.md      # Guía de personalización
```

---

## 📄 Descripción de Archivos

### 1. **index.html** (24 KB)
Archivo HTML principal con toda la estructura semántica.

**Contiene:**
- Meta tags SEO, Open Graph y Twitter Card
- JSON-LD Schema.org para GEO
- 10 secciones completas
- Formulario de contacto con validación
- Enlaces internos con navegación suave
- Lenguaje español

**Líneas importantes:**
- Línea 7-10: Meta tags SEO
- Línea 15-18: Open Graph tags
- Línea 50: Logo de la academia
- Línea 72: Hero section
- Línea 95: Sección Sobre Nosotros
- Línea 123: Programas educativos
- Línea 189: Metodología
- Línea 215: Beneficios
- Línea 241: Testimonios
- Línea 265: Preguntas frecuentes
- Línea 300: Formulario de contacto
- Línea 370: Footer
- Línea 507+: Schema.org JSON-LD

### 2. **styles.css** (19 KB)
Hoja de estilos completa con diseño responsive.

**Características:**
- Variables CSS personalizables (:root)
- Tipografía moderna (Poppins, Playfair Display)
- Gradientes y animaciones
- Flexbox y CSS Grid
- Media queries responsivas (768px, 480px)
- Accesibilidad (focus-visible, prefers-reduced-motion)

**Secciones principales:**
- Línea 1-50: Variables y estilos globales
- Línea 51-120: Tipografía
- Línea 121-180: Botones
- Línea 181-280: Header y navegación
- Línea 281-410: Hero section
- Línea 411-500: Secciones de contenido
- Línea 501-700: Componentes específicos
- Línea 701-1116: Media queries responsive
- Línea 1117-1200: Accesibilidad

### 3. **script.js** (6.3 KB)
JavaScript vanilla sin dependencias externas.

**Funcionalidades:**
- Menú móvil toggle
- Validación de formulario
- Scroll suave (smooth scroll)
- Alertas personalizadas
- Efectos de animación
- Intersection Observer

**Funciones principales:**
- menuToggle() - Abre/cierra menú móvil
- isValidEmail() - Valida dirección de email
- showAlert() - Muestra notificaciones
- scroll events - Efecto dinámico en header
- IntersectionObserver - Animaciones en viewport

### 4. **README.md** (7.3 KB)
Documentación principal del proyecto.

**Incluye:**
- Descripción general
- Características principales
- Estructura de archivos
- Funcionalidades JavaScript
- Paleta de colores y tipografía
- Breakpoints responsivos
- Checklist de validación
- Opciones de hosting
- Notas de seguridad

### 5. **FORMULARIO_GUIA.md** (6.6 KB)
Guía completa para integrar el formulario de contacto.

**Opciones incluidas:**
1. Netlify Forms (Recomendado)
2. FormSubmit.co (Inmediato)
3. EmailJS (Con JavaScript)
4. Backend propio (Node.js)

**Cada opción incluye:**
- Instrucciones paso a paso
- Código de ejemplo
- Ventajas y desventajas
- Comparativa

### 6. **PERSONALIZACION.md** (8.8 KB)
Guía detallada para personalizar la página.

**Temas cubiertos:**
1. Cambiar colores (ejemplos de paletas)
2. Cambiar fuentes (Google Fonts)
3. Reemplazar textos
4. Cambiar imágenes
5. Actualizar redes sociales
6. Personalizar SEO
7. Agregar nuevos cursos
8. Crear nuevas secciones
9. Ajustar breakpoints
10. Optimizaciones finales
11. Checklist de personalización

---

## 🎯 Guía de Uso Rápido

### Paso 1: Abrir la página
```bash
# Simplemente abre index.html en tu navegador
# No necesita servidor web
```

### Paso 2: Personalizar contenido
1. Abre `index.html` en tu editor de texto
2. Reemplaza "Academia Brújula" con tu nombre
3. Actualiza descripciones y textos
4. Reemplaza imágenes placeholder

### Paso 3: Cambiar colores
1. Abre `styles.css`
2. Busca `:root { }` (línea 10)
3. Modifica los valores de colores
4. Guarda y recarga la página

### Paso 4: Conectar formulario
1. Lee `FORMULARIO_GUIA.md`
2. Elige una opción (Netlify recomendado)
3. Sigue las instrucciones
4. Prueba el formulario

### Paso 5: Desplegar
1. Sube archivos a Netlify, Vercel o tu servidor
2. Configura tu dominio
3. ¡Listo!

---

## 🔍 Búsqueda Rápida de Elementos

### Encontrar y cambiar...

| Elemento | Ubicación | Línea |
|----------|-----------|-------|
| Nombre Academia | index.html | 50, 475 |
| Título Hero | index.html | 72 |
| Descripción Hero | index.html | 73 |
| Programa 1 | index.html | 123-146 |
| Programa 2 | index.html | 148-171 |
| Color primario | styles.css | 12 |
| Color secundario | styles.css | 13 |
| Fuente principal | index.html | 25 |
| Email contacto | index.html | 450 |
| Teléfono | index.html | 442 |
| Redes sociales | index.html | 492-498 |
| Copyright | index.html | 505 |

---

## ⚙️ Variables CSS Principales

```css
:root {
    --primary-color: #667eea;        /* Color principal */
    --secondary-color: #764ba2;      /* Color secundario */
    --accent-color: #f093fb;         /* Color de acento */
    --text-dark: #2d3748;            /* Texto oscuro */
    --text-light: #718096;           /* Texto claro */
    --bg-light: #f7fafc;             /* Fondo claro */
    --bg-white: #ffffff;             /* Fondo blanco */
    --shadow: 0 10px 30px rgba...;   /* Sombra estándar */
    --transition: all 0.3s ease;     /* Transición */
}
```

---

## 📱 Breakpoints Responsivos

```css
/* Desktop */
> 1200px          /* Pantalla completa */

/* Tablet */
768px - 1199px    /* 2 columnas */

/* Móvil */
< 768px           /* 1 columna + menú hamburguesa */

/* Móvil Pequeño */
< 480px           /* Ajustes adicionales */
```

---

## 🎨 Colores Predefinidos

```
Primario:    #667eea (Azul)
Secundario:  #764ba2 (Púrpura)
Acento:      #f093fb (Rosa)
Oscuro:      #2d3748 (Gris muy oscuro)
Claro:       #718096 (Gris)
Fondo:       #f7fafc (Gris muy claro)
Blanco:      #ffffff (Blanco puro)
```

---

## 🔗 Enlaces y Anchors

```
#inicio          → Hero section
#nosotros        → Sobre Nosotros
#cursos          → Programas Educativos
#metodologia     → Metodología
#beneficios      → Beneficios
#testimonios     → Testimonios
#faq             → Preguntas Frecuentes
#contacto        → Formulario de Contacto
```

---

## 📊 Estadísticas del Código

| Métrica | Valor |
|---------|-------|
| Total líneas | 2,553 |
| Archivos | 6 (HTML, CSS, JS, 3x MD) |
| Tamaño total | 80 KB |
| Secciones | 10 |
| Cursos incluidos | 6 |
| Componentes | 50+ |
| Animaciones | 15+ |

---

## ✅ Checklist Pre-Lanzamiento

- [ ] Contenido personalizado
- [ ] Imágenes reales cargadas
- [ ] Datos de contacto actualizados
- [ ] URLs de redes sociales actualizadas
- [ ] Formulario conectado a email
- [ ] Testeado en móvil
- [ ] Testeado en tablet
- [ ] Testeado en desktop
- [ ] SEO verificado
- [ ] Google Analytics configurado
- [ ] Certificado SSL instalado
- [ ] Sitemap creado
- [ ] robots.txt creado
- [ ] Validado en W3C
- [ ] Validado en móvil (Mobile-Friendly Test)

---

## 🚀 Hosting Recomendado

| Plataforma | Facilidad | Precio | Recomendado para |
|-----------|----------|-------|------------------|
| Netlify | ⭐⭐⭐⭐⭐ | Gratis | Principiantes |
| Vercel | ⭐⭐⭐⭐⭐ | Gratis | Desarrollo |
| GitHub Pages | ⭐⭐⭐⭐ | Gratis | Estático |
| Bluehost | ⭐⭐⭐ | $2.95/mes | Principiantes |
| SiteGround | ⭐⭐⭐⭐ | $2.99/mes | Profesional |

---

## 📞 Soporte y Documentación

**Para personalización:** Ver `PERSONALIZACION.md`
**Para formulario:** Ver `FORMULARIO_GUIA.md`
**Para información general:** Ver `README.md`

---

## 🎓 Recursos Útiles

### Google Fonts
https://fonts.google.com/

### Schema.org
https://schema.org/

### Netlify
https://www.netlify.com/

### Vercel
https://vercel.com/

### Google Search Console
https://search.google.com/search-console

### Mobile-Friendly Test
https://search.google.com/test/mobile-friendly

### W3C Validator
https://validator.w3.org/

---

## ⚡ Comandos Útiles

```bash
# Iniciar servidor local (Python)
python -m http.server 8000

# Iniciar servidor local (Node.js)
npx http-server

# Validar HTML
npx html-validator index.html

# Validar CSS
npx stylelint styles.css

# Verificar enlaces
npx broken-link-checker index.html
```

---

## 📝 Notas Importantes

1. **No inventes datos:** Reemplaza todos los textos de ejemplo
2. **Imágenes:** Usa imágenes de alta calidad (mín. 1200x800px)
3. **Formulario:** Debe conectarse a un servicio real
4. **SEO:** Personaliza meta tags y descripciones
5. **Móvil:** Prueba siempre en dispositivos reales
6. **Performance:** Optimiza imágenes antes de subir
7. **Seguridad:** Usa HTTPS en producción
8. **Backups:** Mantén backups de tu contenido

---

**¡Proyecto completado! Ahora personaliza y lanza tu página. 🚀**
