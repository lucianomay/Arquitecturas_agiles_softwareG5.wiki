Durante este Sprint trabajamos en la identificación de ASRs de Latencia, para posteriormente tomar decisiones de arquitectura en cuanto al estilo y tácticas mas convenientes para favorecer dicho atributo de calidad. A continuación, explicamos los elementos mas relevantes para cumplir con el objetivo de este Sprint.

# Priorización de ASRs
Con el trabajo previo, teníamos identificados los siguientes requerimientos de Latencia:
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>ID</b></th>
    <th class="tg-yw4l"><b>Stakeholder</b></th>
    <th class="tg-yw4l"><b>Historia de usuario</b></th>
    <th class="tg-yw4l"><b>Criterios de aceptacion</b></th>
    <th class="tg-yw4l"><b>Atributo de calidad</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">ASR2</td>
    <th class="tg-yw4l">encargado de compras</th>
    <td class="tg-yw4l">Como encargado de compras, cuando ingrese al módulo de reportes dado que el sistema opera normalmente, quiero generar un reporte que a través del uso de datos históricos que me permita saber cuántas unidades de cualquier producto se deben comprar para abastecer el inventario esta temporada.  </td>
    <td class="tg-yw4l">Esto debe suceder en menos de 30 segundos. </td>
    <td class="tg-yw4l">Latencia</td>
  </tr>
  <tr>
    <td class="tg-yw4l"><b>ASR8</b></td>
    <th class="tg-yw4l"><b>vendedor</b></th>
    <td class="tg-yw4l">Como vendedor, cuando vaya a realizar una venta dado que el sistema opera normalmente, quiero conocer el inventario disponible de cualquier producto para confirmar la disponibilidad al cliente.  </td>
    <td class="tg-yw4l">Esto debe suceder en menos de 1 segundo. </td>
    <td class="tg-yw4l">Latencia</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASR9</td>
    <th class="tg-yw4l">vendedor</th>
    <td class="tg-yw4l">Como vendedor, cuando vaya a realizar una venta dado que el sistema opera normalmente, quiero conocer toda la información sobre mis puntos de venta asignados para optimizar el proceso de ventas. </td>
    <td class="tg-yw4l">Esto debe suceder en menos de 2 segundos </td>
    <td class="tg-yw4l">Latencia</td>
  </tr>
   <tr>
    <td class="tg-yw4l"><b>ASR12</b></td>
    <th class="tg-yw4l"><b>operario del área de entrega </b></th>
    <td class="tg-yw4l">Como operario del área de entrega, cuando haya movimiento de inventario dado que el sistema opera normalmente, quiero actualizar los datos de inventario para que la información en el sistema sea real.  </td>
    <td class="tg-yw4l">Esto debe suceder en un en menos de 1 segundo. </td>
    <td class="tg-yw4l">Latencia</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASR13</td>
    <th class="tg-yw4l">operario del área de entrega</th>
    <td class="tg-yw4l">Como operario del área de entrega, cuando esté planeando los viajes dado que el sistema opera normalmente, quiero conocer el tiempo de ruta estimado de los camiones para hacer una proyección camiones disponibles para próximos envíos.  </td>
    <td class="tg-yw4l">Esto debe suceder en menos de 10 segundos. </td>
    <td class="tg-yw4l">Latencia</td>
  </tr>
 </table>

Usamos estos requerimientos de arquitectura para priorizarlos de acuerdo al riesgo que representa para el negocio y el nivel de complejidad de implementación desde el punto de vista de arquitectura, y de esta forma elegimos dos ASRs clave:
* **ASR8**: una de las partes mas criticas del nuevo sistema, es la operación relacionada con la venta en tiendas. Es muy importante que cuando el vendedor se encuentre en estas, puede acceder a la información necesaria para concretar sus ventas en tiempos muy cortos para hacer ventas ágiles y brindar un mejor servicio. Vemos que en cuanto a arquitectura, es viable hacerlo hacerlo en el tiempo indicado por el ASR.
* **ASR12**: mantener actualizado el inventarios es de prioridad para el negocio, ya que de esto depende generar ordenes de compra con datos acertados y también hacer pedidos a fabricantes de forma oportuna. Desde el punto de vista de arquitectura vemos como reto lograr que los datos sean actualizados tan rápido como sea posible, pero pensamos que podemos cubrirlo.

