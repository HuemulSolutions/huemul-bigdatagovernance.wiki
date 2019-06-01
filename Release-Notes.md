# Release 1.4
A continuación se detallas los cambios de este release. 

## **Nuevo comportamiento en la versión 1.4**
No hay nuevos comportamientos en esta versión

## **Cambios en Clases / Funciones**
Las siguientes clases y funciones tienen mejoras:

**Clase huemul_Control:** 
* TestPlan_CurrentIsOK(TotalOkExpected: Integer = null): Boolean (issue #33) Determina si todos los casos de prueba de la clase donde se ejecuta el modelo de control termina según lo esperado  .

```scala
//Espera que se hayan ejecutado 10 casos de prueba en forma correcta, si el parámetro no se especifica, se espera que el 100% de los casos ejecutados hayan terminado de forma correcta
if (!control.TestPlan_CurrentIsOK(10)) {
  //error
}
```

* TestPlan_IsOkById(TestPlanId: String, TotalProcessExpected: Integer ): Boolean (issue #33) verifica que "TotalProcessExpected" cantidad de clases hayan terminado correctamente el plan de pruebas, para ello se debe haber validado la ejecución del plan de pruebas de cada clase con el método **TestPlan_CurrentIsOK**   .

```scala
//Espera que se hayan ejecutado 5 clases correctamente 
if (!control.TestPlan_IsOkById("testplan_001",5)) {
  //error
}
```

## **Corrección de Bug**
Se implementan las siguientes correcciones:

- Corrección de bug al almacenar detalle de filas con error en DQ.


# Release 1.3.1
A continuación se detallas los cambios de este release. 

## **Nuevo comportamiento en la versión 1.3**
No hay nuevos comportamientos en esta versión


## **Cambios en Clases / Funciones**
Las siguientes clases y funciones tienen las siguientes mejoras:

**Clase huemul_BigDataGovernance:**
* huemul_BigDataGovernance (appName: String, args: Array[String], globalSettings: huemul_GlobalPath, LocalSparkSession: SparkSession = null): Se agrega parámetro **LocalSparkSession**, lo cual permite al desarrollador enviar su propia sesión de spark. Esto permite mayor nivel de parametrización de Spark.

**Clase huemul_Table:** 
* setNumPartitions: (issue #24) Indica el número de particiones que se almacena al escribir un archivo. El valor predeterminado es null, por tanto se determina en forma automática por Spark. En tablas pequeñas se recomienda que el número de particiones sea bajo (por ejemplo 2), de esta forma se evita el problema de los archivos pequeños de spark.

```scala
//Indica el número de particiones
setNumPartitions(2)
```
* DF_from_SQL(Alias: String, sql: String, SaveInTemp: Boolean = true, **NumPartitions: Integer = null**): (issue #24) Se agrega parámetro **NumPartitions** para señalar la cantidad de particiones que utilizará spark para almacenar el resultado temporal del DataFrame. 

* executeFull(NewAlias: String, **storageLevelOfDF: org.apache.spark.storage.StorageLevel = null**): Agrega parámetro storageLevelOfDF. Esta mejora permite al desarrollador enviar el resultado del DataFrame final a memoria (por ejemplo usando MEMORY_ONLY), por tanto la ejecución de los procesos de DataQuality y validación de integridad referencia se reducen en forma importante. Esto es equivalente a usar el método **DataFrame.persist(StorageLevel)** 

```scala
//Ejemplo de uso
TablaMaster.executeFull("DF_Final", org.apache.spark.storage.StorageLevel.MEMORY_ONLY )
```

* executeOnlyInsert(NewAlias: String, **storageLevelOfDF: org.apache.spark.storage.StorageLevel = null**): Agrega parámetro storageLevelOfDF. Esta mejora permite al desarrollador enviar el resultado del DataFrame final a memoria (por ejemplo usando MEMORY_ONLY), por tanto la ejecución de los procesos de DataQuality y validación de integridad referencia se reducen en forma importante. Esto es equivalente a usar el método **DataFrame.persist(StorageLevel)** 

```scala
//Ejemplo de uso
TablaMaster.executeOnlyInsert("DF_Final", org.apache.spark.storage.StorageLevel.MEMORY_ONLY )
```

* executeOnlyUpdate(NewAlias: String, **storageLevelOfDF: org.apache.spark.storage.StorageLevel = null**): Agrega parámetro storageLevelOfDF. Esta mejora permite al desarrollador enviar el resultado del DataFrame final a memoria (por ejemplo usando MEMORY_ONLY), por tanto la ejecución de los procesos de DataQuality y validación de integridad referencia se reducen en forma importante. Esto es equivalente a usar el método **DataFrame.persist(StorageLevel)** 

```scala
//Ejemplo de uso
TablaMaster.executeOnlyUpdate("DF_Final", org.apache.spark.storage.StorageLevel.MEMORY_ONLY )
```

* executeSelectiveUpdate(NewAlias: String, PartitionValueForSelectiveUpdate: String, **storageLevelOfDF: org.apache.spark.storage.StorageLevel = null**): Agrega parámetro storageLevelOfDF. Esta mejora permite al desarrollador enviar el resultado del DataFrame final a memoria (por ejemplo usando MEMORY_ONLY), por tanto la ejecución de los procesos de DataQuality y validación de integridad referencia se reducen en forma importante. Esto es equivalente a usar el método **DataFrame.persist(StorageLevel)** 

```scala
//Ejemplo de uso
TablaMaster.executeSelectiveUpdate("DF_Final", "2019-05-01", org.apache.spark.storage.StorageLevel.MEMORY_ONLY )
```

**Clase huemul_DataFrame:** 
* DF_from_SQL(Alias: String, sql: String, SaveInTemp: Boolean = true, **NumPartitions: Integer = null**): (issue #24) Se agrega parámetro **NumPartitions** para señalar la cantidad de particiones que utilizará spark para almacenar el resultado temporal del DataFrame. 

## **Mejoras / Optimizaciones**
A continuación el detalle de las mejoras sobre la versión:

* Mensajes de fin de proceso en modo control off: Se muestra mensaje de término cuando RegisterInControl=false. El comportamiento anterior no mostraba el mensaje de término por consola.

* Issue #25: Se agrega validación de las variables requeridas en GlobalSettings. Si alguna de las variables obligatorias no está con valor definido, el programa enviará un error controlado señalado el problema. 

* Issue #27: El modelo de control ahora agrega el tiempo transcurrido en el mensaje de término de procesos enviado por consola.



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