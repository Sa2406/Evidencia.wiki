• Acerca de: 
Es un sencillo programa para realizar Altas en Archivos txt, puedes registrar un Doctor, un Paciente, y crear una Cita y visualizar la Agenda con las citas creadas.
Se puede ejecutar con un JAR desde la consola de Windows con el comando: java -jar nombrejar, el JAR está incluido en la carpeta out < artifacts.
Para ejecutar el JAR, abres el CMD y vas a la ubicación donde está el JAR, y realizas lo comentado en el punto anterior: 
java -jar nombrejar
• Proyecto: 
Al iniciar el programa se desplegará un login,
De manera predeterminada se creara un usuario: "admin" y un password: "123456", 
con estas credenciales se puede iniciar sesion.

Si es correcto el inicio de sesion, se mostrara el menu de opciones con las siguientes:

1. Dar de Alta Doctor
2. Dar de Alta Paciente
3. Crear Cita
4. Ver Agenda
5. Salir

-Dar de Alta Doctor
	El programa Solicitara 3 datos:
	nombre, especialidad y telefono
	Al ingresar los 3, el programa los registrara en su txt añadiendole un ID

-Dar de Alta Paciente
	El programa Solicitara 3 datos:
	nombre, email y telefono
	Al ingresar los 3, el programa los registrara en su txt añadiendole un ID

-Crear Cita
	El programa mostrara los doctores registrados, y solicitara el nombre de un doctor que este registrado.
	Despues mostrara los pacientes registrados, y solicitara el nombre de un paciente que este registrado.
	El programa solicitara otros 2 datos:
	fecha y hora de la cita
	Al terminar, el programa agendara la cita en su txt
-Ver Agenda
	El programa mostrara todas las citas existentes

-Salir
	El programa se cierra


Clases:
Primero esta la Clase DataText, que es la que se encarga de validar si existen los archivos txt para el funcionamiento del programa, si no existen creara dichos txt
Las variables que se usaran son 4 con los Path de los txt y un variable Properties para manejar los txt la cual se inicializa en el constructor

El primer método de esta clase es validarCarpeta, que se encarga de crear la carpeta DataBase si es que no existe
 
El segundo método de esta clase es validarUsersTxt, que crea y/o valida que exista el txt donde se almacenan los usuarios que pueden hacer uso del programa, como usuario predeterminado al crearse el txt se añadirá el user “admin” con su contraseña “123456”.
Método .load carga el archivo para poder utilizarlo
.setProperty añade al archivo
.store Guarda el archivo con lo que agregamos
 
El siguiente método es el validarDoctoresTxt, igual, valida y/o crea el txt donde se registraran los doctores
 
Por ultimo en esta clase tenemos los métodos validarPacientesTxt y validarCitasTxt que hacen lo mismo, validan o crean los respectivos txt para utilizarlos
 

Clase Doctor:
La clase doctor es un POJO, cuenta con sus 2 constructores y sus Getters y Setters
 
Clase Paciente:
Igual es un POJO, con 2 constructores y Getters y Setters 
Clase Cita:
Igual es un POJO, 2 constructores con Getters y Setters
 
Clase TxtHandler:
Se encarga manejar los archivos txt, cuenta con 4 variables en las que se guardan los PATH de los txt y su constructor
 
El primer método de esta clase es el buscarUser, se usa para el Login del Programa, primero lo que se hace es indica a la variable Properties cual archivo va a utilizar, después mete todas las Keys en una lista de Strings

El siguiente método es el addDoctor que se encarga de añadir un registro al txt Doctores, primero obtengo la longitud de un array de keys y lo asigno a una variable, y al objeto doctor se le asigna simulando un AUTO_INCREMENT con el método .setIdDoctor.
Después método .setProperty añade al txt Doctores ID y demás valores y con el método .store guarda los cambios
Y muestra en consola “Registro exitoso”
Le sigue el método añadir Paciente, que prácticamente hace lo mismo que el método anterior pero los registros los añade a su respectivo txt Pacientes
 
Siguiente método es para añadir una cita, que al igual que los anteriores añade el registro a su respectivo txt Citas
 
Ahora, el método mostrarDoctores va a mostrar todos los registros que hay en el txt Doctores,
Si el archivo está vacío arrojara una Excepción
Primero declaramos una Lista de Strings y una variable String, luego metemos las keys en la lista y los valores del txt los vamos encadenando a la variable String values + una “,”
Después a un array de String metemos los valores de la cadena values separándolos por un carácter con el método .split
Declaramos un contador INT, y una lista de Objetos Doctor
En el for, vamos añadiendo objetos a la lista con ayuda de el constructor de la Clase Doctor, y los valores se van extrayendo del array de Strings y se van poniendo según donde corresponde el valor que se necesita. Y el contador va incrementando.
Por ultimo se va imprimiendo cada registro en su formato
 
Método mostrar pacientes funciona exactamente igual que el anterior, pero esta vez se extrae la información del txt Pacientes y los objetos a manipular también son de la Clase Paciente

Método mostrar citas, funciona igual que los anteriores 2 métodos, solo que manipula objetos de la Clase Cita

Por ultimo esta la clase Main, que usa las siguientes variables:
Un BufferedReader para leer entradas desde la consola
El TxtHandler para manipular sus métodos
DataText para crear o validar los archivos
El el main se llaman los métodos del DataText y se usa Recursividad para llamar los propios métodos que tiene el Main

El método loginCreate crea el pequeño inicio de sesión del programa y valida si el user y password son correctos, si lo son permitirá entrar al menú principal, si no lo son, mostrara un mensaje diciendo que las credenciales son incorrectas
 
El método menuCreate crea el menú principal del programa con un switch
 
Los últimos 4 metodos son simplemente para simplificar lo que va dentro de cada case del switch:
Case 1: Dar de Alta Doctor
Case 2: Dar de Alta Paciente
Case 3: Crear Cita
Case 4: Ver Agenda
Case 5: Salir
Y su default por si se ingresa una opción no valida
 

Diagrama de Flujo del Proyecto
 

