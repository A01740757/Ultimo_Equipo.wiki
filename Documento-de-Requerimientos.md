**Requerimientos funcionales**

**01. [Requerimientos para Dueño]**

ID Req. | Requerimiento Funcional

RF01001 | (Dashboard informativo) - Alta

El dashboard debe permitir al dueño del negocio observar sus indicadores de KPI y las ventas.

RF01002 | (Eliminación de perfiles) - Alta

Permite al dueño el poder gestionar las cuentas registradas con la capacidad de eliminarlas

RF01003 | (Visualización de órdenes) - Media

El dueño tendrá acceso a una página que le permita acceder a las distintas órdenes tanto activas como inactivas

**02. [Requerimientos para Detallista y Proveedor]**


ID Req. | Requerimiento Funcional

RF02001 | (Registro de transacciones) - Alta

El sistema deberá permitir que tanto el detallista como el proveedor registren la información de las órdenes generadas. Los datos serán almacenados en una base de datos SAP HAN.

RF02002 | (Notificación en tiempo real) - Media

Este sistema debe de enviar notificaciones en tiempo real a los usuarios para informar sobre nuevos eventos o predicciones con IA en relación al manejo del inventario

RF02003 | (Filtros de órdenes) - Alta

El sistema debe permitir aplicar diferentes filtros a la pantalla de vista de órdenes.

RF02004 | (Inicio de sesion) - Alta

Los diferentes usuarios del sistema deben contar con un inicio de sesión que les permita acceder a sus diferentes áreas en la página.

RF02005 | (Gestión de pedidos) - Media

El detallista tendrá acceso a una página en donde se podrán crear pedidos y gestionarlos. Al igual, el proveedor podrá visualizar los pedidos asignados por parte del detallista.

RF02006 | (Gestion de envios) - Media

El detallista tendrá acceso a una página en donde se muestran los transportistas de los diferentes pedidos así como alertas de entregas.


**03. [Requerimientos para Administrador]**

ID Req. | Requerimiento Funcional

RF03001 | (Creación perfil de usuario) - Alta

El administrador podrá dar de alta perfiles y otorgar un rol específico

RF03002 | (Modificación de Perfiles) - Media

El administrador pueden modificar la información de los demás perfiles


**Requerimientos no funcionales**

**01. Seguridad de datos**


ID Req. | Requerimiento no funcional

RN01001 | Seguridad de Datos Descripción: 
El sistema debe garantizar la seguridad de los datos del usuario. Características:Los datos del usuario deben estar cifrados y protegidos contra accesos no autorizados.

Debe haber un sistema de autenticación seguro para garantizar que solo los usuarios autorizados tengan acceso a la información.

**02. Usabilidad**


ID Req. | Requerimiento no funcional

RN02001 | UsabilidadDescripción: El sistema debe de contar con una UI/UXCaracterísticas:

●	La interfaz de usuario debe ser intuitiva y accesible para usuarios con diferentes niveles de experiencia, conectando

●	El promedio por funcionalidad tiene que tener de 10 click en todo el ciclo de la función.


**03. Cumplimiento de NOM y Estándares SAP**

ID Req. | Requerimiento no funcional

RN03001 | Cumplimiento de NOM y estándares SAPDescripción: 

El sistema debe cumplir con las regulaciones y requisitos proporcionados por SAPCaracterísticas:El sistema debe seguir las directrices y regulaciones establecidas por SAP además de asegurar el cumplimiento con la Norma Oficial Mexicana dentro de todos los procesos.

●	NOM-151-SCFI-2016: Conservación de mensajes de datos y documentos digitales para garantizar la autenticidad y resguardo seguro de la información.

●	ISO/IEC 12207: Estándar internacional para la gestión del ciclo de vida del software, asegurando calidad en su desarrollo, mantenimiento y operación.


**04. Tecnologías SAP**

ID Req. | Requerimiento no funcional

RN04001 | Tecnologías SAP Descripción: 

El sistema debe implementar tecnología SAPCaracterísticas:
●  El sistema debe contar con al menos una implementación de un modulo de SAP(BTP)

●      El sistema debe implementar tecnología SAP en la base de datos.



**05. Rendimiento**

ID Req. | Requerimiento no funcional

RN05001 | Rendimiento Descripción: 

El sistema debe garantizar un rendimiento óptimo en términos de velocidad y capacidad de respuesta.

Características:

●    El sistema debe ser capaz de manejar cargas de trabajo típicas sin degradar el rendimiento.

●      El promedio de Transacciones por internet o uso de apis no deberá exceder los 5 segundos.

●  	Los tiempos de respuesta y latencia entre los usuarios debe ser mínimo.

**06. Identidad Visual**

ID Req. | Requerimiento no funcional

RN06001 | Identidad visual Descripción: 

El sistema debe utilizar la paleta de colores del Carnes Viba además de otros elementos como el logo, para la interfaz de usuario

Características:

●      La interfaz debe estar diseñada en base a los elementos de la empresa, como sus colores, logos, símbolos, entre otros.


**07. Mantenimiento**

ID Req. | Requerimiento no funcional

RN07001 | Mantenimiento Descripción: 
El sistema debe contar con un manual de uso y en este tener datos del mantenimiento general del sistema

Características:

●      Documento de manual de uso, que contenga información sobre el mantenimiento

●      El documento no deberá de exceder del rango de 5 a 100 páginas.

●  El documento tendrá que establecer instrucciones necesarias para cada uno de los 3 roles

●       Buscar que el sistema sea lo más amigable y sencillo de mantener posible


