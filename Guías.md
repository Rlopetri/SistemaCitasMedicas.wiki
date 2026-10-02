# Guías

En esta sección se describen los pasos necesarios para configurar, ejecutar y generar el archivo JAR ejecutable del Sistema de Administración de Citas Médicas.

## 1. Configuración del proyecto

### Requisitos

Para utilizar el proyecto se requiere contar con:

- Java Development Kit (JDK) 11.
- IntelliJ IDEA.
- Git.
- Acceso al repositorio del proyecto en GitHub.

### Configuración

1. Descargar o clonar el repositorio del Sistema de Administración de Citas Médicas.
2. Abrir IntelliJ IDEA.
3. Seleccionar la opción **Open**.
4. Seleccionar la carpeta `SistemaCitasMedicas`.
5. Verificar que el proyecto esté configurado para utilizar **JDK 11**.
6. Esperar a que IntelliJ IDEA cargue e indexe los archivos del proyecto.
7. Verificar que dentro de `src` se encuentren las clases principales de la aplicación.
8. Verificar la existencia de la carpeta `db`. Esta carpeta se utiliza para almacenar los archivos de información generados por el sistema.

## 2. Ejecución del programa

Para ejecutar el Sistema de Administración de Citas Médicas desde IntelliJ IDEA se deben realizar los siguientes pasos:

1. Abrir el proyecto `SistemaCitasMedicas` en IntelliJ IDEA.
2. Localizar la carpeta `src` dentro de la estructura del proyecto.
3. Abrir la clase `Main.java`.
4. Ejecutar la clase `Main` utilizando la opción **Run 'Main.main()'** de IntelliJ IDEA.
5. El programa mostrará en la consola el control de acceso al sistema.
6. Ingresar las credenciales del administrador.
7. Una vez validado el acceso, el sistema permitirá trabajar con la información de doctores, pacientes y citas médicas.
8. Durante la ejecución, la aplicación utiliza la carpeta `db` para almacenar la información correspondiente.
9. Si los archivos de almacenamiento no existen, el programa realiza la validación necesaria y genera los archivos faltantes.

### Credenciales de prueba

Para realizar una prueba del funcionamiento del sistema se pueden utilizar las siguientes credenciales:

- **Usuario:** `admin`
- **Contraseña:** `1234`

Al ingresar las credenciales correctas, el sistema muestra el mensaje **"Acceso concedido"** y permite continuar con la ejecución de la aplicación.

## 3. Creación del JAR ejecutable

El proyecto está configurado para generar un archivo JAR ejecutable que permite ejecutar la aplicación de forma portable.

Para crear el archivo JAR desde IntelliJ IDEA se deben realizar los siguientes pasos:

1. Abrir el proyecto `SistemaCitasMedicas` en IntelliJ IDEA.
2. Seleccionar **File > Project Structure**.
3. Ingresar al apartado **Artifacts**.
4. Seleccionar la opción para crear un nuevo artefacto **JAR > From modules with dependencies**.
5. Seleccionar la clase `Main` como clase principal de la aplicación.
6. Verificar que el archivo `MANIFEST.MF` indique la clase principal mediante `Main-Class: Main`.
7. Aplicar y guardar la configuración.
8. En el menú principal de IntelliJ IDEA seleccionar **Build > Build Artifacts**.
9. Seleccionar el artefacto correspondiente al proyecto.
10. Presionar **Build** para generar el archivo JAR.
11. Una vez finalizada la compilación, localizar el archivo `.jar` generado en la carpeta de salida del proyecto.

### Ejecución del JAR

El archivo generado puede ejecutarse desde una terminal utilizando el siguiente comando:

`java -jar SistemaCitasMedicas.jar`

Al ejecutar el archivo JAR se inicia el Sistema de Administración de Citas Médicas y se muestra en consola el control de acceso de la aplicación.

## Consideraciones

- Se requiere tener Java instalado en el equipo donde se ejecutará la aplicación.
- La aplicación genera y utiliza la carpeta `db` para almacenar la información.
- Los archivos de datos contenidos en `db` no se almacenan en el repositorio GitHub.
- Si los archivos necesarios no existen, la aplicación los genera automáticamente.