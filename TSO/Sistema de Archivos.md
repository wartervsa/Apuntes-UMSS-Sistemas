Ante la necesidad de que todas las computadoras requieren de almacenar la informacion a largo plazo, tenemos una condiciones escenciales para el almacenamiento:
- **Debe ser posible almacenar una gran cantidad de informacion.** La capacidad de almacenamiento de un proceso esta restringido a su espacio de direcciones virtuales y muchas veces se queda muy corto. 
- **La informacion debe sobrevivir aunque termine un proceso**. Ocurre que la informacion en el espacio de direcciones de un proceso, desaparece tras su finalizacion y muchas veces necesitamos que esa informacion dure semanas, meses o incluso eternamente. Ademas ante un fallo en la computadora que termine con el proceso se pierda la informacion.
- **Debe ser posible que varios programas tengan acceso concurrente a la informacion**. 
La solucion es almacenar en discos y en unidades externas llamadas **archivos**. Dichos archivos deben ser persitentes.
El sistemas de archivos es parte del sistema de gestion de almacenamiento. El SO es el encargado de compartir controladamente la informacion de los archivos, tiene funciones asi:
- El usuario debe poder crear, modificar y eliminar archivos.
- Los archivos deben poder ser compartidos controladamente(acceso a lectura, escritura, etc.)
- Se debe poder estructurar los archivos de la manera más apropiada a cada aplicación.
- Los usuarios deben poder compatir en el orden o forma que quieran los archivos.
- Se debe proporcionar un respaldo para poder recuperar la informacion ante un borrado accidental o por un ataque malicioso.
- Se debe referenciar a los archivos con nombre referenciales.
- Para entornos sensibles, debe ofrecer la posibilidad de cifrado y descifrado.
- Se debe ofrecer al usuario una interfaz comoda e intuitiva de los archivos.
- Los usuarios no deben preocuparse de: el dispositivo fisico, el formato de los datos del archivo, los medios fisicos para compartir la informacion desde y hacia otros dispositivos y donde se almacena esa informacion.
# Archivos
Los archivos son un conjunto de datos relacionado logicamente, sirven como abstraccion de como y donde se almacena la informacion, se lo considera la vision del usuario. 
## Nombres de archivos
Un archivo puede ser creado con un nombre para referirse a aquel, sistemas operativos como MS-DOS permiten de 1 a 8 caracteres, algunos como UNIX diferencian mayusculas y minusculas, MS-DOS no. UNIX soporta hasta 255 caracteres, tambien se puede agregar un identificador del archivo tras un '.' punto y si bien no es obligatorio, indica que tan probable es que sea un cierto tipo de archivo como ejemplo.txt, es casi seguro que es un archivo de texto. Un compilador de C podria exigir no compilar tu archivo si no tiene la extension '.c'.
## Estructura de un archivo 
El sistema operativo brinda una vision logica de un archivo a traves de una cadena de bytes. Los programas pueden usar de forma conveniente la estructura logica interna de los datos(registros de tamano fijo, variable o estructuras en arbol/indice), ademas se maneja un puntero que indica la posicion actual(offset) desde la cual ocurrirà la proxima lectura o escritura.
## Tipos de archivos 
En Unix y MS-DOS se tienen 2 tipos principales de archivos, archivos regulares y directorios(folders). Un archivo regular contiene la informacion del usuario. Un directorio es un tipo de archivo ques sirve para mantener la estructura del sistema de archivos. Un archivo especial por caracteres esta realacionado con entrada y salida, modelan dispositivos de E/S como terminales, impresoras y redes. Un archivo especial por bloques, son aquellos que representan un disco. 
Generalmente un archivo normal contiene caracteres ASCII que es texto separado en lineas, este formato es comodo porque puede mostrase tal cual esta, pudiendo ser edita en cualquier editor de texto sin problemas, ademas de ser impreso tal cual. Tambien se tienen archivos binarios que indican que no son archivos ASCII y son ilegibles para un humano, si intentas imprimir dicho archivo saldran caracteres ilegibles para un humano. 
## Metainformacion o atributos de un archivo
Se tiene cierta informacion como el nombre, tamano o fecha de creacion que son relevantes, esta informacion que contiene un archivo se denominan atributos del archivo. Aquellos varian que datos de sistema a sistema, podrian ser nombre, fecha de creacion/modificacion, permisos sobre el archivo, etc.
## Operaciones con archivos
El proposito de un archivo es almacenar informacion y poder recuperla, es por eso que podriamos entender al archivo como un conjunto de datos abstracto al cual podemos aplicar distintas operaciones como leer, escribir, modificar, borrar, etc. A los atributos del archivo tambien podemos aplicar operaciones como leer, escribir y agregar. 
Estas operaciones son realizadas por llamadas al sistema, algunas de las comunes son: READ, WRITE, MODIFY, DELETE, RENAME, CREATE, APPEND, GET ATRRIBUTES, OPEN, CLOSE, entre otros mas. 
# Directorios 
Los directorios son una forma de organizar los archivos, algunos sistemas lo manejan como un tipo de archivo especial. 
Los directorios tendrian un conjunto de entradas(conjunto de archivos) que estarian compuestos del nombre del archivo, sus atributos y su direccion fisica. Otros sistemas podrian manejar como entrada del directorio el nombre del archivo y un apuntado a una estructura de datos con los atributos y las direcciones del disco.
Al abrir un archivo el sistema operativo busca en el directorio hasta encontrar el nombre del archivo, extrayendo los atributos y direcciones del disco ya sea directamente de las entradas o de la estructura de datos a la que apunta, colocando todo en una tabla en la memoria principal. Todas las referencias subsecuentes al archivos utilizan las informacion cargada en memoria principal.
Un usuario puede tener tantos directorios como vea necesario 
## Nombre de directorios
Para los sistemas que manejan un sistema jerarquico de directorios utilizan 2 metodos: 
### Ruta absoluta
 /home/dylan/imagen.png
