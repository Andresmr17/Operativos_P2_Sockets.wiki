## 🛠️ Compilación y ejecución

### 📦 1. Compilar el driver y la biblioteca

Ingresa al directorio del driver:

    cd Driver-Biblioteca/
    make

Esto compilará el archivo `usb_driver_arduino.ko`, un módulo del kernel para comunicación directa con el Arduino.

**Opcional:** si tu sistema carga automáticamente un driver genérico como `ch341`, es recomendable bloquearlo para evitar conflictos:

    echo "blacklist ch341" | sudo tee /etc/modprobe.d/blacklist-ch341.conf
    sudo update-initramfs -u
    sudo reboot

Tras reiniciar o compilar, puedes insertar el módulo con:

    sudo insmod usb_driver_arduino.ko

Verifica que se haya creado el dispositivo:

    ls /dev/proyecto_arduino_usb

Y otorga permisos de escritura:

    sudo chmod 666 /dev/proyecto_arduino_usb

---

### ⚙️ 2. Obtener el VID y PID de tu Arduino

Para identificar correctamente tu dispositivo, ejecuta:

    lsusb

Ejemplo de salida:

    Bus 001 Device 005: ID 2341:0043 Arduino SA Uno R3

Esto indica:

- **VID (Vendor ID):** `0x2341`
- **PID (Product ID):** `0x0043`

Asegúrate de que estos valores coincidan con los definidos en tu driver (`usb_driver_arduino.c`). Si no, deberás modificarlos y recompilar.

---

### 🧠 3. Ejecutar los nodos (en terminales separadas)

Los nodos deben ejecutarse en puertos consecutivos, como 9001, 9002 y 9003:

    cd Nodos/
    ./nodo 9001
    ./nodo 9002
    ./nodo 9003

Cada nodo esperará una conexión desde el servidor.

---

### 🧩 4. Ejecutar el servidor

Una vez que los nodos estén activos, abre una nueva terminal y ejecuta:

    cd Servidor/
    ./servidor

El servidor escuchará en el puerto 9000 y distribuirá los fragmentos a los nodos.

---

### 📨 5. Ejecutar el cliente

En otra terminal, ejecuta el cliente pasando el archivo de entrada (por ejemplo, `test_input`):

    cd Cliente/
    ./cliente ../test_input

Esto iniciará el envío del archivo, cifrará su contenido, y lo transmitirá al servidor.

---

### ✅ 6. Verificación del sistema

Antes de correr el cliente, asegúrate de que todos los procesos estén activos y escuchando:

    netstat -ln | grep ':900'

Deberías ver los puertos `:9000`, `:9001`, `:9002` y `:9003` en estado `LISTEN`.
