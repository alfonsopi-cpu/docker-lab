# Practica Docker Alfonso Ballesteros

# Tarea 1 Creando imágenes
## Paso 1
Ejecuta un contenedor basado en la imagen:
Ubuntu
```
docker run ubuntu 
```

 
 ![Image](./imgs/Tarea-01-1-run-pull-ubuntu.jpg)

Accede a la terminal del contenedor.
Ejecucion interactiva

```
docker run -it ubuntu 
```

![Image](./imgs/Tarea-01-2-ejecucion-interactiva.jpg)

Instala curl:
```
apt-get update
```
![Image](./imgs/Tarea-01-2-ejecucion-interactiva-aptget-update.jpg)

```
apt-get install curl
```

![Image](./imgs/Tarea-01-3-install-curt.jpg)
 
Comprueba que funciona:
curl --version

![Image](./imgs/Tarea-01-4-curl-version.jpg)

 

## Pregunta  ¿Con qué comando podrías guardar los cambios del contenedor como una nueva imagen?

El comando es:
```
docker commit <container_id> <nombre_imagen>

docker commit abc123 mi-ubuntu-con-curl
```

![Image](./imgs/Tarea-01-4-history.jpg)


Esto crea una nueva imagen con los cambios que hiciste dentro del contenedor (como haber instalado curl).

![Image](./imgs/Tarea-01-5-1-Creacion-dockerfile.jpg)



## Paso 2 --- Dockerfile
Crea un Dockerfile que haga lo mismo automáticamente.
![Image](./imgs/Tarea-01-5-2-Creacion-imagen-build.jpg)

Probando La Imagen
![Image](./imgs/Tarea-01-5-3-Probando-imagen.jpg)

Ejemplo:
FROM ubuntu
RUN apt-get update && apt-get install -y curl



 Construye la imagen y ejecuta un contenedor.


Comprueba que curl está instalado.

## Pregunta ¿Qué comando permite ver las capas de una imagen Docker?
El comando es:
docker history <nombre_imagen>

Ejemplo:
```
docker history ubuntu
```

Esto te muestra todas las capas que forman la imagen, incluyendo los comandos usados para crearlas.



# Tarea 2. Limpiando imágenes (opcional)
## Crea un Dockerfile basado en:
ubuntu
Construye la imagen.
 ![Image](./imgs/Tarea-02-1-nuevo-docker-file-con-wget.jpg)


## 2 Después modifica el Dockerfile para instalar:
curl
después wget

```
FROM ubuntu
RUN apt-get update && apt-get install -y curl wget 

```
![Image](./imgs/Tarea-02-2-Creacion-imagen-wget-build.jpg)

## 3 Construye la imagen en cada cambio.

## 4 Lista las imágenes:
```
docker images
```

![Image](./imgs/Tarea-02-3-docker-images.jpg)
 
## Pregunta: ¿Qué ocurre con las imágenes anteriores?
No desaparecen.  Docker las mantiene todas, pero: Las versiones antiguas quedan como imágenes “dangling” (sin etiqueta)


# Tarea 3 Volúmenes persistentes

## 1. Ejecuta un contenedor de   postgres
Usa un volumen Docker montado en:  /var/lib/postgresql/data

![Image](./imgs/Tarea-03-1-doker-volume.jpg)
![Image](./imgs/Tarea-03-2-2-error-en-exec.jpg)
![Image](./imgs/Tarea-03-2-3-logs-y-eliminacion-para-hacerlo-de-nuevo.jpg)
![Image](./imgs/Tarea-03-2-4-docker-postgres-modificado-anterior-da-error.jpg)

Creo el volumen 
docker volume create pgdata

Creo el contendor con la imagen postgres

ojo he tenido que cambiar /var/lib/postgresql/data a /var/lib/PostgreSQL por error en la versión de la imagen

```docker run -d   --name postgres1   -e POSTGRES_PASSWORD=admin   -e POSTGRES_USER=admin   -e POSTGRES_DB=testdb   -v pgdata:/var/lib/postgresql   postgres```

![Image](./imgs/Tarea-03-2-docker-postgres.jpg)


