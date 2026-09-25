Guía paso a paso para llevar un proyecto que ya funciona con Docker / Docker Compose desde nuestro computador local hacia una instancia Amazon EC2, ejecutarlo en la nube y permitir el acceso desde Internet.

---

📌 1. ¿Qué vamos a construir?

Partimos de un proyecto que ya tenemos Dockerizado:

Mi-Proyecto/
│
├── Dockerfile
├── docker-compose.yml
├── backend/
├── frontend/
└── ...

Localmente podemos ejecutar:

docker compose up

y nuestra aplicación funciona en nuestro computador.

Ahora queremos llevarla a AWS:

                    INTERNET
                       │
                       ▼
                🌐 Public IP
                       │
                       ▼
               🛡️ Security Group
                       │
                       ▼
                 ☁️ AWS EC2
                       │
                    Docker
                       │
              Docker Compose
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
      Frontend      Backend      Database

🎯 Objetivo

Al finalizar tendremos:

- Una instancia EC2 con Ubuntu.
- Docker instalado.
- Docker Compose funcionando.
- Nuestro proyecto descargado desde GitHub.
- Los contenedores ejecutándose en EC2.
- Los puertos necesarios configurados en AWS.
- La aplicación accesible desde Internet.

---

🧠 2. Antes de comenzar: conceptos importantes

☁️ ¿Qué es EC2?

Amazon EC2 (Elastic Compute Cloud) permite crear servidores virtuales en AWS.

En términos sencillos:

«EC2 es un computador/servidor virtual que alquilamos en la nube.»

En nuestro caso, EC2 será el lugar donde ejecutaremos Docker.

---

🐳 ¿Qué es Docker?

Docker permite empaquetar una aplicación junto con sus dependencias y ejecutarla dentro de un contenedor.

Podemos verlo así:

Código
   +
Dependencias
   +
Configuración
       │
       ▼
   🐳 Container

Docker responde:

«¿Cómo empaqueto y ejecuto mi aplicación?»

---

🧩 ¿Qué es Docker Compose?

Docker Compose permite definir y ejecutar varios servicios relacionados.

Por ejemplo:

docker-compose.yml

    ┌───────────────┐
    │   Frontend    │
    └───────────────┘
             │
    ┌───────────────┐
    │    Backend    │
    └───────────────┘
             │
    ┌───────────────┐
    │   Database    │
    └───────────────┘

En lugar de iniciar cada contenedor manualmente, podemos ejecutar:

docker compose up

Compose se encarga de levantar los servicios definidos en el archivo.

---

🛡️ ¿Qué es un Security Group?

Un Security Group funciona como un firewall para nuestra instancia EC2.

Controla qué conexiones pueden llegar al servidor.

Por ejemplo:

Internet
   │
   ▼
Security Group
   │
   ├── SSH : 22  ✅
   ├── HTTP: 80  ✅
   └── Otros      ❌
   │
   ▼
  EC2

---

🏗️ 3. Arquitectura que vamos a utilizar

Nuestra arquitectura básica será:

                    👨‍💻 Usuario
                         │
                         │ HTTP / HTTPS
                         ▼
                    Internet
                         │
                         ▼
                🛡️ Security Group
                         │
                         ▼
                  ☁️ EC2 Ubuntu
                         │
                       Docker
                         │
                 Docker Compose
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
         Frontend                Backend
              │                     │
              └──────────┬──────────┘
                         │
                         ▼
                     Database

«Esta arquitectura es adecuada para un laboratorio o proyecto pequeño. Para sistemas de producción pueden utilizarse servicios adicionales como Load Balancers, ECS, RDS, ECR, etc.»

---

🟢 4. Crear la instancia EC2

Ingresamos a la consola de AWS y buscamos:

EC2 → Instances → Launch instance

---

4.1 Name

Colocamos:

EC2-Docker-Server

El nombre solamente sirve para identificar nuestra instancia.

---

4.2 AMI

Seleccionamos:

Ubuntu Server

La AMI es la imagen/plantilla utilizada para crear nuestra máquina.

🧠 Recordatorio

AMI
 ↓
Sistema operativo + configuración inicial
 ↓
EC2

Para este tutorial utilizaremos Ubuntu porque es cómodo para trabajar con Docker y tiene amplia documentación.

---

4.3 Instance Type

Seleccionamos una instancia pequeña apropiada para pruebas o laboratorio.

Por ejemplo:

t3.micro

si está disponible y es adecuada para nuestra cuenta.

Debemos revisar siempre las condiciones actuales de precios y elegibilidad de nuestra cuenta antes de lanzar una instancia.

¿Qué determina el Instance Type?

Principalmente:

- CPU
- RAM
- rendimiento
- características de red
- costo

