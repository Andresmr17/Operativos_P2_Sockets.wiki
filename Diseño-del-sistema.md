## 🧠 Diseño del sistema
El sistema implementado sigue una arquitectura distribuida con múltiples niveles de software que interactúan para procesar, analizar y representar información mediante un dispositivo físico. A continuación se describen las capas, el flujo de ejecución y la organización de los componentes.

### 🧱 Diagrama de capas
Del modelo propuesto en el enunciado, el proyecto está dividido en las siguientes capas funcionales:

*(Aquí puedes agregar una imagen o esquema del diagrama de capas si lo deseas, usando `![Texto alt](ruta/imagen.png)`)*
  
Cada capa tiene una responsabilidad específica y se comunica únicamente con las capas adyacentes, garantizando modularidad y separación de responsabilidades.

### 🔄 Flujo de ejecución
El sistema se ejecuta de la siguiente forma, en orden cronológico:

1. **Cliente:**
   - Lee un archivo de texto.
   - Divide el contenido en 3 fragmentos.
   - Cifra cada fragmento usando `libsodium`.
   - Envía cada fragmento cifrado al servidor mediante sockets TCP/IP.

2. **Servidor:**
   - Recibe los fragmentos del cliente.
   - Se conecta con tres nodos (puertos 9001, 9002, 9003).
   - Reenvía un fragmento a cada nodo.
   - Recibe de cada nodo una lista de palabras y su conteo.
   - Fusiona los resultados y determina la palabra más repetida.
   - Envía el resultado al Arduino mediante UART (usando la biblioteca `uart_control`).

3. **Nodos:**
   - Descifran el fragmento recibido.
   - Cuentan la frecuencia de cada palabra.
   - Devuelven los datos al servidor.

4. **Driver y Arduino:**
   - El driver permite que el servidor envíe texto directamente al Arduino mediante USB.
   - El Arduino interpreta los caracteres y mueve una mano robótica para escribir la palabra más frecuente.

### 📦 Diagrama de componentes y flujo de datos
A continuación se muestra una representación simplificada del sistema y sus comunicaciones:
*(Aquí puedes agregar una imagen o esquema del diagrama de capas si lo deseas, usando `![Texto alt](ruta/imagen.png)`)*
