#  Instalación y Uso de MongoDB en Ubuntu Linux

MongoDB es una base de datos de documentos que ofrece una gran escalabilidad y flexibilidad, y un modelo de consultas e indexación avanzado.

Este documento describe el proceso para instalar MongoDB en Ubuntu, crear una base de datos y cargar archivos `.xlsx` usando Python.

---

## Instalación de MongoDB (Ubuntu 22.04+)

> ⚠️ MongoDB 6.x requiere `libssl1.1`, que no está disponible directamente en Ubuntu 22.04+. A continuación, se instala de forma segura.

- `sudo apt update`  
  Actualiza la lista de paquetes disponibles desde los repositorios configurados.

  ![](img/update.png)

- `sudo apt upgrade`  
  Instala las versiones más recientes de los paquetes disponibles.

  ![](img/upgrade.png)

---

###  Instalación de librería requerida por MongoDB

- `sudo apt install libssl1.1`  
  Instala la versión 1.1 de OpenSSL requerida por MongoDB 6.x.

  ![](img/lib.png)

---

###  Limpieza del repositorio temporal

- `sudo rm /etc/apt/sources.list.d/focal-security.list`  
  Elimina el repositorio temporal agregado para instalar `libssl1.1`.

- `wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -`  
  Agrega la clave GPG oficial de MongoDB para permitir instalaciones seguras.

  ![](img/rm-qo.png)

---

###  Instalación de MongoDB

- `sudo apt install -y mongodb-org`  
  Instala MongoDB desde los repositorios oficiales.

  ![](img/mongo.png)

---

###  Activación del servicio de MongoDB

- `sudo systemctl enable mongod`  
  Habilita MongoDB para que inicie automáticamente al encender el sistema.

- `sudo systemctl status mongod`  
  Verifica el estado del servicio MongoDB.

  ![](img/activo.png)

---

###  Iniciar MongoDB Shell

- `mongosh`  
  Inicia la consola interactiva de MongoDB para ejecutar consultas y comandos.

  ![](img/mongosh.png)

---

## Consultas

-`Jugadores que más veces ganaron en 2023 (top 5)` 

![](img/ganados.png)

-`Promedio de sets ganados por torneo en 2023` 

![](img/promedio.png)
---
## Bibliografía


- **MongoDB Inc.** (2024). *Install MongoDB on Ubuntu*.  
  Guía oficial para instalar MongoDB 6.0 en Ubuntu.  
  Comando clave: `sudo apt install -y mongodb-org`.  
  [https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/)
