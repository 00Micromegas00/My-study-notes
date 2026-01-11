# HTML - Listas
**Tags:** #html #basico

## 📋 Listas NO ordenadas (con viñetas)
```html
<ul>
    <li>Manzanas</li>
    <li>Naranjas</li>
    <li>Plátanos</li>
</ul>
```

### Lista anidada
```html
<ul>
    <li>Frutas
        <ul>
            <li>Manzanas</li>
            <li>Naranjas</li>
        </ul>
    </li>
    <li>Verduras</li>
</ul>
```

## 🔢 Listas ORDENADAS (con números)
```html
<ol>
    <li>Precalentar horno</li>
    <li>Mezclar ingredientes</li>
    <li>Hornear 30 minutos</li>
</ol>
```

### Con tipo de numeración
```html
<ol type="A">
    <li>Primer paso</li>
    <li>Segundo paso</li>
</ol>

<ol type="I">
    <li>Punto I</li>
    <li>Punto II</li>
</ol>
```

## 📝 Listas de DEFINICIÓN
```html
<dl>
    <dt>HTML</dt>
    <dd>Lenguaje de marcado para páginas web</dd>
    
    <dt>CSS</dt>
    <dd>Lenguaje para estilos y diseño</dd>
</dl>
```

## 🎯 Usos comunes
### Menú de navegación
```html
<nav>
    <ul>
        <li><a href="/">Inicio</a></li>
        <li><a href="/productos">Productos</a></li>
        <li><a href="/contacto">Contacto</a></li>
    </ul>
</nav>
```

### Pasos de un proceso
```html
<ol>
    <li>Registrarse</li>
    <li>Confirmar email</li>
    <li>Completar perfil</li>
</ol>
```

## 📌 Buenas prácticas
- Usar `<nav>` para menús de navegación
- Anidar `<ul>` dentro de `<li>` para submenús
- Listas ordenadas para secuencias importantes

[[html-tablas]]