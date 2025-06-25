= 📘 Introducción =

== 🎯 Objetivo general ==
Este proyecto busca implementar un sistema distribuido que integre comunicación entre software y hardware a través del sistema operativo. Se desarrollan todas las capas necesarias para que un dispositivo físico (una mano robótica) sea capaz de escribir señalando letra por letra en un medio externo (un cartel de letras) la palabra más repetida contenida en un archivo de texto, utilizando un enfoque de procesamiento paralelo y comunicación segura donde se prioriza la confidencialidad de los datos transmitidos entre el cliente y el servidor (y también entre servidor y nodos) mediante cifrado simétrico autenticado.

== 🧠 Fundamento teórico ==

=== Sistemas distribuidos ===
El sistema está distribuido en múltiples procesos: un servidor central y tres nodos trabajadores. Cada nodo actúa como un procesador independiente que recibe tareas específicas desde el servidor. Este modelo distribuye la carga de procesamiento, permitiendo ejecutar análisis de palabras en paralelo.

* 🔧 Funciones clave: run_node() en nodo.c, run_server() en servidor.c.
* 📄 Archivos: servidor.c, nodo.c.

=== Modelo cliente-servidor ===
El cliente lee un archivo, lo divide en fragmentos y se conecta al servidor mediante sockets TCP/IP. El servidor actúa como coordinador, aceptando la conexión y redistribuyendo las partes a los nodos. Esto sigue el clásico patrón cliente-servidor donde uno inicia la petición y el otro responde y coordina.

* 🔧 Funciones clave: run_client() en cliente.c, run_server() en servidor.c.
* 📄 Archivos: cliente.c, servidor.c.

=== Procesamiento paralelo ===
El sistema implementa una simulación de procesamiento distribuido utilizando terminales separadas. El servidor actúa como nodo maestro (master) y delega la carga de trabajo en tres procesos independientes (workers) llamados nodos, que se ejecutan localmente. Cada nodo recibe un fragmento del archivo, lo descifra y analiza en paralelo con los otros, aprovechando la concurrencia del sistema operativo sin necesidad de infraestructura distribuida real.

* 🔧 Funciones clave: procesar_texto() y agregar_palabra() en nodo.c.
* 📄 Archivos: nodo.c.

=== Criptografía simétrica con claves compartidas ===
Se genera un secreto compartido entre cliente y servidor usando curvas de Diffie–Hellman (crypto_scalarmult) y se deriva una clave simétrica (crypto_generichash). Los datos se cifran con crypto_aead_chacha20poly1305_ietf_encrypt antes de enviarse. Esto asegura confidencialidad e integridad sin necesidad de SSL.

* 🔧 Funciones: generate_shared_secret(), derive_symmetric_key(), encrypt_message(), decrypt_message()
* 📄 Archivos: encrypt.c, encrypt.h, usados en cliente.c, nodo.c, servidor.c.

=== Desarrollo de drivers ===
Se implementa un módulo del kernel en Linux (usb_driver_arduino.c) que permite crear el dispositivo /dev/proyecto_arduino_usb. El driver usa comunicación USB tipo bulk con un Arduino sin depender de controladores genéricos como ch341, permitiendo una interfaz controlada desde el espacio de usuario.

* 🔧 Funciones: arduino_probe(), arduino_write(), arduino_open()
* 📄 Archivos: usb_driver_arduino.c

=== Interacción con hardware ===
El servidor utiliza una biblioteca personalizada (uart_control.c) para transmitir, carácter por carácter, la palabra más repetida y su frecuencia al Arduino a través de UART. Cada carácter recibido se interpreta como una orden de movimiento. El Arduino traduce esa letra en coordenadas (x, y) previamente calibradas y mueve una mano robótica hacia esa posición, simulando la escritura sobre un teclado o superficie. Una vez finalizado el mensaje, se envía una señal especial (como END\n) para indicar que la escritura ha terminado.

* 🔧 Funciones utilizadas: uart_control_write_string(), uart_control_write_char(), uart_control_signal_done()
* 📄 Archivos involucrados: uart_control.c, uart_control.h

= 🗂 Descripción general del sistema =

== Cliente ==
* Lee un archivo de texto.
* Lo divide en 3 fragmentos.
* Cifra cada fragmento.
* Envía los datos al servidor.

== Servidor ==
* Recibe los 3 fragmentos cifrados.
* Redistribuye cada uno a un nodo.
* Recibe los resultados (conteos de palabras).
* Determina cuál palabra es la más frecuente globalmente.
* La envía al hardware mediante la biblioteca UART personalizada.

== Nodos ==
* Descifran sus fragmentos.
* Realizan análisis de frecuencia de palabras.
* Devuelven sus resultados al servidor.

