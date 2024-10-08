# Planificación Práctica 1

## Definición de la empresa de desarrollo software

![Portada Netflix](https://wallpapers.com/images/hd/netflix-laptop-on-table-qovo7t8cdblumn39.jpg)

La empresa de desarrollo está conformada por 4 estudiantes de las UEX matriculados en el grado de informática de software que se dedicaran en dicho proyecto a hacer la planificación y desarrollo de una aplicación que sigue los pasos de desarrollo de la famosa aplicación “Netflix”. Esta planificación se desarrolla en la asignatura de GPS durante todo el curso dividendo los tiempo de creación en distintos sprint que serán nombrados posteriormente y la implementación de este se desarrolla en la asignatura de ASEE de la misma forma que la anterior.  Dicha empresa está bajo acuerdo de un contrato donde se especifica el tiempo que se dedicará al proyecto o las medidas que se se tomarán en caso de que no se cumpla.

El equipo está compuesto por:
- Alejandro Bofill
- Alvaro Hidalgo
- Francisco Moreno 
- Antonio Jesús Sánchez 

Cada uno de los integrantes tendrá su propio rol en la creación del proyecto que se dictara más tarde.


[**Volver arriba**](#planificación-práctica-1)

## Definición del equipo de trabajo

**Product Owner:**

El encargado de gestionar las tareas pendientes del equipo de trabajo será **Alejandro Bofill**, será este el coordinador principal entre el equipo de desarrollo y las partes interesadas (stakeholders). Asegurará que el equipo esté trabajando correctamente en el desarrollo del trabajo. Aparte de dirigir el equipo también trabajará en el desarrollo de determinados requisitos.

[**Volver arriba**](#planificación-práctica-1)

**Scrum Master:**

Esta tarea la realizará **Francisco Moreno**, pues se encargará de garantizar que se implemente correctamente el modelo de trabajo elegido, que en este caso es **SCRUM**. Por lo que ayudará al equipo a eliminar obstáculos y mejorar en cada Sprint. Actuará como coordinador entre el Product Owner y los desarrolladores tanto senior como junior. Además participará en el desarrollo e implementación de algunos requisitos.

[**Volver arriba**](#planificación-práctica-1)

**Desarrollador senior:**

De esta tarea se encargará **Antonio Jesús Sánchez**, pues tomará las decisiones clave sobre la arquitectura y diseño de software, asegurando que se sigan buenas prácticas de desarrollo, como pruebas automatizadas o revisiones de código. Este se encargará de identificar posibles fallos del proyecto en fases tempranas. Además, ayuda y apoya al desarrollador junior con sus tareas.

[**Volver arriba**](#planificación-práctica-1)

**Desarrollador junior:**

De esta tarea se encargará **Álvaro Hidalgo**, pues implementará las características del producto asignadas en cada Sprint, como puede ser escribir código o corregir errores. También colaborará con el desarrollador senior en lo que haga falta. Además, realizará las pruebas necesarias para que el código esté correctamente implementado.

[**Volver arriba**](#planificación-práctica-1)

## Definición de la idea o producto a desarrollar
El producto a desarrollar sería un software muy similar a la aplicación de **Netflix** (aplicación que se encarga de transmitir contenido como películas o series).  
Este producto consta de varios microservicios para la gestión y control de la aplicación.  
Estos irán dirigidos principalmente a 3 partes, las cuales son: los clientes, el control de película y el control de contenidos, aunque podrá ir aumentando o disminuyendo según las necesidades de la aplicación.

[**Volver arriba**](#planificación-práctica-1)

## Identificación del proceso de desarrollo a seguir
En nuestro caso, hemos escogido **SCRUM** como proceso de desarrollo a seguir. Hemos escogido esta metodología ya que es una de las más utilizadas a día de hoy por los equipos de desarrollo empresariales. Consideramos que acostumbrarnos a trabajar utilizando esta metodología nos puede venir bien para nuestra vida laboral, ya que al ser de las más utilizadas es probable que debamos llevarla a cabo algún día. Por otra parte, creemos también que nos puede beneficiar a la hora de realizar el desarrollo, permitiéndonos realizarlo en base a pequeños objetivos cada semana, y no en base a una gran planificación previa, la cual puede conllevar gran cantidad de esfuerzo y además sufrir cambios durante la implementación debido a imprevistos.

[**Volver arriba**](#planificación-práctica-1)

## Definición del proceso de desarrollo
**SCRUM** es una metodología ágil que ofrece varias ventajas clave en el desarrollo de software. Su enfoque en ciclos cortos (sprints) permite una entrega rápida y continua de valor, lo que facilita la adaptación a cambios en los requisitos o prioridades. Promueve una comunicación constante entre el equipo, lo que mejora la colaboración y la detección temprana de problemas. Al involucrar a los clientes en revisiones periódicas, se asegura que el producto se ajuste a sus necesidades reales. Además, **SCRUM** fomenta la mejora continua a través de retrospectivas, lo que ayuda a optimizar tanto el proceso como la productividad del equipo.


[**Volver arriba**](#planificación-práctica-1)

## Definición de los requisitos

### REQUISITOS NO FUNCIONALES

**Seguridad:**

- **Protección de Datos:** Aquellos datos sensibles correspondientes a usuarios deben de poderse acceder únicamente de manera autorizada.
- **Acceso a rutas protegidas:** Deben de cuidarse los accesos a determinadas rutas que se deban proteger, como el panel de administrador y gestor de contenidos.
- **Acceso autorizado a contenido:** El contenido como series o películas solamente debe reproducirse desde aquellas cuentas que contengan una suscripción que les permita hacerlo.

**Rendimiento:**

- **Tiempo de carga:** Debe ser el adecuado, evitando grandes esperas para cualquier tipo de servicio.

**Escalabilidad:**

- **Uso de microservicios:** Los requisitos se deben implementar desarrollando distintos microservicios de manera que nos permitan una mayor escalabilidad y disponibilidad del sistema en general.

**Mantenibilidad:**

- **Código Limpio y Documentado:** Asegurar que el código fuente esté bien estructurado y documentado para facilitar futuras modificaciones y mejoras.
- **Modularidad:** Implementar una arquitectura modular que permita actualizar componentes individuales sin afectar al sistema completo.

**Usabilidad:**

- **Interfaz Intuitiva:** Diseño de una interfaz amigable, indicando los estados y el apartado en el que nos encontramos, fácil de navegar para todos los usuarios.
- **Diseño Responsive:** Diseño web que se adapte a la mayoría de tamaños de pantalla disponibles.

[**Volver arriba**](#planificación-práctica-1)

### REQUISITOS FUNCIONALES

1. **Gestión de Usuarios**
   - **Registro de Usuarios:** Los usuarios deben poder crear una cuenta proporcionando información básica como nombre, correo electrónico y contraseña.
   - **Inicio de Sesión:** Autenticación segura mediante correo electrónico y contraseña.

2. **Gestión de Perfiles**
   - **Creación de Perfiles:** Cada usuario puede crear múltiples perfiles para diferentes miembros de la familia.
   - **Personalización de Perfiles:** Asignar nombres y avatares a cada perfil.

3. **Navegación y Búsqueda de Contenido**
   - **Catálogo de Contenidos:** Presentar una lista de películas y series organizadas por géneros.
   - **Función de Búsqueda:** Permitir a los usuarios buscar contenido específico por título, género o palabra clave.

4. **Suscripciones y Gestión de Planes**
   - **Planes de Suscripción:** Ofrecer diferentes niveles de suscripción (por ejemplo, Básico, Estándar, Premium) con beneficios específicos.
   - **Proceso de Pago:** Integrar un sistema para gestionar pagos y renovaciones automáticas.

5. **Interacción y Personalización**
   - **Calificaciones y Reseñas:** Permitir a los usuarios calificar sobre los contenidos vistos.
   - **Listas de Favoritos:** Posibilidad de marcar contenidos como favoritos para acceder fácilmente en el futuro.
   - **Historial de Visualización:** Registrar y mostrar el historial de contenidos vistos por cada perfil.
   - **Recomendaciones Personalizadas:** Sugerir contenidos basados en las preferencias y el comportamiento de visualización del usuario.

6. **Administración del Sistema (Dirigido al administrador)**
   - **Gestión de Contenidos:** Herramientas para agregar, editar y eliminar películas y series en la plataforma.
   - **Gestión de Usuarios:** Administrar cuentas de usuarios, incluyendo la capacidad de banear o inactivar cuentas según sea necesario.

[**Volver arriba**](#planificación-práctica-1)

## Relaciones entre requisitos

![Descripción de la imagen](https://drive.google.com/uc?export=view&id=14UPeT7k9KXW_uQZt7iEfZf8oa20nFSrr)

## Justificación de las Relaciones de Requisitos

**1. Administración del sistema ➝ Gestión de usuarios**  
La **Administración del sistema** necesita supervisar y controlar la **Gestión de usuarios** para administrar la creación, modificación, o eliminación de cuentas, así como para asignar roles y manejar problemas relacionados con los perfiles de los usuarios.

**2. Administración del sistema ➝ Gestión de contenidos**  
La **Administración del sistema** es responsable de gestionar los contenidos, asegurando que la plataforma esté siempre actualizada. Esta relación permite a los administradores añadir, editar o eliminar películas y series, controlando así el catálogo que los usuarios pueden ver.

**3. Administración del sistema ➝ Suscripciones**  
Los administradores deben poder gestionar las **Suscripciones** para supervisar los planes disponibles, ajustar precios y ofrecer nuevas opciones de suscripción. Esto asegura que los usuarios puedan tener acceso a los niveles de suscripción correctos según sus pagos.

**4. Gestión de usuarios ➝ Suscripciones**  
La **Gestión de usuarios** está directamente vinculada con las **Suscripciones**, ya que cada usuario necesita gestionar su suscripción, activándola, cancelándola o cambiando de plan. Esta relación asegura que las cuentas de usuario estén vinculadas a los planes de suscripción que seleccionen.

**5. Gestión de usuarios ➝ Gestión de perfiles**  
Desde la **Gestión de usuarios** se gestiona la creación y administración de **Perfiles**. Cada cuenta puede tener varios perfiles, y esta relación permite que los usuarios personalicen y gestionen perfiles individuales dentro de una misma cuenta.

**6. Gestión de contenidos ➝ Navegación de contenido**  
La **Gestión de contenidos** tiene una conexión directa con la **Navegación de contenido**, ya que los contenidos cargados en la plataforma deben estar disponibles y organizados para que los usuarios puedan navegar de manera eficiente por el catálogo de películas y series.

**7. Gestión de perfiles ➝ Interacción y personalización**  
Cada perfil debe tener su propia **Interacción y personalización**, lo que permite que los usuarios personalicen su experiencia según sus preferencias. Esta relación asegura que cada perfil dentro de una cuenta tenga recomendaciones y listas de favoritos personalizadas.

**8. Suscripciones ➝ Navegación de contenido**  
Las **Suscripciones** influyen en la **Navegación de contenido**, ya que los usuarios solo pueden navegar por el contenido correspondiente a su plan de suscripción. Esto asegura que no intenten acceder a contenidos a los que no tienen derecho según el plan que han contratado.

**9. Navegación de contenido ➝ Interacción y personalización**  
La **Navegación de contenido** está relacionada con la **Interacción y personalización**, ya que las decisiones de los usuarios mientras navegan (como los contenidos que eligen ver o añadir a sus favoritos) impactan directamente en las recomendaciones personalizadas y la interacción futura con la plataforma.


[**Volver arriba**](#planificación-práctica-1)


## Granularidad

Teniendo en cuenta la granularidad de requisitos, hemos dividido los requisitos épicos en historias de usuario que deberemos ir completando en cada sprint. Estas historias de usuario se deben completar en un solo sprint, sin dar nunca lugar a implementarlas en diferentes sprints.

[**Volver arriba**](#planificación-práctica-1)

## Priorización de los requisitos 
- **Registro de Usuarios:** Prioridad alta, es un requisito necesario para que la aplicación funcione correctamente. Además es necesario para implementar requisitos posteriores como el inicio de sesión
- **Inicio de sesión:** Prioridad alta, es un requisito necesario para que la aplicación funcione correctamente. Es un requisito necesario para implementar posteriores funcionalidades como por ejemplo las reseñas. 
- **Creación de Perfiles:** Prioridad media, mejora la experiencia de usuarios. Es una función dentro de la aplicación que no sería estrictamente necesaria para implementar otros requisitos. 
- **Personalización de Perfiles:** Prioridad baja, mejora la experiencia de usuarios. No es una tarea necesaria y consideramos que sería menos prioritario que otros requisitos que si son necesarios para desarrollos posteriores. 
- **Catálogo de Contenidos:** Prioridad alta, es necesario tener el catálogo de contenidos para que funcione correctamente. Además es un requisito necesario como por ejemplo la búsqueda. 
- **Función de Búsqueda:** Prioridad media, mejora la experiencia de usuarios. No es una función de la que dependan otras por lo que tendría menos prioridad que las que si las tienen. 
- **Planes de Suscripción:** Prioridad media, no es necesario para que funcione pero es importante. Es una funcionalidad importante para la aplicacion pero existen requisitos mas necesarios que la implementación que los planes de suscripción. 
- **Proceso de Pago:** Prioridad media, es necesario para que los usuarios puedan obtener las diferentes suscripciones de la aplicación. No es una funcionalidad estrictamente necesaria para que funcione y de la que dependan los otros requisitos pero igualmente es importante que exista un proceso de pago dentro de nuestra aplicación. 
- **Calificaciones y Reseñas:** Prioridad baja, mejora la experiencia de usuarios. No es una funcionalidad de la que dependan otras, es una funcionalidad que proporciona calidad a la aplicación. 
- **Listas de Favoritos:** Prioridad baja, mejora la experiencia de usuarios. No es una funcionalidad de la que dependan otras, es una funcionalidad que proporciona calidad a la aplicación. 
- **Historial de Visualización:** Prioridad baja, mejora la experiencia de usuarios. No dependen otras funcionalidades de ella y es un requisito que aporta calidad a la aplicación por lo que no es estrictamente necesario para que la aplicación funcione. 
- **Recomendaciones Personalizadas:** Prioridad baja, mejora la experiencia de usuarios. No dependen otras funcionalidades de ella y es un requisito que aporta calidad a la aplicación por lo que no es estrictamente necesario para que la aplicación funcione
- **Gestión de Contenidos:** Prioridad alta, es un requisito necesario para que la aplicación funcione correctamente. Es un requisito muy importante para la aplicacion ya que un administrador debe poder administrar tanto los contenidos como los usuarios. 
- **Gestión de Usuarios:** Prioridad alta, es un requisito necesario para que la aplicación funcione correctamente.

[**Volver arriba**](#planificación-práctica-1)

## Disponibilidad de los recursos

A continuación se detalla una tabla con la capacidad del equipo:


| **Nombre** | **Rol**                | **Horas por días** | **Otros proyectos** | **Tiempo personal** | **Actividades Scrum a la semana** | **Horas/Esfuerzo disponible al día** | **Horas/Esfuerzo a la semana** |
|------------|------------------------|--------------------|---------------------|---------------------|------------------------------------|--------------------------------------|-------------------------------|
| **Alejandro** | Product Owner         | 8                  | 4                   | 2                   | 4                                  | 2                                    | 10                            |
| **Francisco** | Scrum Master          | 8                  | 5                   | 1                   | 4                                  | 2                                    | 10                            |
| **Antonio**   | Desarrollador Senior  | 8                  | 2                   | 2                   | 4                                  | 4                                    | 20                            |
| **Álvaro**    | Desarrollador Junior  | 8                  | 1                   | 3                   | 4                                  | 4                                    | 20                            |
| **Total**     |                        | **32**             | **12**              | **8**               | **16**                             | **12**                               | **60**                        |

[**Volver arriba**](#planificación-práctica-1)


## Definición de la planificación, adaptada al proceso de desarrollo a seguir

Como se ha dicho anteriormente, la planificación elegida para dicho proyecto es **Scrum**. Para ello, dividiremos los sprints en 4, donde cada uno de estos durará 5 días, ya que las semanas que tengamos disponibles para el desarrollo de la aplicación son de 4.

### Organización de los sprints

A continuación, se detalla la organización de los sprints:

| **Sprint** | **Objetivo**                       | **Duración**              |
|------------|------------------------------------|---------------------------|
| Sprint 1º  | Control de Usuarios                | 07/10/2024 - 11/10/2024   |
| Sprint 2º  | Control de contenido               | 14/10/2024 - 18/10/2024   |
| Sprint 3º  | Control de recomendaciones         | 21/10/2024 - 25/10/2024   |
| Sprint 4º  | Control de requisitos no funcionales | 28/10/2024 - 01/11/2024 |

En cada sprint, además, debemos contar con todas las reuniones que se producen dentro de ellas. En nuestro caso, se llegarán a tener por cada sprint **4 reuniones** con una duración de **1 hora** cada una, con el propósito de poder seguir la metodología de una manera correcta y rápida.

Por último, cada sprint está conformada por distintos **recursos épicos** que a su vez están compuestos por **historias de usuarios** que han de ser completadas en la duración del sprint. Esta parte será detallada en otro apartado de la documentación.

## Estimación del proyecto y requisitos

- **Número de sprint:** 4
- **Duración de los sprints:** 1 semana
- **Viabilidad inicial:** El proyecto será viable si se consigue desarrollar los requisitos establecidos en cada sprint.

[**Volver arriba**](#planificación-práctica-1)

## Estimación del proyecto y requisitos

- **Número de sprint:** 4
- **Duración de los sprints:** 1 semana
- **Viabilidad inicial:** El proyecto será viable si se consigue desarrollar los 8 requisitos por sprint y habría que obviar dos de los requisitos o dejarlos para más adelante para que sea viable.

[**Volver arriba**](#planificación-práctica-1)

### Organización de los sprints

**DISPONIBLES: 60 h semanales**

#### Sprint 1º: 43h Centrada en Usuario (16h de reuniones semanales, 4h por miembro)

- **Registro de Usuario:** 2h + 1 hora de seguridad
- **Inicio de Sesión:** 3h + 1 hora de seguridad
- **Creación de Perfiles:** 4h
- **Personalización de Perfiles:** 2h
- **Planes de Suscripción:** 4h
- **Proceso de Pago:** 2h
- **Gestión de Usuario (Admin):** 8h

**Descripción:**
En este primer sprint hemos comenzado por los requisitos de **Gestión de Usuarios**, ya que es una pieza clave de la que parten otros requisitos como las suscripciones, la gestión de perfiles o la interacción y personalización de contenidos.

#### Sprint 2º: 40h Centrada en Contenido (16h de reuniones semanales, 4h por miembro)

- **Catálogo de Contenido:** 10h
- **Función de Búsqueda:** 6h
- **Gestión de Contenidos (ADMIN):** 8h

**Descripción:**
Este sprint está orientado a la **gestión de contenidos** ya que es un componente clave para desarrollar posteriormente las calificaciones, reseñas, lista de favoritos, historial de visualización y recomendaciones. Hemos organizado las tareas en función de su prioridad dentro del proyecto.

#### Sprint 3º: 44h Centrada en Interacción y Personalización (16h de reuniones semanales, 4h por miembro)

- **Calificaciones y Reseñas:** 5h
- **Lista de Favoritos:** 3h
- **Historial de Visualización:** 6h
- **Recomendaciones:** 14h

**Descripción:**
En este tercer sprint hemos decidido desarrollar los requisitos centrados en **interacción y personalización** ya que no se necesitan implementar estas funcionalidades para implementar requisitos posteriores. Otra razón por la que estos requisitos son implementados en este tercer sprint es porque es necesario tener implementados los requisitos épicos de gestión de usuarios y gestión de contenido para poder desarrollar estas historias de usuario dependientes.

#### Sprint 4º: 44h Comprobación de requisitos no funcionales (16h de reuniones semanales, 4h por miembro)

- **Protección de Datos:** 8h
- **Acceso a rutas protegidas:** 4h
- **Acceso autorizado a contenido:** 4h
- **Tiempo de carga:** 2h
- **Código limpio y Documentado:** 2h
- **Modularidad:** 3h
- **Interfaz Intuitiva:** 1h
- **Diseño Responsive:** 1h
- **Escalabilidad:** 3h

**Descripción:**
Estos **requisitos no funcionales** se habrán ido implementando junto con el requisito funcional que lo requiera. Por ejemplo, para la seguridad de inicio de sesión durante su implementación y durante este sprint se comprobarán las posibles fisuras o detalles a pulir en el inicio de sesión.

[**Volver arriba**](#planificación-práctica-1)


## Costes del proyecto

Para la gestión y realización del proyecto se consta de varios recursos humanos los cuales serán encargados de realizar todas las tareas propuestas, donde los sueldos asociados a cada uno de ellos están regulados por el pago medio en España. Por ello, estos recursos tienen que tener un sueldo asociado a ello, el cual será el siguiente:

| **Rol**               | **Nombre**             | **Presupuesto por hora (€)** |
|-----------------------|------------------------|------------------------------|
| Scrum Master          | Francisco Moreno       | 24,00€                        |
| Product Owner         | Alejandro Bofill       | 28,00€                        |
| Desarrollador Senior  | Antonio Jesús Sánchez  | 45,00€                        |
| Desarrollador Junior  | Álvaro Hidalgo         | 20,00€                        |

Una vez asociado el presupuesto por hora del personal, se realizará una estimación de lo que se llegará a costear el proyecto en recursos humanos.

Considerando que la duración del proyecto son 4 semanas y que el trabajo asociado a cada rol es distinto, se realizarán las siguientes cuentas:

| **Rol**               | **Coste (€)**  |
|-----------------------|----------------|
| Scrum Master          | 836,73€        |
| Product Owner         | 750,00€        |
| Desarrollador Senior  | 2,472,00€      |
| Desarrollador Junior  | 1,098,67€      |
| **Total**             | **5.157,40€**  |


Y si queremos controlar los precios del proyecto según los sprints producidos, quedará la cosa tal que así:

| **Sprint**  | **Coste (€)**  |
|-------------|----------------|
| 1º Sprint   | 1.291,48€      |
| 2º Sprint   | 1.213,50€      |
| 3º Sprint   | 1.326,00€      |
| 4º Sprint   | 1.326,42€      |

[**Volver arriba**](#planificación-práctica-1)

# Viabilidad

En este apartado se analiza la viabilidad del proyecto, tanto a nivel general como por cada uno de los roles clave del equipo. Comprobamos que la carga de trabajo está correctamente distribuida y que el equipo puede cumplir con los objetivos de cada sprint de manera efectiva.

El documento de donde se extraen todas las siguientes tablas se encuentra en la siguiente hoja de cálculo de Google Drive: [Hoja de Cálculo](https://docs.google.com/spreadsheets/d/1G4yZiYAE3W2TVoxeJbWb4qv8AYxUlmrN3lS_etONKw0/edit?usp=sharing).
 

## Viabilidad por roles

En esta sección analizamos más concretamente la viabilidad de cada rol dentro del equipo, evaluando si las horas asignadas a cada miembro son suficientes para cumplir con sus responsabilidades. A través de gráficos y estimaciones, aseguramos que se respeten los límites de tiempo establecidos para cada rol, garantizando así la viabilidad del proyecto y el cumplimiento de los objetivos en los plazos estipulados. Además de esto también conseguimos no "quemar" a ningún integrante del equipo, evitando que trabaje más horas de las que tiene disponibles.

## Viabilidad del Product Owner

El Product Owner puede realizar como máximo 2 horas de trabajo diario. Si echamos un ojo a la gráfica nos damos cuenta que nunca las supera, por lo que la viabilidad del Product Owner es correcta.

| **Día**      | **Sprint 1** | **Sprint 2** | **Sprint 3** | **Sprint 4** |
|--------------|--------------|--------------|--------------|--------------|
| **Lunes**    | 2            | 2            | 2            | 2            |
| **Martes**   | 1            | 2            | 1            | 1            |
| **Miércoles**| 1,5          | 0            | 2            | 1,8          |
| **Jueves**   | 1,67         | 1            | 1            | 1,33         |
| **Viernes**  | 2            | 2            | 2            | 2            |
| **Total -->**| **8,17**     | **7**        | **8**        | **8,13**     |

![Gráfica del Product Owner](https://drive.usercontent.google.com/download?id=1r7dC4bUacdzJW6uGeocKL5mcRy1enUoT&export=view&authuser=0)


## Viabilidad del Scrum Master

El Scrum Master puede realizar como máximo 2 horas de trabajo diario. Al observar la gráfica, podemos ver que nunca excede este límite, lo que indica que la viabilidad del Scrum Master es adecuada."

| **Día**       | **Sprint 1** | **Sprint 2** | **Sprint 3** | **Sprint 4** |
|---------------|--------------|--------------|--------------|--------------|
| **Lunes**     | 2            | 2            | 2            | 2            |
| **Martes**    | 1.33333      | 0            | 1            | 1            |
| **Miércoles** | 1.8          | 1            | 2            | 1.5          |
| **Jueves**    | 1.67         | 1            | 1            | 1.25         |
| **Viernes**   | 2            | 2            | 2            | 2            |
| **Total -->** | **8.13333**  | **6**        | **8**        | **7.75**     |

![Gráfica del Scrum Master](https://drive.google.com/uc?export=view&id=14pxDXn0PyLphz0PCLedgFiYb9ZP84K49)



## Viabilidad del Desarrollador Senior

El Desarrollador Senior puede realizar hasta 4 horas de trabajo diario. Al revisar la gráfica, notamos que el desarrollador se mantiene dentro de este límite en todo momento, lo que garantiza la viabilidad del Desarrollador Senior.

| **Día**       | **Sprint 1** | **Sprint 2** | **Sprint 3** | **Sprint 4** |
|---------------|--------------|--------------|--------------|--------------|
| **Lunes**     | 2            | 2            | 2            | 2            |
| **Martes**    | 2.4          | 4            | 3            | 3            |
| **Miércoles** | 3.36         | 2.5          | 3            | 3.36         |
| **Jueves**    | 3.5          | 3            | 4            | 3.5          |
| **Viernes**   | 2            | 2            | 2            | 2            |
| **Total -->** | **13.26**    | **13.5**     | **14**       | **13.86**    |

![Gráfica del Desarrollador Senior](https://drive.google.com/uc?export=view&id=1BVKWclPMbf1GfGxKO4iuUoWg8iCR8e-P)



## Viabilidad del Desarrollador Junior

El Desarrollador Junior tiene la capacidad de trabajar hasta 4 horas por día. Al observar la gráfica, vemos que no excede este tiempo en ningún momento, lo que asegura que la viabilidad del Desarrollador Junior es correcta.

| **Día**       | **Sprint 1** | **Sprint 2** | **Sprint 3** | **Sprint 4** |
|---------------|--------------|--------------|--------------|--------------|
| **Lunes**     | 2            | 2            | 2            | 2            |
| **Martes**    | 2.32         | 4            | 3            | 3            |
| **Miércoles** | 3.3          | 2.5          | 3            | 3.3          |
| **Jueves**    | 3.5          | 3            | 4            | 3.6          |
| **Viernes**   | 2            | 2            | 2            | 2            |
| **Total -->** | **13.12**    | **13.5**     | **14**       | **13.9**     |

![Gráfica del Desarrollador Junior](https://drive.google.com/uc?export=view&id=1F7JUAZm06KB6qIgnllk0xkU_eGuTIHM-)

[**Volver arriba**](#planificación-práctica-1)

## Viabilidad General

La viabilidad general del proyecto es adecuada, ya que el máximo de horas diarias asignadas es de 12 horas. Si observamos la tabla, en ningún momento se supera este límite, lo que garantiza que la carga de trabajo es manejable y se ajusta a las capacidades del equipo en cada sprint.

| **Día**       | **Sprint 1** | **Sprint 2** | **Sprint 3** | **Sprint 4** |
|---------------|--------------|--------------|--------------|--------------|
| **Lunes**     | 8            | 8            | 8            | 8            |
| **Martes**    | 7,05333      | 10           | 8            | 8            |
| **Miércoles** | 9,96         | 6            | 10           | 9,96         |
| **Jueves**    | 9,67         | 8            | 10           | 9,68         |
| **Viernes**   | 8            | 8            | 8            | 8            |
| **Total -->** | **42,68333** | **40**       | **44**       | **43,64**    |

![Gráfica de la viabilidad general del proyecto](https://drive.google.com/uc?export=view&id=1-l2isNuUVsxWxo_qduAEfdbJD0nEssoJ)


[**Volver arriba**](#planificación-práctica-1)



## Conclusiones
Hemos definido claramente la idea de la aplicación, lo cual nos ha permitido resolver posibles dudas sobre su funcionamiento. Los requisitos se han desglosado explícitamente, asignando las horas de trabajo correspondientes y estimando el esfuerzo necesario para cumplir con ellos. Con esta información, hemos planificado cada uno de los sprints, distribuyendo las tareas a lo largo de los 4 ciclos de desarrollo.

Asimismo, hemos definido las funciones de cada requisito y sus relaciones, lo que facilita el diseño de la arquitectura de la aplicación. Además, hemos establecido un orden de prioridad para centrarnos primero en los requisitos más esenciales y garantizar que las funciones críticas sean desarrolladas con antelación.

Por último, hemos estimado los costes tanto a nivel de recursos humanos como técnicos, concluyendo que el proyecto es viable tanto en términos económicos como de tiempo. Este análisis se basa en un cálculo del tiempo estimado para implementar los requisitos, teniendo en cuenta posibles ajustes y revisiones durante el proceso.
