# MVC Productos

## Autor

- **Nombre:** Kevin Ramirez
- **Codigo:** 02220131008
- **Programa:** Ingenieria de Sistemas
- **Unidad:** 6 JSP con MVC
- **Actividad:** Post-Contenido 1
- **Fecha:** 20/04/2026

Aplicación Web Java con Patrón MVC, Servlets, JSP con EL y JSTL.

---

## Descripción del Proyecto

Sistema de gestión de inventario de productos implementado con el patrón MVC (Modelo-Vista-Controlador) en Java. Es una aplicación web que permite realizar operaciones CRUD completas (Crear, Leer, Actualizar, Eliminar) sobre productos, utilizando Servlets como controlador, JSP con Expression Language (EL) y JSTL como vista, y clases Java como modelo.

---

## Prerrequisitos

Antes de iniciar el laboratorio, el estudiante debe verificar que cuenta con lo siguiente:

- JDK 11 o superior instalado y configurado en el PATH del sistema.
- Apache Tomcat 9.x o 10.x instalado y funcional (puerto 8080 disponible).
- IDE: IntelliJ IDEA (recomendado) o Eclipse IDE for Java EE Developers.
- Proyecto Java Web configurado con soporte para Servlets (jakarta.servlet-api o javax.servlet-api según Tomcat).
- Conocimientos previos: Servlets, JSP básico, JSTL, Expression Language (Unidad 5).
- Git instalado y cuenta en GitHub activa.

---

## Estructura del Proyecto

```
mvc-productos/
├── src/main/java/
│   └── com/universidad/mvc/
│       ├── model/
│       │   ├── Producto.java          ← Entidad del dominio
│       │   └── ProductoDAO.java       ← Acceso a datos (en memoria)
│       ├── service/
│       │   └── ProductoService.java   ← Lógica de negocio
│       └── controller/
│           └── ProductoServlet.java   ← Controlador MVC
├── src/main/webapp/
│   ├── WEB-INF/
│   │   ├── web.xml
│   │   └── views/
│   │       ├── lista.jsp              ← Vista: listado de productos
│   │       ├── formulario.jsp         ← Vista: formulario crear/editar
│   │       └── error.jsp              ← Vista: página de error
│   └── css/
│       └── estilos.css
└── pom.xml
```

---

## Arquitectura MVC

**Modelo:**

- Producto: entidad principal que representa un producto en el inventario.
- ProductoDAO: acceso a datos en memoria (sin base de datos).

**Servicio:**

- ProductoService: contiene validaciones y lógica de negocio.

**Controlador:**

- ProductoServlet: gestiona las peticiones HTTP y delega al servicio.

**Vista:**

- JSP con JSTL y EL (sin scriptlets).
- Ubicadas en WEB-INF/views para protección.

---

## Instrucciones de Ejecución

1. Clonar el repositorio:

https://github.com/kevinjavierramirez55-tech/ramirez-post1-u6.git

2. Abrir en IntelliJ IDEA

3. Compilar proyecto

desde consola:

mvn clean package

4. Configurar Apache Tomcat

- Instalar Apache Tomcat
- Run → Edit Configurations
- Clic en +
- Seleccionar Tomcat Server → Local
- Configurar

5. Desplegar aplicación

6. Ejecutar aplicación

Abrir en el navegador en:
http://localhost:8080/mvc-productos/productos

---

## Checkpoint de Verificación

- Al desplegar la aplicación en Tomcat, la URL /productos carga la lista con los 3 productos precargados.
- Al hacer clic en "+ Nuevo Producto", se muestra el formulario vacío; al guardarlo, el producto aparece en la lista y la URL cambia a /productos?mensaje=... (confirma el redirect POST-GET).
- Al hacer clic en "Editar", el formulario se precarga con los datos del producto seleccionado y el cambio persiste tras guardar.
- Al eliminar un producto, aparece el diálogo de confirmación; si se acepta, el producto desaparece de la lista.
- En la consola de Tomcat no aparecen errores de ClassNotFoundException ni NullPointerException durante el flujo normal.

---

## Capturas del proyecto

Las evidencias visuales del funcionamiento estan en la carpeta `evidencias/`.

### CLista de productos

![lista productos](evidencias/lista%20productos.png)

### Agregar nuevo producto

![nuevo producto](evidencias/nuevo%20producto.png)

### Editar producto

![editar producto](evidencias/editar%20producto.png)

### Eliminar producto

![eliminar producto](evidencias/eliminar%20producto.png)
