# HTML - Elementos Semánticos
**Tags:** #html #semantica #accesibilidad

## 🏗️ Estructura semántica HTML5
```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mi Sitio Web</title>
</head>
<body>
    <header>
        <nav>...</nav>
    </header>
    
    <main>
        <article>
            <section>...</section>
        </article>
        
        <aside>...</aside>
    </main>
    
    <footer>...</footer>
</body>
</html>
```

## 🎯 Elementos semánticos principales

### `<header>` - Cabecera
```html
<header>
    <h1>Nombre del Sitio</h1>
    <nav>Menú de navegación</nav>
</header>
```

### `<nav>` - Navegación
```html
<nav aria-label="Menú principal">
    <ul>
        <li><a href="/">Inicio</a></li>
        <li><a href="/productos">Productos</a></li>
        <li><a href="/contacto">Contacto</a></li>
    </ul>
</nav>
```

### `<main>` - Contenido principal
```html
<main>
    <h1>Título principal del contenido</h1>
    <!-- Todo el contenido principal aquí -->
</main>
```

### `<article>` - Contenido independiente
```html
<article>
    <header>
        <h2>Título del artículo</h2>
        <p>Por: Autor <time datetime="2024-01-15">15 Enero 2024</time></p>
    </header>
    
    <p>Contenido del artículo...</p>
    
    <footer>
        <p>Etiquetas: HTML, Semántica</p>
    </footer>
</article>
```

### `<section>` - Sección temática
```html
<section aria-labelledby="intro">
    <h2 id="intro">Introducción</h2>
    <p>Contenido de la sección...</p>
</section>

<section aria-labelledby="beneficios">
    <h2 id="beneficios">Beneficios</h2>
    <ul>...</ul>
</section>
```

### `<aside>` - Contenido relacionado
```html
<aside>
    <h3>Artículos relacionados</h3>
    <ul>...</ul>
</aside>

<!-- O dentro de un artículo -->
<article>
    <h2>Título artículo</h2>
    <p>Contenido...</p>
    
    <aside>
        <p>Dato curioso: ...</p>
    </aside>
</article>
```

### `<footer>` - Pie de página/sección
```html
<footer>
    <p>&copy; 2024 Mi Empresa</p>
    <address>
        Contacto: <a href="mailto:info@empresa.com">info@empresa.com</a>
    </address>
</footer>

<!-- Footer dentro de article -->
<article>
    <h2>Título</h2>
    <p>Contenido...</p>
    <footer>
        <p>Publicado el <time>2024-01-15</time></p>
    </footer>
</article>
```

## 🎨 Elementos semánticos de texto

### `<figure>` y `<figcaption>`
```html
<figure>
    <img src="grafico.jpg" alt="Gráfico de crecimiento 2024">
    <figcaption>Figura 1: Crecimiento trimestral</figcaption>
</figure>
```

### `<time>` - Fechas y horas
```html
<p>Publicado: <time datetime="2024-01-15">15 de Enero</time></p>
<p>Hora: <time datetime="14:30">2:30 PM</time></p>
<p>Completo: <time datetime="2024-01-15T14:30:00">15 Ene 2024, 2:30 PM</time></p>
```

### `<address>` - Información de contacto
```html
<address>
    Escrito por <a href="mailto:autor@ejemplo.com">Juan Pérez</a><br>
    Visítanos en:<br>
    Calle Ejemplo 123<br>
    Madrid, España
</address>
```

### `<mark>` - Texto resaltado
```html
<p>Buscar resultados para <mark>HTML semántico</mark></p>
```

## 📊 Elementos semánticos técnicos

### `<code>` - Código
```html
<p>Usa <code>console.log()</code> para debuggear.</p>
```

### `<kbd>` - Entrada de teclado
```html
<p>Presiona <kbd>Ctrl</kbd> + <kbd>S</kbd> para guardar.</p>
```

### `<samp>` - Salida de programa
```html
<p>El programa mostró: <samp>Error: archivo no encontrado</samp></p>
```

### `<var>` - Variable
```html
<p>La variable <var>x</var> representa la posición horizontal.</p>
```

## 📌 Beneficios de semántica HTML
1. **Accesibilidad**: Lectores de pantalla entienden estructura
2. **SEO**: Motores de búsqueda indexan mejor
3. **Mantenimiento**: Código más legible
4. **CSS más fácil**: Selectores semánticos

## ❌ MAL vs ✅ BIEN
```html
<!-- ❌ MAL -->
<div id="header">...</div>
<div class="content">...</div>
<div id="footer">...</div>

<!-- ✅ BIEN -->
<header>...</header>
<main>...</main>
<footer>...</footer>
```

## 🎯 Regla de oro
**Si hay un elemento semántico que describe tu contenido, ÚSALO en lugar de `<div>`**

[[html-accesibilidad]]