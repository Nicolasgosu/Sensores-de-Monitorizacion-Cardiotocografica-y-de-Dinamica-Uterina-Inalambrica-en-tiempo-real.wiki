Nuestro proyecto se centra en el desarrollo de un "Sensor de Monitorización Cardiotocográfica y de la Dinámica Uterina Inalámbrico en Tiempo Real". Esta tecnología se propone como una herramienta vital para el seguimiento de embarazos de alto riesgo, proporcionando datos críticos en tiempo real sobre la frecuencia cardíaca fetal y la actividad de las contracciones uterinas. 

El sensor, diseñado para ser no invasivo y de fácil uso, se comunica mediante tecnología inalámbrica con una plataforma centralizada a la que los profesionales de la salud pueden acceder de forma remota. Este enfoque ofrece múltiples beneficios: 

1. **Monitoreo Continuo y Accesible:** Con el sensor inalámbrico, los médicos y el personal de enfermería pueden supervisar continuamente la salud fetal y la actividad uterina sin la necesidad de estar físicamente presentes junto a la paciente. 

1. **Movilidad para la Gestante:** Al ser inalámbrico, el sensor permite a la gestante moverse libremente, lo que es esencial para su comodidad y bienestar, especialmente durante labor prolongada o monitoreo a largo plazo. 

1. **Intervenciones Oportunas:** Con la capacidad de transmitir datos en tiempo real, el equipo médico puede identificar y responder rápidamente a signos de trabajo de parto prematuro o complicaciones, lo que puede ser crucial para el bienestar del feto y la madre. 

1. **Extensión de la Atención Prenatal:** La tecnología permite el seguimiento en zonas rurales o remotas, mejorando la accesibilidad a la atención prenatal de calidad y reduciendo la brecha en la salud maternoinfantil. 

La implementación de este sensor ayudará a superar los retos que enfrentan los sistemas de salud con recursos limitados, mejorando la detección temprana de posibles complicaciones y optimizando la atención prenatal. Con el monitoreo inalámbrico, las mujeres embarazadas de alto riesgo pueden recibir una atención más segura y eficaz, lo cual es esencial para mejorar los resultados perinatales y la experiencia del parto. Principio del formulario 

# Faja de Monitoreo
La faja de monitoreo es una parte central de este dispositivo y proporciona comodidad y movilidad a las embarazadas durante el período cercano al parto. Está diseñada para adaptarse a diferentes tamaños y se coloca estratégicamente en el abdomen para permitir una medición precisa de los datos.
 
## Los sensores utilizados en este dispositivo incluyen: 

* Transductor de Ultrasonido Doppler: Este sensor es capaz de medir la frecuencia cardíaca fetal utilizando ultrasonido. Detecta los latidos cardíacos del feto y genera una señal de audio que representa la frecuencia cardíaca. 

* Sensor de Presión (Tocotransductor): El sensor de presión se utiliza para medir las contracciones uterinas. Puede ser un sensor de presión piezoeléctrico o un sensor resistivo de deformación (strain gauge) que detecta cambios en la presión ejercida en la pared abdominal debido a las contracciones uterinas. 

#  Conexión de Sensores a la Placa

## Conexión del Sensor de Ultrasonido Doppler

La conexión del sensor de ultrasonido Doppler al microcontrolador (en este caso, el ESP32) se realiza de la siguiente manera: 

* El sensor de ultrasonido Doppler genera una señal de audio que representa la frecuencia cardíaca fetal. Esta señal se conecta a una entrada analógica (ADC) del ESP32 a través de un cable adecuado. 

* Para una conexión segura y fiable, se deben utilizar conectores apropiados y cables de calidad para minimizar la interferencia electromagnética. 

* La programación del ESP32 se encargará de muestrear y procesar la señal analógica para calcular la frecuencia cardíaca fetal de manera precisa. 

## Conexión del Sensor de Presión (Tocotransductor)

La conexión del sensor de presión (tocotransductor) al ESP32 se realiza según el tipo de sensor utilizado: 

