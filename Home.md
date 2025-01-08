Welcome to the Mecatronica-2024-2025 wiki!

# Mecatronica-2024-2025

## Día 1
Hoy hemos aprendido a hacer cuadernos de bitácora y a usar GitHub con VSCode.
Para ello, hemos dado permisos a VSCode de usar nuestra cuenta de GitHub y hemos podido subir cosas desde VSCode a nuestro nuevo repositorio de prueba de GitHub.

* **Nombre**: Víctor
* **Universidad**: Universidad Rey Juan Carlos
* **Profesión**: Ingeniero Robótico de software.

![image](https://github.com/user-attachments/assets/684302a7-40b4-4539-9e68-9cd057900aa1)


## Día 2

Hemos aprendido a usar Inkscape haciendo diferentes retos que se nos han propuesto en clase, manejando atajos y formas para hacer dibujos más trabajados.
Personalmente, he estado probando diferentes formas, objetos y propiedades de Inkscape y he creado el siguiente robot:

![image](https://github.com/user-attachments/assets/791657e0-b918-4d7e-a2eb-c9b201dca57d)
### Robot Mecatrónica URJC 1

He utilizado diferentes degradados, formas y bordes para hacerlo.

Y por ultimo he utilizado las diferentes funciones que nos ofrecen los nodos para añadir algunas formas al robot:

![image](https://github.com/user-attachments/assets/67bc3be5-ed34-46f6-988c-9185e32a2f00)
### Robot Mecatrónica URJC 2


## Dias 3 y 4

Durante la sesion 2 hemos seguido con el tutorial de InkScape donde hemos aprendido a usar tećnicas para dibujar mejor.
Como por ejemplo técnicas de calcado para calcar dibujos dificiles sin saber apenas dibujar.
Esta técnica está muy bien para casos como el mío ya que no se me da bien dibujar pero así salen dibujos buenos y bonitos.

#### FreeCad
También hemos aprendido a usar un programa de modelado 3D llamado Freecad en el que de momento, hemos empezado abriendo algunos modelos ya creados como los siguiente:

![imagen](https://github.com/user-attachments/assets/5b17895a-bf48-42d3-b198-5a33647f36dc)

![imagen](https://github.com/user-attachments/assets/d7c9871d-847b-4342-b421-5cd6cec5e8ac)


Después de visualizar diferentes modelos ya hechos, lo que hemos hecho es empezar nosotros a formar nuestros propios modelos y figuras.

Para empezar hemos añadido un cubo a la botella, moneda y lata:

![imagen](https://github.com/user-attachments/assets/26fc083b-321c-4353-823a-4d24282c8780)

Aqui tambien hemos aprendido a hacer diferentes formas con las operaciones disponibles en Freecad.
Por ejemplo, hemos podido hacer diferentes sustracciones y sumas para crear nuevas figuras como estas:

![imagen](https://github.com/user-attachments/assets/c9b43eaf-1c47-49df-9f8d-d4a5949cb638)

![imagen](https://github.com/user-attachments/assets/e98df25e-53f4-4c64-94bc-3b939457266d)


## Dia 5

Hoy hemos aprendido diferentes técnicas de ensamblaje con FreeCad

![imagen](https://github.com/user-attachments/assets/640dc7bb-6d05-458f-a9b1-fe4ddc31a514)

Además, gracias al proyecto final que hemos empezado a hacer y que ya llevamos un tiempo, he aprendido a hacer diferentes piezas y modelos con FreeCAD como:

### Caja para ESP32:

![image](https://github.com/user-attachments/assets/033a8048-9756-45ba-a947-d4aa96d752d4)

### Otra caja para la ESP32:

![image](https://github.com/user-attachments/assets/44f676a0-967f-48da-8049-b61ede741cf7)

En esta versión, en vez de cerrar la caja, he creado una pestaña que se introduce en la caja donde se guarda la ESP32 y así, hace tope y no sale.

### Otras formas:

![image](https://github.com/user-attachments/assets/54a5a84c-a658-4b81-aa8b-b87991ceb3f1)

![image](https://github.com/user-attachments/assets/09f10572-0501-4936-b6c8-db718b40cfa2)

![image](https://github.com/user-attachments/assets/60a8cd95-a3a9-415f-ab0c-ec6a75ef1b5f)


Utilizamos técnicas de redondeado, sustracción y unión para crear todas estas formas.

## Día 6

Hoy hemos aprendido cómo empezar a trabajar con croquis 2D en FreeCAD y a transformarlos en sólidos tridimensionales mediante diferentes operaciones. Esto es lo que he aprendido:

Primero, hemos trabajado con extrusiones. He podido experimentar con:

- Extrusión normal: Aquí estiré un croquis de forma perpendicular al plano, logrando sólidos como prismas rectos.
- Extrusión oblicua: Probé a cambiar la dirección de la extrusión para obtener formas más personalizadas.
- Extrusión por trayectoria: Esta técnica me permitió seguir un recorrido definido, creando formas más complejas.

Después, hemos aprendido a usar la herramienta de revolución, que consiste en rotar un croquis alrededor de un eje para obtener sólidos simétricos. Es ideal para piezas circulares como cilindros o conos.

También he explorado cómo hacer vaciados, eliminando material de un sólido previamente creado. Este método fue útil para crear cavidades y formas internas directamente desde un croquis.

### Creación de croquis
En cuanto a los croquis, he aprendido que hay varias formas de crearlos en FreeCAD:

- Importar diseños: Utilicé archivos SVG hechos en Inkscape y los importé para trabajar sobre ellos.
- Usar formas predefinidas: FreeCAD ofrece figuras básicas como círculos, hexágonos y elipses que se pueden modificar.
- Dibujar desde cero: Creé mis propias figuras utilizando herramientas como multilíneas, ajustando dimensiones y relaciones entre los elementos.

### Restricciones y definición de croquis
Un aspecto clave ha sido entender las restricciones. Estas sirven para definir el croquis con precisión y evitar que las figuras tengan grados de libertad (DOF). Por ejemplo:

He aplicado restricciones geométricas como coincidencia, verticalidad y horizontalidad.
También he usado restricciones dimensionales, definiendo medidas exactas para longitudes y ángulos.
Finalmente, aprendí a aprovechar las restricciones de simetría y proporción para simplificar los diseños.
El objetivo siempre ha sido reducir los DOF a 0, lo que indica que el croquis está completamente definido y listo para extruirse.

### Creación de sólidos más complejos
Por último, hemos practicado cómo combinar estas herramientas para crear diseños más elaborados. Encadenando extrusiones, revoluciones y vaciados, he conseguido formar piezas completas con varios pasos. Esto me permitió trabajar de manera más eficiente y planificar mejor el diseño desde el inicio.

## Día 7: Croquis en FreeCAD

Hoy hemos aprendido diseño 3D en FreeCAD, partiendo de croquis 2D y aplicando operaciones básicas como extrusión, revolución y vaciado. El objetivo ha sido entender cómo usar las restricciones de boceto para crear piezas precisas y funcionales, además de practicar el diseño de modelos sencillos y combinados.

### Croquis y operaciones básicas:
- Extrusión: Para extender formas 2D y convertirlas en sólidos 3D.
- Revolución: Para crear piezas con simetría girando un perfil 2D.
- Vaciado: Útil para diseñar piezas huecas.

También hemos aprendido a usar varias herramientas de FreeCAD para modelar piezas más complejas.

## Día 8: Planos en FreeCAD

Hoy hemos aprendido a crear planos técnicos en FreeCAD, un paso fundamental para documentar diseños y preparar modelos para fabricación. Esta sesión se centró en cómo generar planos a partir de modelos 3D y cómo trabajar con herramientas específicas para organizarlos.



### Creación de planos técnicos:
Hemos aprendido cómo convertir modelos 3D en vistas técnicas, como proyecciones ortogonales, secciones y detalles, para documentar el diseño.
También a añadir cotas y anotaciones que permiten entender las dimensiones y características de las piezas en el plano.

### Herramientas de FreeCAD:
Se utiliza el módulo de dibujo técnico para organizar vistas en hojas de plano.
Hemos configurado hojas con diferentes tamaños y estilos para adaptarme a los estándares más comunes.

### Estructuración de los planos:
Aprendimos a organizar las vistas en una hoja de forma clara y funcional.
Añadimos información relevante como escalas, títulos y referencias para que el plano sea más comprensible.

He entendido cómo crear planos técnicos de calidad a partir de modelos 3D.

### Ejemplos usados en el Proyecto Final:

#### Aleron
![Aleron_Propio-Página](https://github.com/user-attachments/assets/0c41ee1e-2f28-4c7c-afb4-600314e6ad64)

#### Parachoques
![Vistas_Parachoques-Página](https://github.com/user-attachments/assets/bf0d55ff-fde7-499a-b0c8-c2d50604500a)

#### Carcasa Cámara
![Camera_Final_Protector_acotado-Página](https://github.com/user-attachments/assets/5038c250-eda0-47b6-913c-571af2132791)

#### Coche
![coche_acotado-Página](https://github.com/user-attachments/assets/c22e1784-9f24-41b5-944f-be9b77d0e283)


## Día 9: Diseño 3D - Ensamblajes en FreeCAD

Hoy he aprendido a crear ensamblajes sencillos en FreeCAD, una habilidad esencial para construir modelos complejos a partir de piezas individuales.

### Introducción a los ensamblajes:
FreeCAD, incluye un banco de trabajo específico para ensamblajes, permitiendo construir y visualizar diseños completos.

### Exploración de un ejemplo práctico:
Hemos trabajado con un modelo de una pala de excavadora disponible en FreeCAD, lo que me ha permitido entender cómo se estructuran y manipulan los ensamblajes.

### Assembly:
He aprendido a mover y rotar componentes dentro del ensamblaje, comprendiendo la importancia de las restricciones y relaciones entre piezas para lograr movimientos coherentes.

#### Ejemplo de la Grúa
![imagen](https://github.com/user-attachments/assets/77d6ed51-a865-4189-bcdf-5afb17909f9f)

![imagen](https://github.com/user-attachments/assets/cc4cb2ad-9267-413d-a843-fd75488f0ee6)


He adquirido una comprensión sólida de cómo crear y manipular ensamblajes en FreeCAD, sentando las bases para desarrollar modelos más complejos y funcionales en el futuro.

## Días 10, 11 y 12: Garras Mecánicas

Estos días hemos explorado el diseño y funcionamiento de garras mecánicas simples, fundamentales en la robótica para manipular objetos.

### Funcionamiento mecánico de garras simples:
Hemos aprendido cómo las garras utilizan mecanismos básicos para abrir y cerrar, permitiendo la sujeción de objetos de diversas formas y tamaños.

### Método de inspiración para el diseño:
Hemos aprendido a inspirarnos en estructuras naturales, como la mano humana, para diseñar garras eficientes.

### Diseño de una garra mecánica:
- Análisis de la pinza humana:
He estudiado cómo los dedos pulgar e índice interactúan para sujetar objetos, sirviendo de modelo para mi diseño.

- Síntesis del diseño:
He creado bocetos en 2D de las piezas que conforman la garra, como el dedo pulgar y el índice.
He utilizado FreeCAD para desarrollar modelos 3D basados en estos bocetos, refinando el diseño para asegurar su funcionalidad.

- Construcción de la garra:
He elaborado una lista de materiales necesarios y planos detallados para fabricar las piezas de la garra.

- Implementación de una garra activa:
He explorado el uso de servomotores para automatizar el movimiento de la garra, permitiendo su apertura y cierre controlados.

## Día 13: PCBs

Hoy hemos aprendido a usar el polímetro para medir continuidad, una herramienta esencial para verificar si dos puntos están conectados eléctricamente. Para facilitar las mediciones, hemos usado pinzas cocodrilo en las sondas, lo que nos permite trabajar sin necesidad de sujetar los cables con las manos.

### Circuito para encender un LED
Diseñamos un circuito básico con los siguientes componentes:

- Conector: Para conectar el circuito a una placa base como Arduino o FPGA.
- LED: El componente principal, que emite luz.
- Resistencia de polarización: Limita la corriente para proteger el LED. Calculamos su valor usando la ley de Ohm, obteniendo un valor típico de 220Ω.

### Montaje en protoboard
Montamos el circuito en una protoboard, ideal para prototipos rápidos sin necesidad de soldadura. Utilizamos:

- Cables puente: Para conectar componentes en la protoboard.
- Cables Dupont: Para unir la protoboard con la placa base.

Finalmente, ampliamos el diseño para incluir dos LEDs, practicando cómo conectar componentes en paralelo y usar conectores hembra y macho para una conexión rápida.

![image](https://github.com/user-attachments/assets/6df054f5-f2ff-45b0-93ef-9cbcad3664ee)

## Día 14: Kicad

Hoy hemos empezado a diseñar un PCB muy sencillo, llamado MECA-LEDS, que incluye dos LEDs y un conector. Para ello, hemos utilizado Kicad. Este es el proceso que hemos seguido:

### Creación del proyecto

#### Dibujando el esquema

Configuración inicial:
- Configuramos el tamaño de la hoja y añadimos información básica, como título y fecha.

Añadiendo componentes:
- LEDs (D1 y D2): Insertamos dos LEDs desde la librería de símbolos y los colocamos en la hoja.
- Conector (J1): Añadimos un conector macho de 3 pines, que servirá para conectar la placa.
- GND: Agregamos los símbolos de tierra necesarios para completar el circuito.

Editando y organizando:
- Rotamos y alineamos los componentes para que el diseño sea más claro.
- Ocultamos nombres innecesarios, como "LED", y ajustamos las referencias (D1, D2, J1).
- Duplicamos los símbolos de GND según el esquema.

Cableado del circuito
- Usamos la herramienta Wire para conectar los pines de los componentes siguiendo el esquema:
- Conectamos el pin 1 del conector con el LED D1.
- Repetimos el proceso para el resto de las conexiones.
- Creamos un circuito limpio y funcional uniendo todos los componentes correctamente.
- Preparándonos para el PCB

Una vez terminado el esquema, el siguiente paso será:
- Asignar footprints a los componentes, indicando su representación física en la placa.
- Exportar el diseño para comenzar a trabajar en el layout del PCB.

![image](https://github.com/user-attachments/assets/89a6015e-4ba5-4ab8-9f86-d9353e4adf15)

## Días 15, 16, 17 y 18: Introducción a FPGAs y Icestudio, Domadores de bits

### FPGAs
Las FPGAs (Field-Programmable Gate Arrays) son dispositivos electrónicos que permiten diseñar y configurar circuitos digitales de forma programable. A diferencia de los microcontroladores, que ejecutan instrucciones en un procesador, las FPGAs permiten crear hardware personalizado directamente, adaptándolo a las necesidades específicas de un proyecto. La Alhambra II, una FPGA basada en el chip ICE40HX4K, es una placa compacta y compatible con Arduino que permite realizar proyectos de electrónica digital utilizando herramientas libres, con características como pines de entrada/salida protegidos, LEDs integrados y capacidad para conectar periféricos adicionales.

### Icestudio
Icestudio es una herramienta gráfica de diseño digital que permite crear, sintetizar y cargar circuitos en FPGAs de forma sencilla e intuitiva. Diseñada para funcionar con placas como la Alhambra II, Icestudio utiliza bloques visuales para construir circuitos, facilitando la experiencia incluso para principiantes. Además de la interfaz gráfica, incluye una herramienta backend para realizar la síntesis del diseño. Icestudio es modular y ampliable, permitiendo instalar colecciones de bloques adicionales que incluyen puertas lógicas, registros y otros elementos esenciales para el diseño digital.

#### Ejemplo de placa FPGA:

![image](https://github.com/user-attachments/assets/d64d0274-fd8e-455f-99b5-50da8a95869d)

### Proceso de Diseño
1. Creación del Circuito: Se colocan y conectan componentes lógicos para definir el comportamiento del sistema.
2. Síntesis y Simulación: Se genera un bitstream que describe el diseño en lenguaje hardware.
3. Carga en la FPGA: El bitstream se transfiere al dispositivo, convirtiendo el diseño en un sistema funcional.

### Recursos Utilizados
- Lógica Combinacional y Secuencial: Los circuitos pueden incluir puertas lógicas, flip-flops y contadores.
- Uso de Constantes: Los valores constantes pueden utilizarse para simplificar diseños o establecer configuraciones.

### Principales Beneficios
- Permite aprender sobre hardware digital sin necesidad de fabricar circuitos.
- Ideal para prototipado rápido y experimentación con lógica digital.

#### Reloj del Sistema
   - Importancia del reloj como referencia temporal en sistemas digitales.

#### Pulsos y Tiempo
   - Definición y características de las señales periódicas.

#### Contadores
   - Contadores de Eventos:
     - Contadores que registran la ocurrencia de eventos específicos.
     - Ejemplo: Contador manual de 2 bits.
   - Contadores Módulo M:
     - Contadores que reinician su cuenta al alcanzar un valor predefinido.
     - Ejemplo: Contador manual módulo 3.
   - Contadores con Reset:
     - Permiten reiniciar la cuenta en cualquier momento.
     - Ejemplo: Contador módulo 6 con reset.
   - Contadores del Sistema:
     - Integrados en el sistema para diversas funciones.
     - Ejemplo: Contador de 3 bits conectado a LEDs.

#### LEDoscopio
   - Uso de LEDs para visualizar señales y estados de contadores.
   - Ejemplo: Midiendo el contador del sistema.

#### Generador de Frecuencia Fija
   - Diseño de circuitos que producen señales de frecuencia constante.
   - Ejemplo: Señal de 3 MHz.

#### Biestables T
   - Dispositivos que cambian de estado con cada pulso de entrada, utilizados para dividir frecuencias.
   - Ejemplo: Funcionamiento del biestable T en el sistema.

#### Generación de Tonos Audibles
   - Creación de señales en el rango de frecuencias audibles.
   - Ejemplo: Señal de 440 Hz (nota LA).

## Día 19: Robots

### ¿Qué es un robot y cómo funciona?
Un robot es una entidad física que opera en un entorno determinado. A través de sensores, recibe estímulos del entorno, como la detección de objetos o colisiones. Luego, esta información se procesa en su procesador, que genera señales para activar los actuadores, responsables de realizar las acciones que modifican el entorno. Por ejemplo, un robot puede moverse, manipular objetos o realizar tareas específicas.

El procesador puede ser cualquier sistema que interprete los datos de los sensores y controle los actuadores: desde un circuito simple hasta un microprocesador con software. Este esquema básico convierte a los robots en sistemas altamente adaptables y funcionales.

#### Clasificación de los Robots
##### Robots Manipuladores
Estos robots se especializan en interactuar directamente con objetos, ya sea para trasladarlos o modificarlos. El mejor ejemplo es el brazo robótico, que consta de:

- Eslabones: Partes rígidas que se conectan para formar el brazo.
- Articulaciones: Permiten movimiento entre los eslabones.
- Efector final: La "herramienta" del robot, que puede ser una pinza, pincel, taladro, entre otros.
- Un aspecto clave es el espacio de trabajo, que define el volumen donde el efector puede operar. Este volumen depende de la configuración y grados de 
  libertad (GDL) del robot.

Las configuraciones más comunes son:

- Robot Angular: Tiene tres articulaciones de rotación, típicas en robots industriales.
- Robot SCARA: Mezcla articulaciones rotacionales y lineales; ideal para tareas rápidas de ensamblaje.
- Robot Cartesiano: Posee articulaciones lineales y es común en impresoras 3D.

##### Robots Móviles
Los robots con capacidad de locomoción pueden desplazarse dentro de su entorno. Esto se logra mediante diferentes efectores, como ruedas, orugas o patas, dependiendo del terreno. Su diseño se centra en la robótica móvil, que estudia cómo los robots pueden moverse de manera autónoma en entornos desconocidos.

- Con ruedas: Son los más eficientes en terrenos planos.
- Con orugas: Ideales para terrenos irregulares o difíciles.
- Con patas: Ofrecen mayor versatilidad y son bioinspirados en animales.

## Días 20, 21 y 22: Estructuras Mecánicas

### Tipos de articulaciones y sus implementaciones
- Articulaciones de Rotación: Permiten un movimiento angular entre los eslabones y son muy comunes en brazos robóticos. Se implementan con ejes que conectan los eslabones, usando componentes como tornillos, varillas roscadas o tetones. Para evitar que los ejes se desplacen, se emplean topes, como bridas, tuercas autoblocantes o pasadores.

- Articulaciones Activas: Estas se implementan con motores que generan movimiento. Los servos son ideales para robots educativos, ya que permiten controlar con precisión el ángulo de salida. Los servos incluyen una corona para conectar piezas directamente, lo que facilita su integración en diseños robóticos.

### Reduciendo fricción y mejorando rendimiento
Para optimizar las articulaciones, es crucial minimizar la fricción en los puntos de contacto. Esto se logra utilizando:

- Materiales de baja fricción como latón o plástico.
- Casquillos y rodamientos para movimientos más suaves.
- Diseño con tolerancias adecuadas para evitar bloqueos o desgaste excesivo.

Esto sobre articulaciones y estructuras mecánicas nos ayudará a diseñar y construir robots funcionales y eficientes. Cada componente, desde un simple tornillo hasta un servo avanzado, juega un papel clave en el rendimiento del robot.


### Pinzas Robóticas
- Pinza Simple Pasiva: Pinza que no requiere motores, diseñada para abrirse y cerrarse mecánicamente al interactuar con objetos.
- Pinza Simple Simétrica: Cuenta con dos dedos que se mueven de forma equilibrada, ideales para agarrar objetos con mayor estabilidad.
- Mecanismo del Paralelogramo: Permite mantener la orientación de los efectores finales constante. Comúnmente usado en pinzas paralelas.
- Pinza Paralela: Ofrece un agarre uniforme gracias al mecanismo del paralelogramo, ideal para manipular objetos de diferentes tamaños.

Ejemplo: MeArm: Brazo robótico compacto y educativo que emplea mecanismos de paralelogramo para estabilidad y precisión en movimientos.

![image](https://github.com/user-attachments/assets/a21f3f29-2089-4123-ad6c-aad06187ce3a)

### Robots Móviles con Ruedas
#### Tipos de Ruedas:
- Rueda Estándar: Movimiento en una sola dirección.
- Rueda Loca: Permite maniobras y giros suaves.
- Ruedas Omnidireccionales: Facilitan movimiento en todas direcciones sin girar.
- Ruedas Esféricas: Implementación más compleja, pero con movimiento multidireccional.

##### Ruedas Onmidireccionales:

![image](https://github.com/user-attachments/assets/9996123d-f75b-4b9a-ab58-211eb6afb12a)

#### Configuraciones Comunes:
- Dos Ruedas: Simple y eficiente, con una o más ruedas locas para equilibrio.
- Tres Ruedas: Ofrecen mejor maniobrabilidad con dos ruedas motrices y una loca.
- Diferencial: Dos ruedas motrices independientes que permiten giros precisos y gran versatilidad.

Ejemplos:
Printbot Beetle: Robot diferencial educativo de fácil construcción.
Ultimate Gripper: Robot avanzado con pinza integrada para manipulación de objetos.

## Día 23

Los sensores binarios son dispositivos que detectan dos estados posibles, generalmente representados como encendido/apagado o verdadero/falso. Son esenciales en robótica para tareas como detección de límites, presencia de objetos o activación de eventos.

### Ejemplos de Sensores Binarios

- Pulsadores: Botones que, al ser presionados, cambian su estado de abierto a cerrado, generando una señal eléctrica.

- Interruptores: Dispositivos que permiten o interrumpen el flujo de corriente en un circuito, utilizados para controlar el encendido o apagado de componentes.

- Finales de Carrera: Sensores mecánicos que detectan la posición límite de un componente móvil, deteniendo su movimiento para evitar daños.

- Sensores de Choque: Detectan impactos o vibraciones, útiles para identificar colisiones o movimientos bruscos.

- Sensores de Inclinación: Detectan cambios en la orientación o inclinación, utilizados para mantener el equilibrio o detectar caídas.

- Sensores Magnéticos: Detectan la presencia de campos magnéticos, empleados en aplicaciones como la detección de puertas abiertas o cerradas.

- Sensores de Infrarrojos (IR): Detectan la presencia de objetos mediante la emisión y recepción de luz infrarroja, comúnmente usados en sistemas de evitación de obstáculos.

### Etapas de Procesamiento de Señales de Sensores Binarios

1. Etapa Física: Interacción directa del sensor con el entorno físico, donde se produce la detección inicial del fenómeno.

2. Procesamiento Externo: Incluye componentes como resistencias de pull-up o pull-down que estabilizan la señal antes de su lectura por el sistema.

3. Sincronización: Alineación de la señal del sensor con el reloj del sistema para asegurar lecturas coherentes y evitar problemas de metaestabilidad.

4. Normalización: Ajuste de la señal para que coincida con la lógica del sistema, asegurando que los niveles altos y bajos sean interpretados correctamente.

5. Antirrebotes: Implementación de técnicas para eliminar fluctuaciones rápidas e indeseadas en la señal, garantizando una detección precisa de cambios de estado.

### Generación de Eventos

La correcta gestión de las señales de los sensores binarios permite la generación de eventos en el sistema robótico, desencadenando acciones específicas en respuesta a cambios en el entorno.

### Prácticas Recomendadas

- Uso de Resistencias de Pull-up/Pull-down: Estabilizan la señal del sensor, evitando estados flotantes que puedan causar lecturas erróneas.

- Implementación de Circuitos Antirrebotes: Aseguran que las señales de los pulsadores y otros sensores mecánicos sean limpias y fiables.

- Sincronización Adecuada: Garantiza que las señales se registren en el momento correcto, evitando errores en la interpretación de los datos.

