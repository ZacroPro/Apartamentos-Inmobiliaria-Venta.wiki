### Almacenar un destino de viaje
## Identificación


| Campo| Información|
| -----| ---- |
| Autor | Grimaldo - 28/03/2022 |
| Nombre | Administrar venta de apartamentos |
| Descripción |Una vez se realice la compra se podra consultar el usuario  donde se vera nombre , documento , telefono ,saldoPagado|
| Datos entrada| nombre , documento , telefono ,saldoPagado|
| Datos salida| Muestra datos en la tabla los datos |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/101824564/170182702-6eda6f4f-b952-4cd6-b468-5945d02ab47c.png)|
|       | ![image](https://user-images.githubusercontent.com/101824564/170182807-5072ef41-4660-4cdb-b7ee-80ffa5b0de50.png)|
|       |![image](https://user-images.githubusercontent.com/101824564/170182921-bf20ef53-1307-49bc-9967-66e0acdbc324.png) |

  
| Autor | Grimaldo - 28/03/2022 |


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Consultar datos guardados |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que el valor a pagar este concorde con  tipo de Apto (Pequeño, Mediano , Grande). |
| | 5. Validar que la compra este registrada |
| | 6. Validar que se realizo la factura |
| | 7. Validar que hay un Apto en uso y no se debe de poder vender |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de compra|