* Sensor de Presión Piezoeléctrico: 
  * Si se utiliza un sensor de presión piezoeléctrico, la señal de salida del sensor se conecta a una entrada analógica (ADC) del ESP32, similar a la conexión del sensor de ultrasonido Doppler. 

* Sensor de Presión Resistivo (Strain Gauge): 
  * Si se utiliza un sensor resistivo de deformación (strain gauge), se debe implementar un circuito de acondicionamiento de señal para convertir la señal de resistencia del sensor en una señal eléctrica que pueda ser leída por el ESP32. 

* En ambos casos, es importante utilizar cables y conectores adecuados para mantener una conexión confiable y minimizar las interferencias. 

# Programación del Microcontrolador (ESP32) 

## Transmisión de Datos

Una vez que los sensores están conectados y las señales son adquiridas y procesadas por el ESP32, es esencial transmitir los datos recopilados a una ubicación remota para su monitoreo y análisis. La transmisión de datos se logra utilizando una conexión inalámbrica, en este caso, a través de WiFi o Bluetooth. A continuación, se detallan los pasos clave para lograr una transmisión exitosa: 

* Configuración de Conexión Inalámbrica: El ESP32 se configura para establecer una conexión inalámbrica, ya sea mediante WiFi o Bluetooth, según las necesidades del proyecto. Se utilizan bibliotecas y protocolos de comunicación adecuados para la transmisión de datos. 

* Empaquetado de Datos: Los datos recopilados de los sensores se empaquetan en un formato adecuado para la transmisión. Esto puede incluir la creación de paquetes de datos que contengan información sobre la frecuencia cardíaca fetal y las contracciones uterinas, junto con metadatos relevantes. 

* Envío de Datos: Los paquetes de datos se envían de manera continua o periódica a una ubicación remota, que puede ser una aplicación móvil, una plataforma de monitoreo en línea o un servidor dedicado. La elección de la ubicación dependerá de los requisitos del proyecto y las necesidades médicas. 

* Seguridad de Datos: Se implementan medidas de seguridad para proteger la privacidad de los datos del paciente durante la transmisión. Esto puede incluir la encriptación de datos y la autenticación.

# Pruebas y Validación

## Calibración de Sensores

La calibración de los sensores es un proceso crítico para garantizar mediciones precisas y confiables. Aquí se describen los pasos para calibrar tanto el sensor de ultrasonido Doppler como el sensor de presión (tocotransductor): 

Calibración del Sensor de Ultrasonido Doppler: La calibración del sensor de ultrasonido Doppler implica la verificación y ajuste de la relación entre la señal de audio generada por el sensor y la frecuencia cardíaca fetal real. Esto garantiza que las mediciones sean precisas y reflejen con precisión los latidos del corazón del feto. 

Calibración del Sensor de Presión (Tocotransductor):
 * En el caso del sensor de presión (tocotransductor), la calibración implica establecer una relación entre la presión ejercida en la pared abdominal y la señal de salida del sensor. Esto permite traducir la señal de presión en mediciones cuantitativas de la intensidad de las contracciones uterinas. 

* Se realizan pruebas y mediciones con una fuente de referencia conocida para ajustar el sensor y lograr mediciones precisas. 

* La calibración se documenta y se mantiene para garantizar que las mediciones sean consistentes a lo largo del tiempo. 

# Diseño Físico del Dispositivo y Ubicación de Sensores 

## Descripción Física del Dispositivo

El dispositivo de monitoreo prenatal se compone de dos componentes principales: la faja de monitoreo y la unidad de procesamiento. A continuación, se detalla la descripción de cada componente: 

* Faja de Monitoreo: La faja de monitoreo es una prenda ajustable diseñada para ser usada por la embarazada cerca del momento del parto. Está fabricada con materiales suaves y cómodos que se adaptan a diferentes tallas y se ajustan al abdomen de la paciente. La faja es ligera y discreta, lo que permite un uso sin inconvenientes en el entorno clínico y hospitalario. 

* Unidad de Procesamiento (ESP32): La unidad de procesamiento, que incluye el microcontrolador ESP32, se encuentra ubicada en un compartimiento especial de la faja. Este compartimiento está diseñado para asegurar la protección del microcontrolador y para facilitar el acceso a los sensores conectados. Además, la unidad de procesamiento contiene la batería y los circuitos necesarios para el funcionamiento autónomo del dispositivo. 

