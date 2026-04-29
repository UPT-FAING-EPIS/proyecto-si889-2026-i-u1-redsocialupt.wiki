# Red Social UPT

## Descripción general

Red Social UPT es una plataforma social universitaria desarrollada para la comunidad de la Universidad Privada de Tacna. Permite a los usuarios autenticarse con su cuenta institucional `@virtual.upt.pe`, interactuar mediante publicaciones, comentarios, amistades y chat privado, y acceder a un entorno digital pensado para el contexto universitario.

## Objetivo del producto

El objetivo del sistema es ofrecer un espacio digital propio para la comunidad UPT, donde los usuarios puedan comunicarse, compartir contenido y relacionarse de forma segura dentro de una plataforma institucional.

## Alcance general

El sistema permite:

- inicio de sesión con Google OAuth
- onboarding académico
- gestión de perfil
- publicaciones con control de visibilidad
- comentarios y likes
- gestión de amistades
- chat privado entre amigos
- panel de administración y moderación

## Módulos principales

### Autenticación y perfil
Permite el inicio de sesión institucional, la generación de JWT, la edición de perfil y la gestión de roles de usuario.

### Publicaciones
Permite crear publicaciones con texto e imágenes, definir visibilidad, comentar y reaccionar con likes.

### Social
Permite enviar, aceptar y rechazar solicitudes de amistad, además de consultar el directorio de usuarios.

### Chat
Permite intercambiar mensajes privados entre amigos, incluyendo texto e imágenes.

### Administración
Permite gestionar usuarios, bloquear o desbloquear cuentas, cambiar roles y moderar publicaciones y comentarios.

## Tecnologías principales

- Frontend: HTML, CSS y JavaScript
- Backend: PHP con Lumen
- Base de datos: MySQL
- Arquitectura: microservicios
- Contenedores: Docker y Docker Compose
- Calidad: SonarCloud
- Seguridad: Snyk
- CI: GitHub Actions
