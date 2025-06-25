## 💻 Ambiente de desarrollo
Este proyecto fue desarrollado y probado en un entorno Linux moderno, utilizando herramientas estándar del ecosistema C, junto con bibliotecas de criptografía y programación de dispositivos embebidos. A continuación, se detallan los aspectos principales del entorno de trabajo:

### 🖥 Sistema operativo
- **Distribución utilizada:** Ubuntu Linux 24.04 LTS.
- **Versión del kernel:** 6.11.0-26-generic.

Esta versión permitió compilar y cargar correctamente el módulo del kernel para la comunicación directa con el Arduino, sin conflictos con drivers genéricos.

### 🧑‍💻 Lenguaje y herramientas de desarrollo
- **Lenguaje de programación principal:** C.
- **Compilador utilizado:** `gcc`, compatible con C99+.
- **Sistema de construcción:** `make`, con Makefiles personalizados por módulo.
- **Biblioteca de criptografía:** `libsodium`, utilizada para implementar cifrado simétrico con autenticación (XChaCha20-Poly1305) y derivación de claves compartidas.
- **Comunicación en red:** Implementada mediante sockets TCP/IP estándar, para la interacción entre cliente, servidor y nodos.
- **Arduino IDE:** Utilizado exclusivamente para cargar el firmware que controla la mano robótica conectada por USB.
- **Driver personalizado:** Desarrollado en C como módulo del kernel (.ko), permitiendo la creación de un archivo de dispositivo (`/dev/proyecto_arduino_usb`) para comunicar el sistema operativo con el Arduino sin usar controladores genéricos como ch341.

### 🧱 Estructura de módulos del sistema
El proyecto se encuentra organizado en directorios separados, cada uno con responsabilidad clara:

- `Cliente/`: Contiene el programa que lee y cifra un archivo de texto, y lo envía fragmentado al servidor.
- `Servidor/`: Ejecuta la lógica de coordinación, recibe los fragmentos, los distribuye a los nodos, recolecta resultados y envía el mensaje final al hardware.
- `Nodos/`: Ejecutan procesos en paralelo que descifran los fragmentos y cuentan las palabras localmente.
- `Driver-Biblioteca/`: Incluye el driver del kernel (`usb_driver_arduino.c`) y la biblioteca en espacio de usuario (`uart_control.c`) para la comunicación UART con el Arduino.

### 🔌 Hardware utilizado
- **Microcontrolador:** Arduino UNO clónico.
- **Conexión:** USB tipo B directa al sistema Linux.
- **Dispositivo controlado:** Mano robótica calibrada, que traduce caracteres en coordenadas (x, y) para simular escritura sobre una superficie física.
- **Retroalimentación final:** El Arduino interpreta una señal especial (`END\n`) para marcar la finalización del mensaje y ejecutar una acción visible (como mover a una posición de reposo o activar un LED).
