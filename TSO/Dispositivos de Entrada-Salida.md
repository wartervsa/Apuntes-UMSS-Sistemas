Un computador para poder intercambiar informacion con otras computadoras debe hacerlo a traves de un sistema de entrada/salida. Para que un computador pueda manejar un periferico, debe ser conectador(de alguna manera) al computador y controlar la transferencia de datos. Podemos diferenciar la parte fisica(hardware) de la parte logica(software).
La forma en que un proceso se comunica con el usuario o con dispositivos externos al computador se debe a que los sistemas operativos logran gestionar aquellos de forma independiente, aquellos dispositivos son usados por los procesos mediante operaciones proporcionados por el S.O. Cada uno debe ofrecer una interfaz independiente al que lo use, tambien permitiendo explotar las caracteristicas propias de cada dispositivo. 
Los perifericos son los mas cercano y familiarizado que tenemos para entender estos dispositivos.- teclado, mouse, modems o routers, etc.
![[Pasted image 20261207114323.png]]
## Caracteristicas entre dispositivos de Entrada/Salida
Todos los dispositivos presentan carcateristicas diferentes de uno a otro y el sistema debe ser capaz de gestionar cada una de aquellas, es asi que se podemos separar en.- caracteristicas fisica, de acceso y de control.
### Caracteristicas fisicas
Son propiedades intrinsecas al dispositivo:
- Si son **extraibles** o **fijos**, un usb es extraible y un disco interno es fijo.
- Si tienen **capacidad de almacenaje**, un dispositivo puede leer, escribir o almacenar informacion, cada uno tiene su capacidad, siendo gestionada por el sistema operativo.
- El tipo de **Unidad de transferencia**, podemos diferenciar entre:
	- Por **caracteres**, por ejemplo una terminal reacciona ante caracteres y devuelve caracteres.
	- Por **bloques**, se envia un bloque de caracteres o se reciben, siendo los discos un dispositivo por bloques. 
	- Hay otros que no entran en ninguna de las 2 categorias, como los relojes que no reciben ni generan caracteres y tampoco tienen direcciones por bloques.
- La **velocidad de transferencia** es otro factor a considerar, podemos manejar una unidad de bit/segundo, donde por ejemplo un USB 3.0 que trasnfiere a 4,5Gbit/s. Se debe resaltar que el procesador al tener una velocidad superior frente a estos dispositivos, el sistema usa tecnicas para poder disminuir esta diferencia.
- El **tipo de condificacion** es el formato en que se lee o escribe la informacion, como UTF-8, ASCII, entre otros mas.
- **Condiciones de riesgo**, posibles errores, la manera de notificarlos, sus consecuencias y la forma de responder difiere entre dispositivos. Por ejemplo un mouse no puede escribir o un teclado no puede leer.
### Caracteristicas de acceso
Consiste en la forma en que el sistema operativo y los procesos acceden a la informacion de los dispositivos de E/S:
-  El acceso es **entrada** o **salida**, un dispositivo de E/S puede ser uno u otro o ambos y el que determina que tipo de acceso requiere es el sistema operativo.
- El acceso es **directo**, **indexado** o **secuencial**:
	- Directo, se accede por una posicion especifica.
	- Indexado, a traves de una direccion logica.
	- Secuencial, se debe mantener el ultimo acceso para cuando se requiera continuar desde lo ultimo.
- El acceso es **compartido** o **exclusivo**, puede que un dispositivo de E/S slo permita un usuario a la vez(como las impresoras) o permita varios usuario a la vez(como el mouse).
- El acceso es **sincrono** o **asincrono**, puede ser que la informacion no se encuentre en el momento exacto que lo pedimos.
	- Sincrono, si la informacion no se encuentra en ese momento, el proceso se queda a la espera bloqueandose.
	- Asincrono, si la informacion no se encuentra en ese momento, el proceso continuara con otras tareas y en el momento que quiera revisar si ya se encuentra lo hace sin mas mediante una operacion.
### Caracteristicas de control 
Se refiere a la forma de indicar a los dispositivos como quieren que se haga.
- Por un **controlador**, se gestionan las entradas/salidas a traves de un conjunto de puertos que pertenecen al hardware llamado controlador, pueden ser por interrupciones, programados o de acceso directo a la memoria.
- **Lenguajes de pedido**, la manera en que se quiere tener la entrada/salida de un dispositivo, por ejemplo una impresora laser requiere de Postscript para el formato de impresion.

