# Análisis del Sistema – FlowerNet

## Descripción General
FlowerNet es una empresa internacional dedicada a la venta y entrega de arreglos florales a domicilio. La comercialización se realiza exclusivamente por medio de la WEB o mediante un Call Center. 

La empresa trabaja con florerías asociadas en distintos países, las cuales preparan y entregan los pedidos utilizando el sistema de gestión de FlowerNet.

---

## Entradas del Sistema
Las entradas representan toda la información que ingresa al sistema.

### Entradas del Cliente
* País y ciudad de origen.
* País y ciudad de destino.
* Selección de arreglo floral.
* Fecha deseada de entrega.
* **Datos de la tarjeta de crédito:**
  * Nombre del titular.
  * Tipo de tarjeta.
  * Número de tarjeta.
  * Fecha de vencimiento.
  * Código de seguridad.
* **Datos del destinatario:**
  * Nombre.
  * Dirección completa.
  * Teléfono.
  * E-mail.
* Mensaje personalizado para el destinatario.
* **Solicitudes de:**
  * Consulta de estado del pedido.
  * Cancelación del pedido.

### Entradas del Operador del Call Center
* Registro manual del pedido telefónico.
* Selección sugerida de arreglo floral.
* Carga de datos del cliente y destinatario.
* Consulta de estado del pedido.

### Entradas de las Florerías Asociadas
* Confirmación de preparación del pedido.
* Asignación de responsable de preparación.
* Organización de entregas por zonas.
* Asignación de vehículos.
* Registro de fecha y hora de entrega.
* Registro de reintentos de entrega.

---

## Salidas del Sistema
Las salidas representan la información generada por el sistema.

### Salidas para el Cliente
* Confirmación de disponibilidad de entrega.
* Mensaje de rechazo si no existe cobertura.
* Confirmación o rechazo del pago.
* Número de pedido asignado.
* Comprobante imprimible del pedido.
* **Estado actualizado del pedido:** *Pendiente, Asignado, Preparado, En entrega, Entregado.*
* Confirmación de cancelación.

### Salidas para la Florería
* Listado de pedidos asignados.
* Planilla de entrega.
* Organización de entregas por zonas.
* Información del destinatario.
* Estado actualizado de pedidos.

### Salidas para Administración
* Reportes de pedidos.
* Reportes de entregas.
* Información de pagos realizados.
* Control de cobertura internacional.

---

## Fronteras del Sistema
Las fronteras delimitan qué pertenece al sistema y qué queda fuera de él.

### Dentro del Sistema
* Gestión de pedidos.
* Gestión de clientes.
* Gestión de florerías asociadas.
* Gestión de entregas.
* Gestión de pagos.
* Consulta de estados.
* Cancelación de pedidos.
* Gestión del catálogo floral.
* Asignación de pedidos a florerías.
* Emisión de comprobantes.

### Fuera del Sistema
* Bancos y administradoras de tarjetas.
* Vehículos de reparto físicos.
* Internet y proveedores de conexión.
* Producción física de flores.
* Servicios externos de correo electrónico.

---

## Alcance del Sistema

### Alcance Incluido
El sistema permitirá:
* Registrar pedidos web y telefónicos.
* Validar cobertura internacional.
* Procesar pagos con tarjeta.
* Gestionar datos del destinatario.
* Asignar pedidos automáticamente a florerías.
* Administrar preparación y entrega.
* Consultar estados de pedidos.
* Cancelar pedidos antes de ser preparados.
* Generar comprobantes.

### Alcance Excluido
El sistema no contempla:
* Pago en efectivo.
* Compra de múltiples arreglos en un mismo pedido.
* Venta presencial.
* Gestión de inventario floral detallado.
* Gestión de recursos humanos.
* Fabricación de arreglos florales.

---

## Requerimientos Funcionales
Los requerimientos funcionales describen lo que el sistema debe hacer.

* **RF01 – Gestión de Cobertura:** El sistema debe validar si existe cobertura en la ciudad y país de destino.
* **RF02 – Registro de Pedidos:** El sistema debe permitir registrar pedidos vía WEB y Call Center.
* **RF03 – Gestión de Catálogo:** El sistema debe mostrar el catálogo de arreglos florales disponibles.
* **RF04 – Validación de Pago:** El sistema debe validar tarjetas de crédito con la administradora correspondiente.
* **RF05 – Rechazo de Pago:** El sistema debe informar cuando una tarjeta sea rechazada.
* **RF06 – Cancelación de Pedido:** El cliente podrá cancelar pedidos siempre que no estén preparados.
* **RF07 – Asignación Automática:** El sistema debe asignar pedidos a una florería del destino.
* **RF08 – Gestión de Preparación:** La florería debe poder registrar pedidos como preparados.
* **RF09 – Gestión de Entregas:** El sistema debe permitir asignar pedidos a vehículos de reparto.
* **RF10 – Reintento de Entrega:** El sistema debe permitir reprogramar entregas fallidas.
* **RF11 – Consulta de Estado:** Los clientes podrán consultar el estado del pedido mediante el número asignado.
* **RF12 – Generación de Comprobante:** El sistema debe generar un comprobante imprimible del pedido.
* **RF13 – Registro de Entrega:** El sistema debe registrar fecha y hora de entrega.

---

## Requerimientos No Funcionales
Los requerimientos no funcionales describen características de calidad del sistema.

* **RNF01 – Disponibilidad:** El sistema debe estar disponible las 24 horas.
* **RNF02 – Seguridad:** Los datos de tarjetas de crédito deben transmitirse de manera segura.
* **RNF03 – Rendimiento:** Las consultas y registros deben responder en tiempos cortos.
* **RNF04 – Escalabilidad:** El sistema debe soportar operaciones internacionales y crecimiento de usuarios.
* **RNF05 – Usabilidad:** La interfaz web debe ser simple e intuitiva.
* **RNF06 – Confiabilidad:** El sistema debe garantizar integridad en pedidos y pagos.
* **RNF07 – Compatibilidad:** El sistema web debe funcionar en distintos navegadores y dispositivos.
* **RNF08 – Trazabilidad:** Debe existir seguimiento completo del estado del pedido.
* **RNF09 – Mantenibilidad:** El sistema debe permitir agregar nuevas florerías y zonas de cobertura fácilmente.
* **RNF10 – Disponibilidad Multicanal:** El sistema debe operar tanto vía WEB como Call Center.