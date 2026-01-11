# Git - Comandos Esenciales PRÁCTICOS
**Tags:** #git #github #control-versiones #basico

## 🚀 Configuración INICIAL (solo una vez)
```bash
# Tu nombre y email (para saber quién hizo cambios)
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"

# Verificar configuración
git config --list
```

## 📦 Crear repositorio NUEVO
```bash
# 1. Crear carpeta y entrar
mkdir mis-notas
cd mis-notas

# 2. Inicializar Git
git init

# 3. Crear primer archivo (ej: README.md)
echo "# Mis Notas" > README.md

# 4. Primer commit
git add README.md
git commit -m "Primer commit: estructura inicial"
```

## 🔗 Conectar con GitHub
```bash
# 1. Crear repo en GitHub.com (sin README, sin .gitignore)
# 2. Copiar URL (https://github.com/tuusuario/mis-notas.git)

# 3. Conectar repo local con GitHub
git remote add origin https://github.com/tuusuario/mis-notas.git

# 4. Verificar conexión
git remote -v
```

## 💾 FLUJO DIARIO de trabajo
### Escenario: Ya tienes repo, trabajas normalmente

```bash
# PASO 1: Ver estado actual
git status

# PASO 2: Añadir archivos NUEVOS o MODIFICADOS
git add nombre-archivo.md           # Archivo específico
git add .                           # TODOS los archivos

# PASO 3: Guardar cambios (commit)
git commit -m "Añadí nota sobre HTML"

# PASO 4: Subir a GitHub
git push origin main

# PASO 5: Si hay errores, forzar (cuidado)
git push origin main --force
```

## 📥 Traer cambios de GitHub (si trabajas en otra PC)
```bash
# 1. Ir a la carpeta del proyecto
cd mis-notas

# 2. Traer cambios
git pull origin main

# 3. Si hay conflictos, solucionarlos y luego:
git add .
git commit -m "Resuelto conflicto"
git push origin main
```

## 🔍 Comandos de CONSULTA (sin modificar)
```bash
# Ver estado actual
git status

# Ver historial de commits
git log --oneline

# Ver diferencias con última versión
git diff

# Ver ramas
git branch

# Ver conexiones remotas
git remote -v
```

## 🛠️ Solucionar PROBLEMAS comunes

### "Olvidé añadir algo al último commit"
```bash
# 1. Añadir archivo olvidado
git add archivo-olvidado.md

# 2. Modificar último commit (NO hacer si ya subiste)
git commit --amend -m "Mensaje completo con lo olvidado"

# 3. Si ya habías subido, forzar push
git push origin main --force
```

### "Hice cambios pero quiero volver atrás"
```bash
# Descartar cambios en archivo específico
git checkout -- archivo.md

# Descartar TODOS los cambios no guardados
git checkout -- .
```

### "Commit con mensaje incorrecto"
```bash
# Cambiar mensaje del ÚLTIMO commit
git commit --amend -m "Nuevo mensaje correcto"
```

### "Subí archivos que NO deberían estar"
```bash
# 1. Crear archivo .gitignore en raíz
echo "node_modules/" >> .gitignore
echo ".env" >> .gitignore
echo "*.log" >> .gitignore

# 2. Eliminar del Git (pero mantener local)
git rm --cached archivo-secreto.txt

# 3. Hacer commit
git add .gitignore
git commit -m "Añadido .gitignore"
```

## 📁 .gitignore - Archivos que NO subir
Crear archivo `.gitignore` en la raíz:
```
# Sistema operativo
.DS_Store
Thumbs.db

# Editores
.vscode/
.idea/
*.swp

# Logs
*.log
npm-debug.log*

# Archivos temporales
*.tmp
*.temp

# Archivos de entorno
.env
.env.local

# Tus archivos personales
notas-personales.md
pruebas/
experimentos/
```

## 🎯 Comandos que NUNCA olvidar

### Para SUBIR cambios:
```bash
git add .
git commit -m "mensaje claro"
git push origin main
```

### Para BAJAR cambios:
```bash
git pull origin main
```

### Para VER qué pasa:
```bash
git status
git log --oneline
```

## 🔄 Flujo COMPLETO ejemplo:
```bash
# Día 1: Crear proyecto
mkdir proyecto-web
cd proyecto-web
git init
git add .
git commit -m "Inicio proyecto"
git remote add origin URL_GITHUB
git push origin main

# Día 2: Trabajar normal
# ... trabajas en archivos ...
git add .
git commit -m "Añadido HTML básico"
git push origin main

# Día 3: En otra PC
git pull origin main
# ... trabajas ...
git add .
git commit -m "Añadido CSS"
git push origin main
```

## ⚠️ ERRORES y SOLUCIONES

### "fatal: not a git repository"
```bash
# Estás en carpeta equivocada
cd ruta-correcta/
```

### "Updates were rejected"
```bash
# Alguien más subió cambios antes
git pull origin main
# Resolver conflictos si hay
git push origin main
```

### "Please tell me who you are"
```bash
# Configurar nombre/email
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

### Archivo demasiado grande
```bash
# Añadir al .gitignore
echo "video-grande.mp4" >> .gitignore
git rm --cached video-grande.mp4
git add .gitignore
git commit -m "Ignorar archivo grande"
```

## 📱 Comandos en ORDEN de USO

### Diario (90% del tiempo):
1. `git status` - Ver qué hay
2. `git add .` - Preparar todo  
3. `git commit -m "mensaje"` - Guardar
4. `git push origin main` - Subir

### Semanal:
1. `git pull origin main` - Actualizar
2. `git log --oneline` - Ver historial

### Mensual:
1. `git branch` - Ver ramas
2. `git remote -v` - Ver conexiones

## 🎮 Truco: Alias para más rápido
```bash
# Añadir al ~/.bashrc o ~/.zshrc
alias gs='git status'
alias ga='git add .'
alias gc='git commit -m'
alias gp='git push origin main'
alias gl='git log --oneline'
```

## 📚 Resumen ULTRA simple:
```
1. git add .               → Prepara cambios
2. git commit -m "texto"   → Guarda local
3. git push origin main    → Sube a GitHub
4. git pull origin main    → Baja de GitHub
```

---

**Importante:** Estos comandos cubren el 95% de lo que necesitas. El otro 5% (ramas, merge, rebase) lo aprendes después.

[[github-configuracion]] → Siguiente