# Práctica 03 - GIT e Integración Continua

## Introducción
En este documento se detalla el proceso llevado a cabo para realizar la práctica 3 de la asignatura GPS. 

El objetivo principal de esta práctica es establecer un proceso continuo en la plataforma GIT que permita almacenar el trabajo de forma estable en la nube. Esto facilita que todos los miembros del equipo puedan continuar trabajando desde la última modificación realizada. Las subidas al repositorio se realizarán de forma organizada, empleando distintos repositorios creados previamente (uno por cada componente de la aplicación) con nombres representativos.

Cabe mencionar que debido a que en la asignatura de ASEE se inició la implementación antes del comienzo de esta práctica, los commits correspondientes siguiendo el flujo de trabajo GIT Flow se realizaron al terminar la implementación de los distintos componentes.

---

## Creación de Tareas de las Historias de Usuario
Como primer paso, se definieron las tareas correspondientes a las historias de usuario creadas en la práctica anterior. Estas tareas están diseñadas para respetar la planificación establecida en **ProjectLibre**, asegurando un balance adecuado en la carga de trabajo entre los miembros del equipo.

### Clasificación de tareas
Las tareas se han dividido en dos categorías según la implementación de la aplicación de ASEE:
1. **Back-End**: Desarrollo y funcionalidades del lado del servidor.
2. **Front-End**: Desarrollo de la interfaz de usuario.

En casos donde una historia de usuario contiene más de dos tareas, estas se asignan orientadas al **Back-End** o al **Front-End**, según corresponda.

**Ejemplo de trabajo realizado:** *(pendiente incluir ejemplo específico).*

---

## IDE Utilizado para la Integración Continua
Para garantizar una integración eficiente con GIT y facilitar la implementación de la asignatura de ASEE, se utiliza el entorno de desarrollo integrado **Visual Studio Code (VS Code)**.

### Características principales:
1. **Implementación de la plataforma ASEE**: Una aplicación al estilo Netflix, estructurada en componentes independientes. Cada componente está asociado a tareas específicas previamente asignadas.
2. **Gestión de tareas con JIRA**: VS Code permite integrar JIRA directamente en el IDE mediante una extensión específica, lo que facilita la visualización y gestión de tareas.

#### Integración JIRA en VS Code:
La extensión JIRA en VS Code presenta una interfaz que muestra todas las tareas asignadas, proporcionando un flujo de trabajo constante y organizado. Esto permite al equipo:
- Realizar subidas al repositorio correspondiente según la tarea.
- Gestionar el trabajo de forma separada para cada componente del proyecto.

### Estructura de repositorios:
Dado que el proyecto se divide en tres componentes principales, el equipo ha decidido crear un repositorio por cada componente. De esta forma, se garantiza que el trabajo esté claramente delimitado y accesible para todos los integrantes.

En el proyecto se han definido los siguientes componentes, cada uno representado por un repositorio en GitHub:

1. **proyecto24-gb03-cliente**: Este repositorio se encarga de gestionar los aspectos relacionados con la parte cliente de la aplicación, incluyendo interfaces y comunicación con el back-end.

2. **proyecto24-gb03-Contenido**: Aquí se maneja todo lo relacionado con la gestión y visualización de contenido en la plataforma, como listas, detalles de elementos, y secciones de la aplicación.

3. **proyecto24-gb03-InteraccionYPersonalizacion**: Este repositorio está dedicado a las funcionalidades que permiten a los usuarios interactuar con la plataforma y personalizar su experiencia, como recomendaciones y configuraciones personalizadas.

4. **proyecto24-gb03-UsuariosYSuscripciones**: Este componente gestiona las funcionalidades relacionadas con los usuarios, como registro, inicio de sesión, y la gestión de suscripciones dentro de la plataforma.

Esta división permite que el equipo trabaje de manera modular, asignando tareas específicas a cada repositorio. Además, la separación asegura una mayor claridad en la gestión del código y facilita la integración continua.

---

## Flujo de Trabajo

Para realizar los commits, hemos seguido el flujo de trabajo de Gitflow, comenzando con la creación de una rama principal llamada Develop, de la cual parten las ramas correspondientes a cada historia de usuario. Estas ramas se han generado a partir de Develop al inicio de cada sprint. En nuestro caso, al trabajar con un sprint por componente, todas las ramas de cada repositorio fueron creadas simultáneamente al comienzo del sprint.

Este enfoque nos ha planteado un desafío en las tareas que dependían de otras, ya que fue necesario incorporar manualmente los cambios de la rama Develop a la rama de la tarea antes de iniciar su desarrollo. Esto impidió que pudiéramos traer nuevamente los cambios actualizados de Develop al final del desarrollo para verificar la compatibilidad y el correcto funcionamiento del código.

En contraste, para las ramas que no dependían directamente de otras tareas, se realizó un merge de la rama Develop antes de finalizar la implementación de cada tarea. Esto permitió comprobar que la integración funcionara correctamente antes de completar el desarrollo y preparar la tarea para su integración final.

Respecto a los commits, se ha realizado un commit por subtarea asignada a cada tarea, resultando esto en un commit por subtarea en cada rama del repositorio. Aparte de estos commits de substareas también se han realizado commits al hacer merge entre las distintas ramas, utilizando la opción non-fast-forward para que estos cambios se vean reflejados. Debido a que nuestro IDE utilizado no proporcionaba la opción de mensaje personalizado en los commits al hacer merge, no hemos podido poner mensajes más adecuados a estos commits.

## Mapa de Commits Realizado en GitHub *(pendiente por realizar)*

### Mapa de proyecto24-gb03-UsuariosYSuscripciones

![Árbol de versiones](https://drive.google.com/uc?id=1lLQdNQ1tEjIRcZAiimJxE2rKHGzA7j8H)


### Mapa de proyecto24-gb03-Contenido

![Árbol de versiones](https://drive.google.com/uc?id=1K80x1waG-HBoXx_By7WmmDzMS2dgTtQD)


### Mapa de proyecto24-gb03-InteraccionYPersonalizacion

![Árbol de versiones](https://drive.google.com/uc?id=1ezukHQaysdPJWZPxpOlL2xCtA0kh5sXQ)

### Mapa de proyecto24-gb03-cliente

![Árbol de versiones](https://drive.google.com/uc?id=1s4g7GIVkHbsIrfmOEKzVd-oDMuPEqS_K)
![Árbol de versiones](https://drive.google.com/uc?id=1RV-Nnolf0ZShC4OloIGP6J3ldxQYI80c)
![Árbol de versiones](https://drive.google.com/uc?id=1TSdA6pOshkUrwi1C6KElqIgnEoRyllKM)

