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
3. [Componente de Interacción y Personalización](#Componente-de-Interacción-y-Personalización)  
   1. [Breve Introducción](#Breve-Introducción) 
   2. [Creación de ramas](#Creación-de-ramas) 
   3. [Corrección de errores](#Corrección-de-errores)
   4. [Resultado de las ramas](#Resultado-de-las-ramas) 
   5. [URL del trabajo](#URL-del-trabajo)  
    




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

![Descripción de la imagen](https://drive.google.com/uc?id=19nGj5Tyv26oFmaOF30wRPhGSmCKbBLev)


En la imagen se puede observar cómo solo se importan las librerías necesarias.  

### Creación de las ramas  
Para la gestión de las ramas en Git, se siguieron estos pasos:  

1. Se añadieron nuevas tareas en *JIRA* para registrar las correcciones necesarias en el código. Estas tareas se asignaron a los miembros correspondientes del equipo.  
2. En el entorno virtual *Visual Studio Code*, se crearon nuevas ramas asociadas a las tareas asignadas.  
3. Se aplicó la metodología *gitflow* utilizada desde la práctica anterior, integrando finalmente los cambios en la rama principal (*main*).  

En la siguiente imagen se puede observar cómo quedó configurado el repositorio en *SourceTree*.  

 [Archivo en Google Drive](https://drive.google.com/file/d/19nGj5Tyv26oFmaOF30wRPhGSmCKbBLev/view?usp=sharing)


Las últimas tareas, clasificadas como *FIX*, fueron realizadas por la misma persona (en este caso, yo mismo). Cada cambio fue probado y validado en su respectiva rama antes de integrarlo en la rama principal para garantizar su correcto funcionamiento.

Por ultimo se indica los enlaces al repositorio donde se ha creado todos los commit y también la página de SonnarCube  

## URL del trabajo
**Git:**
https://github.com/Pitu6505/proyecto24-gb03-Contenido

**SonarCloud:**
https://sonarcloud.io/project/overview?id=Pitu6505_proyecto24-gb03-Contenido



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


# Componente de Interacción y Personalización

Este componente corre a cargo de Francisco Moreno Vélez

## Breve Introducción
Para esta práctica, se realizó un fork del proyecto principal de Interacción y Personalización. Este proyecto se configuró en la plataforma SonarCloud con el objetivo de analizar y detectar errores en el código.

Al ejecutar el análisis en SonarCloud, se identificó un listado de errores en el código. En total, el número de errores fue 16 (16 Issues):
![Errores en Sonar](https://drive.google.com/uc?id=1YZatCzaCmS8jMSA_3NCcwT6lZGRYVZT3)


Como se puede observar, el número de errores es de 16, siendo 4 graves, 1 medio y 11 no tan graves.
Para ello, se decidió corregir los dos errores asignados a mi nombre.
![Mis errores](https://drive.google.com/uc?id=1cGucvlrev3D-9KjOKOE-OycW-3e20XrI)

Adicionalmente, se seleccionaron otros dos errores marcados de alta gravedad ("High").
![Errores en Sonar](https://drive.google.com/uc?id=1QyxofVHaiAy_9owduFmQ3QECQsQ9XcPl)

En total, se abordaron cuatro errores para su corrección.

## Creación de ramas
Para gestionar el trabajo de manera ordenada, se añadieron cuatro subtareas en JIRA asociadas a mi nombre (Francisco Moreno Vélez), cada una asociada a un error específico.
Desde el entorno de desarrollo (Visual Studio Code), se crearon ramas correspondientes a cada subtarea.
Tras solucionar cada error, se realizó el commit pertinente en la rama asignada, y se realizaron los merge correspondientes.
Una vez corregido los errores, se verá el resultado de las ramas (al final del apartado de Interacción Y Personalización, en [Resultado de las ramas](#Resultado-de-las-ramas))

## Corrección de errores
### 1. Primer Error 

**Error detectado:**  
En la clase Displays_DA, se detectó un problema relacionado con la falta de comentarios para tener más claro el código y que se pueda entender perfectamente.
![Error Inicial Displays_DA en Sonar](https://drive.google.com/uc?id=1kBbkThVTIqF4ZFprmFcGHwQdRg5VYgh0)

![Error Inicial Displays_DA en Sonar2](https://drive.google.com/uc?id=1UDuryO5oQcJnTvaPIfgYIBqlAopE9vT0)

**Error en el Visual:**  
Aquí se puede encontrar el error (falta de comentarios a la hora de implementar el código).
![Error Inicial Displays_DA en Visual](https://drive.google.com/uc?id=17k4AM-zL9bRmHTdEqajVRSQtIt0NhjQ6)

**Solución implementada:**  
Para solucionarlo, se añadió un comentario explicativo, en este caso el comentario añadido es "Clase para acceder a la tabla Display de la base de datos".
![Error Corregido Displays_DA](https://drive.google.com/uc?id=1l_Oj-AHUc7pYKpmlGrWCkxGQX_NALMbX)

### 2. Segundo Error

**Error detectado:**  
Se identificó en la clase Recomendaciones_DA en la función recomendaciones_aleatorias que la variable "id_usuario" estaba declarada pero no utilizada en el código. 
![Error Inicial Recomendaciones_DA1 en Sonar](https://drive.google.com/uc?id=1XfixZz1w0GcoBAy_h8aMYnXVAQ9jFim6)

![Error Inicial Recomendaciones_DA1 en Sonar2](https://drive.google.com/uc?id=1RJYA9AqYnsPj0QuVUxMmphpn5jNRv-0K)

**Error en el Visual:**  
Aquí se puede observar como se pasa por parámetro "id_usuario" pero no se utiliza.
![Error Inicial Recomendaciones_DA1 en Visual](https://drive.google.com/uc?id=1_nx4YG-vhNP7t7s-UhycD_gG3xyzwYIf)

**Solución implementada:**  
Para corregirlo, se eliminó ese parámetro.
![Error Corregido Recomendaciones_DA1](https://drive.google.com/uc?id=1AC-TGoBOpZ8GloB3EUVq5l_aCTvu9-p5)


### 3. Tercer Error
 
**Error detectado:**

Se detectó en data_base_setup que se estaban importando módulos innecesarios en una clase.  
![Error Inicial database_setup en Sonar](https://drive.google.com/uc?id=1W8oDEhRETcy3PsQ_s7cMg4Y0CJQvoEM4)

![Error Inicial database_setup en Sonar2](https://drive.google.com/uc?id=1cLqrpmCPnXbKwFP2-SPrChpPPI0mFyhu)

**Error en el Visual:**

Como se observa en el código del programa, se usa la sentencia "from sqlalchemy import *", en la que se utilizan todas las dependencias de sqlachemy.  
![Error Inicial database_setup en Visual](https://drive.google.com/uc?id=1Fo__CExr1srLFoCFdQv-nXLZuNknfa__)

**Solución implementada:**  
La solución consiste en eliminar "from sqlalchemy import *", y escribir en el código las que se utilizan únicamente.
![Error Corregido database_setup](https://drive.google.com/uc?id=1HDde1WKLOTEHgrKIkZPU9OG-AYG5LNr4)

### 4. Cuarto Error

**Error detectado:**  
En base_model, en la función _ne_, se encontró un operador lógico mal empleado ("not"). 
![Error Inicial base_model_ en Sonar](https://drive.google.com/uc?id=1jSUTswm4cQlT_o_rUcmHAsGlTPHOA4cY)

**Error en el Visual:**  
Se observa como se está utilizando "not" en el código.
![Error Inicial base_model_ en Visual](https://drive.google.com/uc?id=1Ym3btVnQTW6x-iLoTRR0YeA4IgkLKSff)

**Solución implementada:**  
Se corrigió reemplazándolo por el operador de comparación "!=".
![Error Corregido base_model_](https://drive.google.com/uc?id=110H-XTE34yCAUOZOerwhHesyEAPptlOY)

### Errores corregidos
Para ver si se han corregido correctamente los errores, se comprueba en el SonarCloud si en vez de haber 16 errores, hay 12.
![Errores corregidos](https://drive.google.com/uc?id=1CclMXCuoDLGhG0kDu5f6HVkvFgbEiHKz)

Como se observa en la imagen, hay 12 errores, 2 graves y 10 no tan graves.
De esta manera, los errores han sido corregidos correctamente.

Otra manera de verlo sería desde el inicio del proyecto.
![Vista errores corregidos](https://drive.google.com/uc?id=1MAn3Kty3SDhxRo1WO_Ef5im4Il92-MLW)


O también sobre la evolución de la rama principal, en la que se observa que hay 4 errores menos (12 Issues).
![Vista errores corregidos2](https://drive.google.com/uc?id=10CtEG3ohtuouaV2GHLT0MjWGGiHeSCzF)


## Resultado de las ramas
Como se puede observar, después de corregir cada error, se realizaba un commit para indicar que ya estaba solucionado el error. De tal manera, que el árbol de las ramas con sus respectivos commit que se ha creado ha sido el siguiente:
![Ramas del árbol](https://drive.google.com/uc?id=1T6BhWJLlEy2MtMD-a9INKnQoTdSWXjUI)

## URL del trabajo
**Git:**
https://sonarcloud.io/project/overview?id=Frann06_proyecto24-gb03-InteraccionYPersonalizacion

**SonarCloud:**
https://github.com/Frann06/proyecto24-gb03-InteraccionYPersonalizacion



