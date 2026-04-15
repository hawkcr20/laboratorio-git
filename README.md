# Laboratorio 2 - Git y Proyecto Web

## Descripción
En este laboratorio se creó un proyecto web utilizando HTML y CSS, aplicando control de versiones con Git y gestión de repositorio en GitHub.

## Estructura del proyecto
- index.html
- styles.css
- login.html

## Comandos utilizados

### Inicialización del repositorio
git init

### Ver estado del repositorio
git status

### Agregar archivos al staging
git add .

### Realizar commit
git commit -m "Primer commit"

### Ver historial de commits
git log --oneline

### Crear y cambiar a rama desarrollo
git checkout -b desarrollo

### Crear y cambiar a rama login
git checkout -b login

### Cambiar entre ramas
git checkout main
git checkout desarrollo
git checkout login

### Fusionar ramas
git checkout main
git merge desarrollo

### Ver diferencias en archivos
git diff
git diff styles.css
git diff --staged

### Subir cambios al repositorio remoto
git push -u origin main

### Subir una rama específica
git push -u origin login

### Crear Pull Request
- Ir al repositorio en GitHub
- Seleccionar "Pull requests"
- Crear nuevo Pull Request
- Comparar rama login con main
- Confirmar cambios


## Autor
Estudiante de Informática Empresarial