Todos los archivos tienen una ruta absoluta, y es la direccion desde la raiz hasta el archivo.
### Ruta relativa
./imagen.png
La direccion de un archivo esta siempre anclada a un directorio de trabajo o directorio activo(actual). Si la ruta absoluta funciona como directorio de trabajo podemos manejar otros directorios como directorios de trabajo, en casi la mayoria de sistemas operativos que emplean un sistema de directorios jerarquico donde cada directorio contiene 2 entradas '.' y '..'(punto y punto punto) que '.' es el directorio actual y '..' es el directorio padre. Asi por ejemplo si queremos llegar a imagen.png podriamos usar directamente su ruta relativa(imagen.png) si nos encontramos exactamente en '/home/dylan'.
**Rutas en Unix**
En Unix se maneja un solo arbol de directorios('/' raiz) entonces cada dispositivo de almacenamiento se monta en un espacio de ese arbol.
Detalles: Se usa '/' .
**Rutas en Windows**
Manejan un solo arbol por dispositivo pero por su sistema de archivos(NTFS) que permite la operacion de montado podemos hacer todo en un mismo arbol.
Detalles: Se usa \ .
Ambos contienen las entredas punto y punto punto.
### Operaciones de directorios
Las operaciones que se pueden realizar a lso directorios varia segun el sistema, pero para mostrar la naturaleza de las operaciones que se pueden hacer sobre ellos tenemos ejemplos sacados de Unix.- CREATE, DELETE, RENAME, LINK, UNLINK, OPENDIR, CLOSEDIR, entre otro mas.
## Implementacion de Sistemas de archivos
Ahora nos importa saber como almacenar los archivos y directorios en el disco, la parte del usuario ya fue comentada, todo lo visual(la interfaz), los nombres y rutas serian lo relavante para ellos, pero para la persona que implementa esos sistemas de archivos debe por como y cuanto espacio asignar a un archivo. Podemos ver al disco en partes(bloques) de cierto tamano que pueden ser asignados n cantidad de bloques por archivo, pero tambien aparecen problemas de fragmentacion(bloques dispersos de un mismo archivo) que podrian solucionar reorganizando de alguna manera los espacios de los archivos y haciendo una limpieza. 
### Implementacion de archivos
El aspecto clave que debemos tener en cuenta para el almacenamiento de los archivos es tener rastreado cada uno de los espacios que compone un archivo, aunmentando este enfoque podemos modelar el disco como bloques consecutivos de 0 a N-1, de tamano fijo(normalmente 512 bytes). Seguimos con el problema de almacenar esos archivos entonces podriamos implementar uno de estos metodos para hacerlo:
#### Asignacion contigua o adyacente
Es la idea mas sencilla de implementar porque solo debemos agarrar bloques seguidos y asignar al archivo, dandonos un rendimiento muy alto, ademas de ser muy faci ubicarlos teniendo solo la primera direccion del bloque. La desventaja de esta implementacion es que debemos saber de primera el tamano maximo del archivo y ademas produce una gran fragmentacions de los discos porque al no tener un espacio contiguo suficiente para el archivo vamos dejando pequenos huecos. 
### Asignacion por lista enlazada
Consiste en mantener los bloques de un archivo enlazados, nos ofrece ventajas como el uso casi completo de los bloques del disco, porque como esta enlazado podemos saltar de bloque en bloque por donde haya espacio, otra ventaja seria la facilidad en guardar esos archivos porque solo necesitariamos la primera direccion en disco del bloque. Para implementar tenemos una palabra en cada bloque que sirve como referencia al siguiente bloque, el resto del bloque es de datos, aqui entra la desventaja y sucede que dicho apuntador cuesta unos bytes, que podrian ser considerables.
### Asignacion por lista enlazada empleando indices
En lugar de mantener un puntero por cada bloque este metodo propone una tabla que contenga todos los punteros, dejando el bloque completo para datos. Dicha tabla FAT(Tabla de Asignacion de archivos) estara cargada en memoria, y ofrece ventajas como solo tener el numero del bloque inicial como entrada del directorio para encontrar todos los bloques del archivo. Una de las desventajas de esta implementacion es tener toda la tabla en memoria, ya que la tabla puede ser muy costosa para la memoria. 
### Asignacion indexada(Nodos-i)
Es como la version simplificada de FAT pero cada tabla contiene los bloques de datos unicamente del archivo. Los inodes ademas de contener el conjunto de bloques pertenecientes a un archivo pueden contener informacion de metadatos(atributos) del archivo. Tambien tiene la ventaja de tener en el directorio tan solo la referencia al inode. 
En caso de tener archivos muy grandes, se usan bloques de indireccion que en lugar de apuntar a un bloque de datos, apuntan a otro bloque de punteros, y se puede extender asi cuanto sea necesario. Los inodes se mantienen en disco hasta que se abre el archivo y recien se lleva a memoria.
### Implementacion de directorios
Los directorios son un tipo de objeto univoco de archivos, por lo tanto el nombre del directorio debe ser unico. El sistemas operativo los ofrece como unidad de organizacion. Se pueden tener directorios planos de un solo nivel pero casi exclusivamente todos los sistemas aplican un sistema jerarquico de nombres. En dicho arbol cada hoja seria un archivo y los demas nodos son directorios, la raiz del arbol seria la raiz '/' en Unix. Cada directorio tiene un padre por lo tanto se los puede denominar subdirectorios, menos la raiz. 
Cada directorio tiene la funcion basica de relacionar el DFF(Descriptor Fisico del Archivo) con el nombre del archivo, entonces se implementan los directorios con una tabla de nombre/IDFF.
Para identificar un archivo debemos conocer su IDFF(numero de inode en Unix) entonces obligando a recorrer el arbol de directorios, la informacion requerida va a depender de sistema a sistema, ya sean inodes, asignacion contigua o listas enlazadas.
#### Directorios en MS-DOS
Tenemos la entrada de un directorio con una longitud de 32 bytes que contiene el nombre del archivo, los atributos y la primera direccion en disco, dicha direccion se usa como indice a una tabla FAT. Los directorios pueden contener directorios, por tanto se genera un arbol jerarquico 
#### Directorios en Unix
En Unix un directorio tiene como entradas el inode y el nombre del archivo, solo eso. Como ejemplo de su funcionamiento supongamos '/home/dylan/ejemplo'.-
- Lo primero que hace el sistema de archivos es ir a la raiz, que tiene una posicion fija en el disco.
- '/' Una vez encontrado busca 'home', encuentro home y obtiene el numero de inode 
- '/home' Obtiene el inode por ende su bloque fisico y procedemos a buscar dylan
- '/home/dylan' Ocurre igual y por fin encontramos 'ejemplo' completando la ruta.
Todas las veces que se encuentra el inode se trae a memoria mientras siga abierto.
### Administracion del espacio en disco
Los archivos normalmente se almacenan en discos. Si tenemos que almacenar un archivo de n bytes tenemos dos maneras de hacerlo.- asignando una cadena de n bytes contiguos o asignando bloques de tamano fijo. El problema con la primera opcion se debe a que si crece el archivo entonces debemos buscar un espacio que cumple con el tamano nuevo, posiblemente generando fragmentacion externa. La operacion de mover en disco un archivo es bastante costosa, en cambio en los segmentos es relativamente barato en comparacion. Por esta razon la mayoria de sistemas operativos opto por bloques de tamano fijo.
#### Tamano del bloque 
Una vez se decida por este metodo debemos asignar el tamano del bloque. La naturaleza de los discos, sectores, pista y cilindros pueden tomarse posible unidad de asignacion. En un sistema con [[Gestión de Memoria#Paginacion|paginacion]], tambien debe considerarse el tamano de las paginas. 
Segun una investigacion del 1983, se contro e tamano promedio de los archivos en Unix es de 1k, entonces suponiendo un bloque de 32k, estariamos desperdiciando el 97% del espacio. Si nos vamos por otro extremo de corto tamano, por ejemplo es tamano promedio 1k, se tendria un costo de velocidad. Siempre tendremos un costo inherente a la eficiencia del tiempo y la del espacio.
#### Seguimiento de bloques libres
Como tenemos un tamano fijo para cada bloque, debemos ver por otro aspecto importante, el espacio libre en el disco. Se pueden considerar dos maneras de manejarlos.- con una lista enlazada de los bloques libres o con un mapa de bits. Para la lista enlazada tenemos un bloque(suponiendo 1KB(1024 bytes) por bloque) donde el numero del bloque libre es de 32 bits/4 bytes, podremos guardar 255 numeros de bloques libres y en caso de no ser suficiente, usaremos otro bloque para hacer lo mismo, de los 256 bloques que contiene uno de ellos servira como puntero al siguiente bloque de bloques libres. En el mapa de bits tendremos un bit por cada bloque, 1 representa libre y 0 ocupado o al reves, por ejemplo en un espacio de 200M(suponiendo 1KB(1024 bytes) por bloque) necesitariamos 200M/1024 = 200K bits aprox., si queremos saber cuantos bloques implica, tendriamos que dividir 200k/8 bits = 25k bytes / 1024 bytes = 25 bloques aproximadamente. Dependiendo del caso puede ser mejor uno u otro, para situaciones donde el disco esta casi lleno una lista enlazada seria mejor porque solo cargariamos 1 bloque o lo minimo necesario, en cambio para el mapa de bits tendriamos todos los bloques del mapa de bits. Si el sistema tiene una cantidad razonable de memoria principal, el mapa de bits es mucho mas preferible. Por otro lado si es muy reducido y por ejemplo solo podemos cargar un bloque en memoria y el disco esta casi lleno, la lista enlazada es mas preferible.
#### Consistencia de sistemas de archivos
Mantener la consistencia de los archivos es muy importante para no perder su informacion, pero que ocurre tras un fallo en el sistema. Puede pasar que mientras modificamos en memoria principal y luego pasamos a modificar en disco ocurra una interrupcion de algun tipo, en ese caso nuestro sistema quedaria en un estado inconsistente y es mas critico si ocurre justo con: nodos-i, bloques libres y bloques de directorios.
Para estas situaciones el sistema ofrece un programa para identificar las inconsistencias y dar una solucion, dicho programa puede ser ejecutado en cada arranque, a voluntad o incluso ser programado. Podemos tener dos enfoques para el diagnostico.- por bloques y por archivos. Para los bloques el verificador genera dos listas, la primera es armada enumerando los bloques de un archivo a traves de su nodo-i, la segunda se arma con los bloques libres y cada vez que coincidan los numeros de los bloques en cada tabla se hace una comparación de su contador(estar presente o no) y la imagen a) presenta un estado consistente porque el bloque pertenece a una u otra tabla, por otro lado el inciso b) presenta un estado inconsistente porque hay un bloque que no se encuentra en ninguna de las 2 tablas(0 y 0), lo cual no representa un daño pero ocupa espacio, su solucion es colocarlo en los bloques libres. Otra situación inconsistente implica estar presente en ambas tablas, lo cual si es un riesgo importante que debe buscar solucion el verficador.
![[Pasted image 20261206115324.png]]
Aparte de revisar si lo bloques estan donde deben estar, el verificador tambien puede realizar una comprobacion del sistema de directorios. Se hace se similar manera a la de los bloques, pero aqui en lugar de comparar bloques, lo hacemos con los archivos, se recorre todo el arbol de directorios con un contador del numero de enlaces que tiene cada archivo y despues de aquello se compara con el dato de numero de enlaces del archivo. Si el conteo es igual entonces el sistema se encuentra en un estado consistente. 
### Ejemplos de sistemas de archivos
![[Pasted image 20261206142049.png]]
Un sistema de archivos es un conjunto autonomo de informaciones que se incluye en el almacenamiento(volumen). Se puede construir el sistema de archivos en un volumen a traves de FORMAT en Windows y mkfs en Unix.
El sistema de archivos suele constar de:
- Informacion neta(usuario).- Archivos regulares, programas y datos, que son almacenados por el usuario. 
- Metainformacion:
	- Mapa de archivos, determina la estructura fisica del archivo.
	- Atributos de los archivos.
	- Directorio, que incluyen la informacion relativa al nombre de los archivos.
