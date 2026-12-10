# Guía de Implementación del Formulario de Contacto

## Opciones para Recibir Correos

### 1. **Netlify Forms** (RECOMENDADO - Más fácil)

#### Pasos:
1. Despliega tu sitio en Netlify
2. Netlify automáticamente detectará el formulario con `name="contactForm"`
3. Recibirás notificaciones por email

#### Cambios necesarios en HTML:
```html
<form class="contact-form" name="contactForm" method="POST" netlify>
    <!-- Resto del formulario igual -->
</form>
```

#### Ventajas:
✓ No requiere configuración backend
✓ Fácil integración
✓ Almacenamiento en dashboard Netlify
✓ Redirecciones automáticas
✓ Formularios reCAPTCHA disponibles

---

### 2. **FormSubmit.co** (Muy simple)

#### Pasos:
1. Reemplaza `action="#"` con `action="https://formsubmit.co/tu-email@ejemplo.com"`
2. ¡Listo! Los emails se envían automáticamente

#### Cambio en HTML:
```html
<form class="contact-form" id="contactForm" method="POST" 
      action="https://formsubmit.co/info@academiabrujula.com">
    <!-- Resto del formulario igual -->
    
    <!-- Redirección después de envío (opcional) -->
    <input type="hidden" name="_next" value="https://tudominio.com/gracias">
    <!-- Anti-spam (opcional) -->
    <input type="hidden" name="_captcha" value="false">
</form>
```

#### Ventajas:
✓ No requiere cuenta
✓ Funciona inmediatamente
✓ Redirecciones personalizadas
✓ Gratuito

---

### 3. **EmailJS** (Con JavaScript)

#### Instalación:
1. Regístrate en https://www.emailjs.com/
2. Copia tu Public Key
3. Agrega en `script.js`:

```javascript
// Al inicio del script.js
emailjs.init("tu_public_key_aqui");

// Reemplaza la sección de validación del formulario con:
if (contactForm) {
    contactForm.addEventListener('submit', function(e) {
        e.preventDefault();

        const name = document.getElementById('name').value.trim();
        const email = document.getElementById('email').value.trim();
        const phone = document.getElementById('phone').value.trim();
        const course = document.getElementById('course').value;
        const message = document.getElementById('message').value.trim();

        // Validaciones previas...
        if (!name) {
            showAlert('Por favor, ingresa tu nombre completo.', 'error');
            return;
        }
        // ... más validaciones

        // Enviar con EmailJS
        emailjs.send('tu_service_id', 'tu_template_id', {
            from_name: name,
            from_email: email,
            phone: phone,
            course: course,
            message: message,
            to_email: 'info@academiabrujula.com'
        }).then(() => {
            showAlert('¡Mensaje enviado con éxito!', 'success');
            contactForm.reset();
        }).catch((error) => {
            showAlert('Error al enviar. Intenta de nuevo.', 'error');
            console.error('Error:', error);
        });
    });
}
```

#### Ventajas:
✓ Control total con JavaScript
✓ Sin backend necesario
✓ Plantillas personalizables
✓ Gratuito (limitado)

---

### 4. **Servidor Propio con Backend**

#### Ejemplo con Node.js y Express:

**backend/server.js:**
```javascript
const express = require('express');
const nodemailer = require('nodemailer');
const cors = require('cors');
require('dotenv').config();

const app = express();
app.use(express.json());
app.use(cors());

app.post('/api/contact', async (req, res) => {
    const { name, email, phone, course, message } = req.body;

    // Validar
    if (!name || !email || !course || !message) {
        return res.status(400).json({ error: 'Faltan campos requeridos' });
    }

    try {
        // Configurar email
        const transporter = nodemailer.createTransport({
            service: 'gmail',
            auth: {
                user: process.env.EMAIL_USER,
                pass: process.env.EMAIL_PASSWORD
            }
        });

        // Enviar email
        await transporter.sendMail({
            from: process.env.EMAIL_USER,
            to: 'info@academiabrujula.com',
            subject: `Nuevo contacto: ${name}`,
            html: `
                <h2>Nuevo mensaje de contacto</h2>
                <p><strong>Nombre:</strong> ${name}</p>
                <p><strong>Email:</strong> ${email}</p>
                <p><strong>Teléfono:</strong> ${phone || 'No proporcionado'}</p>
                <p><strong>Programa:</strong> ${course}</p>
                <p><strong>Mensaje:</strong><br>${message}</p>
            `
        });

        res.json({ success: true, message: 'Mensaje enviado' });
    } catch (error) {
        console.error(error);
        res.status(500).json({ error: 'Error al enviar' });
    }
});

app.listen(3000, () => console.log('Servidor en puerto 3000'));
```

**Cambio en script.js:**
```javascript
if (contactForm) {
    contactForm.addEventListener('submit', async function(e) {
        e.preventDefault();

        const name = document.getElementById('name').value.trim();
        const email = document.getElementById('email').value.trim();
        const phone = document.getElementById('phone').value.trim();
        const course = document.getElementById('course').value;
        const message = document.getElementById('message').value.trim();

        // Validaciones...

        try {
            const response = await fetch('/api/contact', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json'
                },
                body: JSON.stringify({ name, email, phone, course, message })
            });

            if (response.ok) {
                showAlert('¡Mensaje enviado con éxito!', 'success');
                contactForm.reset();
            } else {
                showAlert('Error al enviar. Intenta de nuevo.', 'error');
            }
        } catch (error) {
            console.error('Error:', error);
            showAlert('Error de conexión.', 'error');
        }
    });
}
```

---

## Recomendación Final

| Opción | Dificultad | Costo | Recomendado para |
|--------|-----------|-------|-----------------|
| Netlify Forms | ⭐ Muy Fácil | Gratis | Principiantes / Sitios estáticos |
| FormSubmit.co | ⭐ Muy Fácil | Gratis | Prototipo rápido |
| EmailJS | ⭐⭐ Fácil | Gratis (limitado) | Proyectos pequeños |
| Backend Propio | ⭐⭐⭐ Difícil | Variable | Proyectos grandes |

**Para empezar:** Usa **Netlify Forms** o **FormSubmit.co** - son inmediatos y sin complicaciones.

---

## Verificación

Para verificar que tu formulario funciona:
1. Abre el navegador DevTools (F12)
2. Ve a la pestaña "Network"
3. Envía el formulario
4. Verifica que haya una petición POST exitosa

¡Listo para recibir mensajes de tus clientes! 📧
