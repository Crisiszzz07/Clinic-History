# Historial Clínico - Rama de Producción y Despliegue

---

Esta rama está dedicada exclusivamente a la configuración, empaquetado y mantenimiento del sistema en el entorno de producción. Contiene las modificaciones necesarias en las rutas base, servicios de conexión a la base de datos y scripts de automatización requeridos para que la aplicación opere correctamente bajo un servidor web con proxy inverso.

---

## Estructura del Entorno

El sistema se divide en tres componentes interconectados que interactúan de forma local en el servidor para mitigar la exposición de puertos innecesarios hacia el exterior:

* **Frontend (Angular):** Los archivos estáticos de producción se alojan en el directorio público del servidor web y se sirven optimizados para el navegador.
* **Backend (Node.js/Express):** La API se ejecuta en segundo plano como un servicio continuo administrado por un gestor de procesos.
* **Servidor Web (Nginx):** Funciona como la capa externa del sistema, encargándose de recibir las peticiones HTTPS, servir la interfaz gráfica y redirigir el tráfico de la API de manera interna.

---

## Automatización del Despliegue (Frontend)

Para evitar la transferencia manual de archivos y agilizar el ciclo de actualizaciones en la interfaz de usuario, se configuró un comando unificado dentro del entorno de desarrollo del cliente.

Cada vez que se realice una modificación en los componentes, interfaces o estilos de Angular, el despliegue se ejecuta con el siguiente comando desde la carpeta del cliente:

```bash
npm run deploy

```

### Mecanismo interno del script

El comando ejecuta de forma secuencial las siguientes tareas críticas:

1. Compila la aplicación optimizando el código para producción.
2. Inyecta la directiva `--base-href` asignando la subruta específica donde reside el proyecto para que el enrutador de Angular resuelva los recursos correctamente.
3. Limpia el directorio público del servidor web para evitar persistencia de archivos obsoletos.
4. Transfiere el nuevo paquete compilado directamente a la ruta destino de lectura del servidor web.

---

## Mantenimiento de Servicios

Al realizar cambios que afecten la lógica del servidor o la infraestructura de proxy, se deben reiniciar los procesos correspondientes para que los cambios surtan efecto.

### Servidor de Aplicaciones (Backend)

Si se modifica el código de la API, no se requiere una nueva compilación, pero es obligatorio reiniciar el proceso en el gestor para refrescar la memoria:

```bash
pm2 restart clinic-api

```

### Servidor Web (Proxy Inverso)

Si se altera el archivo de configuración del servidor web para modificar rutas de acceso o añadir parámetros de cabecera, se debe validar la sintaxis antes de reiniciar el servicio:

```bash
nginx -t
systemctl restart nginx

```

---

> **Nota de Seguridad:** Las credenciales de acceso a la base de datos y las claves secretas de los tokens de autenticación se gestionan localmente en los archivos de configuración del servidor. Estos parámetros no deben ser rastreados por el sistema de control de versiones ni enviados a ramas públicas de desarrollo.