🧠 Regla

«Instance Type = potencia de nuestro servidor.»

---

4.4 Key Pair

Creamos una nueva Key Pair:

Name:
EC2-Docker-Key

Formato:

.pem

AWS descargará un archivo parecido a:

EC2-Docker-Key.pem

⚠️ IMPORTANTE

Esta clave es privada.

No debemos:

- subirla a GitHub;
- compartirla;
- enviarla públicamente;
- incluirla dentro del proyecto.

La utilizaremos para conectarnos mediante SSH.

🧠 Regla

«Key Pair = credencial para conectarnos de forma segura a la instancia.»

---

4.5 Network Settings

Para un laboratorio sencillo podemos utilizar:

VPC:
Default VPC

Subnet:
Default subnet

También necesitamos una dirección IP pública para poder conectarnos desde nuestro computador.

Activamos:

Auto-assign Public IP: Enable

---

4.6 Security Group

Creamos un Security Group:

EC2-Docker-SG

SSH — Puerto 22

Agregamos:

Type: SSH
Port: 22
Source: My IP

Esto permite que nuestra dirección IP pueda conectarse mediante SSH.

¿Por qué My IP?

Porque no necesitamos permitir conexiones SSH desde cualquier lugar.

Evitemos, cuando no sea necesario:

0.0.0.0/0

para SSH.

---

HTTP — Puerto 80

Si nuestra aplicación utilizará HTTP directamente desde Internet:

Type: HTTP
Port: 80
Source: Anywhere IPv4

Podemos utilizarlo para una aplicación web o Nginx.

---

HTTPS — Puerto 443

Si posteriormente configuramos HTTPS:

Type: HTTPS
Port: 443
Source: Anywhere IPv4

Para este laboratorio básico no es obligatorio.

---

4.7 Storage

Podemos utilizar el almacenamiento predeterminado para el laboratorio.

Por ejemplo:

8 GiB
gp3

🧠 Regla

«EBS = almacenamiento/disco de nuestra instancia EC2.»

---

🚀 5. Lanzar la instancia

Revisamos:

Name:
EC2-Docker-Server

AMI:
Ubuntu Server

Instance Type:
Instancia pequeña apropiada

Key Pair:
EC2-Docker-Key

Security Group:
EC2-Docker-SG

Public IP:
Enabled

Después seleccionamos:

Launch instance

Esperamos hasta que el estado aparezca como:

Running

---

🔐 6. Conectarnos a EC2 mediante SSH

Seleccionamos nuestra instancia y hacemos:

Connect → SSH client

AWS nos mostrará las instrucciones correspondientes.

Una conexión típica será:

ssh -i "EC2-Docker-Key.pem" ubuntu@TU_IP_PUBLICA

Por ejemplo:

ssh -i "EC2-Docker-Key.pem" ubuntu@54.xxx.xxx.xxx

La primera vez puede aparecer:

Are you sure you want to continue connecting?

Respondemos:

yes

Si la conexión funciona veremos algo parecido a:

ubuntu@ip-172-31-xx-xx:~$

🎉 Ya estamos dentro de nuestro servidor EC2.

---

🧪 7. Verificar que estamos dentro de EC2

Podemos ejecutar:

whoami

Resultado esperado:

ubuntu

También:

hostname

Y:

uname -a

Estos comandos nos permiten comprobar que estamos trabajando dentro del servidor remoto.

---

🔄 8. Actualizar Ubuntu

Ejecutamos:

sudo apt update

Después:

sudo apt upgrade -y

Esto actualiza los paquetes del sistema.

---

🐳 9. Instalar Docker

Instalamos Docker:

sudo apt install docker.io -y

Comprobamos la instalación:

docker --version

Deberíamos obtener una respuesta similar a:

Docker version XX.X.X

---

▶️ 10. Iniciar Docker

Activamos Docker para que se inicie automáticamente:

sudo systemctl enable docker

Iniciamos el servicio:

sudo systemctl start docker

Comprobamos su estado:

sudo systemctl status docker

Debemos encontrar:

Active: active (running)

Para salir de la pantalla de estado podemos presionar:

q

---

🧩 11. Verificar Docker Compose

En versiones modernas de Docker utilizamos:

docker compose

Comprobamos:

docker compose version

Si aparece la versión de Docker Compose, estamos listos.

---

📦 12. Instalar Git

Necesitamos Git para descargar nuestro proyecto:

sudo apt install git -y

Comprobamos:

git --version

---

📥 13. Descargar nuestro proyecto

Si nuestro proyecto está en GitHub:

git clone https://github.com/USUARIO/REPOSITORIO.git

Por ejemplo:

