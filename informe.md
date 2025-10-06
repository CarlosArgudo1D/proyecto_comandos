# Práctica No. 1 — Comandos de Linux

---

## 1. Título
**Creación y manipulación de archivos y directorios en Linux usando Git Bash**

---

## 2. Tiempo de duración
Aproximadamente **90 minutos**, incluyendo la ejecución de comandos, creación de archivos, verificación y elaboración del informe.

---

## 3. Fundamentos

En los sistemas operativos basados en UNIX, como Linux, todo se organiza en forma de **directorios (carpetas)** y **archivos**. La interacción con el sistema se realiza mediante una **terminal**, que permite ejecutar comandos para crear, mover, copiar, eliminar o visualizar archivos.  
En esta práctica, utilizamos **Git Bash**, un emulador de terminal de Linux para Windows, que nos permite ejecutar los mismos comandos que usaríamos en un entorno Linux real.

Los comandos básicos aprendidos incluyen:

- `mkdir`: Crea directorios (carpetas).  
- `cd`: Cambia de directorio actual.  
- `ls`: Lista archivos y carpetas dentro de un directorio.  
- `echo` y `cat`: Crean, muestran y concatenan contenido en archivos de texto.  
- `cp` y `mv`: Copian y mueven archivos.  
- `rm` y `rmdir`: Eliminan archivos o carpetas vacías.  
- `history`: Muestra los comandos ejecutados recientemente.  

El objetivo principal fue **aprender a manipular archivos y carpetas desde la terminal** en lugar de hacerlo gráficamente, desarrollando habilidades de administración básica de sistemas.

---

## 4. Conocimientos previos

Para realizar esta práctica el estudiante debe conocer:

- Comandos básicos de Linux (mkdir, cd, ls, cp, mv, rm, echo, cat, history).  
- Estructura de rutas en Linux (`~`, `..`, `/`).  
- Manejo básico de una terminal o consola de comandos.  
- Uso de editores de texto en terminal (nano o vim).  

---

## 5. Objetivos a alcanzar

- Crear una estructura de carpetas utilizando comandos de Linux.  
- Manipular archivos de texto desde la terminal (crear, copiar, mover y eliminar).  
- Aplicar redirecciones y concatenaciones de texto en archivos.  
- Generar un archivo de historial con los comandos ejecutados durante la práctica.  

---

## 6. Equipo necesario

- Computador con sistema operativo **Windows 10/11**.  
- **Git Bash** instalado.  
- **Conexión a internet** (para subir el informe a GitHub).  
- **Cuenta en GitHub**.  
- Editor de texto (Nano, Vim o Visual Studio Code).  

---

## 7. Material de apoyo

- Documentación oficial de Git: [https://git-scm.com/doc]
- Manual de comandos de Linux: [https://www.freecodecamp.org/espanol/news/comandos-de-linux]
- Guía de la asignatura de **Tendencias Tecnológicas**. 

---

## 8. Procedimiento

**Paso 1.** Crear la carpeta principal del proyecto:
```bash
mkdir proyecto_comandos
cd proyecto_comandos

![Figura 1. Creacion de carpeta](scripts/creacion1.png)

**Paso 2.** Crear las subcarpetas requeridas:

mkdir documentos imagenes scripts

![Figura 2. Creacion de carpetas](scripts/creacion2.png)

**Paso 3.** Crear un archivo de texto y escribir tres líneas con el editor nano:

cd documentos
nano notas.txt
Contenido (escribir dentro de nano):
PRIMERA LINEA
SEGUNDA LINEA
TERCERA LINEA

![Figura 3. Creacion de lineas en nano](scripts/nano.png)


**Paso 4.** Copiar y mover el archivo:

cp notas.txt ../scripts/backup_notas.txt
mv ../scripts/backup_notas.txt ../imagenes/

![Figura 4. Copiar archivos](scripts/copiar.png)

![Figura 5. Mover archivos](scripts/mover.png)



**Paso 5.** Redirección y concatenación:

touch resumen.txt
cat notas.txt > resumen.txt
echo "Línea adicional al resumen sin sobrescribir." >> resumen.txt

![Figura 6. Redireccion](scripts/cat.png)

**Paso 6.** Eliminación de archivos y carpetas:

rm ../imagenes/backup_notas.txt
rmdir ../imagenes

![Figura 7. Eliminacion de archivos](scripts/rm.png)

![Figura 8. Eliminacion de carpetas](scripts/rmdir.png)

**Paso 7.** Guardar historial de comandos:

cd ..
history > tarea-s1-carlos_argudo.txt

![Figura 9. Estructura de carpetas](scripts/history.png)

Estructura final del proyecto

proyecto_comandos/
├── documentos/
│   ├── notas.txt
│   └── resumen.txt
├── scripts/
├── tarea-s1-carlos_argudo.txt
└── informe.md

## 9. Resultados esperados
Al finalizar esta práctica, se espera que se hayan cumplido todas las indicaciones de la tarea, y que el estudiante haya adquirido experiencia y familiaridad con la interfaz de Git Bash, así como con los comandos necesarios para manipular directorios y archivos.
El resultado final incluye los archivos notas.txt, resumen.txt, informe.md, el archivo de historial (tarea-s1-carlos_argudo.txt), y el audio con la reflexión personal.

## 10. Bibliografía
•	Carrillo, J. (2020, 28 de noviembre). El manual de comandos de Linux. FreeCodeCamp. https://www.freecodecamp.org/espanol/news/comandos-de-linux/
•	Git. (s.f.). Git documentation. https://git-scm.com/docs

## 11. Evidenvias

Se adjunta una carpeta llamada "capturas" con la evidencia de toda la practica realizada.