## Ubicación de Sensores

Los sensores utilizados en el dispositivo se encuentran estratégicamente ubicados en la faja de monitoreo para garantizar mediciones precisas y cómodas. A continuación, se describe la ubicación de los sensores: 

* Sensor de Ultrasonido Doppler: Este sensor se encuentra colocado en la parte frontal de la faja, en el área abdominal donde se encuentra el feto. Se coloca de manera que el transductor de ultrasonido tenga contacto directo con la piel de la paciente en la zona donde se busca medir la frecuencia cardíaca fetal de manera no invasiva. 

* Sensor de Presión (Tocotransductor): El sensor de presión, ya sea un sensor piezoeléctrico o un sensor resistivo de deformación (strain gauge), se encuentra estratégicamente colocado en la parte inferior de la faja, en la zona abdominal correspondiente a las contracciones uterinas. Se ajusta de manera que esté en contacto directo con la pared abdominal de la paciente. 

##Comodidad y Facilidad de Uso

Se ha prestado especial atención al diseño ergonómico de la faja de monitoreo para garantizar la comodidad de la embarazada durante el uso. La disposición de los sensores permite un monitoreo constante sin causar molestias adicionales a la paciente. La faja es de fácil colocación y ajuste, lo que permite un uso intuitivo tanto en entornos clínicos como en el hogar. 

# Implementación y Desafíos 

La implementación de esta solución debe considerar factores como la adaptabilidad del sistema a diferentes entornos hospitalarios, la capacitación del personal médico y la accesibilidad para las pacientes. Se debe asegurar la estandarización de la recopilación y transmisión de datos para la interoperabilidad entre diferentes sistemas de salud. 

Los desafíos incluyen asegurar la precisión y confiabilidad del dispositivo, la gestión y el análisis ético de los datos de salud, y la navegación por el panorama regulatorio de dispositivos médicos en diferentes países. 

# Ventajas del de Monitorización Cardiotocográfica Inalámbrica en tiempo real  

Proporciona datos vitales como la frecuencia cardíaca fetal y las contracciones uterinas. 

Permite movilidad a la madre durante el trabajo de parto. 

Ofrece datos continuos para un seguimiento en tiempo real. 

**Microcontrolador por utilizar: ESP32** 

### Razones para elegir ESP32: 

Conectividad Wi-Fi y Bluetooth: ESP32 ofrece Wi-Fi integrado y Bluetooth, lo cual es esencial para un sensor inalámbrico que necesita transmitir datos en tiempo real. 

Bajo consumo de energía: Importante para dispositivos portátiles que deben funcionar durante varias horas en el trabajo de parto. 

Entradas Analógicas y Digitales: Tiene la capacidad de leer señales tanto analógicas como digitales, lo cual es útil para leer datos de sensores diversos. 

Soporte de Comunidad y Recursos: Hay una amplia comunidad de desarrolladores y una gran cantidad de bibliotecas y recursos disponibles para facilitar el desarrollo. 

# Implementación: 

Sensor CTG: Este sensor se compone generalmente de un transductor de ultrasonido Doppler para detectar la frecuencia cardíaca fetal y un tocotransductor para detectar las contracciones uterinas. 

ESP32: Programar el ESP32 para leer las señales del sensor CTG, procesarlas y enviarlas de manera segura a una base de datos clínica o a una estación de monitoreo. 

Seguridad: Implementar protocolos de seguridad para asegurar la transmisión de datos, como SSL/TLS para la conexión Wi-Fi. 

