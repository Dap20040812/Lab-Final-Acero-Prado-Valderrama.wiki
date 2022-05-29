## Criterios de diseño
El diseño se implementó pensado en como el cliente iba a lograr comunicarse con el servidor para realizar su solicitud de datos al utilizar el socket UDP teniendo en cuenta que en este no se asegura la llegada de todos los paquetes, por lo que se muestra el paso a paso de cómo se realiza este procedimiento.

## Diagramas de flujo general (o diagrama de actividades)
![image](https://user-images.githubusercontent.com/78450717/170895934-5c8fb2f4-91e0-46fb-9614-e92a3d3ddb7f.png)

## Diagrama de tiempo (o diagrama de secuencia).
![image](https://user-images.githubusercontent.com/78450717/170895942-a3e9669f-e69f-4907-ac17-66e9a94808bf.png)
![image](https://user-images.githubusercontent.com/78450717/170895945-5e6ad5a2-5798-4059-a8f6-7d19501c3fec.png)

## Códigos documentados totalmente

> Cliente

![image](https://user-images.githubusercontent.com/78450717/170895964-f94b93c9-a030-4d6d-81af-f1c4e08a86f0.png)
![image](https://user-images.githubusercontent.com/78450717/170895967-12e5f63d-170f-4d96-8f80-7aeff5bacf96.png)
![image](https://user-images.githubusercontent.com/78450717/170895969-b93b11a6-3dab-40c2-a60c-b96698621605.png)

> Servidor

![image](https://user-images.githubusercontent.com/78450717/170895996-6a2e641b-62b2-4b37-9fcd-9e4e784f4b1a.png)
![image](https://user-images.githubusercontent.com/78450717/170896000-329e2314-c0e0-4482-986d-2d3a5873a802.png)
![image](https://user-images.githubusercontent.com/78450717/170896001-196b0477-a9d5-4e3b-8482-c46ea9474e30.png)

## Configuración experimental y resultados de validación.

Para verificar el funcionamiento de la configuración experimental del socket, se optó por imprimir un mensaje “ping” de los paquetes que fueran recibidos acompañados del número del paquete, mientras los que eran mayores de 5 en los números aleatorios no se mostraban dando por hecho que había perdida del paquete.
 
