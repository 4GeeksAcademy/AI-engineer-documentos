# 🚀 Inicio Rápido - Academia Brújula

## ⚡ 5 Minutos para Empezar

### Paso 1: Abrir la página (30 segundos)
```
1. Busca el archivo "index.html"
2. Haz clic derecho → "Abrir con" → Navegador
3. ¡Tu página está funcionando!
```

### Paso 2: Ver en móvil (1 minuto)
```
1. En tu navegador, presiona F12 (DevTools)
2. Haz clic en el icono de móvil
3. ¡Mira cómo se adapta!
```

### Paso 3: Cambiar colores (2 minutos)
```
1. Abre "styles.css" en editor de texto
2. Ve a línea 12: --primary-color: #667eea;
3. Cambia el código de color (ej: #0066cc)
4. Guarda (Ctrl+S)
5. Recarga página en navegador (F5)
```

### Paso 4: Cambiar nombre de academia (1 minuto)
```
1. Abre "index.html" en editor de texto
2. Ve a línea 50: <h1>Academia Brújula</h1>
3. Reemplaza "Academia Brújula" con tu nombre
4. Guarda y recarga
```

---

## 📋 Personalización Rápida

| Qué quiero cambiar | Dónde | Línea | Tiempo |
|-------------------|-------|-------|--------|
| Nombre academia | index.html | 50 | 30s |
| Título hero | index.html | 72 | 30s |
| Colores | styles.css | 12-15 | 1m |
| Email contacto | index.html | 450 | 30s |
| Teléfono | index.html | 442 | 30s |
| Programa 1 | index.html | 123 | 2m |
| Redes sociales | index.html | 492 | 2m |

**Total: Puedes personalizar lo básico en 10 minutos** ⏱️

---

## 🎨 Cambios de Color en 1 Minuto

**En `styles.css` (línea 12-15):**

Actual:
```css
--primary-color: #667eea;      /* Azul */
--secondary-color: #764ba2;    /* Púrpura */
--accent-color: #f093fb;       /* Rosa */
```

Cambia a:
```css
--primary-color: #10b981;      /* Verde */
--secondary-color: #059669;    /* Verde oscuro */
--accent-color: #34d399;       /* Verde claro */
```

**Recarga la página y ¡voilà! Todo cambia de color automáticamente.**

---

## 📝 Cambiar Textos en 2 Minutos

### Cambiar el nombre de la academia

```html
<!-- Línea 50 -->
<h1>Academia Brújula</h1>
↓
<h1>Mi Academia</h1>
```

### Cambiar el título hero

```html
<!-- Línea 72 -->
<h2>Tu Camino Hacia el Éxito Educativo</h2>
↓
<h2>Aprende con Nosotros</h2>
```

### Cambiar email

```html
<!-- Línea 450 -->
<a href="mailto:info@academiabrujula.com">info@academiabrujula.com</a>
↓
<a href="mailto:contacto@miempresa.com">contacto@miempresa.com</a>
```

---

## 🖼️ Cambiar Imágenes en 3 Minutos

### Actual:
```html
<img src="https://via.placeholder.com/400x300?text=Academia+Brujula" 
     alt="Equipo de Academia Brújula">
```

### Pasos:
1. Crea carpeta `images/` junto a `index.html`
2. Coloca tu imagen `equipo.jpg` en esa carpeta
3. Cambia el código a:

```html
<img src="./images/equipo.jpg" 
     alt="Equipo de Academia Brújula">
```

4. ¡Listo!

---

## 📱 Testear en Móvil en 2 Minutos

**Opción 1 - En tu PC:**
- Abre DevTools (F12)
- Haz clic en icono de móvil 📱
- Ajusta el tamaño

**Opción 2 - En tu teléfono:**
- Coloca `index.html` en Dropbox/Google Drive
- Accede desde tu teléfono
- ¡Ver cómo se ve en mobile!

---

## 🔗 Cambiar Redes Sociales en 1 Minuto

**Ubicación: `index.html` línea 492-498**

Actual:
```html
<a href="https://facebook.com" target="_blank">f</a>
```

Cambiar a:
```html
<a href="https://facebook.com/miempresa" target="_blank">f</a>
```

Haz lo mismo con Twitter, LinkedIn e Instagram.

---

## 📧 Conectar Formulario en 5 Minutos

### Opción más fácil: FormSubmit.co

**Paso 1:** En `index.html` línea 433, cambiar:
```html
<form ... action="#" ...>
```

**Por:**
```html
<form ... action="https://formsubmit.co/tu-email@ejemplo.com" method="POST">
```

**Paso 2:** Envía un test desde la página

**Paso 3:** ¡Recibe el email!

---

## 🎯 Checklist de 15 Minutos

- ⏱️ 1 min: Abre index.html
- ⏱️ 2 min: Cambia nombre de academia
- ⏱️ 2 min: Cambia colores (opcional)
- ⏱️ 3 min: Cambia información de contacto
- ⏱️ 3 min: Reemplaza imágenes
- ⏱️ 2 min: Conecta formulario
- ⏱️ 2 min: Testea en móvil

**Total: 15 minutos para tener tu página personalizada** ⏱️

---

## 🎓 Si necesitas más ayuda:

| Problema | Solución |
|----------|----------|
| ¿Cómo cambio colores? | Lee PERSONALIZACION.md |
| ¿Cómo conecto email? | Lee FORMULARIO_GUIA.md |
| ¿Dónde está X elemento? | Busca en INDICE.md |
| ¿Cómo despliego? | Ve a sección "Hosting" en README.md |

---

## 💡 Tips Pro

✓ **Usa plantillas de color:** Google "color palette generator"
✓ **Busca fuentes nuevas:** https://fonts.google.com/
✓ **Testea en DevTools:** F12 → Responsive Mode
✓ **Revisa en móvil real:** Pide a un amigo que lo vea
✓ **Haz backup:** Copia tus archivos antes de cambios grandes

---

## 🚀 Siguiente: Desplegar

Cuando esté listo para publicar:

1. **Registra un dominio** (Godaddy, Namecheap, etc.)
2. **Despliega en Netlify** (muy fácil)
3. **Apunta DNS** a tu hosting
4. **¡Listo!** Tu página está en línea

---

## ⚡ Cambios Más Comunes

### Cambiar el título de la página
Busca en `index.html` línea 21:
```html
<title>Academia Brújula - Programas Educativos</title>
```

### Cambiar descripción SEO
Busca en `index.html` línea 7:
```html
<meta name="description" content="Tu nueva descripción aquí">
```

### Cambiar foto hero
Búsca `<img` y reemplaza `src`

### Cambiar programa completo
Busca un `<article class="course-card">` y edita todo

---

## ✅ ¡Listo para empezar?

**Próximo paso:**
1. Abre `index.html` en tu navegador
2. Personaliza lo básico (5-10 minutos)
3. ¡Muestra a tus amigos!
4. Lee PERSONALIZACION.md para más cambios

---

**¡Tu academia está a solo 5 minutos de distancia! 🚀**
