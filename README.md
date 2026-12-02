# Sistema de Gestión de Grupos de Estudio

Aplicación web desarrollada en Java (Servlets y JSP) bajo el patrón MVC para la creación, búsqueda, matching automático y coordinación de grupos de estudio universitarios, con enfoque en accesibilidad.

## Funcionalidades Principales

* **Registro y Perfil de Usuario:** Alta de estudiantes con preferencias de estudio y accesibilidad (espacio físico accesible, material en formato digital y preferencia de comunicación: escrita, voz o mixta).
* **Creación de Grupos:** Configuración de grupos por materia, horarios, modalidad (presencial, virtual o híbrida), cupo máximo, objetivo y disponibilidad de espacio accesible.
* **Búsqueda y Matching Automático:** Listado de grupos disponibles con evaluación automática de compatibilidad al solicitar ingreso (verifica cupos disponibles y criterios de accesibilidad física).
* **Chat Grupal:** Espacio de mensajería interna para los miembros de cada grupo.
* **Reuniones y Asistencia:** Programación de encuentros de estudio y registro de asistencia de los integrantes.

## Tecnologías Utilizadas

* **Backend:** Java (Servlets, JSP)
* **Arquitectura:** MVC (`model`, `dao`, `service`, `controller`)
* **Base de Datos:** MySQL
* **Frontend:** HTML5, CSS3, JSP
