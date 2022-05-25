### Almacenar un destino de viaje
## Identificación


| Campo| Información|
| -----| ---- |
| Autor | Grimaldo - 28/03/2022 |
| Nombre | Administrar venta de apartamentos |
| Descripción | Suma los valores del saldo para decir cuanto a pagado el usuario y muetsra cuanto falta por pagar del apto saldo , documento , numeroFactura  |
| Datos entrada| saldo , documento , numeroFactura |
| Datos salida| Se realiza el cambio en el saldo y la compra del apto |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/101824564/170182062-256a82da-9975-4df9-8fd8-f4e517b0c491.png)|
|       | ![image](https://user-images.githubusercontent.com/101824564/170182177-3ef94e5a-e67c-4a9e-b2c1-47177a3d209d.png)|
  
| Autor | Grimaldo - 28/03/2022 |


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Realizar Movimiento"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que el documento este registrado |
| | 5. Validar el numero de la factura sea correcto|
| | 6. Validar que no sea nulo el valor a pagar |
| | 7. Validar que hay un Apto en uso y no se debe de poder vender |
| | 8. Se realiza el cambio de saldo  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de compra|