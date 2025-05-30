# Objetivo
Crear una aplicación que cuente con interfaz gráfica (GUI) elaborada con la herramienta **PyQt5** y **Qt Designer**. La aplicación le permitirá al usuario introducir un nombre que se le asignará al archivo, el texto que se le escribirá y el número de líneas por las que se repetirá el texto. Para que posteriormente al presionar un botón muestre la cantidad de vocales y consonantes presentes.

# Herramientas a utilizar
- PyQt5 → Librería usada para el diseño de la interfaz gráfica (GUI).
- Qt Designer → Aplicación para la creación visual de interfaces gráficas → [Descargar aquí.](https://build-system.fman.io/qt-designer-download)
- Raspberry Pi 4 → Para comprobar compatibilidad.

# Elementos que garantizan los resultados
- Uso de Qt Designer en la creación de la interfaz (GUI) ahorrando tiempo en el diseño y centrando los esfuerzos en la lógica interna del código.
- Conversión adecuada entre el archivo de diseño .ui a código Python mediante **pyuic5**.
- Implementación de listas predefinidas (vocales y consonantes) para realizar el conteo de caracteres.
- Creación de un archivo .txt sin formato con utf-8 lo que evita problemas en la interpretación.