git clone https://github.com/usuario/mi-proyecto.git

Después:

ls

Entramos al proyecto:

cd mi-proyecto

Y verificamos su contenido:

ls

Deberíamos encontrar nuestro archivo:

docker-compose.yml

o:

compose.yaml

---

🔎 14. Revisar Docker Compose antes de ejecutarlo

Antes de levantar los contenedores, ejecutamos:

docker compose config

Este comando permite verificar que Docker Compose puede interpretar correctamente nuestra configuración.

Si no hay errores importantes, continuamos.

---

🚀 15. Levantar los contenedores

Ahora sí:

docker compose up -d

¿Qué significa "-d"?

Significa:

Detached

Los contenedores se ejecutan en segundo plano y podemos continuar utilizando nuestra terminal.

También existe:

docker compose up

pero en ese caso veremos los logs directamente en la terminal.

---

🔍 16. Comprobar los contenedores

Ejecutamos:

docker compose ps

Podemos obtener algo parecido a:

NAME          STATUS
frontend      Up
backend       Up
database      Up

También podemos utilizar:

docker ps

para visualizar los contenedores activos.

---

📋 17. Revisar los logs

Si un contenedor presenta problemas:

docker compose logs

Para revisar solamente un servicio:

docker compose logs backend

Podemos seguir los logs en tiempo real:

docker compose logs -f

Para salir:

Ctrl + C

---

🌐 18. Entender los puertos

Esta parte es MUY importante.

Supongamos que nuestro "docker-compose.yml" contiene:

services:

  backend:
    build: ./backend
    ports:
      - "8080:8080"

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"

La estructura:

"8080:8080"

significa:

PUERTO DEL HOST : PUERTO DEL CONTENEDOR

Por lo tanto:

EC2 : 8080
     │
     ▼
Container : 8080

Y:

EC2 : 3000
     │
     ▼
Container : 3000

---

🛡️ 19. Configurar los puertos en AWS

Aquí debemos recordar algo:

«Docker puede tener un puerto publicado, pero AWS todavía puede bloquear el tráfico.»

Por ejemplo:

Internet
   │
   ▼
Security Group
   │
   │ ¿Está permitido el puerto?
   ▼
EC2
   │
   ▼
Docker
   │
   ▼
Container

Si nuestro frontend utiliza:

3000

podemos agregar temporalmente al Security Group:

Type: Custom TCP
Port: 3000
Source: My IP

Esto permite probar la aplicación desde nuestro computador.

---

🌎 20. Acceder a nuestra aplicación

Supongamos que nuestra EC2 tiene:

Public IPv4:
54.xxx.xxx.xxx

Y nuestro frontend utiliza:

3000

Entonces podemos probar:

http://54.xxx.xxx.xxx:3000

Si todo está correctamente configurado, deberíamos ver nuestra aplicación.

---

⚠️ 21. Si Docker funciona pero la página NO abre

Esto es un problema muy común.

Podemos tener:

docker compose ps

y ver:

frontend   Up

pero no poder abrir la página.

Debemos revisar varias cosas.

---

21.1 ¿El puerto está publicado?

Ejecutamos:

docker ps

Buscamos algo como:

0.0.0.0:3000->3000/tcp

Esto indica que el puerto está publicado en el host.

---

21.2 ¿El Security Group permite el puerto?

En AWS:

EC2
 ↓
Security Groups
 ↓
Inbound rules

Debemos comprobar que el puerto correspondiente esté permitido.

---

21.3 ¿La aplicación escucha en "0.0.0.0"?

Una aplicación dentro del contenedor no debería escuchar solamente en:

127.0.0.1

Para muchos servidores web necesitamos que escuche en:

0.0.0.0

Por ejemplo, en una aplicación Node.js:

app.listen(3000, '0.0.0.0');

---

🔐 22. Variables de entorno

Muchos proyectos necesitan variables como:

DATABASE_URL
JWT_SECRET
API_KEY
PORT

No debemos colocar secretos directamente en GitHub.

Podemos crear un archivo ".env" en EC2:

nano .env

Por ejemplo:

DATABASE_URL=...
JWT_SECRET=...
API_KEY=...

Guardamos el archivo.

Después podemos ejecutar:

docker compose up -d

si nuestro "docker-compose.yml" está configurado para utilizar esas variables.

⚠️ Importante

El archivo ".env" que contiene secretos debe estar incluido en ".gitignore".

Ejemplo:

.env

---

🔄 23. ¿Qué ocurre cuando modifico mi código?

Supongamos que hacemos cambios localmente y los subimos a GitHub.

En EC2 podemos actualizar el proyecto:

git pull

Si cambió la imagen o el código que necesita reconstrucción:

docker compose up -d --build

