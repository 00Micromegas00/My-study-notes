# HTML - Enlaces e Imágenes
**Tags:** #html #basico

## 🔗 Enlaces (hipervínculos)
### Enlace básico
```html
<a href="https://google.com">Ir a Google</a>
```

### Enlace a sección misma página
```html
<a href="#seccion2">Ir a Sección 2</a>
<!-- ... -->
<h2 id="seccion2">Sección 2</h2>
```

### Enlace que abre en nueva pestaña
```html
<a href="https://google.com" target="_blank" rel="noopener noreferrer">
    Google (nueva pestaña)
</a>
```

### Enlace a email
```html
<a href="mailto:correo@ejemplo.com">Enviar email</a>
```

## 🖼️ Imágenes
### Imagen básica
```html
<img src="ruta/imagen.jpg" alt="Descripción de la imagen">
```

### Imagen con tamaño
```html
<img src="logo.png" alt="Logo" width="200" height="100">
```

### Imagen responsiva
```html
<img src="foto.jpg" alt="Foto" style="max-width:100%; height:auto;">
```

## 📌 REGLAS DE ORO
### Para enlaces:
- Siempre usar `rel="noopener noreferrer"` con `target="_blank"`
- Texto descriptivo (no "clic aquí")

### Para imágenes:
- **SIEMPRE** usar atributo `alt`
- Si es decorativa: `alt=""`
- Si es importante: descripción clara en `alt`

## ❌ MAL vs ✅ BIEN
```html
<!-- ❌ MAL -->
<a href="#">Clic aquí</a>
<img src="foto.jpg">

<!-- ✅ BIEN -->
<a href="/productos">Ver productos</a>
<img src="foto.jpg" alt="Producto XYZ en exhibición">
```

[[html-listas]]