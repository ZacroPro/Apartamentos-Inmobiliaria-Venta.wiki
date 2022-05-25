### Almacenar un destino de viaje
## Identificación


| Campo| Información|
| -----| ---- |
| Autor | Grimaldo - 28/03/2022 |
| Nombre | Administrar venta de apartamentos |
| Descripción |Se llenan los datos por el usuario ,Selecciona el tipo  de apartamento , ingresa el valor , verifica que los datos no sean nulos y se guarda el los datos del registro  usando  valor a pagar , Apartamento , cliente |
| Datos entrada| valor a pagar , Apartamento , cliente |
| Datos salida| " Venta exitosa " |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/101824564/164402434-5f8f0994-4035-41c4-a47f-0e36c0af6d00.png)|
|       | ![image](https://user-images.githubusercontent.com/101824564/164777116-fba03cd2-7e32-402d-a6ac-8a140c62ca2b.png)| 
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