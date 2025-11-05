Documentación de la gestión
1. Descripción general

El proyecto Sistema de Detección Facial y Monitoreo de Humedad con ESP32-S3-CAM tiene como propósito integrar tecnologías de visión artificial y sensores ambientales en un solo sistema inteligente, capaz de reconocer rostros registrados en una base de datos y medir la humedad del entorno en tiempo real.
El sistema utiliza una placa ESP32-S3-CAM, que combina cámara, procesamiento local e interfaces de red, permitiendo la ejecución de modelos de reconocimiento facial y la transmisión de datos hacia plataformas en la nube o bases de datos locales.


2. Objetivos
Objetivo general

Desarrollar un sistema basado en ESP32-S3-CAM que realice el análisis facial y el monitoreo de la humedad, validando la identidad de los usuarios y registrando parámetros ambientales en una base de datos para su posterior gestión y análisis.

Objetivos específicos

Configurar la ESP32-S3-CAM para la captura y procesamiento de imágenes faciales en tiempo real.

Implementar un algoritmo de comparación facial que determine si la persona detectada se encuentra en la base de datos.

Establecer comunicación entre el dispositivo IoT y una base de datos para almacenar los registros de detección y condiciones ambientales.

Evaluar la precisión, estabilidad y eficiencia del sistema en entornos de prueba.

3. Justificación

En la actualidad, los sistemas inteligentes combinan procesamiento de imágenes, sensores ambientales y conectividad IoT para crear soluciones autónomas y eficientes. Este proyecto permite explorar dichas capacidades mediante un módulo de bajo costo, como la ESP32-S3-CAM, que integra cámara, Wi-Fi y capacidad de procesamiento.


4. Alcance del sistema

El sistema abarca las siguientes funciones:

Captura de imágenes faciales y análisis de similitud con una base de datos local o remota.

Registro automático de la humedad ambiente en intervalos definidos.

Comunicación inalámbrica con un servidor o plataforma de almacenamiento.

Interfaz de monitoreo que permite visualizar los datos capturados (rostros detectados, nivel de humedad y fecha/hora).

Operación autónoma del dispositivo sin intervención constante del usuario.

El alcance no incluye la gestión de temperatura, el reconocimiento de múltiples rostros simultáneos ni la implementación de seguridad biométrica avanzada (como detección de vida o spoofing).

5. Actores del sistema

Administrador del sistema: Encargado de registrar usuarios, supervisar el funcionamiento y mantener la base de datos actualizada.

Dispositivo ESP32-S3-CAM: Actúa como el núcleo del sistema, realizando la captura de imágenes, detección facial y lectura del sensor de humedad.

Base de datos / Servidor IoT: Almacena la información facial y los registros de humedad, permitiendo la verificación de identidad y el análisis histórico.

Módulo de visualización o aplicación cliente: Interfaz (web o móvil) que permite consultar los resultados, monitorear el ambiente y gestionar los usuarios.

6. Requerimientos del sistema
Requerimientos funcionales

RF1: El sistema debe capturar imágenes faciales utilizando la cámara de la ESP32-S3-CAM.

RF2: El sistema debe comparar las imágenes capturadas con los registros existentes en la base de datos.

RF3: El sistema debe enviar los datos de reconocimiento y humedad al servidor mediante Wi-Fi.

RF4: El sistema debe generar alertas o registros cuando detecte un rostro no reconocido.

Requerimientos no funcionales


RNF1: La comunicación debe realizarse mediante protocolo seguro HTTP o MQTT.

RNF2: El tiempo de respuesta para detección facial no debe superar los 2 segundos.

RNF3: La base de datos debe soportar al menos 100 registros faciales.


7. Procesos de gestión y funcionamiento

Inicio del sistema: La ESP32-S3-CAM se inicializa, configura los periféricos de cámara y sensor de humedad, y se conecta a la red Wi-Fi.

Captura de imagen facial: El sistema detecta la presencia de un rostro y toma una imagen para procesarla localmente.

Comparación facial: Se realiza la verificación contra la base de datos; si el rostro coincide, se autoriza la acción correspondiente.

Envío de datos: Se transmiten los resultados (imagen procesada, nivel de humedad, fecha y hora) al servidor.

Visualización y análisis: El administrador y los usuarios pueden acceder al panel de monitoreo para consultar los datos y el historial.

8. Conclusión

El Sistema de Detección Facial y Monitoreo de Humedad con ESP32-S3-CAM demuestra la viabilidad de integrar múltiples tecnologías IoT en un entorno embebido de bajo costo. Su implementación favorece la seguridad, el control ambiental y la gestión inteligente de datos, permitiendo ampliar su aplicación a escenarios industriales, educativos y domésticos.
