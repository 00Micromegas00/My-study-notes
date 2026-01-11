# HTML - Div vs Span: Diferencia Práctica
**Tags:** #html #basico #layout #fundamental

## 🎯 Regla RÁPIDA (2 segundos)
- **¿Contenedor/Sección?** → `<div>`
- **¿Parte de texto?** → `<span>`

## 📦 DIV: Elemento de BLOQUE

### ¿Qué hace?
```html
<!-- DIV crea NUEVA línea -->
Antes<div>CONTENIDO</div>Después

/* RESULTADO VISUAL:
   Antes
   CONTENIDO
   Después
   (3 líneas separadas)
*/
```

### Cuándo usar DIV - Ejemplos REALES:
```html
<!-- 1. Contenedor principal de página -->
<div class="container">
  <header>...</header>
  <main>...</main>
  <footer>...</footer>
</div>

<!-- 2. Tarjeta de producto -->
<div class="product-card">
  <img src="producto.jpg" alt="Producto">
  <h3>Nombre Producto</h3>
  <p>Descripción...</p>
  <button>Comprar</button>
</div>

<!-- 3. Grupo de elementos -->
<div class="button-group">
  <button>Aceptar</button>
  <button>Cancelar</button>
  <button>Ayuda</button>
</div>

<!-- 4. Sección con fondo especial -->
<div class="hero-section">
  <h1>Bienvenido</h1>
  <p>Texto destacado...</p>
</div>
```

### Características DIV:
- ✅ **Ocupa todo el ancho disponible**
- ✅ **Empieza en nueva línea** (como un párrafo nuevo)
- ✅ **Puede contener múltiples elementos**
- ✅ **Altura definida por su contenido**
- ✅ **Perfecto para: layouts, grids, contenedores**

---

## 🔤 SPAN: Elemento EN LÍNEA

### ¿Qué hace?
```html
<!-- SPAN queda EN LA MISMA línea -->
Antes<span>CONTENIDO</span>Después

/* RESULTADO VISUAL:
   AntesCONTENIDODespués
   (1 línea continua)
*/
```

### Cuándo usar SPAN - Ejemplos REALES:
```html
<!-- 1. Resaltar parte de un texto -->
<p>Precio: <span class="oferta">$29</span> <span class="tachado">$49</span></p>

<!-- 2. Icono dentro de texto -->
<p>
  <span aria-hidden="true">📧</span>
  <span>contacto@empresa.com</span>
</p>

<!-- 3. Badge/etiqueta en título -->
<h2>Producto <span class="badge">NUEVO</span></h2>

<!-- 4. Cambiar estilo de palabras específicas -->
<p>Este <span class="keyword">término</span> es importante.</p>

<!-- 5. Estrellas de valoración -->
<p>Valoración: <span class="stars">⭐⭐⭐⭐⭐</span> (5/5)</p>

<!-- 6. Para JavaScript (manipular texto) -->
<p id="contador">Tienes <span id="numero">0</span> mensajes.</p>
```

### Características SPAN:
- ✅ **Solo ocupa el espacio de su contenido**
- ✅ **Fluye con el texto** (no rompe línea)
- ✅ **Ideal para partes de texto**
- ✅ **Perfecto para: iconos, badges, estilos específicos**

---

## ⚠️ ERRORES COMUNES (y cómo solucionarlos)

### Error 1: Div dentro de párrafo
```html
<!-- ❌ MAL - ¡ROMPE EL PÁRRAFO! -->
<p>Texto importante <div class="destacado">ALERTA</div> continúa aquí.</p>

/* RESULTADO:
   "Texto importante "
   "ALERTA" 
   " continúa aquí."
   (¡Tres líneas separadas!)
*/

<!-- ✅ BIEN - Usa span -->
<p>Texto importante <span class="destacado">ALERTA</span> continúa aquí.</p>

/* RESULTADO:
   "Texto importante ALERTA continúa aquí."
   (1 línea perfecta)
*/
```

### Error 2: Span para contenedores
```html
<!-- ❌ MAL - Span no puede contener elementos de bloque -->
<span class="contenedor">
  <h3>Título</h3>  <!-- ¡INVÁLIDO! -->
  <p>Párrafo</p>
</span>

<!-- ✅ BIEN - Usa div -->
<div class="contenedor">
  <h3>Título</h3>
  <p>Párrafo</p>
</div>
```