== Driver + Biblioteca UART ==
* El driver se encarga de comunicar el sistema operativo con el Arduino por USB utilizando un protocolo Bulk.
* La biblioteca ofrece funciones de alto nivel para escribir texto al Arduino desde el espacio de usuario.

== Arduino ==
* El Arduino, mediante el archivo controlador.ino,  recibe caracteres por UART y, usando un mapeo definido en el código, convierte cada letra en coordenadas (x, y). Luego mueve una mano robótica hacia esas posiciones para simular escritura. Al finalizar la palabra, ejecuta una señal indicando que el proceso está completo.

= 🔍 En este proyecto se demuestra: =
* La capacidad de implementar un sistema de múltiples capas que incluye: cliente, servidor, procesamiento paralelo, cifrado y hardware.
* La integración de un módulo del kernel de Linux, biblioteca en C y programas en espacio de usuario.
* La ejecución de comunicación segura y transmisión de datos cifrados.
* La sincronización de múltiples procesos en un entorno distribuido.
* El control directo de hardware desde un sistema Linux moderno.

= 💻 Ambiente de desarrollo =

== 🖥️ Sistema operativo ==
* Distribución utilizada: Ubuntu Linux 24.04 LTS.
* Versión del kernel: 6.11.0-26-generic.
Esta versión permitió compilar y cargar correctamente el módulo del kernel para la comunicación directa con el Arduino, sin conflictos con drivers genéricos.

== 🧑‍💻 Lenguaje y herramientas de desarrollo ==
* Lenguaje de programación principal: C.
* Compilador utilizado: gcc, compatible con C99+.
* Sistema de construcción: make, con Makefiles personalizados por módulo.
* Biblioteca de criptografía: libsodium, utilizada para implementar cifrado simétrico con autenticación (XChaCha20-Poly1305) y derivación de claves compartidas.
* Comunicación en red: Implementada mediante sockets TCP/IP estándar, para la interacción entre cliente, servidor y nodos.
* Arduino IDE: Utilizado exclusivamente para cargar el firmware que controla la mano robótica conectada por USB.
* Driver personalizado: Desarrollado en C como módulo del kernel (.ko), permitiendo la creación de un archivo de dispositivo (/dev/proyecto_arduino_usb) para comunicar el sistema operativo con el Arduino sin usar controladores genéricos como ch341.

= 🧱 Estructura de módulos del sistema =
El proyecto se encuentra organizado en directorios separados, cada uno con responsabilidad clara:

* Cliente/: Contiene el programa que lee y cifra un archivo de texto, y lo envía fragmentado al servidor.
* Servidor/: Ejecuta la lógica de coordinación, recibe los fragmentos, los distribuye a los nodos, recolecta resultados y envía el mensaje final al hardware.
* Nodos/: Ejecutan procesos en paralelo que descifran los fragmentos y cuentan las palabras localmente.
* Driver-Biblioteca/: Incluye el driver del kernel (usb_driver_arduino.c) y la biblioteca en espacio de usuario (uart_control.c) para la comunicación UART con el Arduino.

= 🔌 Hardware utilizado =
* Microcontrolador: Arduino UNO clónico.
* Conexión: USB tipo B directa al sistema Linux.
* Dispositivo controlado: Mano robótica calibrada, que traduce caracteres en coordenadas (x, y) para simular escritura sobre una superficie física.
* Retroalimentación final: El Arduino interpreta una señal especial (END\n) para marcar la finalización del mensaje y ejecutar una acción visible (como mover a una posición de reposo o activar un LED).

= 🧠 Diseño del sistema =

== 🧱 Diagrama de capas ==
Del modelo propuesto en el enunciado, el proyecto está dividido en las siguientes capas funcionales:

Cada capa tiene una responsabilidad específica y se comunica únicamente con las capas adyacentes, garantizando modularidad y separación de responsabilidades.

== 🔄 Flujo de ejecución ==
El sistema se ejecuta de la siguiente forma, en orden cronológico:

=== Cliente ===
* Lee un archivo de texto.
* Divide el contenido en 3 fragmentos.
* Cifra cada fragmento usando libsodium.
* Envía cada fragmento cifrado al servidor mediante sockets TCP/IP.

=== Servidor ===
* Recibe los fragmentos del cliente.
* Se conecta con tres nodos (puertos 9001, 9002, 9003).
* Reenvía un fragmento a cada nodo.
* Recibe de cada nodo una lista de palabras y su conteo.
* Fusiona los resultados y determina la palabra más repetida.
* Envía el resultado al Arduino mediante UART (usando la biblioteca uart_control).

=== Nodos ===
* Descifran el fragmento recibido.
* Cuentan la frecuencia de cada palabra.
* Devuelven los datos al servidor.

=== Driver y Arduino ===
* El driver permite que el servidor envíe texto directamente al Arduino mediante USB.
* El Arduino interpreta los caracteres y mueve una mano robótica para escribir la palabra más frecuente.
