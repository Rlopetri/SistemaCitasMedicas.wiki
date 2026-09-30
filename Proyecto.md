# Proyecto

## Descripción del proyecto

El proyecto Sistema de Administración de Citas Médicas fue desarrollado en Java aplicando programación orientada a objetos. Su propósito es administrar la información de doctores, pacientes y citas médicas, además de contar con control de acceso para administradores y almacenamiento de información en archivos.

## Diagrama de flujo

En esta sección se incluye el diagrama de flujo elaborado durante la primera entrega del proyecto.

**Diagrama de flujo del Sistema de Administración de Citas Médicas:**

<img width="1199" height="1312" alt="ChatGPT Image 21 sept 2026, 19_04_50" src="https://github.com/user-attachments/assets/79bbb432-03f3-4a8a-9238-4530f1c019a6" />


## Clases del proyecto

El proyecto está compuesto por las siguientes clases:

- `Main`
- `Administrador`
- `Doctor`
- `Paciente`
- `Cita`
- `ArchivoUtil`
### Clase Administrador

La clase `Administrador` se encarga del control de acceso al sistema.

**Atributos:**
- `usuario`: almacena el nombre de usuario del administrador.
- `contrasena`: almacena la contraseña del administrador.

**Métodos principales:**
- `Administrador(String usuario, String contrasena)`: constructor que permite crear un administrador con usuario y contraseña.
- `getUsuario()`: devuelve el nombre de usuario del administrador.
- `iniciarSesion(String usuarioIngresado, String contrasenaIngresada)`: verifica que el usuario y la contraseña ingresados coincidan con los datos del administrador y permite validar el acceso al sistema.
### Clase Doctor

La clase `Doctor` representa a los doctores registrados en el sistema.

**Atributos:**
- `id`: identificador del doctor.
- `nombre`: nombre del doctor.
- `especialidad`: especialidad médica del doctor.

**Métodos principales:**
- `Doctor(String id, String nombre, String especialidad)`: constructor para crear un doctor.
- `getId()`: devuelve el identificador del doctor.
- `getNombre()`: devuelve el nombre del doctor.
- `getEspecialidad()`: devuelve la especialidad del doctor.
- `toString()`: devuelve los datos del doctor en formato de texto para su consulta y almacenamiento.
### Clase Paciente

La clase `Paciente` representa a los pacientes registrados en el sistema.

**Atributos:**
- `id`: identificador del paciente.
- `nombre`: nombre del paciente.

**Métodos principales:**
- `Paciente(String id, String nombre)`: constructor para crear un paciente.
- `getId()`: devuelve el identificador del paciente.
- `getNombre()`: devuelve el nombre del paciente.
- `toString()`: devuelve los datos del paciente en formato de texto para su consulta y almacenamiento.
### Clase Cita

La clase `Cita` representa las citas médicas registradas en el sistema y permite relacionar cada cita con un doctor y un paciente.

**Atributos:**
- `id`: identificador de la cita.
- `fecha`: fecha programada para la cita.
- `hora`: hora programada para la cita.
- `motivo`: motivo de la consulta.
- `doctor`: doctor relacionado con la cita.
- `paciente`: paciente relacionado con la cita.

**Métodos principales:**
- `Cita(String id, String fecha, String hora, String motivo, Doctor doctor, Paciente paciente)`: constructor para crear una cita y relacionarla con un doctor y un paciente.
- `getId()`: devuelve el identificador de la cita.
- `getFecha()`: devuelve la fecha de la cita.
- `getHora()`: devuelve la hora de la cita.
- `getMotivo()`: devuelve el motivo de la cita.
- `getDoctor()`: devuelve el doctor relacionado con la cita.
- `getPaciente()`: devuelve el paciente relacionado con la cita.
- `toString()`: devuelve los datos de la cita en formato de texto, incluyendo el doctor y el paciente relacionados.
### Clase ArchivoUtil

La clase `ArchivoUtil` se encarga del manejo y almacenamiento de la información del sistema en archivos.

**Atributos:**
- `CARPETA_DB`: constante que define la carpeta `db` donde se almacenan los archivos del sistema.

**Métodos principales:**
- `inicializarArchivos()`: crea la carpeta `db` si no existe e inicializa los archivos `doctores.csv`, `pacientes.csv` y `citas.csv`.
- `crearArchivoSiNoExiste(String nombreArchivo)`: verifica si un archivo existe y, en caso contrario, lo crea dentro de la carpeta `db`.
- `guardarDoctores(ArrayList<Doctor> doctores)`: guarda la información de los doctores registrados en el archivo `doctores.csv`.
- `guardarPacientes(ArrayList<Paciente> pacientes)`: guarda la información de los pacientes registrados en el archivo `pacientes.csv`.
- `guardarCitas(ArrayList<Cita> citas)`: guarda la información de las citas registradas en el archivo `citas.csv`.

La clase utiliza `File`, `FileWriter` y el manejo de excepciones mediante `IOException` para realizar las operaciones de almacenamiento de forma controlada.
### Clase Main

La clase `Main` contiene el método principal del programa y se encarga de integrar el funcionamiento de las demás clases del Sistema de Administración de Citas Médicas.

**Funcionamiento principal:**
- Inicializa el sistema mediante el método `ArchivoUtil.inicializarArchivos()`.
- Crea las colecciones `ArrayList` para almacenar doctores, pacientes y citas.
- Crea un usuario administrador para controlar el acceso al sistema.
- Solicita al usuario su nombre de usuario y contraseña.
- Valida las credenciales mediante el método `iniciarSesion()`.
- Si las credenciales son correctas, permite el acceso al sistema.
- Crea datos de prueba de un doctor, un paciente y una cita médica.
- Relaciona la cita con el doctor y el paciente correspondientes.
- Muestra en pantalla la información registrada.
- Guarda la información de doctores, pacientes y citas en archivos CSV mediante la clase `ArchivoUtil`.
- Si las credenciales son incorrectas, muestra un mensaje de acceso denegado.
- Al finalizar, cierra el objeto `Scanner`.

**Método principal:**
- `main(String[] args)`: inicia la ejecución del programa, controla el acceso y coordina las operaciones principales del sistema.

**Datos de acceso utilizados para la prueba:**
- Usuario: `admin`
- Contraseña: `1234`

La clase `Main` funciona como punto de entrada de la aplicación y permite demostrar la integración entre las clases `Administrador`, `Doctor`, `Paciente`, `Cita` y `ArchivoUtil`.
