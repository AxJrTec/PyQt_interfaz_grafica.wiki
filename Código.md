Importamos los módulos necesarios, en este caso **PyQt5** es la que nos permite crear la interfaz gráfica y **sys** obtener acceso a variables y funciones del sistema.

```python3
from PyQt5 import QtCore, QtGui, QtWidgets
import sys
```

El objetivo del código aparte de generar un archivo de texto de **n líneas** con un mensaje inicial que se replicará por las **n líneas**, también debe ser capaz de contar la cantidad de vocales y consonantes presentes en el texto, por ello creamos 2 listas, una con las vocales y otra las consonantes que nos servirá para identificar si están presentes en el texto.

```python3
vocales = [
    'a', 'e', 'i', 'o', 'u', 
    'A', 'E', 'I', 'O', 'U',
    'á', 'é', 'í', 'ó', 'ú',
    'Á', 'É', 'Í', 'Ó', 'Ú'
]

consonantes = [
    'b', 'B', 'c', 'C', 'd', 'D', 'f', 'F', 'g', 'G',
    'h', 'H', 'j', 'J', 'k', 'K', 'l', 'L', 'm', 'M',
    'n', 'N', 'ñ', 'Ñ', 'p', 'P', 'q', 'Q', 'r', 'R',
    's', 'S', 't', 'T', 'v', 'V', 'w', 'W', 'x', 'X',
    'y', 'Y', 'z', 'Z' ]
```

Para crear la interfaz gráfica se utilizó el software **Qt Designer**, con ayuda de este software se puede definir las características visuales de nuestra aplicación (tamaño, titulos, cuadros de texto, etc), dicha aplicación genera un archivo **.ui** el cual es necesario pasarlo a lenguaje python para añadirle funcionalidades, para ello utilizamos la siguiente instrucción en una terminal windows:

```sh
pyuic5.exe -x p1.ui -o p1.py
```

El archivo resultante ya incluye una clase con todas las características visuales que habíamos definido con anterioridad en **Qt Designer**. Este proceso nos ahorra el tiempo en crear la interfaz gráfica por código, pasando directamente a crear la lógica de la aplicación.

Explicando un poco el codigo generado por **Qt Designer**. Primero se crea la clase definiendo el tamaño de la ventana para que sea de 800x600 píxeles.

```python3
    def setupUi(self, MainWindow):
        MainWindow.setObjectName("MainWindow")
        MainWindow.resize(800, 600)
```

Luego se crean el botón, etiquetas y cajas de texto para ingresar y mostrar los datos.

```python3
        self.centralwidget = QtWidgets.QWidget(MainWindow)
        self.centralwidget.setObjectName("centralwidget")
        self.btn_analizar = QtWidgets.QPushButton(self.centralwidget)
        self.btn_analizar.setGeometry(QtCore.QRect(320, 320, 121, 51))
        
        font = QtGui.QFont()
        font.setPointSize(15)
        self.btn_analizar.setFont(font)
        self.btn_analizar.setObjectName("btn_analizar")
        self.lb_archivo = QtWidgets.QLabel(self.centralwidget)
        self.lb_archivo.setGeometry(QtCore.QRect(450, 60, 181, 41))
        
        font = QtGui.QFont()
        font.setPointSize(12)
        self.lb_archivo.setFont(font)
        self.lb_archivo.setObjectName("lb_archivo")
        self.lb_texto = QtWidgets.QLabel(self.centralwidget)
        self.lb_texto.setGeometry(QtCore.QRect(450, 140, 181, 41))
        
        font = QtGui.QFont()
        font.setPointSize(12)
        self.lb_texto.setFont(font)
        self.lb_texto.setObjectName("lb_texto")
        self.lb_nlineas = QtWidgets.QLabel(self.centralwidget)
        self.lb_nlineas.setGeometry(QtCore.QRect(450, 230, 281, 41))
        
        font = QtGui.QFont()
        font.setPointSize(12)
        self.lb_nlineas.setFont(font)
        self.lb_nlineas.setObjectName("lb_nlineas")
        self.lb_vocales = QtWidgets.QLabel(self.centralwidget)
        self.lb_vocales.setGeometry(QtCore.QRect(30, 420, 261, 41))
        
        font = QtGui.QFont()
        font.setPointSize(12)
        self.lb_vocales.setFont(font)
        self.lb_vocales.setObjectName("lb_vocales")
        self.lb_consonantes = QtWidgets.QLabel(self.centralwidget)
        self.lb_consonantes.setGeometry(QtCore.QRect(500, 420, 261, 41))
        
        font = QtGui.QFont()
        font.setPointSize(12)
        self.lb_consonantes.setFont(font)
        self.lb_consonantes.setObjectName("lb_consonantes")
        self.show_consonantes = QtWidgets.QLineEdit(self.centralwidget)
        self.show_consonantes.setGeometry(QtCore.QRect(500, 460, 261, 51))
        self.show_consonantes.setObjectName("show_consonantes")
        self.show_vocales = QtWidgets.QLineEdit(self.centralwidget)
        self.show_vocales.setGeometry(QtCore.QRect(30, 460, 261, 51))
        self.show_vocales.setObjectName("show_vocales")
        self.tx_texto = QtWidgets.QTextEdit(self.centralwidget)
        self.tx_texto.setGeometry(QtCore.QRect(90, 140, 261, 51))
        self.tx_texto.setObjectName("tx_texto")
        self.tx_lineas = QtWidgets.QTextEdit(self.centralwidget)
        self.tx_lineas.setGeometry(QtCore.QRect(90, 220, 261, 51))
        self.tx_lineas.setObjectName("tx_lineas")
        self.tx_archivo = QtWidgets.QTextEdit(self.centralwidget)
        self.tx_archivo.setGeometry(QtCore.QRect(90, 60, 261, 51))
        self.tx_archivo.setObjectName("tx_archivo")

        MainWindow.setCentralWidget(self.centralwidget)
        self.menubar = QtWidgets.QMenuBar(MainWindow)
        self.menubar.setGeometry(QtCore.QRect(0, 0, 800, 26))
        self.menubar.setObjectName("menubar")
        
        MainWindow.setMenuBar(self.menubar)
        self.statusbar = QtWidgets.QStatusBar(MainWindow)
        self.statusbar.setObjectName("statusbar")
        MainWindow.setStatusBar(self.statusbar)

        self.retranslateUi(MainWindow)
        QtCore.QMetaObject.connectSlotsByName(MainWindow)
```