### Para monitorizar la frecuencia cardíaca fetal y las contracciones uterinas, se utilizan dos tipos principales de sensores en un sistema de cardiotocografía (CTG): 
|Transductor de Ultrasonido Doppler|Tocotransductor o Sensor de Presión Externa |
|---|---|
|**Uso:** Este sensor se emplea para medir la frecuencia cardíaca fetal. |**Uso:** Este dispositivo se usa para monitorear las contracciones uterinas. |
|**Funcionamiento:** El transductor emite ondas de ultrasonido que rebotan en el corazón del feto. Las ondas son reflejadas de vuelta al sensor, y los cambios en la frecuencia de estas ondas reflejadas (efecto Doppler) se utilizan para calcular la frecuencia cardíaca.|**Funcionamiento:** El tocotransductor mide la tensión de la pared abdominal, que cambia durante las contracciones uterinas. No mide la presión intrauterina directamente, sino que detecta el endurecimiento del abdomen como un indicativo de la contracción. |
|**Tipo de Señal:** El transductor convierte las ondas de ultrasonido reflejadas en una señal eléctrica que se puede visualizar y monitorizar. |**Tipo de Señal:** El sensor convierte la fuerza mecánica de la tensión de la pared abdominal en una señal eléctrica que se correlaciona con la frecuencia y duración de las contracciones uterinas.|
|**Frecuencia de operación:** 2-8 MHz para aplicaciones obstétricas.  |**Rango de presión:** Capaz de detectar desde la presión mínima hasta las contracciones uterinas más intensas. |
|**Potencia de salida:** Limitada para uso obstétrico, típicamente <100 mW/cm² para evitar efectos térmicos en el feto. |**Rango de presión:** Capaz de detectar desde la presión mínima hasta las contracciones uterinas más intensas. |
|**Sensibilidad:** Capacidad de detectar flujos sanguíneos bajos y con alta resolución. |**Sensibilidad y precisión:** Alta para detectar incluso contracciones leves. |
|**Dimensiones:** Lo suficientemente pequeño para ser colocado sobre el abdomen de la mujer embarazada. | |


Las especificaciones técnicas mencionadas para el transductor de ultrasonido Doppler y el tocotransductor no provienen de una fuente específica, sino que son valores generales basados en el conocimiento común de la tecnología médica hasta la fecha. 

## Componentes del diseño
|DESCRIPCIÓN|ILUSTRACIÓN|
|---|---|
|ESP32: Un microcontrolador con Wi-Fi integrado que manejará la adquisición de datos, el procesamiento y la comunicación inalámbrica. |![ESP32](https://digitalcodesign.com/web/image/product.template/6563/image_256/%5B00028431%5D%20Placa%20de%20desarrollo%20Lolin%20D32%20Pro%2016MB%20Flash%20ESP32?unique=a57832e)|
|Conectividad: Wi-Fi 802.11 b/g/n, Bluetooth v4.2 BR/EDR y BLE. |![Router](https://www.computerssalejalapa.com/web/image/product.template/3770/image_256/%5BNCR-N301%5D%20Router%20Inal%C3%A1mbrico%20Nexxt%20Nebula%20301Plus?unique=2b6de19)|
|Batería: Debe ser de larga duración y recargable, con un sistema de manejo de energía eficiente. |![Batera de litio ](https://www.starx.com.ar/web/image/product.template/4344/image_256)|
|Carcasa: Diseñada con un material biocompatible, resistente al agua y fácil de desinfectar. (Hecho en impresora 3D) |![generic case](https://media.printables.com/media/prints/495479/images/4035537_ea1b7d85-429b-4b51-ad34-502c4426ec2b/thumbs/inside/1280x960/jpg/850816c44e8a8e0dde7b85d551712ea4_display_large_495479.webp)|
|Software de procesamiento de señales: Para analizar las señales Doppler y de presión, detectar los latidos del corazón fetal y las contracciones uterinas. El doctor se puede conectar por red local o vpn en caso de estar  |[<img width="1545" alt="interface figma auto" src="https://github.com/Nicolasgosu/Sensor-de-Monitorizacion-Cardiotocografica-y-de-Dinamica-Uterina-Inal-mbrica-en-tiempo-real/assets/71670329/a062a201-9544-4027-8dbd-10aacc1d15bb">](https://www.figma.com/file/SnLJG8kr1gMCe0iV7weyaY/interface-figma-auto?type=whiteboard&node-id=0%3A1&t=P5CEYlDmCKnfnh8e-1)|