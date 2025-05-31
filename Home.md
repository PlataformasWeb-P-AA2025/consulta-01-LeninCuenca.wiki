#  Instalación y Uso de MongoDB en Ubuntu Linux

MongoDB es una base de datos de documentos que ofrece una gran escalabilidad y flexibilidad, y un modelo de consultas e indexación avanzado.

Este documento describe el proceso para instalar MongoDB en Ubuntu, crear una base de datos y cargar archivos `.xlsx` usando Python.

---

## Instalación de MongoDB (Ubuntu 22.04+)

> ⚠️ MongoDB 6.x requiere `libssl1.1`, que no está disponible directamente en Ubuntu 22.04+. A continuación, se instala de forma segura.

### 1. Habilitar acceso temporal a `libssl1.1` desde Ubuntu 20.04

```bash
sudo apt update

MongoDB es una base de datos de documentos que ofrece una gran escalabilidad y flexibilidad, y un modelo de consultas e indexación avanzado.
sudo apt install libssl1.1
sudo rm /etc/apt/sources.list.d/focal-security.list

