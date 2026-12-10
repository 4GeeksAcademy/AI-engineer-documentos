# Academia Brújula - Sitio Web Oficial

Una página web moderna, elegante, profesional y completamente responsive para Academia Brújula.

## 📋 Descripción del Proyecto

Este proyecto contiene un sitio web completo para una academia educativa con las siguientes características:

### ✨ Características Principales

1. **Diseño Moderno y Elegante**
   - Interfaz limpia y profesional
   - Gradientes atractivos y animaciones suaves
   - Paleta de colores profesional (azul y púrpura)

2. **Completamente Responsive**
   - Adaptable a todos los dispositivos (móvil, tablet, desktop)
   - Menú hamburguesa en dispositivos móviles
   - Optimizado para velocidad de carga

3. **Secciones Incluidas**
   - ✅ Inicio (Hero) - Presentación atractiva
   - ✅ Sobre Nosotros - Historia y datos de la academia
   - ✅ Cursos y Programas - 6 programas educativos detallados
   - ✅ Metodología - 6 pilares de la enseñanza
   - ✅ Beneficios - Por qué elegir Academia Brújula
   - ✅ Testimonios - Voces de estudiantes satisfechos
   - ✅ Preguntas Frecuentes - 6 FAQs con animación
   - ✅ Formulario de Contacto - Con validación
   - ✅ Footer - Enlaces útiles y redes sociales

4. **SEO Optimizado**
   - Etiquetas HTML semánticas correctas
   - Meta descripción y palabras clave
   - Títulos optimizados para buscadores
   - Jerarquía correcta de encabezados (H1, H2, H3)
   - Atributos alt en imágenes
   - URLs canónicas
   - Open Graph y Twitter Cards
   - Datos estructurados JSON-LD Schema.org

5. **GEO (Generative Engine Optimization)**
   - Contenido claro y bien estructurado
   - Respuestas directas a preguntas frecuentes
   - Información institucional comprensible para IA
   - Schema.org con EducationalOrganization
   - BreadcrumbList para navegación

6. **Accesibilidad (A11y)**
   - Atributos ARIA adecuados
   - Navegación por teclado
   - Focus visible en enlaces
   - Contraste de colores adecuado
   - Soporte para modo prefers-reduced-motion

## 📁 Estructura de Archivos

```
4geeks/
├── index.html          # Archivo HTML principal
├── styles.css          # Estilos CSS3 (19 KB)
├── script.js           # Interactividad con JavaScript
└── README.md           # Este archivo
```

## 🎯 Funcionalidades JavaScript

### Menú Móvil
- Toggle automático del menú en dispositivos pequeños
- Cierre al hacer clic en un enlace
- Cierre al hacer clic fuera del menú

### Validación de Formulario
- Validación de campos requeridos
- Validación de email
- Mensajes de error/éxito
- Limpeza automática después del envío

### Scroll Suave
- Navegación suave entre secciones
- Desplazamiento automático a 70px del header

### Animaciones
- Efecto de entrada de tarjetas
- Animaciones de scroll
- Efectos hover en botones
- Animaciones en FAQ

### Intersección Observer
- Carga lazy de imágenes
- Animaciones al entrar en viewport
- Optimización de rendimiento

## 🎨 Colores y Tipografía

### Paleta de Colores
- **Primario**: #667eea (Azul)
- **Secundario**: #764ba2 (Púrpura)
- **Acento**: #f093fb (Rosa)
- **Texto Oscuro**: #2d3748
- **Texto Claro**: #718096
- **Fondo Claro**: #f7fafc

### Tipografía
- **Fuente Principal**: Poppins (Google Fonts)
- **Fuente Títulos**: Playfair Display (Google Fonts)
- **Pesos**: 300, 400, 600, 700

## 📱 Breakpoints Responsivos

- **Desktop**: > 1200px (pantalla completa)
- **Tablet**: 768px - 1199px (2 columnas)
- **Móvil**: < 768px (1 columna)
- **Móvil Pequeño**: < 480px (ajustes adicionales)

## 🚀 Cómo Usar

1. **Abrir en Navegador**
   - Abre `index.html` en tu navegador web
   - No requiere servidor web

