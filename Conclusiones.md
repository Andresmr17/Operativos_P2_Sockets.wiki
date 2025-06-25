## ✅ Conclusiones

El proyecto **RoboticTEC** logró cumplir satisfactoriamente con los objetivos planteados, estableciendo una comunicación efectiva entre el software del sistema operativo y el hardware físico (Arduino con mano robótica) mediante el desarrollo e integración de un driver personalizado de Linux. Esta capa de bajo nivel permitió controlar el dispositivo y simular escritura física de manera precisa.

Aunque no se implementó un entorno distribuido real, el sistema simula correctamente el paralelismo al ejecutar los nodos de procesamiento en terminales separadas. Esto fue suficiente para demostrar el reparto de carga y la coordinación entre procesos bajo una arquitectura *master–worker*, evidenciando los principios de sistemas distribuidos.

La utilización de **sockets TCP/IP** facilitó enormemente la implementación de la comunicación entre cliente, servidor y nodos. Gracias a esta tecnología estándar, se pudo diseñar un sistema flexible y modular, que podría extenderse fácilmente a redes reales.

El uso de la biblioteca **libsodium** aportó una capa de seguridad y autenticación en la transmisión de datos. Aunque la prioridad del proyecto no era la criptografía, esta implementación permitió reforzar buenas prácticas de diseño seguro en comunicaciones distribuidas.

En conjunto, el proyecto no solo demostró dominio técnico en programación en C y en el desarrollo de drivers, sino también la capacidad de integrar múltiples niveles de abstracción —desde la manipulación de hardware hasta la gestión de procesos concurrentes— en un sistema funcional, coordinado y bien estructurado.
