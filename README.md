# Creación de un Flujo Automatizado y Seguro de Despliegue e Integración Continua (CI/CD)

## 📝 Descripción General
Este proyecto forma parte del módulo de "Bastionado de Redes y Sistemas". Documenta la creación de un entorno de desarrollo seguro diseñado para implementar un flujo de trabajo de integración y despliegue continuo (CI/CD). Utilizando herramientas de software libre, el objetivo ha sido automatizar el ciclo de vida de una aplicación, garantizando que el código pase por fases de prueba rigurosas antes de llegar a producción, todo ello bajo estrictas medidas de seguridad y control de accesos.

## 🎯 Objetivos
* Automatizar la ejecución de tests para eliminar el error humano en los despliegues.
* Configurar un servidor de automatización (Jenkins) aplicando medidas de seguridad perimetral.
* Integrar el control de versiones (Git/GitHub) para disparar pipelines mediante código (Pipeline as Code).
* Aplicar el principio de mínimo privilegio separando roles de administración y desarrollo.
* Garantizar el bloqueo automático de despliegues si se detectan errores en el código fuente.

## 🛠️ Tecnologías y Herramientas
* **Virtualización**: Entorno local en VirtualBox.
* **Servidor CI/CD**: Jenkins.
* **Control de Versiones**: Git y GitHub.
* **Lenguaje y Testing**: Python, entorno virtual (venv) y pytest.
* **Seguridad**: Firewall (UFW) y plugins de autorización basada en roles (RBAC).

## ⚙️ Detalles de Implementación Destacados
* **Bastionado a Nivel de Red**: El servidor se aseguró mediante firewall, permitiendo exclusivamente el tráfico entrante por los puertos estrictamente necesarios para la administración web y la conexión remota por consola.
* **Gestión Segura de Credenciales**: Las conexiones con los repositorios remotos se configuraron utilizando tokens de acceso personal, evitando almacenar contraseñas en texto plano dentro del servidor.
* **Control de Acceso (RBAC)**: Se habilitó una estrategia de autorización por roles. Se creó un perfil específico de "desarrollador" con permisos limitados a la lectura y ejecución de tareas, impidiendo modificaciones accidentales o malintencionadas en la configuración global del sistema.
* **Validación Continua**: Se implementó un pipeline que descarga el código, instala las dependencias y ejecuta las pruebas automatizadas. El sistema demostró su eficacia al detener en seco el proceso tras detectar errores de sintaxis en los scripts de prueba.

## 📄 Documentación Completa
Para revisar los comandos de instalación, la configuración detallada de los roles y las evidencias de los pipelines ejecutados, consulta la memoria técnica del proyecto:

[Enlace al Informe Técnico en Google Drive](https://docs.google.com/document/d/1_11tlX_ZGsN1qAy2pE5X-qDzU4qKBCUED-lTbgzso6c/edit?usp=sharing)

## ⚠️ Aviso Legal / Ética
*Este proyecto se ha realizado con fines puramente académicos en un entorno de laboratorio controlado.*