## 2. Conéctate a la base de datos y Crear tabla la siguiente tabla 

```
docker exec -it postgres1 psql -U admin -d testdb
```

Crea la tabla:

```sql
CREATE TABLE items (
 id SERIAL PRIMARY KEY,
 name TEXT
);
```
## 3.Inserta un registro:

```
INSERT INTO items(name) VALUES ('item1');
```


![Image](./imgs/Tarea-03-3-exec.jpg)


Comprobación con un select 

![Image](./imgs/Tarea-03-4-ejecucion-BD.jpg)

## 4. Stop 
Para el contenedor y Elimina el contenedor
```
testdb=# docker stop postgres1
testdb-# docker rm postgres1
```

![Image](./imgs/Tarea-03-5-stop-y-rm.jpg)


## 5.  nuevo contenedor
Crea un nuevo contenedor usando el mismo volumen y Comprueba que los datos siguen existiendo.

docker run -d   --name postgres_NUEVO   -e POSTGRES_PASSWORD=admin   -e POSTGRES_USER=admin   -e POSTGRES_DB=testdb   -v pgdata:/var/lib/postgresql   postgres

Vuelvo a conectar
docker exec -it postgres_NUEVO  psql -U admin -d testdb

ejecuto sql y compruebo un item de antes 
testdb=# SELECT * FROM items;

![Image](./imgs/Tarea-03-6-Recreacion-nuevo-concexion-y-consulta.jpg)


# Tarea 4 Volúmenes persistentes Bind mounts 

## Crea un archivo en tu máquina: 
index.html
Ejemplo:
<h1>Hola Docker</h1>


 
# Ejecuta un contenedor nginx:
mapea el puerto 80 
monta el archivo en:	/usr/share/nginx/html/index.html
docker run -d   --name nginx-bind   -p 80:80   -v "C:\Users\usuario\Desktop\Practica Docker tareaBind:/usr/share/nginx/html"  nginx
Ojo me ha dado muchos problemas pq de primeras estaba usando la barra \ para la ruta en Windows pero hay que usar la de Linux /
![Image](./imgs/Tarea-04-1-creo-el-nginx-y-compruebo-la-conexion.jpg)

![Image](./imgs/Tarea-04-2-localhost.jpg)
 
# Abre el navegador.
http://localhost/index.html

#Pregunta:  
¿Qué ocurre si modificas el archivo index.html en tu máquina?
Pues como están conectados que también se modifica en tiempo real 

![Image](./imgs/Tarea-04-3-localhost-modificacion-windows.jpg)

# Tarea 5. Auditando volúmenes (opcional) 
# Investiga: ¿Qué comando permite ver dónde guarda Docker los datos de un volumen?

El comando es: docker volume inspect <nombre_volumen>
En Nuestro caso   docker volume inspect pgdata
Verás algo así:
```
[
    {
        "CreatedAt": "2026-04-29T15:23:55Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/pgdata/_data",
        "Name": "pgdata",
        "Options": null,
        "Scope": "local"
    }
]
```
En Windows es es la ruta dentro de la VM de Docker asi que no lo podemos ver directamente desde el explorador


![Image](./imgs/Tarea-05-1-docker-volume-inspect.jpg)


# Tarea 6. Creando redes privadas

# 1. Crea una red llamada:my-net
 `` docker network create my-net ``
 
# 2. Arranca dos contenedores ubuntu en esa red.
```
docker run -dit --name ubuntu1 --network my-net ubuntu

docker run -dit --name ubuntu2 --network my-net ubuntu
```

![Image](./imgs/Tarea-06-1-red-y-ubuntus.jpg)

# 3. Instala ping si es necesario. 
```
docker exec -it ubuntu1 bash
apt-get update
apt-get install -y iputils-ping
```
![Image](./imgs/Tarea-06-2-instalndo-ping.jpg)


# 4. Desde un contenedor intenta hacer: ping otro_contenedor

```
ping ubuntu2
```

![Image](./imgs/Tarea-06-3-pings-entre-ubuntus.jpg)

 
# Pregunta ¿Los contenedores pueden comunicarse entre sí?

