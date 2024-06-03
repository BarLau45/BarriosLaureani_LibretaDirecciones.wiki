# Resumen
En este proyecto se desarrolla un programa simple que emula un directorio de contactos, o llamado de otra forma, "libreta de direcciones".
Este programa permite que los usuarios, mediante la introducción de datos por consola, puedan agregar datos desde 0, cargar desde un archivo de texto plano, buscar y encontrar registros, eliminarlos y mostrar todos los registros actuales.
Este proyecto se desarrolló completamente en inglés, a pesar de no ser mi lengua nativa, para hacer énfasis en la codificación en lenguaje universal, sin embargo, esta Wiki y el archivo README serán elaborados completamente en español.

# Descripción
El proyecto está organizado en 3 distintos paquetes y 7 clases, incluyendo 3 de prueba

### Package `address`
En este paquete se encuentran las clases: 
- **`Menu`**: Despliega un menú con distintas opciones para el usuario y realiza un chequeo menor de los datos, para cersiorarse de que su introducción es correcta.
- **`AddressBookApplication`**: Clase que se encarga de ejecutar todo el programa y presenta la interfaz al usuario.

### Package `address.data`
En este paquete se encuentran las clases:
- **`AddressEntry`**: Plantilla inicial que dicta los datos necesarios para un registro del AddressBook.
- **`AddressBook`**: Se encarga de manejar el ArrayList que contiene las entradas principales del directorio y contiene los métodos esenciales para la ejecución.

### Package `tests`
En este paquete se encuentran las clases encargadas de realizar las pruebas unitarias con JUnit Jupiter
- **`AddressEntryTest`**: Prueba los getters, setters y toString de la clase para cersiorarse de proporcionar y obtener los datos correctos.
- **`AddressBookTest`**: Se encarga de probar los métodos orientados a la manipulación de los datos dentro del ArrayList que conforman el directorio de contactos.
- **`MenuTest`**: Comprueba los métodos para evitar duplicados en el directorio.

**Aclaración sobre pruebas unitarias**: Al momento de ejecutar completa la clase **`AddressBookTest`** aparecen como incorrectos la mayoría de los métodos de prueba, o que esperaban valores diferentes. Sin embargo, al ejecutar los métodos por separado, no presentan problemas en su funcionamiento.


## Operaciones
Este programa tiene las siguientes operaciones disponibles para el usuario:
1. **Añadir contacto**: Mediante el ingreso de datos por la terminal, crea un registro para el directorio y lo añade a este, dándole la opción al usuario de exportarlo a un archivo de texto plano.
2. **Cargar desde archivo**: Permite al usuario añadir al directorio un registro desde un archivo de texto plano.
3. **Buscar registros con similitudes**: Al ingresar la parte de un apellido, le muestra al usuario las coincidencias que pudiera encontrar con ese fragmento del apellido de cada contacto.
4. **Eliminar un registro**: Al buscar un apellido específico, se puede eliminar por completo del directorio.
5. **Mostrar todos los registros**: Permite al usuario visualizar todos los registros actuales del directorio.

# URL del Javadoc

El archivo Javadoc fue introducido en el archivo README de este repositorio, por cuestiones de practicidad.
https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/blob/main/README.md

# UML/Diseño

Este diagrama sufrió en realidad pocos cambios de su versión original, pues se consideró que era favorable enfocarse en la codificación, debugging y pruebas unitarias para un mejor funcionamiento.
![AddressBook_imgV2](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/26118121-1944-4596-9b92-1f243a6d1f05)

# Capturas de Pantalla del sistema

### Opciones principales del menú:
![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/482b2391-a261-4b7d-8177-9fa928bd149f)

### D.1) Evidencia 1: 
Leer entradas del archivo seguidas de Mostrar listado. El archivo datos debe contener un mínimo de 2 direcciones. Incluir captura de pantalla de salida y también mostrar el contenido correspondiente del archivo de datos

![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/be6f7d6c-e682-4ddf-a7d8-2d2bb2f675ad)
![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/fa5bb2e8-406a-4579-b790-98f3a2cbfe10)
![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/79e2ded9-ec65-48d6-8a7e-4f15d5cca0be)


### D.2) Evidencia 2: 
Inmediatamente después de D.1, agregue un nuevo objeto AddressEntry seguido de un mostrar el resultado de un nuevo listado en consola

![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/480b6631-45e8-4e01-9566-7c005e82b5aa)
![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/929f6e5e-660a-4598-8677-b57d7db080d3)

### D.3) Evidencia 3: 
Inmediatamente después de D.2 hacer una eliminación de una entrada seguida de un mostrar listado

![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/b9e98064-b66b-45c8-9b44-422dc71fa010)
![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/9da25aaa-ae15-4548-a55a-a97d8084756e)

### D.4) Evidencia 4: 
Inmediatamente siguiendo D.3 hago una búsqueda usando una entrada que debería recuperar al menos una entrada. Ahora haga una búsqueda usando una entrada que no debería recuperar ninguna entrada. Coloque capturas de pantalla de cada hallazgo aquí.

![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/2fd588b6-debc-4682-be22-383b2acc939e)
![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/afb0cc55-e6bd-4a67-878f-ddced648c861)

# Historial de Commits

![image](https://github.com/BarLau45/BarriosLaureani_LibretaDirecciones/assets/163688826/ac094481-f43b-424b-8e40-75d523ae8b94)

### Aclaración
No estoy seguro si funcione al clonar el repositorio, pero al menos en mi caso, todo funcionaba a la perfección al momento de ejecutarlo con todo y pruebas, pues ahí están las capturas de comprobación que sí funciona. Desconozco si haya algún error con los paquetes pues al querer clonarlo, me sucedía. Espero disculpe las molestias y no afecte muy negativamente la calificación sobre este proyecto