## Aspectos basicos de dispositivos de E/S
Todas las solicitudes son gobernadas por el procesador, el determina en que momento y con que periferico.
![[Pasted image 20261207125518.png]]
Un periferico necesita estar conectado con el computador, entonces para una correcta gestion se utiliza un modulo de E/S para uno mas perifericos. Dicho modulo se llama **controlador** y se encarga de ser intermediario entre la computadora(procesador y memoria) y el periferico. 
La comunicacion entre el controlador y la computadora es siempre la misma. Esa comunicacion ocurre a traves del bus del sistema, el procesador mira al controlador como un espacio de memoria, que en realidad es el controlador y lo que envia lo redirige al mismo. 
### Registros de controlador
Es necesario ciertos tipos de senales o registros para la gestion de un controlador, encontramos tres registros importantes: registros de control(comandos), registros de estado y registrado de datos.
- **Registros de control**.- Aca podemos dar ordenes al controlador, como que realice cierta funcion, habilitar alguna caracteristica especifica del periferico.
- **Registros de estado**.- Para saber si esta habilitado o no, si esta realizando alguna accion, si ocurrio algun error y cual, si esta pausado o no, etc. Se actualizan segun la logica del controlador.
- **Registros de datos**.- Tenemos la informacion que se comparten los dispositivos E/S con el procesador.
### Metodos o tecnicas para realizar E/S
Las operaciones entre el procesador y los dispositivos E/S, en un inicio, al final y la programacion son hechas por el procesador. 
Para la transferencia de datos(sincronizacion e intercambio de datos) tenemos formas basicas:
#### E/S programada
Para esta tecnica, el procesador ejecuta un programa que se encarga de todo.
La transferencia de un datos se hace asi.-
- **Sincronizacion**, el procesador ejecuta un programa que esta a la espera de ver el cambio de estado del controlador E/S, se ejecuta en bucle hasta que este presente. Aquella sincronizacion debe ser de corto tiempo porque ocupa el cien por ciento del procesador.
- **Transferencia de datos**, para una operacion de lectura el procesador se va al registro de datos y recoge el dato enviado por el periferico, para una operacion de escritura va al registro de datos del controlador y deja la informacion.
#### E/S por interrupciones
Utilizada para evitar perder ese tiempo de sincronizacion del procesador con el controlador.
Toda la sincronizacion es cedida al controlador, para lograr estas operaciones debemos tomar en cuenta algunos aspectos del software y hardware.
El computador debe tener una linea especial en el bus de datos para la interrupcion, denominanda linea de peticion de interrupcion(INT), ademas tanto periferico como procesador deben tener un punto de conexion para las interrupciones. 
Las operaciones ocurren de manerasimilar a la E/S programada pero en lugar de quedarse quieto el procesador esperando la sincronizacion, puede estar ejecutando otros programas y una vez el controlador active la senal de interrupcion(INT) el procesador recibira la senal y activara un rutina de servicio de interrupcion(RSI) que se encargara la trasnferencia de datos con el controlador, y una vez acaba continua con el programa.
### E/S por acceso directo a memoria
Las dos tecnicas anteriores siguen ocupando una parte considerable del procesador, ademas que ocurre si pasamos un bloque de datos. Es asi que se puede acortar el uso de la CPU y dejarla hacer las demas tareas, con ayuda de un nuevo elemento(fisico) conectado al bus del sistema que se encarga de llevar a memoria toda la informacion del periferico a la memoria. El procesador se encarga de hacer la programacion iniclal y luego pasa a manos de la DMA, para esto la CPU proporciona al controlador la direccion en disco del bloque, la direccion en memoria donde debe colocarse y el numero de bytes de transferencia.
...

## SSD(Solid State Drive)
Es una forma de almacenamiento con mejor rendimiento frente a un disco duro, con una desventaja de que tiene escrituras limitadas y en algun punto esa informacion puede perderse de forma irrecuperable. 
Funciona con memoria flash basada en compuertas NAND, que permiten mantener su estado de carga sin corriente electrica. Los electrones son almacenados en un puente flotante, 1 es libre y 0 cuando esta cargado. La memoria NAND esta organizada en una matriz que si bien la matriz se entiende como un bloque, sus filas se denominadas paginas, cada pagina tiene un tamano de entre 2Kib y 16Kib, con unas 256 paginas por bloque 

Si bien un SSD es muy rapido es escritura y lectura, al momento de reescribir se torna complicado porque no es posible eliminar al nivel de pagina, tiene que ser el bloque entero sin poder determinar las filas utiles. Entonces lo que se hace es mandar las filas utiles a otro bloque, copiando las filas utilies del antiguo al nuevo y dejando libre el bloque entero. Proceso llamado **Garbage Collection**.
Todos estos bloques trasladados(el antiguo) son marcados como eliminados para que luego el sistema operativo determine cuales se borran realmente. TRIM es la tecnologia de intercomunicacion entre el sistema operativo y el controlador del SSD, aquel es el que avisa de lo bloques no usados("eliminados").
### Controlador
La principal razon por la que son tan veloces es por el controlador. No se distancia tanto de un computador, porque cuenta con su propio procesador, memoria ram DDR2 o DDR3 para manejar la NAND, interfaz de entrada, memoria.
Tenemos a los protocolos SATA, que en concreto el SATA 2 popularizo su uso con hasta 300MB/s, luego SATA 3 con 600MB/s y lo ultimo que fueron los NVMe, que utiliza canales pci-express llegando hasta 4000MB/s, un crecimiento muy superior a los discos duro.
