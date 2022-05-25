### Almacenar un destino de viaje
## Identificación


| Campo| Información|
| -----| ---- |
| Autor | Grimaldo - 28/03/2022 |
| Nombre | Administrar venta de apartamentos |
| Descripción |Selecciona el tipo  de apartamento y ingresa el valor a pagar para finalizar realizando la compra usando  nombre , telefono , documento ,valor a pagar , Factura , cuenta|
| Datos entrada|  nombre , telefono , documento ,valor a pagar , Factura , cuenta |
| Datos salida| " Venta exitosa " |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/101824564/170181616-e79707dc-ec50-4816-bdca-56f3319965a4.png)|
|       | ![image](https://user-images.githubusercontent.com/101824564/170181431-274b2fab-99d6-4915-b3e2-7e7bb1c5c646.png)|
  
| Autor | Grimaldo - 28/03/2022 |


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que el valor a pagar este concorde con  tipo de Apto (Pequeño, Mediano , Grande). |
| | 5. Validar que la compra este registrada |
| | 6. Validar que se realizo la factura |
| | 7. Validar que hay un Apto en uso y no se debe de poder vender |
| | 8. Generar el mensaje de compra exitosa. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de compra|