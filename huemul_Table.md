# huemul_Table
**huemul_Table** permite definir una estructura de tabla en BigData. La definición se hace en forma similar a la definición de una clase, y conceptualmente tiene los mismos principios que una tabla tradicional, pero con las ventajas de definir el almacenamiento en HDFS, y la conexión con Hive. 

## Inicialización
La clase se inicializa con la instancia de huemul_BigDataGovernance y Control
```scala
import com.huemulsolutions.bigdata.common._
import com.huemulsolutions.bigdata.control._
import com.huemulsolutions.bigdata.tables._

//El nombre de la tabla es el nombre de la clase
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  /**********   C O N F I G U R A C I O N   D E   L A   T A B L A   ****************************************/

  /**********   S E T E O   I N F O R M A T I V O   ****************************************/

  /**********   D A T A   Q U A L I T Y   ****************************************/

  /**********   S E G U R I D A D   ****************************************/

  /**********   C O L U M N A S   ****************************************/

  
  this.ApplyTableDefinition()
}
```
class huemul_Table(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control)

## Métodos para la configuración de la tabla.
Estos métodos permiten configurar el tipo de tabla, comportamiento al agregar/modificar datos y tipo de almacenamiento, entre otros. Adicionalmente estos parámetros son almacenados en el modelo de Gobierno de Datos en PostgreSQL.

* **setDataBase(value: ArrayBuffer[huemul_KeyValuePath])**: Asigna la base de datos en Hive donde se creará la tabla externa, value se obtiene desde la configuración de GlobalSettings
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.setDataBase(huemulBigDataGov.GlobalSettings.MASTER_DataBase)
...
```
* **setTableType(value: huemulType_Tables)**: Define el tipo de tabla. Las tablas de tipo "Master" y "Reference" son tablas de catálogos tipo maestras, es decir no tienen partición por fechas y los datos pueden ser actualizables, aunque su variación es poco probable (por ejemplo tabla de países). Las tablas de tipo "Transaction" tienen partición, por lo general la partición es por período, y cuando hay reprocesamiento de una partición los datos son eliminados y se vuelven a cargar.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.setTableType(huemulType_Tables.Transaction)
...
```
* **setStorageType(value: huemulType_StorageType)**: Establece el tipo de almacenamiento de la tabla en HDFS, la recomendación es usar Parquet como almacenamiento.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.setStorageType(huemulType_StorageType.PARQUET)
...
```
* **setPartitionField(value: String)**: Para las tablas de tipo "Transaction", define el campo que contiene la partición de la tabla, por lo general es una columna con datos por periodo. Para las tablas de tipo "Master" y "Reference" este método no se debe incluir en la definición de la tabla.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.setPartitionField("periodo_mes")
...
```
* **setGlobalPaths(value: ArrayBuffer[huemul_KeyValuePath])**: Establece la ruta en HDFS donde se almacenará la tabla. La ruta completa se compone por GlobalPath + LocalPath. La ruta de GlobalPath es establecida por el administrador del ambiente, y está disponible en los parámetros de GlobalSettings.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.setGlobalPaths(huemulBigDataGov.GlobalSettings.MASTER_BigFiles_Path)
...
```
* **setLocalPath(value: String)**: Establece la sub-carpeta en HDFS donde se almacenará el archivo físico.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.setLocalPath("yourapplication/")
...
```
* **setFrequency(value: huemulType_Frequency)**: Establece la frecuencia de datos que tiene esta tabla. Este parámetro es relevante para poder monitorear y controlar los datos.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.setFrequency(huemulType_Frequency.MONTHLY)
...
```

## Métodos para información relevante.
Estos métodos permiten agregar información de documentación de la tabla. Cuando se crea la instancia de la clase se almacena esta información en forma automática en el modelo de Gobierno de Datos en PostgreSQL, y puede ser consultado por cualquier persona con acceso al diccionario de datos.
* **setDescription(value: String)**: Descripción del contenido de la tabla
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.setDescription("Contenido de la tabla, ideal incluir algunos ejemplos para que cualquier persona pueda entender")
...
```
* **setIT_ResponsibleName(value: String)**: Responsable desde la perspectiva de TI, se puede especificar el área y/o persona responsable.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.setIT_ResponsibleName("Area de archivos normativos")
...
```
* **setBusiness_ResponsibleName(value: String)**: Responsable desde la perspectiva del negocio, se puede especificar el área y/o persona responsable.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.setBusiness_ResponsibleName("Area de Contabilidad")
...
```
## Métodos para implementar DataQuality de insersión de registros

## Métodos para implementar seguridad en la ejecución de la tabla
* **WhoCanRun_executeFull_addAccess(ClassName: String, PackageName: String)**: Establece autorización de ejecutar una carga full de datos en la tabla (método ExecuteFull). La omisión de este método indica que la carga de datos full sobre la tabla es pública.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.WhoCanRun_executeFull_addAccess("process_entidad_mes", "com.yourcompany.yourapplication")
...
```
* **WhoCanRun_executeOnlyInsert_addAccess(ClassName: String, PackageName: String)**: Establece autorización para insertar datos nuevos en la tabla, sin modificar los datos ya existentes (método ExecuteOnlyInsert). La omisión de este método indica que la carga de datos sobre la tabla es pública.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.WhoCanRun_executeOnlyInsert_addAccess("process_entidad_mes", "com.yourcompany.yourapplication")
...
```
* **WhoCanRun_executeOnlyUpdate_addAccess(ClassName: String, PackageName: String)**: Establece autorización para actualizar datos en la tabla, sin insertar nuevos datos (método ExecuteOnlyUpdate). La omisión de este método indica que la actualización de datos sobre la tabla es pública.
```scala
class tbl_NombreTabla(huemulBigDataGov: huemul_BigDataGovernance, Control: huemul_Control) extends huemul_Table(huemulBigDataGov, Control) with Serializable {
  this.WhoCanRun_executeOnlyUpdate_addAccess("process_entidad_mes", "com.yourcompany.yourapplication")
...
```




## Métodos para ejecutar la carga de datos

## Atributos
Atributos disponibles para obtener información de la tabla.

* **TableName**: Obtiene el nombre de la tabla