### Error 3: Olvidar que div es bloque
```html
<!-- ❌ ESPERABA: "Producto1 Producto2" (en línea) -->
<div class="producto">Producto1</div>
<div class="producto">Producto2</div>

/* RESULTADO REAL:
   "Producto1"
   "Producto2"
   (en líneas separadas)
*/

<!-- ✅ SOLUCIÓN: CSS display: inline-block -->
<div class="producto" style="display: inline-block;">Producto1</div>
<div class="producto" style="display: inline-block;">Producto2</div>
```

---

## 🎨 CSS Básico para cada uno

### Para DIV (contenedores):
```css
.container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;  /* centrar */
  padding: 20px;
  background: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 8px;
}
```

### Para SPAN (texto):
```css
.oferta {
  color: #e53935;
  font-weight: bold;
  background: #ffebee;
  padding: 2px 6px;
  border-radius: 4px;
}

.badge {
  background: #4caf50;
  color: white;
  font-size: 0.8em;
  padding: 2px 8px;
  border-radius: 12px;
  margin-left: 8px;
}

.stars {
  color: #ffd700;
  font-size: 1.2em;
}
```

---

## 🔍 ¿Cómo decidir rápidamente?

### Pregúntate:
1. **¿Estoy agrupando VARIOS elementos?** → DIV
2. **¿Es solo PARTE de un texto/párrafo?** → SPAN
3. **¿Quiero que esté en línea con texto?** → SPAN
4. **¿Necesito un contenedor para CSS Grid/Flexbox?** → DIV

### Diagrama mental:
```
¿Es CONTENEDOR? (varios elementos juntos)
    ├── Sí → DIV
    └── No → ¿Es parte de TEXTO?
              ├── Sí → SPAN
              └── No → ¿Elemento semántico? (section, article, nav...)
```

---

## 📚 Ejemplo COMPLETO de uso correcto:
```html
<!-- Página web real -->
<div class="page-container">
  
  <header>
    <h1>Tienda <span class="online">Online</span></h1>
    <nav>...</nav>
  </header>
  
  <main>
    <div class="products-grid">
      
      <!-- Producto 1 -->
      <div class="product-card">
        <h3>Zapatillas <span class="badge">NUEVO</span></h3>
        <p>Precio: <span class="price">$89</span> <span class="old-price">$120</span></p>
        <p>Valoración: <span class="stars">⭐⭐⭐⭐☆</span> <span class="rating">4.2/5</span></p>
        <button>
          <span aria-hidden="true">🛒</span>
          <span>Añadir al carrito</span>
        </button>
      </div>
      
      <!-- Producto 2 -->
      <div class="product-card">...</div>
      
    </div>
  </main>
  
  <footer>
    <p>Contacto: <span class="email">tienda@example.com</span></p>
  </footer>
  
</div>
```

---

## 🎯 Reglas de oro para recordar:
1. **DIV = BLOQUE** = nueva línea = contenedor
2. **SPAN = EN LÍNEA** = fluye con texto = parte de texto
3. **NUNCA pongas DIV dentro de texto** (rompe el flujo)
4. **NUNCA uses SPAN como contenedor** (no es válido)
5. **Primero piensa en elementos semánticos**, luego div/span

---

## ❓ Pregunta frecuente:
**"¿Por qué no usar siempre DIV ya que puede hacer ambas cosas?"**
```html
<!-- ❌ TÉCNICAMENTE funciona, pero... -->
<p>Texto <div style="display: inline;">resaltado</div> aquí</p>

/* PROBLEMAS:
   1. HTML inválido (div dentro de p)
   2. Código confuso
   3. Accesibilidad afectada
   4. Mantenimiento difícil
*/

<!-- ✅ MEJOR: Usa la herramienta correcta -->
<p>Texto <span class="resaltado">resaltado</span> aquí</p>
```

---

## 🔗 Relacionado:
- [[html-elementos-semanticos]] (alternativas a div)
- [[css-display-property]] (block, inline, inline-block)
- [[html-accesibilidad]] (importancia semántica)

---

**Fecha creación:** {{date:YYYY-MM-DD}}  
**Última revisión:** {{date:YYYY-MM-DD}}  
**Nivel:** Básico/Fundamental  
**Importancia:** ⭐⭐⭐⭐⭐ (Crítico)