#### Sistemas de archivos contiguos
El sistema de archivos ISO-9660 esta pensado para dispositivos de almacenamiento de una sola escritura como CD, DVD y BD. Los archivos se van guardando de forma contigua hasta el final de la sesion, pero se pueden hacer 2 cosas.- marcar el final del volumen o finalizar la sesion. Si finalizamos los datos, marcando el final de los datos,  ya no podremos escribir mas y si finalizamos la sesion, podemos tener otras sesiones hasta cerrar el volumen. 
![[Pasted image 20261206180320.png]]
El tamano de cada sector es de 2Kib y el tamano de direccion de cada sector es de 32 bits. Por lo tanto tendriamos disponible un maximo teorico de 2^32 bit * 2Kib = 8Gib aproximadamente. 
La division de sectores va asi:
- Los primeros 16 sectores quedan libres.
- Zona de descriptores, donde cada descriptor ocupa un sector:
	- Primario.- Guarda los datos de la identificacion del volumen y sus contenidos, la estrctura del volumen y el sector del directorio raiz.
	- Secundario.- opcional.
	- Particiones.- opcional.
	- Boot.- opcional.
	- Finalizacion.- Solo indica donde termina la zona.
- Tabla de caminos. - Contiene el arbol jerarquico de los directorios, menos de los archivos regulares, lo cual es un poco rendundante porque los directorios mismo contienen la informacion necesaria. Pero ofrece una velocidad considerable para buscar rutas en comparacion con ir buscando director por director.
- Tanto directorios como archivos se guardan como extents(Sectores contiguos)
la entrada de un directorio se ve asi:
![[Pasted image 20261206182101.png]]
Algo relevante seria que el tamano del fichero no puede pasar de 4Gib aproximadamente(2^32).
### Sistemas de archivos en Windows
#### FAT(File Allocation Table)
Es el sistema de archivos mas sencillo de implementar y fue emmpleado primero por DOS, despues fue adoptado por Windows y Unix. FAT en base al tamano de sus entradas se le nombra FAT#N, por ejemplo una entrada de 12 bits seria FAT12 y asi con los demas. 
La tabla FAT reside en la parte mas superior del volumen. Se manejan 2 copias de la tabla por si una u otra es afectada, el directorio raiz debe almacenarse en una ubicacion fija para que los archivos de arranque los encuentren sin problemas.
![[Pasted image 20261206213351.png]]
Las funciones que tienen esas zonas son:
- Registro de Arranque.- Contiene codigo del arranque del sistema ademas de caracteristicas fisica y logicas del sistema de archivos.
- FAT.- Tabla de asignacion de archivos.
- Directorio raiz.- Estructura con entradas que mantienen la informacion de todos los archivos del sistema 
- Zona de datos.- Formada por clusteres que contienen la informacion del archivo.
En FAT se guardan los datos en clusters(clusters es la unidad de espacio utilizado en Windows), que son una unidad logica mas pequena que el sistema operativo puede asignar a un archivo. Al crear un archivo o directorio, se crea una entrada para colocar el numero del primer cluster. Para la grabacion del archivos o directorio se busca primero un cluster libre, luego se busca otro en caso de necesitar(en lo posible consecutivo). En la primera entrada del archivo se establece el nombre y luego se determina el tamano para buscar o no mas clusters, si fuera el unico necesario se coloca EOF. 
FAT utiliza nombres de tamano fijo donde el nombre ocupa 8 caracteres y la extension 3, en un punto se vuelve muy ineficiente porque debe generar una entrada mas por cuan grande es el nombre, entonces mejora con vFAT.
#### vFAT
Simplemente se extiende la cantidad de caracteres hasta 255 en UNICODE de 16 bits.
##### Conveciones de FAT
Los nombres debes ser escritos con caracteres de ASCII.
Todas las letras seran convertidas a mayusculas.
##### Ventajas
No se puede hace runa recuperacion de archivos en Windows NT en ninguno de los sitemas de archivos compatibles. Si tendria en FAT y reinicias el sistema en MS-DOS te permitira recuperar el archivo. FAT es conveniente para particiones o volumenes de menos de 200MB.
##### Desventajas
En volumenes de mas de 200MB tiene a bajar mucho su rendimiento. Otro asunto son los permisos, que no puede ser asignados facilmente a los archivos de la tabla. Las particiones FAT tienen un tamano limitado de hasta 4GB en Windows NT y 2GB en MS-DOS.
#### HPFS(Sistema de archivos de alto rendimiento)
Nacio por necesidad de un crecimiento en el espacio. Es como FAT pero aplica una ordenacion automatica de directorio por nombre de archivos. Ademas permite agregar un archivo de datos y atributos especiales para mayor flexibilidad con convenciones. Deja de lado los clusteres y se emplean los sectores(512 B).
Aplica una tecnica distinta para la la organizacion de una unidad, divide en bandas de 8MB junto con un mapa de bits de 2Kb, que hacen un seguimiento de que sectores han sido asignados o no en la banda. Para determinar el espacio de un archivo, es mas eficiente porque en lugar de ir a la base(cilindro 0) solo debe buscar en el mapa de bits.
Algo interesante que aplica es la revision, que ocurre cuando se encuentra un sector defectuoso, aquel es llevado a otro espacio y marca al defectuoso como no valido, todo esto lo hace por detras sin que se haya enterarado la aplicacion.
**SuperBloque** Contiene el puntero al directorio raiz.
#### NTFS(New Technology File System)
Basada en HPFS e influencias en HFS(de Apple), aplicando la ordanacion de HPFS y Sobre HFS por la parte grafica
Sus caracteristicas principales son:
- Permite compresion y encriptacion.
- Permite cambiar el tamano de las particiones sin perder la informacion.
- Teoricamente permite volumenes de hasta 2^64 clusters, equivalentes a 16 Tib con clusteres de 4Kib.
- Utiliza journaling. 
- Todos son archivos.
MFT(Master File Table) es la tabla que describe a los archivos y los metadatos del volumen, ocupa el 12,5% del volumen. 
A diferencia de FAT, que posiciona su tabla junto a los registros de arranque, NTFS lo posiciona de forma fija en una ubicacion desconocida.
Emplea el concepto de extents, que es una derivacion de las bandas, para agrupar bloques contiguos asi mejorando la velocidad de recuperacion de datos.
Utiliza mapas de bits para los bloques libres.
Permite tamano variable de lo clusteres en base al tamano del volumen equilibrando la eficiencia del espacio frente al tamano del volumen.
Su estructura es un arbol binario balanceado.
##### Ventajas
- La mejor opcion con volumenes mayores a 400MB
- La posibilidad de recuperacion esta hecha para que el usuario no haga nada.
##### Desventajas 
En volumenes pequenos es un desperdicio toda la estructura que genera.

