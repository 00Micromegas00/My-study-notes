# HTML - Accesibilidad Web
**Tags:** #html #accesibilidad #aria

## 🎯 ¿Qué es accesibilidad web?
Hacer que sitios web sean usables por TODAS las personas, incluyendo:
- Personas con discapacidad visual (lectores de pantalla)
- Personas con discapacidad motriz
- Personas mayores
- Personas en entornos difíciles (poca luz, ruido)

## 📝 Fundamentos básicos

### 1. HTML semántico (lo más importante)
```html
<!-- ✅ BIEN - Semántico -->
<button>Enviar</button>
<nav>...</nav>
<main>...</main>

<!-- ❌ MAL - No semántico -->
<div onclick="enviar()">Enviar</div>
<div class="menu">...</div>
<div id="contenido">...</div>
```

### 2. Texto alternativo en imágenes
```html
<!-- ✅ BIEN -->
<img src="logo.png" alt="Logo de Mi Empresa">

<!-- Si es decorativa -->
<img src="decoracion.jpg" alt="">

<!-- ❌ MAL -->
<img src="foto.jpg">
```

### 3. Contraste de color suficiente
```css
/* ✅ BIEN - Alto contraste */
color: #000000;  /* Negro */
background: #FFFFFF; /* Blanco */

/* ❌ MAL - Bajo contraste */
color: #888888;  /* Gris claro */
background: #FFFFFF; /* Blanco */
```

## 🔤 ARIA (Accessible Rich Internet Applications)

### Cuándo usar ARIA
**Regla de oro**: NO uses ARIA si hay HTML semántico equivalente

```html
<!-- ❌ MAL - ARIA innecesario -->
<div role="button" tabindex="0">Click me</div>

<!-- ✅ BIEN - HTML semántico -->
<button>Click me</button>
```

### ARIA útil cuando HTML no basta

#### `aria-label` - Etiqueta descriptiva
```html
<!-- Icono sin texto -->
<button aria-label="Cerrar ventana">×</button>

<!-- Enlace con icono -->
<a href="/carrito" aria-label="Carrito de compras (3 items)">
    🛒
</a>
```

#### `aria-labelledby` - Referencia a elemento
```html
<div id="nombre-form">Nombre completo</div>
<input type="text" aria-labelledby="nombre-form">
```

#### `aria-describedby` - Descripción adicional
```html
<input type="password" aria-describedby="pass-help">
<span id="pass-help">Mínimo 8 caracteres</span>
```

#### `aria-hidden="true"` - Ocultar de lectores
```html
<!-- Icono decorativo -->
<span aria-hidden="true">⭐</span>
<span>Valoración: 4.5</span>

<!-- Contenido duplicado -->
<h2>
    <span aria-hidden="true">📞</span>
    Contacto
</h2>
```

### Estados ARIA
#### `aria-expanded` - Acordeones/menús
```html
<button aria-expanded="false" aria-controls="menu1">
    Mostrar menú
</button>
<ul id="menu1" hidden>
    <li>Opción 1</li>
    <li>Opción 2</li>
</ul>
```

#### `aria-checked` - Checkboxes personalizados
```html
<div role="checkbox" aria-checked="false" tabindex="0">
    Acepto términos
</div>
```

#### `aria-current` - Navegación actual
```html
<nav aria-label="Navegación principal">
    <a href="/">Inicio</a>
    <a href="/productos" aria-current="page">Productos</a>
    <a href="/contacto">Contacto</a>
</nav>
```

## ⌨️ Navegación por teclado

### `tabindex`
```html
<!-- Elemento enfocable en orden normal -->
<button tabindex="0">Normal</button>

<!-- Elemento enfocable primero -->
<button tabindex="1">Primero</button>

<!-- Elemento no enfocable -->
<div tabindex="-1">No enfocable</div>
```

### Saltar al contenido principal
```html
<!-- Enlace skip al inicio -->
<a href="#main" class="skip-link">Saltar al contenido principal</a>

<!-- Menú de navegación -->
<nav>...</nav>

<!-- Contenido principal -->
<main id="main">...</main>
```

```css
/* Ocultar pero accesible para lectores */
.skip-link {
    position: absolute;
    top: -40px;
    left: 0;
    background: #000;
    color: white;
    padding: 8px;
}

.skip-link:focus {
    top: 0;
}
```

## 🎯 Formularios accesibles

### Labels obligatorios
```html
<!-- ✅ BIEN -->
<label for="nombre">Nombre:</label>
<input type="text" id="nombre">

<!-- ✅ MEJOR - Label implícito -->
<label>
    Nombre:
    <input type="text">
</label>
```

### Mensajes de error
```html
<label for="email">Email:</label>
<input type="email" id="email" aria-invalid="false" 
       aria-describedby="email-error">
<span id="email-error" class="error" hidden>
    Por favor ingresa un email válido
</span>
```

### Fieldset y legend
```html
<fieldset>
    <legend>Método de pago</legend>
    
    <input type="radio" id="tarjeta" name="pago">
    <label for="tarjeta">Tarjeta</label><br>
    
    <input type="radio" id="paypal" name="pago">
    <label for="paypal">PayPal</label>
</fieldset>
```

## 🖼️ Multimedia accesible

### Videos
```html
<video controls>
    <source src="video.mp4" type="video/mp4">
    <!-- Subtítulos -->
    <track kind="subtitles" src="subtitles.vtt" srclang="es" label="Español">
    <!-- Transcripción -->
    <a href="transcripcion.txt">Transcripción del video</a>
</video>
```

### Audio
```html
<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    <!-- Transcripción -->
    <a href="transcripcion.txt">Transcripción del audio</a>
</audio>
```

## 📋 Checklist de accesibilidad
- [ ] HTML semántico correcto
- [ ] Todas las imágenes tienen `alt`
- [ ] Contraste suficiente (mínimo 4.5:1)
- [ ] Navegable solo con teclado (Tab, Enter, Esc)
- [ ] Formularios con `<label>`
- [ ] Texto claro y legible (tamaño mínimo 16px)
- [ ] Sin dependencia del color para información
- [ ] Videos con subtítulos/transcripción
- [ ] Zoom habilitado (no usar `user-scalable=no`)

## 🛠️ Herramientas para probar
1. **Lector de pantalla**: NVDA (Windows gratis), VoiceOver (Mac)
2. **Validadores**: WAVE, axe DevTools
3. **Contraste**: WebAIM Contrast Checker
4. **Navegación teclado**: Probar solo con Tab

## 📚 Recursos
- [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [WebAIM Checklist](https://webaim.org/standards/wcag/checklist)
- [MDN Web Docs - Accessibility](https://developer.mozilla.org/es/docs/Web/Accessibility)

## 🎯 Regla final
**Piensa en accesibilidad desde el inicio, no como algo para añadir al final.**

[[html-formularios]] ← Anterior | [[css-basico]] → Siguiente