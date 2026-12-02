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
La direccion de un archivo esta siempre anclada a un directorio de trabajo o directorio activo(actual)