![[Pasted image 20261207094138.png]]
#### ReFS(Sistema de archivos resistente a errores)
Utilizado para Windows server, pensado para superar la capacidad maxima de NTFS. 
Ofrece:
- Un tamano maximo por archivo de 2^64(16 exabytes)
![[Pasted image 20261207094817.png]]
### Sistemas de archivos Unix
#### Unix System V
- Aplica la organizacion clasica de nodos-i.
- Las entradas de los directorios son de tamano fijo(hasta 14 caracteres)
- Agrupaciones de 3 o 4 bytes.
- Estructura lineal.- boot -> superbloque -> mapas de bits -> nodos-i -> agrupaciones.
- La asignacion de nodos-i y agrupaciones es totalmente libre, lo que produce un rendimiento reducido(2%-5%) porque el cabezal tiene que hacer mas recorrido.
![[Pasted image 20261207100844.png]]
#### Berkley FFS
Es la version mejorada de System V, sigue aplicando nodos-i y agrupaciones/bloques.
Caracteristicas destacables:
- Modelo de grupos, aplica algo similar a las bandas de HPFS, agrupando nodos-i, mapas de bits y una copia del superbloque, que es un poco redundante pero sirve para mejorar posibles fallos. 
- Agrupacions de 4Kib u 8Kib.
- Se agrupa los recursos por proximidad, se intenta acomodar lo mas cerca posible los nodos-i y las agrupaciones para mejorar el rendimiento.
- Cache. Utiliza delayed-write para los datos(consiste en manejar los cambios en cache y luego volvar en disco) y write-throught(consiste en escribir inmediatamente en disco los metadatos).
- Nombre de caracteres hasta 255.
![[Pasted image 20261207102233.png]]
#### ext
Hecho especificamente para Linux.
![[Pasted image 20261207103125.png]]
#### ext2
Muy similar a FFS, lo mas destacable:
- Agrupaciones de 1Kib a 8Kib.
- Uso de cache agresiva, con write-delayed y metadatos.
![[Pasted image 20261207103433.png]]
#### ext3
Es casi lo mismo que ext4 pero se aplica journaling, modelo de grupos con journaling que permite 3 tipos de funcionamiento.- Journal, Ordered y Writeback.
![[Pasted image 20261207103831.png]]
![[Pasted image 20261207103846.png]]
#### ext4
Incluye mejoras respecto a ext3:
- Diarios con checksums.
- Mayor capacidad.
- Se utilizan extents en lugar de agrupaciones fisicas. Los extents son un grupo de bloques contiguos fisicos 
![[Pasted image 20261207104349.png]]

![[Pasted image 20261207104406.png]]