Luego para llevar una correcta ejecución del código, hacemos que al presionar el botón, se active otra función.

```python3
        self.btn_analizar.clicked.connect(self.crear_archivo)
```

Esta función solo asigna textos a las etiquetas y botones en la interfaz.

```python3
    def retranslateUi(self, MainWindow):
        _translate = QtCore.QCoreApplication.translate
        MainWindow.setWindowTitle(_translate("MainWindow", "MainWindow"))
        self.btn_analizar.setText(_translate("MainWindow", "Analizar"))
        self.lb_archivo.setText(_translate("MainWindow", "Nombre del Archivo"))
        self.lb_texto.setText(_translate("MainWindow", "Texto a escribir"))
        self.lb_nlineas.setText(_translate("MainWindow", "Número de lineas en el archivo"))
        self.lb_vocales.setText(_translate("MainWindow", "Número de Vocales"))
        self.lb_consonantes.setText(_translate("MainWindow", "Número de Consonates"))
```

Ahora definimos la función que es mandada a llamar al presionar el botón. Esta función procesa la información que el usuario inserto en los cuadros de texto: nombre_archivo, texto y líneas. Almacena estos datos en distintas variables y las manda a imprimir por terminal verificando de esta forma que los datos fueron leídos correctamente. 

```python3
    def crear_archivo(self):
        nombre_archivo = self.tx_archivo.toPlainText()
        texto = self.tx_texto.toPlainText()
        lineas = self.tx_lineas.toPlainText()

        print(nombre_archivo)
        print(texto)
        print(lineas)
```

Dentro de la misma función de ***crear_archivo(self)***, con **with open** se crea un archivo de texto (con el nombre dado por el usuario) donde dentro se replica el mensaje por las **n líneas** que recibió como parámetros. Por último, manda a llamar otra función que es la encarga de contar la cantidad de vocales y consonantes presentes en el texto.

```python3
        with open(f"{nombre_archivo}.txt", "w", encoding="utf-8") as archivo_texto: 
            for i in range(int(lineas)):
                archivo_texto.write(texto + "\n")  # Agregar el texto con un salto de línea

        self.analizar_archivo(nombre_archivo)
```

Esta nueva función con **with open** abre el archivo de texto creado con anterioridad, inicializa 2 contadores y recorriendo carácter por carácter aumenta el valor de un contador si la letra corresponde a una vocal o el otro si corresponde a una consonante, una vez que termina el proceso imprime ambos contadores por terminal y los muestra en la interfaz gráfica.

```python3
    def analizar_archivo(self, nombre_archivo):
        contVocales = 0
        contConsonantes = 0

        with open(f"{nombre_archivo}.txt", "r", encoding="utf-8") as archivo_texto:
            contenido = archivo_texto.read()
            for i in contenido:
                if i in vocales:
                    contVocales += 1
                if i in consonantes:
                    contConsonantes += 1 
        print(contVocales)
        print(contConsonantes)
        self.show_vocales.setText(str(contVocales))
        self.show_consonantes.setText(str(contConsonantes))
```

Por último, mandamos a llamar al **main** para que se ejecute nuestra interfaz gráfica, creando y mostrando la ventana.

```python3
if __name__ == "__main__":
    import sys
    app = QtWidgets.QApplication(sys.argv)
    MainWindow = QtWidgets.QMainWindow()
    ui = Ui_MainWindow()
    ui.setupUi(MainWindow)
    MainWindow.show()
    sys.exit(app.exec_())
```