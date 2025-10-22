#  Informe Técnico: Curso "Aprende Docker ahora!" - HolaMundo

##  Objetivo del informe
Documentar los conceptos aprendidos en el curso de Docker impartido por HolaMundo, reflexionar sobre su aplicabilidad práctica, y presentar un ejemplo funcional usando contenedores, imágenes y `docker-compose`.

---

##  Resumen por video

### 1. Introducción a Docker
- Explicación de qué es Docker y por qué es útil.
- Diferencias entre contenedores y máquinas virtuales.
- Casos de uso comunes: desarrollo, despliegue, microservicios.

### 2. Instalación y primeros comandos
- Instalación de Docker en Windows, macOS y Linux.
- Comandos básicos: `docker run`, `docker ps`, `docker stop`, `docker rm`.

### 3. Imágenes y contenedores
- Qué es una imagen Docker.
- Cómo crear contenedores a partir de imágenes.
- Uso de imágenes oficiales desde Docker Hub.

### 4. Dockerfile
- Creación de imágenes personalizadas usando `Dockerfile`.
- Instrucciones clave: `FROM`, `COPY`, `RUN`, `CMD`.

### 5. Volúmenes y persistencia
- Cómo mantener datos fuera del contenedor.
- Uso de `docker volume` y montaje de carpetas locales.

### 6. Redes en Docker
- Comunicación entre contenedores.
- Redes bridge, host y overlay.

### 7. Docker Compose
- Definición de múltiples servicios en un solo archivo `docker-compose.yml`.
- Comandos: `docker-compose up`, `down`, `build`.

---

##  Reflexiones personales

###  Ventajas
- **Portabilidad total**: el mismo contenedor funciona en cualquier sistema.
- **Aislamiento de entornos**: ideal para evitar conflictos entre dependencias.
- **Escalabilidad**: fácil de replicar servicios en producción.

###  Desafíos
- **Curva de aprendizaje inicial**: requiere entender varios conceptos nuevos.
- **Gestión de múltiples contenedores**: sin `docker-compose`, puede volverse complejo.

###  Aplicación práctica
Docker es especialmente útil en proyectos backend con múltiples servicios (API, base de datos, frontend). Planeo usarlo para encapsular APIs con FastAPI, bases de datos PostgreSQL, y dashboards con Streamlit.

---

##  Ejemplo práctico: API con FastAPI + Docker

### Estructura del proyecto
