

\# Portal de análisis comercial



Proyecto desarrollado para el Examen práctico 3 de Herramientas de Software en la Nube.



\## Descripción



Portal web diseñado para mostrar indicadores de ventas y demanda comercial. El proyecto utiliza Docker para ejecutar la aplicación mediante contenedores independientes.



\## Tecnologías utilizadas



\- HTML5

\- Docker

\- Nginx

\- Git

\- GitHub

\- Kubernetes (diseño de arquitectura)



\## Archivos del proyecto



\- `index.html`: página principal del portal.

\- `Dockerfile`: instrucciones para construir la imagen Docker.

\- `arquitectura.md`: propuesta de arquitectura con Kubernetes.



\## Ejecución



Construir la imagen:



```bash

docker build -t portal-comercial:217O01834 .

```



Ejecutar el primer contenedor:



```bash

docker run -d --name portal1 -p 8081:80 portal-comercial:217O01834

```



Ejecutar el segundo contenedor:



```bash

docker run -d --name portal2 -p 8082:80 portal-comercial:217O01834

```



Acceder desde el navegador:



\- http://localhost:8081

\- http://localhost:8082



\## Autor



Matrícula: 217O01834

Grupo: 08AS