Sí pq están en la misma red (my-net) y además Docker tiene DNS interno (por eso pilla ubuntu2) 

PING ubuntu2 (172.18.0.3): 56 data bytes
64 bytes from ubuntu2: icmp_seq=1 ttl=64 time=0.1 ms

Tambien se puede hacer con la ip por supuesto 
ping 172.18.0.3

![Image](./imgs/Tarea-06-4-ping-ips.jpg)

# Tarea 7. Red none
![Image](./imgs/Tarea-07-1-red-none.jpg)

 Investiga: ¿Para qué serviría ejecutar un contenedor con red: none

docker run -it --network none ubuntu

El contenedor arranca sin red: No tiene IP, No tiene acceso a internet,  No puede comunicarse con otros contenedores,  Solo tiene localhost (loopback)


# Tarea 8. Multi-network
## 1. Crea dos redes: secure-zone public-zone 
```
docker network create secure-zone
docker network create public-zone
```

![Image](./imgs/Tarea-08-1-crear-redes-y-conectar.jpg)
![Image](./imgs/Tarea-08-2-comprobacion.jpg)


## 2. Arranca un contenedor en public-zone. 

## 3. Pregunta: ¿Puedes conectarlo también a secure-zone? 
 Sí. Un contenedor puede estar en varias redes a la vez.

## 4. ¿Qué comando usarías?
```
docker network connect secure-zone mi-contenedor
```

## 5. Comprobación

```
docker network inspect secure-zone
```

# Tarea 9. Docker Compose --- Compartiendo volúmenes 

## 1. Crea un fichero docker-compose.yml  

Con dos servicios. Servicio Writer que Debe: 
• montar un volumen en /app/logs 
• escribir un timestamp cada 30 segundos 
Servicio Reader que Debe: 
• montar el volumen en modo solo lectura 
• mostrar el contenido en consola

Este es el archivo que debemos lanzar 

```
version: '3.8'

services:
  writer:
    image: ubuntu
    volumes:
      - logs-data:/app/logs
    command: >
      bash -c "while true; do date >> /app/logs/log.txt; sleep 30; done"

  reader:
    image: ubuntu
    volumes:
      - logs-data:/app/logs:ro
    command: >
      bash -c "tail -f /app/logs/log.txt"

volumes:
  logs-data: {}

```

![Image](./imgs/Tarea-09-1-dokercomposer.jpg)



## 2. Lo ejecuto 
```docker 
docker compose up
```

![Image](./imgs/Tarea-09-2-ejecucion.jpg)

# Tarea 9. Docker Compose Profiles 

# docker-compose.yml 
Crea un docker-compose.yml con:
    • postgres
    • pgadmin
Haz que pgadmin pueda conectarse a postgres.

'''
services:
  postgres:
    image: postgres
    container_name: postgres-db
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin
      POSTGRES_DB: testdb
    volumes:
      - pgdata:/var/lib/postgresql
    ports:
      - "5432:5432"

  pgadmin:
    image: dpage/pgadmin4
    container_name: pgadmin
    profiles:
      - completo
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@admin.com
      PGADMIN_DEFAULT_PASSWORD: admin
    ports:
      - "8080:80"
    depends_on:
      - postgres

volumes:
  pgdata: {}
'''
![Image](./imgs/Tarea-10-2-perfil-base.jpg)



# Crea dos perfiles:
Perfil completo Levanta:
    • postgres
    • pgadmin

![Image](./imgs/Tarea-10-3-interfaz-pgadmin.jpg)



Perfil base Levanta solo:
    • postgres

![Image](./imgs/Tarea-10-3-perfil-completo.jpg)

Como postgres no tiene profile, se levanta por defecto:
docker compose up -d postgres


docker compose up -d
Levantar perfil completo

docker compose --profile completo up -d
Entrar a pgAdmin

Abre:

http://localhost:8080

Login:
Email: admin@admin.com
Password: admin

Conectar pgAdmin a PostgreSQL

En pgAdmin, crea un servidor nuevo:

Host name/address: postgres
Port: 5432
Username: admin
Password: admin
Database: testdb

![Image](./imgs/Tarea-10-5-servicio.jpg)