2. **Personalizar Contenido**
   - Reemplaza los textos provisionales con información real
   - Actualiza los datos de contacto
   - Agrega imágenes reales (reemplaza placeholder)

3. **Configurar Formulario**
   - Actualiza el atributo `action` del formulario
   - Conecta a un servicio de email (FormSubmit, Netlify, etc.)

4. **Redes Sociales**
   - Actualiza los links de redes en el footer
   - Añade tus URLs reales

## 🔧 Personalización

### Cambiar Colores
Edita las variables CSS en `styles.css`:
```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-color: #f093fb;
    /* ... más variables */
}
```

### Cambiar Fuentes
En `index.html`, reemplaza el link de Google Fonts:
```html
<link href="https://fonts.googleapis.com/css2?family=TUAFUENTE:wght@300;400;600;700&display=swap" rel="stylesheet">
```

### Agregar Cursos
En la sección `#cursos`, duplica un `article.course-card` y personaliza:
```html
<article class="course-card">
    <div class="course-icon">🎓</div>
    <h3>Tu Curso</h3>
    <p>Descripción</p>
    <!-- ... -->
</article>
```

## 📊 Validación y Testing

### SEO
- Validado con estándares HTML5 semántico
- Meta etiquetas completas
- Estructura de datos JSON-LD
- URLs amigables con hash

### Rendimiento
- CSS minificado y optimizado
- JavaScript eficiente sin dependencias externas
- Lazy loading de imágenes
- Carga de fuentes optimizada

### Accesibilidad
- WCAG 2.1 Level AA
- Navegación por teclado funcional
- Atributos ARIA adecuados
- Contraste de colores suficiente

## 🌐 Implementación en Producción

### Opciones de Hosting
1. **GitHub Pages** - Gratis, estático
2. **Netlify** - Gratis, con formularios
3. **Vercel** - Gratis, con funciones serverless
4. **Servidor Web** - Apache, Nginx, etc.

### Configuración de Dominio
1. Compra un dominio
2. Apunta los DNS a tu hosting
3. Configura certificado SSL/HTTPS
4. Actualiza la URL canónica en HTML

### Formulario de Contacto
Opciones para recibir correos:
- **Netlify Forms** (integrado)
- **FormSubmit** (sencillo)
- **EmailJS** (JavaScript)
- **Servidor propio** (con backend)

## 📈 SEO Checklist

- ✅ Meta descripción optimizada
- ✅ Palabras clave relevantes
- ✅ Título único y descriptivo
- ✅ Encabezados jerárquicos
- ✅ URLs amigables
- ✅ Imágenes con alt text
- ✅ Enlaces internos
- ✅ Open Graph tags
- ✅ Schema.org JSON-LD
- ✅ Mobile-friendly
- ✅ Velocidad de carga optimizada
- ✅ Sitemap (recomendado agregar)
- ✅ robots.txt (recomendado agregar)

## 🔒 Seguridad

- Formulario sin conexión a servidor (implementar backend)
- Sanitización recomendada en servidor
- HTTPS requerido en producción
- Content Security Policy (CSP) recomendado
- Validación en cliente Y servidor

## 📝 Notas Importantes

1. **Contenido Provisional**: Los textos de ejemplo deben reemplazarse con información real
2. **Imágenes**: Usa placeholder.com para pruebas, reemplaza con imágenes reales
3. **Email**: El formulario necesita un backend para funcionar
4. **Personalización**: Adapta colores, fuentes y contenido a tu marca
5. **Monitoreo**: Implementa Google Analytics para métricas

## 🛠️ Tecnologías Usadas

- **HTML5** - Estructura semántica
- **CSS3** - Diseño responsive y animaciones
- **JavaScript (Vanilla)** - Interactividad sin dependencias
- **Google Fonts** - Tipografía moderna
- **Schema.org** - Datos estructurados

## 📄 Licencia

Proyecto educativo. Uso libre para propósitos no comerciales.

## 👨‍💻 Autor

Desarrollado por: Copilot SDK en VS Code
Fecha: Diciembre 2026
Versión: 1.0

---

**¿Preguntas o mejoras?** Este es un proyecto completamente personalizable según tus necesidades.
