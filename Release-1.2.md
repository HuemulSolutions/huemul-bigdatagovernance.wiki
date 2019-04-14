# Release 1.2
A continuación se detallas los cambios de este release. 

## **Nuevo comportamiento en la versión 1.2**

Supongamos que tenemos la tabla **tbl_nombre_tabla**. Si al aplicar data quality sobre las filas de dicha tabla se detectan errores (error o warning), el detalle de las filas que no cumplen con la condición se guardan en una nueva tabla llamada **tbl_nombre_tabla_dq** (mismo nombre definido por el usuario, se agrega "_dq" al final. Esta tabla tiene las siguientes columnas adicionales:

* dq_control_id: Id del proceso que identifica la ejecución del modelo de control de huemul.
* dq_error_columnname: nombre de la columna sobre la cual se aplica la calidad de datos (puede estar en null, depende de la especificación del usuario)
* dq_error_notification: tipo de notificación (error o warning)
* dq_error_code: código de error devuelto (según lo indicado por usuario, o Id interno de huemul según sea el caso)
* dq_error_descripcion: descripción del error indicada por el usuario

El resto de las columnas son idénticas a las que contiene la tabla original.


## **Cambios en Clases / Funciones**
Las siguientes clases y funciones han sufrido modificaciones:

**Clase huemul_Table:** 
* setSaveDQResult: Nuevo método para indicar si la tabla guarda o no el detalle de errores en DataQuality. El valor por default es "true"

```scala
//para evitar guardar el detalle de los errores de DataQuality en la tabla
setSaveDQResult(false)
```

**Clase huemul_DataQuality**: Se agrega parámetro "SaveErrorDetails", valor por default "true". En caso de encontrar errores en DataQuality, guarda automáticamente el detalle en la tabla de detalle.

```scala
huemul_DataQuality(FieldName: huemul_Columns
            ,Description: String
            ,sqlformula: String
            ,Error_Code: Integer
            ,QueryLevel: huemulType_DQQueryLevel = huemulType_DQQueryLevel.Row //,IsAggregated: Boolean
            ,Notification: huemulType_DQNotification = huemulType_DQNotification.ERROR //RaiseError: Boolean
            ,SaveErrorDetails: Boolean = true
```

## **Cambios en GlobalSettings**

Se agrega la siguiente configuración:
* Nombre de base de datos en Hive para consultar el detalle
* ruta HDFS donde se almacenará detalle de filas con problemas de data quality

```scala
   //DQ_ERROR SETTING
   Global.DQ_SaveErrorDetails = true
   Global.DQError_DataBase.append(new huemul_KeyValuePath("production","production_DQError"))
   Global.DQError_DataBase.append(new huemul_KeyValuePath("other_environment","other_DQError"))
   
   Global.DQError_Path.append(new huemul_KeyValuePath("production","hdfs:///user/data/production/dqerror/"))
   Global.DQError_Path.append(new huemul_KeyValuePath("other_environment","hdfs:///user/data/other/dqerror/"))
```