# Proyecto Final – RoboticTEC 🤖

**Curso:** Principios de Sistemas Operativos  
**Período:** I Semestre 2025  
**Institución:** Instituto Tecnológico de Costa Rica  

Este proyecto representa el trabajo final del curso *Principios de Sistemas Operativos*, donde se desarrolló un sistema distribuido que simula procesamiento paralelo y permite controlar una mano robótica desde software mediante comunicación segura.

El sistema permite leer un archivo de texto, identificar la palabra más repetida a través de nodos concurrentes, y luego enviar el resultado a un microcontrolador que escribe la palabra físicamente con una mano robótica. Todo el procesamiento y control fue implementado en lenguaje C, incluyendo sockets TCP/IP, cifrado simétrico con `libsodium`, y un driver personalizado para comunicación directa con el hardware.

---

## 👥 Autores

- **Josué Granados Chacón**  
- **Luis Alfredo González Sánchez**  
- **Mariana Rojas Rojas**  
- **Andrés Molina Redondo**

---

## Contenido de la wiki

En las siguientes secciones se documenta todo el desarrollo técnico del sistema:

### 📘 [Introducción](Introduccion)
Presenta el contexto y los objetivos del proyecto, orientados a demostrar la integración entre software de bajo nivel y hardware físico, mediante un enfoque modular y distribuido.

### 🧠 [Fundamento teórico](Introduccion)
Describe los conceptos clave: sistemas distribuidos, cliente-servidor, procesamiento paralelo simulado, criptografía simétrica, drivers Linux, y UART hacia Arduino.

### 🗂️ [Diseño del sistema](Diseño-del-sistema)
Explica la arquitectura general, el flujo de datos entre procesos y la interacción con el hardware. Se incluyen diagramas ASCII y cronología del sistema.

### 💻 [Ambiente de desarrollo](Ambiente-de-desarrollo)
Detalla el entorno utilizado: Ubuntu 24.04, kernel 6.11, lenguaje C, Makefiles, libsodium, y microcontrolador Arduino UNO clónico conectado por USB.

### 🛠️ [Compilación y ejecución](Compilación-y-ejecución)
Guía paso a paso para compilar el driver, ejecutar nodos, servidor y cliente, además de verificar la correcta conexión del hardware.

### ✅ [Conclusiones](Conclusiones)
Resumen de resultados alcanzados y aprendizajes. Se destacan la modularidad del sistema, la sincronización entre procesos y la integración entre software y hardware de bajo nivel.

---

🔍 Te invitamos a explorar cada página para comprender a fondo cómo se construyó **RoboticTEC**, un sistema funcional que combina programación concurrente, seguridad en la transmisión de datos y control físico de hardware desde Linux.
