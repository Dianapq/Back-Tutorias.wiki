## Integrantes

-David cortes
-Diana Pinzón
-Leidy Duarte
-Jhon Arias

# Plataforma Web de Tutorías Universitarias

## 1. Problema Planteado

Muchos estudiantes tienen dificultades en ciertas materias y no encuentran fácilmente compañeros que los puedan ayudar. Además, la coordinación de horarios para tutorías informales suele ser desorganizada.

**Solución propuesta:**  
Desarrollar una plataforma web donde los estudiantes puedan ofrecer tutorías en materias específicas, y otros estudiantes puedan agendar sesiones según disponibilidad.

---

## 2. Objetivos y Restricciones de Negocio

### Objetivos

- Facilitar el contacto entre tutores y estudiantes.
- Permitir el agendamiento de tutorías con base en disponibilidad horaria.
- Promover el aprendizaje colaborativo dentro de la comunidad estudiantil.

### Restricciones de Negocio

- El uso debe ser gratuito.
- Los datos deben almacenarse de forma segura.
- La aplicación debe ser accesible desde dispositivos móviles y PC.

---

## 3. Restricción Tecnológica

- Lenguaje obligatorio: JavaScript (frontend y backend).

---

## 4. Historias de Usuario

1. **Registro de Tutor**
   - Como tutor, quiero registrar mis datos para que los estudiantes puedan contactarme.
   - Como tutor, quiero indicar las materias que domino para aparecer en los resultados de búsqueda.

2. **Gestión de Disponibilidad**
   - Como tutor, quiero configurar mis horarios disponibles para evitar conflictos de agenda.

3. **Gestión de Solicitudes**
   - Como tutor, quiero aceptar o rechazar solicitudes de tutoría según mi disponibilidad.

4. **Búsqueda de Tutores**
   - Como estudiante, quiero buscar tutores por nombre de materia.

5. **Agendamiento de Tutorías**
   - Como estudiante, quiero agendar sesiones en horarios disponibles del tutor.

---

## 5. Requerimientos

### Requerimientos Funcionales (RF)

- El sistema debe permitir el registro de usuarios como tutores, estudiantes o ambos.
- Los tutores deben poder crear un perfil indicando materias que dominan y su disponibilidad.
- Los estudiantes deben poder buscar tutores por materia y horarios disponibles.
- Los estudiantes deben poder agendar sesiones de tutoría.
- El sistema debe mostrar un panel de sesiones (activas, pasadas, canceladas).
- El acceso a funcionalidades debe estar restringido por el rol del usuario.

### Requerimientos No Funcionales (RNF)

- El sistema debe ser accesible desde navegadores web modernos.
- La interfaz debe ser responsiva (móviles, tablets y PCs).
- La disponibilidad debe ser alta.
- El tiempo de respuesta debe ser menor a 3 segundos.
- El sistema debe cumplir con normativas de protección de datos personales.

---

## 6. Atributos de Calidad (ASRs)

| Atributo     | Descripción                                                  |
|--------------|--------------------------------------------------------------|
| Usabilidad   | Interfaz clara, intuitiva y fácil de usar                    |
| Escalabilidad| Capacidad para crecer si aumenta el número de usuarios       |
| Disponibilidad| Accesible desde cualquier navegador web                     |
| Seguridad    | Autenticación básica (correo/contraseña), cifrado de datos   |
| Rendimiento  | Búsqueda y carga de sesiones con respuesta rápida           |

---

## 7. Arquitectura de Software

### Modelo Cliente-Servidor

- **Frontend:** HTML, CSS, JavaScript (React)
- **Backend:** Node.js + Express
- **Base de Datos:** MongoDB (Mongoose)

### Componentes Clave

- Registro/Login de usuarios
- Perfil de tutor
- Búsqueda de tutores
- Agendamiento de sesiones
- Panel de gestión de sesiones para tutores

---

## 8. Producto Mínimo Viable (MVP)

- Registro de usuarios (tutores y estudiantes)
- Lista filtrable de tutores por materia
- Sistema de agendamiento con disponibilidad
- Panel de sesiones del tutor
- Interfaz responsiva y funcional desde dispositivos móviles

---

## 9. Tecnologías y Herramientas

| Categoría           | Herramientas                         |
|---------------------|--------------------------------------|
| Frontend            | HTML, CSS, JavaScript (React)        |
| Backend             | Node.js, Express.js                  |
| Base de Datos       | MongoDB (con Mongoose)               |
| Control de Versiones| Git + GitHub                         |
| Despliegue Frontend | Vercel                               |
| Despliegue Backend  | Render o Railway                     |
