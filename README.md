# NetAutoConfig 🌐⚙️
 
![Python](https://img.shields.io/badge/Python-3.11-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-estable-brightgreen.svg)
 
## 📋 Descripción del proyecto
 
**NetAutoConfig** es un script en Python diseñado para automatizar la configuración inicial de dispositivos de red (routers y switches) mediante conexión SSH. El proyecto elimina la necesidad de configurar cada dispositivo manualmente, permitiendo aplicar plantillas de configuración (VLANs, direccionamiento IP, reglas básicas de seguridad) a múltiples equipos de forma simultánea, reduciendo tiempo y errores humanos en despliegues de infraestructura.
 
Este proyecto fue desarrollado como parte de la asignatura **Automatización de Infraestructura Digital I**, con el objetivo de aplicar buenas prácticas de automatización, control de versiones y documentación técnica profesional.
 
---
 
## 📌 Índice
 
- [Requisitos](#-requisitos)
- [Instalación](#-instalación)
- [Ejemplo de uso](#-ejemplo-de-uso)
- [Resultado esperado](#-resultado-esperado)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Licencia](#-licencia)
---
 
## 🧰 Requisitos
 
Antes de instalar el proyecto, asegúrate de contar con lo siguiente:
 
- **Python** 3.10 o superior
- **pip** (gestor de paquetes de Python)
- **Git**
- Acceso SSH a los dispositivos de red que se desean configurar
- Sistema operativo: Windows, Linux o macOS
### Dependencias de Python
 
| Paquete   | Versión  | Uso                              |
|-----------|----------|-----------------------------------|
| `netmiko` | 4.3.0    | Conexión SSH a dispositivos de red|
| `pyyaml`  | 6.0.1    | Lectura de plantillas de configuración |
| `rich`    | 13.7.0   | Salida en consola con formato     |
 
---
 
## 🚀 Instalación
 
Sigue estos pasos para instalar el proyecto en tu equipo:
 
**1. Clona el repositorio**
 
```bash
git clone https://github.com/tu-usuario/netautoconfig.git
```
 
**2. Ingresa a la carpeta del proyecto**
 
```bash
cd netautoconfig
```
 
**3. Crea un entorno virtual (recomendado)**
 
```bash
python -m venv venv
```
 
**4. Activa el entorno virtual**
 
```bash
# En Windows
venv\Scripts\activate
 
# En Linux / macOS
source venv/bin/activate
```
 
**5. Instala las dependencias**
 
```bash
pip install -r requirements.txt
```
 
---
 
## 💻 Ejemplo de uso
 
**1. Configura tu inventario de dispositivos**
 
Edita el archivo `inventario.yaml` con los datos de tus equipos:
 
```yaml
dispositivos:
  - nombre: switch-core-01
    ip: 192.168.1.10
    usuario: admin
    tipo: cisco_ios
 
  - nombre: router-borde-01
    ip: 192.168.1.1
    usuario: admin
    tipo: cisco_ios
```
 
**2. Ejecuta el script principal**
 
```bash
python netautoconfig.py --inventario inventario.yaml --plantilla vlan_basica.yaml
```
 
**3. Salida esperada en consola**
 
```bash
[✔] Conectando a switch-core-01 (192.168.1.10)...
[✔] Aplicando configuración de VLANs...
[✔] Configuración guardada correctamente.
[✔] Conectando a router-borde-01 (192.168.1.1)...
[✔] Aplicando configuración de VLANs...
[✔] Configuración guardada correctamente.
 
Proceso finalizado: 2 dispositivos configurados, 0 errores.
```
 
---
 
## 🖼️ Resultado esperado
 
A continuación se muestra una captura de pantalla del script en ejecución:
 
![Resultado de ejecución de NetAutoConfig](docs/screenshot-ejecucion.png)
 
> ⚠️ **Nota:** reemplaza la imagen anterior con tu propia captura de pantalla al ejecutar el script, guardándola en la carpeta `docs/` de tu repositorio.
 
---
 
## 📁 Estructura del proyecto
 
```
netautoconfig/
├── netautoconfig.py
├── inventario.yaml
├── plantillas/
│   └── vlan_basica.yaml
├── docs/
│   └── screenshot-ejecucion.png
├── requirements.txt
├── LICENSE
└── README.md
```
 
---
 
## 📄 Licencia
 
Este proyecto está bajo la licencia **MIT**. Esto significa que puedes usar, copiar, modificar y distribuir el software libremente, siempre que se mantenga el aviso de copyright original.
 
Consulta el archivo [LICENSE](LICENSE) para más detalles.
 
---
 
## 👨‍💻 Autor
 
Desarrollado como proyecto académico para la asignatura **Automatización de Infraestructura Digital I**, Ingeniería en Redes Inteligentes y Ciberseguridad, Universidad Tecnológica de Aguascalientes.
 
