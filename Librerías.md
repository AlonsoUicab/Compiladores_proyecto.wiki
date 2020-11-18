Aquí utilice las siguientes librerías:

* **jflex-full-1.8.2.jar:** JFlex es una herramienta para la generación de analizadores léxicos escritos en java. Esta librería se utilizó porque es la más necesaria ya que necesitamos que nuestro programa defina y entienda cuales son los escáneres léxicos que estarán implementados.

* **java_cup.jar:**  Es un analizador sintáctico que construye un parser para gramáticas tipo LALR(1), con código de producción y asociación de fragmentos de código JAVA. Se utiliza para que cuando se escriba el código en nuestro programa identifique los compuestos y relacione si esta correctamente escrito los valores, funciones o sentencias al momento de compilar.

* **rsyntaxtextarea-3.1.1.jar:** Es un componente de texto de plegado de código y resaltado de sintaxis para Java Swing. Este se usó para que la ventana que mostremos tenga un parecido a un lenguaje de programación donde nos arroja el número de línea de código, nos muestra con colores los diferentes tipos de valores en el código(main, sentencias, tipos de datos) y haga los espaciados cuando se usan llaves o algún separador de funciones.