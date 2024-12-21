# Índice

1. [Componente de Contenido](#componente-de-contenido)  
   1. [Introducción](#introducción)  
   2. [Corrección de errores](#corrección-de-errores)  
      1. [Error 1: Reiteración de código](#1-error-reiteración-de-código)  
      2. [Error 2: Variable no utilizada](#2-error-variable-no-utilizada)  
      3. [Error 3: Falta de explicaciones en el código](#3-error-falta-de-explicaciones-en-el-código)  
      4. [Error 4: Importación de librerías innecesarias](#4-error-importación-de-librerías-innecesarias)  
   3. [Creación de las ramas](#creación-de-las-ramas)  
2. [Componente de Cliente](#Cliente)  
   1. [Pasos Iniciales](#pasos-iniciales) 
   2. [Incidencias a Corregir](#incidencias-a-corregir) 
   3. [Correcciones](#correcciones)
   4. [Resultado Final](#resultado-final)  


# Componente de Contenido
Este componente esta a cargo del alumno Antonio Jesús Sánchez Gil

### Introducción  
En esta práctica se utilizará la herramienta *SonarCloud* para automatizar la evaluación de la calidad del código. Esto ayudará a mejorar la calidad del proyecto y a prevenir posibles errores futuros.  

Para llevar a cabo esta práctica, se realizó un *fork* del proyecto principal con el fin de obtener una copia del mismo y efectuar los cambios necesarios en ella.  
Una vez creada la copia del proyecto, se debe sincronizar *SonarCloud* con nuestra cuenta de GitHub. Para ello, seguiremos los pasos indicados en la aplicación. Después de configurar esta sincronización, *SonarCloud* detectará todos los posibles fallos en el código. En este caso, se corregirán únicamente 4 de esos fallos, ya que muchos de ellos son repetitivos.  
Cabe destacar que, aunque se hayan corregido más de 4 errores (algunos de manera involuntaria o por ser muy simples), solo se documentarán los cuatro principales.  

  ![Foto Cloud](https://drive.google.com/uc?id=1mlAav7W5NlouhXtvcpdsMxSUAfBMwnJS)

Para los *commits* realizados en Git, se seguirá la misma estructura utilizada en la práctica anterior, empleando la metodología *gitflow*.  

### Corrección de errores  
Para corregir los errores, se identificará primero cada fallo y luego se explicará cómo fue solucionado.  

#### 1. Error: Reiteración de código  

  ![1º Error](https://drive.google.com/uc?id=1m0XW40NVc16QwttxKJd515SEazPoEzV_)

En este caso, se detectó que un mismo comentario se repitió cinco veces, lo cual disminuye su significado. Para resolverlo, se reemplazaron los comentarios repetidos por mensajes más específicos, como se muestra en la siguiente imagen. 

  ![1º Resuelto](https://drive.google.com/uc?id=1h5JbEHmr3ggSfFKPla4zmp98CPLI36fX)

Estos comentarios hacen referencias al metodo donde se han producido el error, esto tiene como objetivo el saber en que método en especifico esta creando el problema.

#### 2. Error: Variable no utilizada  

  ![2º Error](https://drive.google.com/uc?id=1r2cQdc__2mbUIcKWUm7iB7mSzDOsJ2j-)

Se identificó que en el controlador de contenido se declara una variable que no se utiliza. Para solucionar esto, se le asignó un uso dentro de la función correspondiente.  

  ![2º Resuelto](https://drive.google.com/uc?id=1gv2_Mu0E2Jp7CWSVa7QcgKCgDUaRjO1-)

La variable en cuestión era una excepción nombrada como `e`. En lugar de simplemente ignorarla, se utilizó adecuadamente en la función.  

#### 3. Error: Falta de explicaciones en el código  

  ![3º Error](https://drive.google.com/uc?id=1rG-4HNYTSmk1lIAKCHP83PJ9MWnevKll)

En el DAO de actores, algunos métodos carecían de comentarios explicativos sobre su funcionalidad. Para resolver este problema, se añadieron descripciones claras que explican el propósito y funcionamiento de cada método señalado.

  ![3º Resuelto](https://drive.google.com/uc?id=1ZcezgpvO-QP1HBF6yDNTKUDF9OfFguZ8)

#### 4. Error: Importación de librerías innecesarias  

  ![4º Error](https://drive.google.com/uc?id=104vwJrgfgypwUd3udWgwvw7p-YgvHkM8)

En la configuración de la base de datos (*database setup*), se detectó que se importaron librerías completas (como `sqlalchemy`) en lugar de las específicas necesarias. Después de revisar el código completo, se identificaron las librerías concretas que se utilizaban y se ajustaron las importaciones.  

  ![4º Resuelto](https://drive.google.com/uc?id=1orU6boqX3Ik7cJvZ2lgMXJ3qzL9L86d7)

En la imagen se puede observar cómo solo se importan las librerías necesarias.  

### Creación de las ramas  
Para la gestión de las ramas en Git, se siguieron estos pasos:  

1. Se añadieron nuevas tareas en *JIRA* para registrar las correcciones necesarias en el código. Estas tareas se asignaron a los miembros correspondientes del equipo.  
2. En el entorno virtual *Visual Studio Code*, se crearon nuevas ramas asociadas a las tareas asignadas.  
3. Se aplicó la metodología *gitflow* utilizada desde la práctica anterior, integrando finalmente los cambios en la rama principal (*main*).  

En la siguiente imagen se puede observar cómo quedó configurado el repositorio en *SourceTree*.  

  ![Foto SourceTree](https://drive.google.com/uc?id=1Hlpw1P60bxZF2PsrmoHxHcvTlm546xMx)

Las últimas tareas, clasificadas como *FIX*, fueron realizadas por la misma persona (en este caso, yo mismo). Cada cambio fue probado y validado en su respectiva rama antes de integrarlo en la rama principal para garantizar su correcto funcionamiento.  





# Cliente

Este componente corre a cargo de Álvaro Hidalgo Rodríguez

Durante esta práctica se han corregido diferentes problemas que ha propuesto SonarCloud para poder mejorar el código respecto al servicio del cliente.

## Pasos Iniciales

Para comenzar, hemos creado un fork del proyecto del cliente para realizar los cambios necesarios.
![fork](https://drive.google.com/uc?id=1bwsWqbAbX5HPE-eIFGr7e9Nu_3d08rKv)


Sobre este proyecto se han configurado las GitHub Actions para que, cuando se detecte un cambio en la rama `main`, se vuelva a ejecutar el análisis. En un estado inicial, el análisis muestra **95 posibles fallos a corregir**.

![Estado Inicial](https://drive.google.com/uc?id=1cLP6pbUFU29a0kK4wl9PGcrSDNhHG7fs)

## Incidencias a Corregir

Durante esta práctica se van a corregir las siguientes 4 incidencias:

1. **Imports innecesarios**
![Incidencia 1](https://drive.google.com/uc?id=1gnYv0oN3DZ9KLQLGOn_gVpff4NSjG3pS)
2. **Declaración de variable incorrecta**
![Incidencia 2](https://drive.google.com/uc?id=149_7A5vbMnkGtMWiccjsKX8NamRGRnOI)
3. **Imports duplicados**
![Incidencia 3](https://drive.google.com/uc?id=1aUIpjBir0GXpM6fEzH838OKmk5gsvXKu)

---

## Correcciones

### 1. Corrección de la Variable Incorrecta
![Variable Incorrecta](https://drive.google.com/uc?id=1jxbNXtjoPyiriIA7KnlBATVN62KGB4D0)

La variable incorrecta fue localizada en el archivo `login/page.tsx`. 

Una vez hecho el merge con `main` de la rama correspondiente, se lanza la GitHub Action y, al realizar el análisis de nuevo con SonarQube, se observa que se ha reducido **una incidencia**.

![Correción 1](https://drive.google.com/uc?id=1H8xEm9DV7kqkHMFcJkWPN3sVB2nCwGZX)

### 2. Corrección de Imports Innecesarios

Se corrigieron los imports innecesarios en `admin/page.tsx`. Se resolvieron **dos errores** relacionados con la duplicidad de imports.
![imports innecesarios](https://drive.google.com/uc?id=1b-g--WV6fY8Yfn9Uf1n7mB_vt1GjECUQ)

Después de realizar el merge de la rama `admin` con la rama `main`, se vuelve a lanzar la GitHub Action. Al realizar el análisis, se observa que se han reducido **dos incidencias más**.

![estado incidencias](https://drive.google.com/uc?id=1qAC6Rxz-InRopjrDLOqWH_dTVvdH2fGV)

### 3. Corrección de Imports Duplicados

La solución consistió en borrar el import duplicado, ya que no era utilizado en el código.

Al eliminar el import, también se corrigieron las incidencias relacionadas con el uso de imports innecesarios, lo que contribuyó a reducir aún más el número total de incidencias.
![estado incidencias](https://drive.google.com/uc?id=1p9Y1_CJxRvzGeuZ9yIrFeo7jxZRZ5dEU)

---

## Resultado Final

Se han corregido las incidencias detectadas, y ahora el análisis de SonarCloud muestra un número significativamente menor de incidencias en el código del cliente.

1. Preparación del Proyecto
Realiza un fork del proyecto de Interacción y Personalización.
Introduce el proyecto en la aplicación Sonar Cloud para analizarlo y detectar errores.
2. Errores Detectados en Sonar Cloud
Al realizar el análisis en Sonar Cloud, se detectaron varios errores en el código. De estos, se han seleccionado cuatro errores para corregir, cumpliendo los siguientes criterios:

Dos errores asociados a tu nombre.
Dos errores con nivel de gravedad High.
3. Corrección de Errores
Proceso General
Crear subtareas en Jira: Para cada error seleccionado, crea una subtarea asociada a tu nombre.
Gestionar ramas en Git: Desde Visual Studio Code, crea una rama para cada subtarea.
Realizar commits específicos: Corrige cada error en su respectiva rama, realiza un commit, y luego integra los cambios a la rama develop.
A continuación, se describen los errores seleccionados y sus correcciones:

Error 1: Comentario en Displays_DA
Descripción: Se detectó un error en la clase Displays_DA.
Solución: Se añadió un comentario adecuado para solucionar el error.
python
Copiar código
# Comentario que explica la corrección realizada
Estado: Error solucionado.

Error 2: Eliminación de id_usuario
Descripción: El atributo id_usuario no se utiliza en el código.
Solución: Se eliminó el atributo innecesario para mejorar la limpieza del código.

Estado: Aquí estaría solucionado.

Error 3: Importación de Módulos Necesarios
Descripción: Se importaron módulos innecesarios.
Solución: Solo se importaron los módulos realmente necesarios.
python
Copiar código

Estado: Corrección realizada con los imports necesarios.

Error 4: Corrección en base_model
Descripción: En la clase base_model, existe un error en una comparación lógica.
Solución: Se corrigió el código, reemplazando not con el operador !=.
Antes:

python
Copiar código
return not self == other
Después:

python
Copiar código
return self != other
Estado: Error solucionado.

4. Errores Propios
Finalmente, se corrigieron los errores asociados a tu nombre. Estos errores se manejaron siguiendo los pasos descritos anteriormente:

Crear subtareas.
Crear ramas específicas para cada error.
Realizar commits claros y detallados.
Nota: Documenta aquí los detalles específicos de los errores asociados a tu nombre.
