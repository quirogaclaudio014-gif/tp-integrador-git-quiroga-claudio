# Entrega - Trabajo Práctico Integrador

## Datos del participante
- **Nombre:** Claudio Quiroga
- **Curso:** Introducción a Git y GitHub para la Gestión de Proyectos Digitales
- **Fecha de entrega:** 10/12/2026

## Enlace al repositorio
https://github.com/quirogaclaudio014-gif/tp-integrador-git-quiroga-claudio

## Enlace al issue
https://github.com/quirogaclaudio014-gif/tp-integrador-git-quiroga-claudio/issues/1

## Enlace al pull request
https://github.com/quirogaclaudio014-gif/tp-integrador-git-quiroga-claudio/pull/2

---

## Comandos utilizados

### 1. Configuración
```
git config --global user.name "Claudio Quiroga"
git config --global user.email "quirogaclaudio014@gmail.com"
git config --global --list
```

### 2. Terminal (PowerShell en Windows)
```
pwd
cd ~
mkdir tp-integrador-git-quiroga-claudio
cd tp-integrador-git-quiroga-claudio
ls
clear
```

### 3. Inicialización
```
git init
git status
```

### 4. Registro de cambios
```
git add README.md
git commit -m "Agrega README inicial con título y descripción"
git log
git log --oneline
```

### 5. Área de preparación y reset
```
git add README.md ENTREGA.md
git status
git reset ENTREGA.md
git status
git commit -m "Agrega README inicial con título y descripción"
```
**Para qué sirve `git reset`:** saca un archivo del área de preparación (staging) sin borrar sus cambios. Lo usé porque había agregado README.md y ENTREGA.md juntos y quería registrarlos en commits separados.

### 6. GitHub
```
git branch -M main
git remote add origin https://github.com/quirogaclaudio014-gif/tp-integrador-git-quiroga-claudio.git
git remote -v
git push -u origin main
```
Git creó la rama inicial con el nombre `master`, y la renombré a `main` con `git branch -M main`.

### 7. Clonación
```
cd ~
mkdir prueba-clon
cd prueba-clon
git clone https://github.com/quirogaclaudio014-gif/tp-integrador-git-quiroga-claudio.git
cd tp-integrador-git-quiroga-claudio
git status
```

### 8. Ramas
```
git branch
git switch -c mejora-readme
git switch main
```
`git switch -c mejora-readme` crea la rama y cambia a ella. Con el comando anterior sería `git checkout -b mejora-readme`. Para volver a main, `git switch main` equivale a `git checkout main`. Usé `switch` porque es el comando más nuevo y específico para cambiar de rama.

### 9. Merge
```
git switch main
git merge mejora-readme
git log --oneline
git push origin main
git push origin mejora-readme
```

### 10. Pull request y pull
```
git switch -c agregar-glosario
git push origin agregar-glosario
git switch main
git pull
```
**Para qué sirve `git pull`:** trae los cambios del repositorio remoto y los integra a la rama local. Lo usé porque el pull request #2 se fusionó en GitHub y mi `main` local había quedado atrás.

---

## Descripción del proceso
1. Configuré Git con mi nombre y correo, y creé la carpeta del proyecto desde PowerShell.
2. Inicié el repositorio y registré los apuntes en commits separados: herramientas, seguridad, circuitos, README y ENTREGA.
3. Creé el repositorio público en GitHub, lo conecté con `origin` y subí los commits. Lo cloné en otra carpeta para comprobar que funcionaba.
4. Creé el **issue #1** para completar el README. Trabajé la tarea en la rama `mejora-readme` con dos commits y la integré a `main` con `git merge` en mi computadora. El mensaje `Closes #1` cerró el issue automáticamente.
5. Creé la rama `agregar-glosario` con dos commits, la subí y abrí el **pull request #2**. Lo revisé y lo fusioné en GitHub.
6. Traje el resultado del merge a mi computadora con `git pull`.

## Problemas encontrados
- **Nombre de carpeta:** la creé con el nombre de ejemplo y tuve que renombrarla con mi apellido.
- **README sin commit:** con `git status` detecté que README.md había quedado sin registrar y lo agregué después.
- **Archivo en la carpeta equivocada:** Notepad++ guardó ENTREGA.md dentro de `docs/`. Lo moví con `Move-Item` y borré una copia que el editor volvió a crear con la pestaña abierta.
- **Remoto repetido:** apareció `remote origin already exists`. Lo verifiqué con `git remote -v` y la URL era correcta.
- **Visor de `git log`:** quedé dentro del visor y aprendí a salir con `q`.
- **Caracteres raros:** `cat` en PowerShell mostraba mal las tildes. Comprobé con `Get-Content -Encoding UTF8` que el archivo estaba bien; en GitHub se ve correctamente.
- **Sesión de GitHub:** no podía crear el pull request porque no había iniciado sesión.

## Reflexión final
Git me permitió trabajar con un historial ordenado, donde cada cambio queda registrado con un mensaje que explica qué se hizo. Lo más útil fue ver cómo las ramas separan las tareas: pude modificar el README sin afectar `main` hasta que la tarea estuvo lista. También entendí la diferencia entre integrar cambios con `git merge` en mi computadora y hacerlo con un pull request en GitHub, que agrega una instancia de revisión. Los errores que tuve me enseñaron a usar `git status` antes de cada paso.