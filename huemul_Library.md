Huemul_Library es la clase inicial de la librería Huemul Data Governance.

Esta clase expone atributos y métodos relacionados a spark, y utilitarios de uso común en cualquier proyecto BigData. 

Argumentos que recibe:
* **Environment**: argumento **obligatorio**, valida que el valor entregado por parámetros corresponda a los definidos en GlobalSettings.GlobalEnvironments
* **Malla_Id**: argumento opcional, si hay un orquestador de procesos que está invocando la llamada del programa, se debe especificar en este parámetro. En el modelo de control quedará relacionado el Id e malla con el Id de proceso
* **DebugMode**: argumento opcional, posibles valores: true o false. Valor por default: false. Permite ver el 100% de mensajes, querys y resultado de querys por la consola, adicionalmente guarda el resultado intermedio de cada consulta en un ambiente temporal definido en las variables de GlobalSettings. Al habilitar el modo Debug hace que la ejecución del programa tome más tiempo, debido principalmente a la captura de estadísticas y la persistencia de los DF.
* **HideLibQueryuery**: argumento opcional, posibles valores: true o false. Valor por default: false. Al cambiar el valor a true, oculta todas las Querys que son ejecutadas por la librería (siempre y cuando esté **DebugMode** en true).
* **SaveTempDF**: argumento opcional, posibles valores: true o false. Valor por default: true. Guarda los resultados intermedios de cada DF en disco, siempre y cuando esté DebugMode en true. 