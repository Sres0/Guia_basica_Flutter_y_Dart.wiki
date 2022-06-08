[Revisa la documentación](https://docs.flutter.dev)

# [Widgets](https://docs.flutter.dev/development/ui/widgets-intro#:~:text=Flutter%20widgets%20are%20built%20using,their%20current%20configuration%20and%20state)
Los Widgets son códigos que describen cómo se renderizan (cómo se ven) los elementos en la aplicación, y a partir de ellos se construye la interfaz de usuario (UI). 

## [Botones](https://docs.flutter.dev/release/breaking-changes/buttons)
En una de las actualizaciones del 2021, Flutter cambió el nombre de los botones. Los nuevos son:

### [TextButton](https://api.flutter.dev/flutter/material/TextButton-class.html)
Los botones de texto no tienen bordes visibles. Recibe mínimamente un Child (otro widget, generalmente Text()) que va a ser el contenido, y un onPressed (una función) que dictará lo que hace el botón.
Nota: al aplicar una función para el método, es importante diferenciar entre vincular la función y realizarla. Esto es, si por ejemplo tenemos la función presionarBotón(), la manera correcta de vincularla al onPressed (y al resto de parámetros que requieren funciones) es presionarBoton, sin los paréntesis. Esto también aplica para los otros botones.

### [ElevatedButton](https://api.flutter.dev/flutter/material/ElevatedButton-class.html)
Los botones elevados tienen sombra para destacar en el contexto. Como el TextButton, recibe mínimamente un Child, que en este caso es generalmente texto o ícono. También recibe una función para onPressed.

### [OutlinedButton](https://api.flutter.dev/flutter/material/OutlinedButton-class.html)
Los botones delineados tienen un borde visible que los separa del resto de elementos. Como los anteriores, recibe mínimamente un Child--generalmente texto. También recibe una función para onPressed.

Por otra parte, también están:

### [FloatingActionButton](https://api.flutter.dev/flutter/material/FloatingActionButton-class.html)
Los botones flotantes de acción son generalmente redondos y van en la esquina inferior derecha, "flotando" sobre el contenido. La idea es utilzarlos para acciones muy comunes en la aplicación. Recibe mínimamente un Child--generalmente ícono descriptivo--y una función para onPressed.

### [IconButton](https://api.flutter.dev/flutter/material/IconButton-class.html)
Los botones de ícono se caracterizan por ser íconos que realizan alguna función al presionarlos. Recibe un Icon en forma de ícono (Ej. icon: Icon(Icons.favorite)) y una función.

Adicionalmente, además de los dos parámetros que recibe cada uno, hay otras propiedades de diseño para cambiar el color, el tamaño, definir qué hacer con los diferentes tipos de presionado, etc. 