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

## 1.2 Funcionalidades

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


## 1.3 Alcance

 Con LiveCoding se busca brindar una poderosa herramienta de conexión y comunicación en la que los usuarios puedan realizar y visualizar sus aportes y los de sus compañeros en tiempo real permitiendo la creación de equipos de trabajo de hasta 10 usuarios.

## 1.4 Supuestos  

+ Los usuarios de LiveCoding compilan y ejecutan los proyectos realizados en ambientes externos.

+ Los usuarios de LiveCoding poseen una conexión estable y veloz, de esta forma no se presentarán inconsistencias debido a la latencia. 

+ Se asume que en los términos y condiciones de la aplicación el usuario autoriza el acceso a sus datos de conexión. 

## 1.5 Restricciones 

+ Los productos usados para el funcionamiento de la aplicación deben ser Microsoft Azure. 

+ La arquitectura planteada debe permitir escalar horizontalmente la aplicación. 

+ Se deben garantizar los atributos de calidad de Disponibilidad, Mantenibilidad y Seguridad.

    ## 1.5.1 Atributos de calidad

    ### **Disponibilidad**
    Se debe garantizar una alta disponibilidad de la aplicación, para esto se emplea un LoadBalancer de Azure junto a dos máquinas vistuales que ejecutan la aplicación. (Ver diagrama de despliegue)

    | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de respuesta |
    | -- | -- | -- | -- | -- | -- |
    | VM donde se encuentra el servicio  | Caída del servicio  | Proceso de la aplicación | De ejecución |Migración del servicio a otra de las VM disponibles | Tiempo de recuperación del servicio |


    ### **Mantenibilidad**

    Se debe garantizar la mantenibilidad de la aplicación, para esto se implementa una inspección continúa del código estático de la aplicación mediante la herramienta de SonarCloud en donde se válida que no se presenten bugs, vulnerabilidades entre otros. Esta herramienta se integra al ciclo de integración continúa que se realiza mediante CircleCI.

    | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de respuesta |
    | -- | -- | -- | -- | -- | -- |
    | Código fuente de la aplicación | Despliegue de la aplicación | Proceso de análisis del código fuente | De **despliegue** | Inspección del código fuente en la integración continua | Métricas de calidad para cada uno de los aspectos |

    **CircleCI:**

    [![CircleCI](https://circleci.com/gh/CodeTeamARSW/Live-Coding/tree/master.svg?style=svg)](https://app.circleci.com/pipelines/github/CodeTeamARSW/Live-Coding?filter=all)

   
    Resultados de análisis de calidad de código con la herramienta **SonarCloud**:

    [![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=CodeTeamARSW_Live-Coding&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

    [![Bugs](https://sonarcloud.io/api/project_badges/measure?project=CodeTeamARSW_Live-Coding&metric=bugs)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

    [![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=CodeTeamARSW_Live-Coding&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

    [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=CodeTeamARSW_Live-Coding&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

    [![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=CodeTeamARSW_Live-Coding&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

    [![SonarCloud](https://sonarcloud.io/images/project_badges/sonarcloud-black.svg)](https://sonarcloud.io/summary/new_code?id=CodeTeamARSW_Live-Coding)

    ### **Seguridad**

    Se debe garantizar la trazabilidad y no repudio de las actividades realizadas por los usuarios en la aplicación. Para esto se tiene un sistema de Logs el cual por cada evento que se presenta en la aplicación es guardado en la base de datos mediante la ejecución de un hilo para evitar afectar el rendimiento de la aplicación. 

    | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de respuesta |
    | -- | -- | -- | -- | -- | -- |
    | Usuario de la aplicación con intenciones maliciosas  |Intento de alterar o modificar proyectos ingresandoa la sala sin autenticarse en la aplicación.  | Proyectos almacenados en la base de dato | De ejecución |Migración del servicio a otra de las VM disponibles | Identificación de los atributos de la red desde donde se esta intentando realizar la conexión de manera inmediata.

## 1.6 Decisiones arquitectónicas

+ Los productos de Microsoft Azure usados son:
    - Azure Load Balancer: Distribuye el tráfico de las peticiones de ejecucción de la aplicación.
    - Azure Virtual Machine: Se hace uso de dos máquinas virtuales para ejecutar la aplicación y garantizar la prestabilidad del servicio.
    - Azure DataBase for PostgreSQL: Base de datos relacional donde se almacenan los datos de la aplicación. 
+ Se implementa un estilo arquitectónico de API-REST con un nivel de madurez 3.   
+ Se hace uso del patrón MVN(Modelo-Vista-Controlador) mediante el framework de Spring para la construcción de la aplicación. 
+ Para garantizar el real-time de la aplicación en la edición de archivos, mensajes del chat y comentarios se hace uso del módulo de STOMP para el aprovechamiento y configuración de los tópicos. 
+ Se implementa una base de datos relacional para garantizar la persistencia y almacenar los datos de usuarios, salas, mensajes y logs de eventos. Los comentarios no se hacen persistentes.    
+ La descripción del stack de tecnologías usado en cada capa puede verse en el númeral ***1.8 Descripción de la arquitectura y del Stack de tecnologías utilizado.***

## 1.7 Descripción de los diagramas

A continuación, se presentan una serie de diagramas que permiten visualizar y comprender la arquitectura de la aplicación LiveCoding.

## Diagramación

### Diagrama de conceptos

![Diagrama E-R](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/DiagramaDeConceptos.png)

Los colores especifican los CRUDs implementados para la construcción. 

### Diagrama E-R

![Diagrama E-R](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20E-R.png)

### Edición de archivos concurrentes

+ **Diagrama de Actividades Edición de Archivos**

![Diagrama de Actividades Edición de Archivos](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20de%20actividades%20File.png)

+ **Diagrama de Actividades Envío de mensajes del Chat**

![Diagrama de Actividades Mensajes de Chat](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20de%20actividades%20Chat.png)

+ **Diagrama de Actividades Envío de comentarios**

![Diagrama de Actividades envío de comentarios](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20de%20actividades%20Comentario.png)

+ **Diagrama de componentes**

![Diagrama de componentes](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20de%20componentes.png)


+ **Diagrama de Despliegue**

![Diagrama de Despliegue](https://github.com/CodeTeamARSW/Live-Coding/blob/master/img/Diagrama%20de%20despliegue.png)


## 1.8 Descripción de la arquitectura y del Stack de tecnologías utilizado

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

## 1.9 Conclusiones

En el presente documento se presentó la arquitectura para la aplicación web LiveCoding. Esta aplicación responde a la necesidad de la codificación en tiempo real para equipos u estudiantes de desarrollo. Considerando el requerimiento de un servicio on-line, se propone un sistema basado en una aplicación web.

Para esto la arquitectura de software que se presenta esta basada en el patrón de diseño Model-View-Controler (MVC) apoyado por servicios cloud suministrados por Microsoft Azure. La decisión de desplegar el aplicativo en la nube surge a partir de la necesidad de tener una alta disponibilidad debido a la finalidad de la aplicación, aunque por restricciones de tiempo los requisitos de implementación no fueron satisfechos, por ende la culminación de este requisito será cubierto en futuras actualizaciones.

En cuanto al aspecto de seguridad se cumple con los requerimientos de no repudio y/o trazabilidad especificados. Esto se logra a través del sistema de Logs personalizados e implementados por el equipo de desarrollo. De igual manera la inspección de código estático como requisito para el atributo de Mantenibilidad evidencia las prácticas de seguridad implementadas en el desarrollo de la aplicación teniendo como resultado un código libre de vulnerabilidades o bugs que puedan llegar a afectar la disponibilidad, integridad o la confidencialidad de la aplicación en general.


