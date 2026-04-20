# MVC Productos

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

## Rúbrica de Evaluación

Criterio (Peso) 	Excelente 	(90100%) 	Bueno 	(70-
89%) 	Aceptable 	(5069%) 	Insuficiente (049%)
Implementación (40%) 	El código aplica correctamente el patrón MVC: Servlet delega al servicio, JSP usa EL/JSTL sin scriptlets, y las clases tienen responsabilidades bien delimitadas. 	La estructura MVC es visible pero presenta algunas desviaciones menores, como lógica de negocio en el Servlet o uso puntual de scriptlets en la JSP. 	La separación MVC es parcial: algunos componentes mezclan responsabilidades 
de 	manera 	que afecta la claridad y la 	mantenibilidad del código. 	No se evidencia aplicación del patrón MVC; la lógica de negocio, acceso a datos y 
presentación están mezclados sin separación clara.
Funcionalidad (25%) 	Todas 	las 
funcionalidades requeridas operan correctamente: la aplicación responde a los flujos de éxito y de error, y los checkpoints del laboratorio se cumplen en su totalidad. 	La mayoría de 
las 
funcionalidades operan correctamente; 
se presentan fallas menores en casos borde que no afectan el flujo principal de la aplicación. 	Las funcionalidades básicas funcionan, pero al menos una funcionalidad 
requerida 	está incompleta 	o produce errores en escenarios normales de uso. 	La aplicación no compila, no 
despliega correctamente, o la mayoría de las funcionalidades requeridas 	no operan como se especificó.
Documentación (20%) 	El repositorio incluye un README detallado con instrucciones claras de ejecución, capturas de pantalla de cada función, y mínimo 3 commits descriptivos que reflejan el progreso del desarrollo. 	El README existe y permite ejecutar el proyecto, y hay al menos 3 commits. Faltan algunas capturas o 	las instrucciones podrían ser más detalladas. 	El README existe pero 	está incompleto; las instrucciones son insuficientes para ejecutar el proyecto de manera autónoma, o los commits no son descriptivos. 	No hay README o está vacío; el repositorio 
carece 	de 
documentación 
mínima 	para entender 	el propósito 	y 	la estructura 	del proyecto.
Estilo 	y convenciones 
(15%) 	El código sigue convenciones Java estándar: nombres significativos en camelCase, métodos cortos con una 	sola 
responsabilidad, 
ausencia de código comentado 	o duplicado. 	El 	código 	es mayormente 
legible y sigue las convenciones, aunque presenta algunas inconsistencias 
en nombres, indentación o presencia de código muerto. 	El código presenta dificultades de 
legibilidad frecuentes: 
nombres 	poco 
descriptivos, 
métodos 	muy largos 	o inconsistencias de estilo que afectan la revisión. 	El 	código 	es difícil de leer y no sigue 	ninguna convención reconocible; 	la estructura impide comprender 	su propósito 	sin esfuerzo significativo.

---

## Entregables

Elemento 		Especificación
Plataforma 		GitHub (repositorio público o privado compartido con el docente)
Nombre 
repositorio 	del 	apellido-post1-u6
Estructura requerida 		README.md + código fuente del proyecto Java Web + capturas de pantalla en carpeta /capturas/
README 		Debe incluir: descripción del proyecto, prerrequisitos, instrucciones de ejecución, capturas y lista de funcionalidades implementadas
Commits 		Mínimo 3 commits descriptivos que reflejan el progreso del desarrollo (no subir todo en un solo commit)
