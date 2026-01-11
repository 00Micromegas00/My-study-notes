# HTML - Tablas
**Tags:** #html #basico

## 📊 Estructura básica
```html
<table>
    <tr>
        <th>Nombre</th>
        <th>Edad</th>
        <th>Ciudad</th>
    </tr>
    <tr>
        <td>Ana</td>
        <td>25</td>
        <td>Madrid</td>
    </tr>
    <tr>
        <td>Juan</td>
        <td>30</td>
        <td>Barcelona</td>
    </tr>
</table>
```

## 🏷️ Elementos de tabla
### Encabezados
```html
<!-- Encabezado simple -->
<th>Nombre</th>

<!-- Encabezado con ámbito -->
<th scope="col">Precio</th>  <!-- Para columnas -->
<th scope="row">Producto A</th>  <!-- Para filas -->
```

### Celdas
```html
<td>Contenido normal</td>
<td colspan="2">Ocupa 2 columnas</td>
<td rowspan="2">Ocupa 2 filas</td>
```

## 🎯 Tabla semántica completa
```html
<table>
    <caption>Lista de productos</caption>
    <thead>
        <tr>
            <th scope="col">Producto</th>
            <th scope="col">Precio</th>
            <th scope="col">Stock</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Laptop</td>
            <td>$999</td>
            <td>15</td>
        </tr>
        <tr>
            <td>Mouse</td>
            <td>$25</td>
            <td>50</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td colspan="2">Total productos</td>
            <td>65</td>
        </tr>
    </tfoot>
</table>
```

## 📌 Accesibilidad en tablas
```html
<!-- Tabla accesible -->
<table aria-label="Inventario de productos">
    <thead>
        <tr>
            <th id="producto">Producto</th>
            <th id="precio">Precio</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td headers="producto">Laptop</td>
            <td headers="precio">$999</td>
        </tr>
    </tbody>
</table>
```

## ⚠️ Cuándo NO usar tablas
- **NO** para layout de página (usar CSS Grid/Flexbox)
- **SÍ** para datos tabulares (precios, horarios, comparativas)

## 🎨 Estilo básico CSS
```css
table {
    border-collapse: collapse;
    width: 100%;
}

th, td {
    border: 1px solid #ddd;
    padding: 8px;
    text-align: left;
}

th {
    background-color: #f2f2f2;
}

tr:nth-child(even) {
    background-color: #f9f9f9;
}
```

[[html-formularios]]