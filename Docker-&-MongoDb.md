## Intro
* Docker : Permite crear contenedores de diferentes aplicaciones y sistemas en imágenes
* MongoDB : Base de de datos NoSql en el que datos se guardan en sistemas muy similares a objetos JSON, podemos ejecutar código JavaScript en la base de
datos
## instalación Docker:
* ir la web https://www.docker.com/ y seguir los pasos según el SO.

## instalación MongoDB:
Descargar imagen de mongo directamente de docker-hub.
* docker run –d –p 27017:27017 --name mongo mongo:3.4.2
crea la imagen y el contenedor

## Configuración y acceso:
1. lanzar comando-> docker run –it mongo mongo
Lanza el servicio de docker con la imagen de mongo corriendo

2. lanzar comando->docker exec -it IdDelContenedor mongo admin

ya estaríamos dentro de la base de datos dockerizada 