Esto reconstruye las imágenes necesarias y vuelve a levantar los servicios.

---

🛑 24. Detener los contenedores

Para detener la aplicación:

docker compose down

Esto detiene y elimina los contenedores creados por Compose.

Después podemos volver a iniciarlos:

docker compose up -d

---

🔄 25. Flujo completo

Una vez configurado todo, el flujo normal será:

                 👨‍💻 DESARROLLO
                       │
                       ▼
                    GitHub
                       │
                       │ git pull
                       ▼
                ☁️ EC2 Ubuntu
                       │
                       ▼
                     Docker
                       │
                       ▼
                Docker Compose
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
      Frontend      Backend      Database
          │            │
          └──────┬─────┘
                 │
                 ▼
          Security Group
                 │
                 ▼
              Internet
                 │
                 ▼
              👤 Usuario

---

🧠 26. ¿Qué hace cada tecnología?

Tecnología| Función
GitHub| Almacena nuestro código
EC2| Proporciona el servidor virtual
Ubuntu| Sistema operativo del servidor
Docker| Ejecuta aplicaciones en contenedores
Docker Compose| Administra múltiples servicios
EBS| Almacenamiento de EC2
Security Group| Controla el tráfico hacia EC2
Public IP| Permite encontrar el servidor desde Internet
SSH| Permite administrar EC2 remotamente

---

🎯 27. La idea clave

Es importante entender que Docker y EC2 no hacen lo mismo.

Docker responde:

«¿Cómo empaqueto y ejecuto mi aplicación?»

EC2 responde:

«¿Dónde voy a ejecutar mi aplicación?»

Por eso podemos tener:

Docker
   +
EC2
   =
Aplicación Dockerizada ejecutándose
en un servidor de AWS

---

🎤 28. Explicación corta para una presentación

Podemos explicarlo de esta manera:

«"Nuestro proyecto ya está dockerizado, por lo que tenemos una forma consistente de ejecutar nuestra aplicación. EC2 nos proporciona una máquina virtual en AWS. Primero creamos la instancia, nos conectamos mediante SSH, instalamos Docker, descargamos nuestro proyecto desde GitHub y ejecutamos Docker Compose. Finalmente configuramos el Security Group para permitir únicamente los puertos que necesitamos exponer."»

---

🚨 29. Checklist antes de decir "funciona"

AWS

- [ ] Instancia EC2 creada.
- [ ] Instancia en estado "Running".
- [ ] Ubuntu instalado.
- [ ] Public IP disponible.
- [ ] Key Pair guardada.
- [ ] Security Group configurado.

EC2

- [ ] SSH funcionando.
- [ ] Docker instalado.
- [ ] Docker activo.
- [ ] Docker Compose funcionando.
- [ ] Git instalado.
- [ ] Proyecto descargado.

Docker

- [ ] "docker-compose.yml" correcto.
- [ ] "docker compose config" sin errores.
- [ ] "docker compose up -d" ejecutado.
- [ ] Contenedores en estado "Up".
- [ ] Puertos correctamente publicados.

Internet

- [ ] Security Group permite el puerto necesario.
- [ ] Aplicación escucha en la interfaz adecuada.
- [ ] Public IP correcta.
- [ ] URL/puerto correcto.

---

🏁 30. Comandos esenciales

Una vez configurado el servidor, estos serán los comandos que más utilizarás:

# Conectarse a EC2
ssh -i "EC2-Docker-Key.pem" ubuntu@TU_IP

# Actualizar sistema
sudo apt update

# Ver Docker
docker --version

# Ver Compose
docker compose version

# Descargar proyecto
git clone URL_DEL_REPOSITORIO

# Entrar al proyecto
cd NOMBRE_DEL_PROYECTO

# Validar Compose
docker compose config

# Levantar aplicación
docker compose up -d

# Ver contenedores
docker compose ps

# Ver logs
docker compose logs

# Ver logs en tiempo real
docker compose logs -f

# Reconstruir y levantar
docker compose up -d --build

# Detener aplicación
docker compose down

---

🚀 Resultado final

Al terminar tendremos:

                     🌎 INTERNET
                          │
                          ▼
                    Public IP
                          │
                          ▼
                 🛡️ Security Group
                          │
                          ▼
                   ☁️ AWS EC2
                     Ubuntu
                          │
                       Docker
                          │
                   Docker Compose
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
          Frontend     Backend     Database
              │           │
              └─────┬─────┘
                    │
                    ▼
              🚀 Aplicación

Docker empaqueta y ejecuta la aplicación.
EC2 proporciona el servidor.
Docker Compose coordina los servicios.
Security Group controla el acceso.
La Public IP permite llegar al servidor desde Internet.