# Estilo de Arquitectura seleccionado
Pensando en mantener un sistema capaz de tener componentes independientes para llevar a cabo sus responsabilidades, decidimos trabajar con un estilo de capas, en el que contamos con una capa de presentación, una de logica de negocio y una de persistencia. A pesar de que este no es el estilo que mas favorece a la latencia, buscamos disenar una arquitectura que sea mantenible y que se ajuste de la mejor forma posible a las restricciones tecnológicas existentes tales como recursos, conocimientos del equipo de desarrollo y tiempo. Adicionalmente pensamos en una serie de tácticas que nos van a favorecer la optimización de la latencia.

Otra ventaja que identificamos en este estilo, es que podemos aplicar pruebas de latencia a diferentes niveles y de ser necesario buscar estrategias de mejora.

# Tácticas de arquitectura utilizadas
Buscando favorecer la latencia en el estilo planteado, decidimos aplicar las siguientes tácticas:

**1. Priorización de eventos:** Identificamos que de los diferentes tipos de solicitudes, existen algunos con mayor prioridad para el negocio. Estos son los relacionados con las ventas y manejo de inventario. Por lo tanto, vimos que esta táctica se acopla muy bien a los ASRs seleccionados, ya que identificamos que podemos usar una cola, en la que priorizamos dichos eventos y damos una menor prioridad a aquellas solicitudes relacionadas con reportes internos. De esta manera, aseguramos una menor latencia para las operaciones criticas.

**2. Múltiples copias:** Adicionalmente, queremos asegurar que esas solicitudes de alta prioridad sean atendidas de la forma mas eficiente posible, y dado que contamos con los recursos necesarios, decidimos desplegar dos instancias de el servidor que las va a procesar. Para esto es necesario tener un balanceador de carga (desplegado en otra maquina) que distribuya eficientemente las solicitudes encoladas en dichas instancias.

# Modelos y vistas diseñadas durante el sprint
A continuación presentamos los modelos diseñadas para el sprint:
## Vista de contexto

La decisión de arquitectura tomada por el equipo es la implementación del sistema usando un estilo de capas: Presentación, Lógica del negocio y Persistencia. A continuación, presentemos el modelo de contexto en el cual se puede observar que la capa de presentación esta representada por la gráfica en forma de nube, el sistema ERP representa la lógica del negocio, y la base de datos la capa de persistencia:

Para el desarrollo del proyecto se contemplaron 4 roles que interactúan directamente con el sistema:

* Administrador del sistema
* Vendedor
* Encargado de compras
* Encargado de despacho

Todos se conectan al nuevo ERP por medio de una aplicación móvil o por peticiones http en un explorador. Esta conexión pasa por un componente de autenticación que garantiza la seguridad del sistema. En el ERP se concentran la mayor parte de funcionalidades del sistema como son: compras, ventas, administración de usuarios, clientes y proveedores y el CRUD de inventario. 

Se tiene presente un componente de IoT para realizar el monitoreo por GPS de los camiones. Esto le permite al encargado de despacho estimar tiempos de ruta y asignar de camiones. 
Una vez el conductor debita el pago de los pedidos en banco, este se integra con el ERP para registrar el pago también en el sistema. Esto se hace a partir de un middleware que llamamos pasarela de pago

Se consumen servicios de tres aplicaciones externas:	
* Facturación electrónica:
  * Tercerización para generar facturas con las normativas que exige el país para este ejercicio
* Catalogo de productos de fabricantes
  * Le permite al encargado de compras conectarse con los ERPs de los vendedores para consultar los productos, en caso que el vendedor no tenga servicios de productos expuestos, el proceso se realiza manualmente.
