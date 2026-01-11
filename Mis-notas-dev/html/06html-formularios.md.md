# HTML - Formularios
**Tags:** #html #forms #basico

## 📝 Estructura básica
```html
<form action="/procesar" method="POST">
    <!-- Campos del formulario aquí -->
    <button type="submit">Enviar</button>
</form>
```

## 📦 Campos de entrada comunes
### Texto
```html
<label for="nombre">Nombre:</label>
<input type="text" id="nombre" name="nombre" required>

<label for="email">Email:</label>
<input type="email" id="email" name="email" required>

<label for="password">Contraseña:</label>
<input type="password" id="password" name="password" minlength="8">
```

### Texto largo
```html
<label for="mensaje">Mensaje:</label>
<textarea id="mensaje" name="mensaje" rows="4" cols="50"></textarea>
```

### Select (desplegable)
```html
<label for="pais">País:</label>
<select id="pais" name="pais">
    <option value="">Selecciona un país</option>
    <option value="es">España</option>
    <option value="mx">México</option>
    <option value="ar">Argentina</option>
</select>
```

### Radio buttons
```html
<fieldset>
    <legend>Género:</legend>
    
    <input type="radio" id="masculino" name="genero" value="m">
    <label for="masculino">Masculino</label><br>
    
    <input type="radio" id="femenino" name="genero" value="f">
    <label for="femenino">Femenino</label><br>
    
    <input type="radio" id="otro" name="genero" value="o">
    <label for="otro">Otro</label>
</fieldset>
```

### Checkboxes
```html
<fieldset>
    <legend>Intereses:</legend>
    
    <input type="checkbox" id="deportes" name="intereses" value="deportes">
    <label for="deportes">Deportes</label><br>
    
    <input type="checkbox" id="musica" name="intereses" value="musica">
    <label for="musica">Música</label><br>
    
    <input type="checkbox" id="lectura" name="intereses" value="lectura">
    <label for="lectura">Lectura</label>
</fieldset>
```

## 🎯 Atributos importantes
### Validación
```html
<!-- Campo obligatorio -->
<input type="text" required>

<!-- Longitud mínima -->
<input type="text" minlength="3">

<!-- Longitud máxima -->
<input type="text" maxlength="50">

<!-- Patrón específico -->
<input type="text" pattern="[A-Za-z]{3,}">

<!-- Placeholder (texto ejemplo) -->
<input type="text" placeholder="Ej: Juan Pérez">
```

### Otros tipos de input
```html
<!-- Número -->
<input type="number" min="1" max="100" step="1">

<!-- Fecha -->
<input type="date">

<!-- Hora -->
<input type="time">

<!-- Color -->
<input type="color">

<!-- Rango -->
<input type="range" min="0" max="100" value="50">

<!-- Archivo -->
<input type="file" accept=".jpg,.png,.pdf">
```

## 📌 Buenas prácticas formularios
### 1. Siempre usar `<label>`
```html
<!-- ✅ BIEN -->
<label for="nombre">Nombre:</label>
<input type="text" id="nombre">

<!-- ❌ MAL -->
<input type="text" placeholder="Nombre">
```

### 2. Agrupar con `<fieldset>` y `<legend>`
```html
<fieldset>
    <legend>Datos de contacto</legend>
    <!-- campos aquí -->
</fieldset>
```

### 3. Mensajes de error accesibles
```html
<label for="email">Email:</label>
<input type="email" id="email" aria-describedby="email-error">
<span id="email-error" class="error" style="display:none">
    Email inválido
</span>
```

### 4. Botones correctos
```html
<!-- Para enviar -->
<button type="submit">Enviar</button>

<!-- Para resetear -->
<button type="reset">Limpiar</button>

<!-- Para acciones normales -->
<button type="button">Cancelar</button>
```

## 🛡️ Seguridad básica
- Siempre usar `method="POST"` para datos sensibles
- Validar en frontend Y backend
- Usar HTTPS en producción
- Sanitizar datos recibidos

[[html-elementos-semanticos]]