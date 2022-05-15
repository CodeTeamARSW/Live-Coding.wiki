# LiveCoding

## Product Owner

+ Diego Triviño

## Desarrolladores 

+ Camilo Andrés Pichimata Cárdenas
+ José Manuel Gamboa Gómez
+ Zuly Valentina Vargas Ramírez

# 1. Introducción 

En sus inicios la programación se realizó de manera individual ya que los proyectos eran llevados por una sola persona, posteriormente se fue escalando al punto de tener equipos de trabajo desarrollando un mismo proyecto mediante el uso de nuevas herramientas como los repositorios en los que cada persona trabaja localmente para después actualizar el código alojado en el repositorio. Con LiveCoding hacer de esto una experiencia mejorada.

## 1.1 Próposito 

LiveCoding es una aplicación web que permite la codificación, depuración, chat y comentarios de manera instantánea para equipos de trabajo con el fin de hacer más fluida la interacción y comunicación entre los diferentes miembros de un mismo proyecto.

## 1.2 Alcance

 Con LiveCoding se busca brindar una poderosa herramienta de conexión y comunicación en la que los usuarios puedan realizar y visualizar sus aportes y los de sus compañeros en tiempo real permitiendo la creación de equipos de trabajo de hasta 10 usuarios.


## 1.3 Funcionalidades

### LiveCoding ofrece las siguientes funcionalidades:


![Diagrama de Funcionalidades](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Usermodel.png)


- **Edición de archivos en simultáneo:** Los miembros del mismo equipo pueden editar el mismo archivo y sus cambios se verán reflejados en tiempo real para el resto de colaboradores. Solo un usuario puede editar una línea a la vez. 

- **Chat en vivo:** Cada una de las salas cuenta con un chat con el cual los integrantes pueden comunicarse instantáneamente.

- **Comentarios:** La aplicación cuenta con una sección para agregar comentarios 
sobre cierta línea de código para poder agregar sugerencias, al agregar este, se resalta la línea de código y en la sección indicada se muestra a todos los demás usuarios el mensaje junto al nombre del autor del comentario.    

- **Salas de equipo de trabajo:** Un usuario de LiveCoding puede crear una sala de desarrollo en donde se generará un código el cual podrá compartir con las personas que desee que editen su código.

### Historias de Usuario

Las historias de usuario se pueden visualizar ingresando en el siguiente link.

- https://tree.taiga.io/project/jose-gamboa-livecoding/backlog

## 1.4 Atributos de calidad

### Disponibilidad

### Mantenibilidad

Resultados de análisis de calidad de código con la herramienta SonarCloud:

[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=CodeTeamARSW_Live-Coding&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=CodeTeamARSW_Live-Coding&metric=bugs)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=CodeTeamARSW_Live-Coding&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=CodeTeamARSW_Live-Coding&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=CodeTeamARSW_Live-Coding&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

[![SonarCloud](https://sonarcloud.io/images/project_badges/sonarcloud-black.svg)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

### Seguridad

## 1.4 Descripción

A continuación, se presentan una serie de diagramas que permiten visualizar y comprender la arquitectura de la aplicación LiveCoding. 

## Diagramación


### Edición de archivos concurrentes

+ **Diagrama de Actividades Edición de Archivos**

![Diagrama de Actividades Edición de Archivos](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20de%20actividades%20File.png)

+ **Diagrama de Actividades Envío de mensajes del Chat**

![Diagrama de Actividades Mensajes de Chat](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20de%20actividades%20Chat.png)

+ **Diagrama de Actividades Envío de comentarios**

![Diagrama de Actividades envío de comentarios](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20de%20actividades%20Comentario.png)


+ **Diagrama de Despliegue**

![Diagrama de Despliegue](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20de%20despliegue.png)

+ **Diagrama de componentes**

![Diagrama de componentes](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20de%20componentes.png)




## 1.5 Descripción de la arquitectura y del Stack de tecnologías utilizado

## Capas

+   Aplicación
+   Presentación
+   Persistencia

**Capa de aplicación:** En la capa de aplicación se utilizaron las siguientes tecnologías:

+   Java : Java es una tecnología empleada para el desarrollo de aplicaciones que convierten a la Web en un elemento más interesante y útil. Empleamos este lenguaje de programación para el desarrollo de la aplicación de LiveCoding.

+   Maven : Maven es una herramienta de software para la gestión y construcción de proyectos. Este fue empleado para la construcción y administración de nuestro proyecto de inicio a fin.

+   Spring Boot: SpringBoot es un modulo del proyecto de Spring que fue creado para simplificar el desarrollo de aplicaciones con Spring Framework. Dispone de una infraestructura para el desarrollo de aplicaciones en una plataforma de lenguaje Java de código abierto.

+  JPA: JPA (Java Persistence API) proporciona un mecanismo para gestionar la persistencia y la correlación relacional de objetos. Este fue implementado para el manejo de las diferentes consultas a la base de datos.

**Capa de presentación:**

+   HTML: HTML es un lenguaje de marcado que permite indicar la estructura de un documento mediante etiquetas. Este fue usado para la estructura básica de las diferentes vistas de la aplicación.

+   CSS: CSS es un lenguaje que permite dar estilo a los archivos html. CSS fue empleado para dar estilo y posicionar visualmente las diferentes interfaces. 

+ JavaScript:  JavaScript es el lenguaje de programación encargado de dotar de mayor interactividad y dinamismo a las páginas web. Este fue usado para las interacciones del usuario y para la conexión con el servidor de la capa de aplicación.

**Capa de persistencia:** 

+   PostgreSQL: Postgrest es un sistema gestor de bases de datos relacionales. Fue usado para la persistencia de la información correspondiente al proyecto.

+ Azure Cosmos DB: Azure Cosmos DB es un servicio de base de datos NoSQL totalmente gestionado para el desarrollo de aplicaciones modernas. Esta es implementada para el almacenamiento de Logs del sistema.
