# Diseño de la Solución
- Se elaborará una GUI con la aplicación **Qt Designer** para crear los elementos a mostrar de forma visual.
- Se convertirá el archivo **.ui** a código python para añadir la lógica interna.
```sh
pyuic5.exe -x interfaz_grafica.ui -o interfaz_grafica.py
```
- Implementación de una función que lea los datos introducidos por el usuario en la interfaz y cree un archivo **.txt** con esos parámetros al presionar un botón.
- Implementación de una función auxiliar que analice el contenido del archivo **.txt** contando la cantidad de vocales y consonantes presentes.
- Mostrar por terminal y la interfaz gráfica la cantidad de Vocales y Consonantes encontradas.

# Entradas
- Nombre del archivo: dato de tipo string.
- Texto a escribir: dato de tipo string.
- Número de líneas a escribir: dato de tipo entero.

# Salidas
- Archivo generado **.txt**
- Conteo de vocales.
- Conteo de consonantes.

# Condiciones de Operación
- Se ejecutará en una Raspberry Pi 4 con Python 3.9+ instalado.
- Se probarán diferentes textos con variaciones en longitud, cantidad de vocales y consonantes.
- La entrada de datos será solo por la GUI sin contacto con la terminal.