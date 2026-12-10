# **PODMAN Y DOCKER**

## **1. ¿Qué es Docker?**

**Docker** es una plataforma de software que permite crear, ejecutar y administrar aplicaciones dentro de contenedores.

Los contenedores incluyen la aplicación y sus dependencias para que funcione de manera similar en diferentes computadoras.

**Características principales:**

- Permite crear y ejecutar contenedores.
- Facilita el desarrollo de aplicaciones.
- Utiliza imágenes para desplegar programas.
- Ayuda a mantener entornos de trabajo iguales.
- Es ampliamente utilizado en desarrollo de software y servidores.

## **2. ¿Qué es Podman?**

**Podman** es una herramienta que permite crear, ejecutar y administrar contenedores, de manera similar a Docker.

Se caracteriza por permitir ejecutar contenedores sin necesidad de utilizar un servicio central permanente (daemon).

**Características principales:**

- No necesita un daemon permanente.
- Permite ejecutar contenedores sin privilegios de administrador (rootless).
- Es compatible con imágenes OCI.
- Puede administrar pods y contenedores.
- Ofrece una alternativa a Docker.

## **3. Diferencias entre Podman y Docker**

| Característica | Docker                         | Podman                                |
| -------------- | ------------------------------ | ------------------------------------- |
| Funcionamiento | Usa Docker Engine              | No necesita daemon                    |
| Seguridad      | Puede ejecutarse como rootless | Soporta rootless                      |
| Contenedores   | Sí                             | Sí                                    |
| Imágenes OCI   | Sí                             | Sí                                    |
| Administración | Docker CLI                     | Podman CLI                            |
| Pods           | No es su función principal     | Sí                                    |
| Compatibilidad | Amplio ecosistema              | Compatible con muchos comandos Docker |

## **4. ¿Cómo funcionan?**

El funcionamiento general consiste en:

1. Crear una imagen de la aplicación.
2. Descargar o construir la imagen.
3. Crear un contenedor.
4. Ejecutar la aplicación.
5. Administrar y detener los contenedores cuando sea necesario.

## **5. Comandos básicos**

Los dos programas tienen comandos muy similares.

| Acción              | Docker              | Podman              |
| ------------------- | ------------------- | ------------------- |
| Ver versión         | `docker --version`  | `podman --version`  |
| Descargar imagen    | `docker pull nginx` | `podman pull nginx` |
| Ejecutar contenedor | `docker run nginx`  | `podman run nginx`  |
| Ver contenedores    | `docker ps`         | `podman ps`         |
| Detener contenedor  | `docker stop ID`    | `podman stop ID`    |
| Eliminar contenedor | `docker rm ID`      | `podman rm ID`      |

## **6. Ventajas y desventajas**

**Docker**

Ventajas:

- Gran comunidad de usuarios.
- Amplia documentación.
- Fácil integración con herramientas de desarrollo.
- Muy utilizado en empresas.

Desventajas:

- Su arquitectura tradicional utiliza un daemon.
- Requiere una configuración adecuada para mejorar la seguridad.

**Podman**

Ventajas:

- No requiere daemon permanente.
- Mayor flexibilidad para ejecutar contenedores sin privilegios.
- Compatible con imágenes OCI.
- Permite trabajar con pods.

Desventajas:

- Algunos flujos de trabajo pueden requerir adaptación.
- Su ecosistema es menos extendido que el de Docker en ciertos entornos.

## **7. ¿Para qué se utilizan?**

**Desarrollo de software**

Crear ambientes de programación.

**Servidores**

Ejecutar aplicaciones y servicios.

**Microservicios**

Separar aplicaciones en componentes.

**DevOps**

Automatizar pruebas y despliegues.

## **8. Conclusión**

Docker y Podman son herramientas importantes para la virtualización basada en contenedores. Ambas permiten ejecutar aplicaciones de forma rápida, organizada y eficiente.

La principal diferencia es que Docker utiliza tradicionalmente un servicio llamado daemon, mientras que Podman puede trabajar sin un daemon permanente y ofrece soporte nativo para pods.