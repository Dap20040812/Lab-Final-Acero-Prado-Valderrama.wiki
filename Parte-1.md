## a) Realice una revisión de los conceptos principales asociados a los siguientes temas:  Modelo Cliente-Servidor, y funcionamiento Ping. Documente lo encontrado.

El modelo de cliente-servidor hace parte de la capa de aplicación, para lograr entenderlo es importante saber quién es el cliente y el servidor, el primero es el que solicita datos o informacion sin depender de la ubicación fisica del servidor y el segundo es el que responde a esta solicitud realizada por el cliente o realiza la gestión de los datos. Con lo antes mencionado podemos decir que este modelo se encarga de realizar solicitudes y respuestas entre el cliente y el servidor permitiendo una comunicación y complemento entre ellos.[1]

Por otra parte, el funcionamiento PING se basa en el intercambio de infromacion mediante el envío de mensajes ICMP de 32bytes en una IP determinada desde un PC o cliente, en el que importa el tiempo que tarde en enviar el paquete ya que entre menor tiempo tarde mayor será la calidad de la conexión. Aunque si no obtienen respuesta por parte del router al ser enviada, puede ser por la configuracion del dispositivo. El PING nos brinda un periodo de validez de los paquetes junto con un tiempo de respuesta con el fin de verificar el estado de una conexión.[2]

## b) Elabore una breve descripción de la funcionalidad y utilidad de socket TCP y UDP.  Documente lo encontrado.

La utilidad del socket TCP (Protocolo de Control de Transmisión) y UDP (Protocolo de Datagrama de Usuario) es tener una comunicación y eficiencia al lograr enviar y recibir informacion al localizarse uno con otro, esto al hacer uso del modelo cliente-servidor. Ahora bien, el socket TCP proporciona seguridad en el intercambio de informacion, por lo que este se utiliza cuando no se quiere perder ningún dato y que no posea ningún error en el proceso, ademas de garantizar la llegada de sus paquetes en el orden en el que son transmitidos requiriendo consigo de una conexión. Por otro lado, el socket UDP tiene una comunicación asíncrona, no asegura la llegada de todos los paquetes ni el orden en que fueron enviados y no estan enfocados en la conexión.[3]

## c) Averigüe cómo comunicar dos máquinas virtuales (misma red). Documente lo encontrado.

La comunicación ente máquinas virtuales las realizamos para obtener diferentes pruebas al enviar informacion. Ahora bien, para lograr esto es necesario de inicializar la máquina virtual simulando nuestros servidores y una red LAN con diferentes dispositivos, por lo que los pasos que se mencionaran a continuación son de gran importancia.[4]

* Instalar nuestra máquina virtual que en nuestro caso es Virtualbox.
* Seleccionamos un sistema operativo para luego dirigirnos a la opción de configuracion en la que se seleccionara la opción de red.
* En la opción de red verificamos que este habilitado la opción adaptadora de red
* Cambiamos la opción de conexión a NAT a Adaptador Puente y definimos un nombre que deseemos para este. Cabe destacar que el Adaptador puente simula una conexión física a la red de la máquina virtual al obtener una IP lo cual permite tener las mismas funcionalidades que en un equipo fisico.
* En el campo de nombre seleccionamos wlan() y si es una conexión con cable seleccionamos eth().
* Corremos maquina virtual
* En el terminal digitamos el comando sudo apt-get install nmap. Esto es para verificar la correcta instalación del paquete nmap. 
* Comprobamos IP con el comando ifconfig
* Comprobamos de los equipos dentro de la terminal mediante el comando sudo nmap (junto con la IP que nos haya salido en el paso anterior o la puerta de entrada de nuetro router) 
* Finalmente, con esto realizado podemos interactuar con nuestros dispositivos.