# Índice

1. [Componente de Contenido](#componente-de-contenido)  
   1. [Introducción](#introducción)  
   2. [Corrección de errores](#corrección-de-errores)  
      1. [Error 1: Reiteración de código](#1-error-reiteración-de-código)  
      2. [Error 2: Variable no utilizada](#2-error-variable-no-utilizada)  
      3. [Error 3: Falta de explicaciones en el código](#3-error-falta-de-explicaciones-en-el-código)  
      4. [Error 4: Importación de librerías innecesarias](#4-error-importación-de-librerías-innecesarias)  
   3. [Creación de las ramas](#creación-de-las-ramas)  


# Componente de Contenido
Este componente esta a cargo del alumno Antonio Jesús Sánchez Gil

### Introducción  
En esta práctica se utilizará la herramienta *SonarCloud* para automatizar la evaluación de la calidad del código. Esto ayudará a mejorar la calidad del proyecto y a prevenir posibles errores futuros.  

Para llevar a cabo esta práctica, se realizó un *fork* del proyecto principal con el fin de obtener una copia del mismo y efectuar los cambios necesarios en ella.  

![Descripción de la imagen](https://drive.google.com/uc?id=1KFLA8fa4HZJrRHieWik0Z9h9-cNHWem5)

Una vez creada la copia del proyecto, se debe sincronizar *SonarCloud* con nuestra cuenta de GitHub. Para ello, seguiremos los pasos indicados en la aplicación. Después de configurar esta sincronización, *SonarCloud* detectará todos los posibles fallos en el código. En este caso, se corregirán únicamente 4 de esos fallos, ya que muchos de ellos son repetitivos.  

Cabe destacar que, aunque se hayan corregido más de 4 errores (algunos de manera involuntaria o por ser muy simples), solo se documentarán los cuatro principales.  

 **Foto Cloud**  
  ![Foto Cloud](https://drive.google.com/uc?id=1mlAav7W5NlouhXtvcpdsMxSUAfBMwnJS)

Para los *commits* realizados en Git, se seguirá la misma estructura utilizada en la práctica anterior, empleando la metodología *gitflow*.  

### Corrección de errores  
Para corregir los errores, se identificará primero cada fallo y luego se explicará cómo fue solucionado.  

#### 1. Error: Reiteración de código  
**1º Error**  
  ![1º Error](https://drive.google.com/uc?id=1m0XW40NVc16QwttxKJd515SEazPoEzV_)
En este caso, se detectó que un mismo comentario se repitió cinco veces, lo cual disminuye su significado. Para resolverlo, se reemplazaron los comentarios repetidos por mensajes más específicos, como se muestra en la siguiente imagen. 
**1º Resuelto**  
  ![1º Resuelto](https://drive.google.com/uc?id=1h5JbEHmr3ggSfFKPla4zmp98CPLI36fX)

#### 2. Error: Variable no utilizada  
**2º Error**  
  ![2º Error](https://drive.google.com/uc?id=1r2cQdc__2mbUIcKWUm7iB7mSzDOsJ2j-)
Se identificó que en el controlador de contenido se declara una variable que no se utiliza. Para solucionar esto, se le asignó un uso dentro de la función correspondiente.  

 **2º Resuelto**  
  ![2º Resuelto](https://drive.google.com/uc?id=1gv2_Mu0E2Jp7CWSVa7QcgKCgDUaRjO1-)

La variable en cuestión era una excepción nombrada como `e`. En lugar de simplemente ignorarla, se utilizó adecuadamente en la función.  

#### 3. Error: Falta de explicaciones en el código  
**3º Error**  
  ![3º Error](https://drive.google.com/uc?id=1rG-4HNYTSmk1lIAKCHP83PJ9MWnevKll)
En el DAO de actores, algunos métodos carecían de comentarios explicativos sobre su funcionalidad. Para resolver este problema, se añadieron descripciones claras que explican el propósito y funcionamiento de cada método señalado.
**3º Resuelto**  
  ![3º Resuelto](https://drive.google.com/uc?id=1ZcezgpvO-QP1HBF6yDNTKUDF9OfFguZ8)

#### 4. Error: Importación de librerías innecesarias  
**4º Error**  
  ![4º Error](https://drive.google.com/uc?id=104vwJrgfgypwUd3udWgwvw7p-YgvHkM8)
En la configuración de la base de datos (*database setup*), se detectó que se importaron librerías completas (como `sqlalchemy`) en lugar de las específicas necesarias. Después de revisar el código completo, se identificaron las librerías concretas que se utilizaban y se ajustaron las importaciones.  

**4º Resuelto**  
  ![4º Resuelto](https://drive.google.com/uc?id=1orU6boqX3Ik7cJvZ2lgMXJ3qzL9L86d7)

En la imagen se puede observar cómo solo se importan las librerías necesarias.  

### Creación de las ramas  
Para la gestión de las ramas en Git, se siguieron estos pasos:  

1. Se añadieron nuevas tareas en *JIRA* para registrar las correcciones necesarias en el código. Estas tareas se asignaron a los miembros correspondientes del equipo.  
2. En el entorno virtual *Visual Studio Code*, se crearon nuevas ramas asociadas a las tareas asignadas.  
3. Se aplicó la metodología *gitflow* utilizada desde la práctica anterior, integrando finalmente los cambios en la rama principal (*main*).  

En la siguiente imagen se puede observar cómo quedó configurado el repositorio en *SourceTree*.  

  **Foto SourceTree**  
  ![Foto SourceTree](https://drive.google.com/uc?id=1Hlpw1P60bxZF2PsrmoHxHcvTlm546xMx)

Las últimas tareas, clasificadas como *FIX*, fueron realizadas por la misma persona (en este caso, yo mismo). Cada cambio fue probado y validado en su respectiva rama antes de integrarlo en la rama principal para garantizar su correcto funcionamiento.  