* Analítica y reportes
  * Se usan herramientas y modelos descriptivos y predictivos para generar reportes y hacer inteligencia de datos.

![contexto](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%2014%20-%20Grupal%20Semana%206/contextModel.jpg)

### Convenciones Modelo
![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%2014%20-%20Grupal%20Semana%206/convenci%C3%B3n.jpg)

## Vista funcional

Se representa un flujo completo, tomando como punto de partida la acción de consultar inventario existente por parte de el encargado de compras, el cual debe tener una respuesta no mayor a 1 segundo, y es quien consulta a los fabricantes correspondientes y genera una orden de compra, que es persistida y el inventario es actualizado.

El flujo inicia con la acción del vendedor quien también consulta el inventario y junto al tendero generan una orden de venta, la cual es persistida y debe tener baja latencia.

Con la orden de venta generada, se notifica al encargado de despacho, este debe consultar dicha orden, consultar y programar rutas y finalmente se va a actualizar el inventario.Para esta orden también se genera (con apoyo del sistema de facturación electrónica) la factura correspondiente, cuyos datos deben ser persistidos.
### Modelo de Componentes
![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%2014%20-%20Grupal%20Semana%206/Flujo%20de%20datos.png)
### Convenciones Modelo
![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%2014%20-%20Grupal%20Semana%206/convecionesflujodatos.PNG)

### Modelo de Clases
Para el modelo de clases se seleccionó el modelo de capas donde se puede visualizar los diferentes tipos de peticiones realizadas desde la capa de presentación del cliente los cuales en la capa de negocios se establecerá el artefacto que hará el manejo de las colas de solicitudes.

De igual manera, tendrá el artefacto que hará el manejo de los reportes, usando la consulta a base de datos y realizará y aplicará todos los modelos predictivos y descriptivos relacionados con la analítica de datos.

![Capas](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%2014%20-%20Grupal%20Semana%206/Layers.png)
### Convenciones Modelo
![Convenciones](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%2014%20-%20Grupal%20Semana%206/Convenciones.png)

## Vista de Despliegue
Para la vista de despliegue se selecciona un modelo de aplicación, el cual visualiza los entornos donde estarán asignados cada uno de los nodos y artefactos que se comunican en los procesos de la aplicación del ERP.

En el modelo se observa los tipos y características de servidores donde están alojados tanto la base de datos como la aplicación, así como tambien los protocolos de comunicación y dispositivos (endpoint) clientes. En este caso se incluye el balanceador de carga que permite dividir la carga en los servidores de aplicación.

### Modelo de aplicación
![modeloAplicacion](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/LucianoMay%20-Semana3/Despliegue.png)
### ...

## Vista de Información
### Modelo Entidad Relación

Para la vista de Información tenemos el modelo entidad relación el cual nos proporciona información de los datos que serán almacenados en la base de datos, las entidades, junto con las relaciones que tiene cada entidad con las demás. 
Para este sprint estaremos enfocados en los elementos que tienen relación con los requerimientos funcionales que tienen asociados el requerimiento de calidad de latencia. (producto, categoría, inventario, fabricante)
![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Sprint%201%20-%20Latencia/modeloEntidadRelacion.PNG)

Convenciones
![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Sprint%201%20-%20Latencia/convencionesEntidadRelacion.png)

### Modelo de Flujo de Datos 
Se representa un flujo completo, tomando como punto de partida la acción de consultar inventario existente por parte de el encargado de compras, quien consulta a los fabricantes correspondientes y genera una orden de compra, que es persistida y el inventario es actualizado.

Con la orden de venta generada, se notifica al encargado de despacho, este debe consultar dicha orden, consultar y programar rutas y finalmente se va a actualizar el inventario.Para esta orden también se genera (con apoyo del sistema de facturación electrónica) la factura correspondiente, cuyos datos deben ser persistidos.

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%2014%20-%20Grupal%20Semana%206/Flujo%20de%20datos.png)

Convenciones

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%2014%20-%20Grupal%20Semana%206/convecionesflujodatos.PNG)

### ...

