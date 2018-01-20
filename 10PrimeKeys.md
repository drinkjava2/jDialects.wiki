jDialects supply 10 prime key generators:

#### UUID36
Put @UUID36 annotation on entity class's field or use Java method uuid36() to configure.
An ORM tool can use dialect.getNexID(col.getIdGenerator(), jdbc, col.getColumnType()) method to get a 36 letter length String, format example:"d3ad36c0-c6c2-495c-a414-b9cc4a0a7a93".  
UUID36 based on Base16 encoding.  

#### UUID32
Put @UUID32 annotation on entity class's field or use Java method uuid32() to configure.
An ORM tool can use dialect.getNexID(col.getIdGenerator(), jdbc, col.getColumnType()) method to get a 32 letter length String, format example:"bca5414e9b1b4bdfa257125e05428b92".  
UUID32 based on Base16 encoding.  

#### UUID25
Put @UUID25 annotation on entity class's field or use Java method uuid25() to configure.
An ORM tool can use dialect.getNexID(col.getIdGenerator(), jdbc, col.getColumnType()) method to get a 25 letter length String, format example:"pbicz3grgu0zk3ipe1yur03h7".  
UUID32 based on Base36 encoding.   

#### UUIDAny
Use @UUIDAny annotation or uuidAny() Java method.
To define a any length UUID, An example：@UUIDAny(name="uuid50", length=50)，or columnModel.uuidAny("uuid50", 50)。  
If put annotation on class instead of on field，to use it use:@GeneratedValue(strategy = GenerationType.UUIDAny, generator = "uuid50")  or tableModel.column("someField").idGenerator("uuid50");   
UUIDAny based on Base36 encoding.

#### Identity
Use @IdentityId annotation or identityId() Java method.
This type prime key only can be used when a database support Identity type.

#### Sequence
Use @SequenceAnnotation annotation or sequence() Java method.
This type prime key only can be used when a database support Sequence type.
Example:
```
@SequenceGenerator(name = "seqID1", sequenceName = "seqName1", initialValue = 1, allocationSize = 10) 
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "seqID1") 
public String someField;
or
tableModel.sequenceGenerator("seqID1", "seqseqName11", 1, 10);
tableModel.column("someField").LONG().idGenerator("seqID1");
```

#### Table
Use @TableGenerator annotation or tableGenerator() method.
Example:
```
@TableGenerator(name = "t1", table = "tb1", pkColumnName = "pkCol1", valueColumnName = "vcol1", pkColumnValue = "pkval", initialValue = 2, allocationSize = 20)
@GeneratedValue(strategy = GenerationType.Table, generator = "t1") 
public String someField;
or
tableModel.tableGenerator("t1", "tb1", "pkCol1", "vcol1", "pkval", 2, 20);
tableModel.column("someField").LONG().idGenerator("t1");
```

#### Auto
Auto类型，由ORM工具来决定采用何种方式来生成主键，可能是Table、Sequence、Identity之一。  
用@AutoId注解来标注在字段上，与其等效的Java配置方法是autoId()。  
这个标记在DDL生成时，如果数据库方言支持Sequence, 会创建一个名为"jdia_seq_autoid"的序列，用于生成ID。 如果数据库不支持Sequence, 会创建一个名为"jdia_table_autoid"的表格，用来生成ID。  
ORM工具可以用dialect.getNexID方法来获取由数据库自动生成的ID值。   

#### TimeStampId
采用本机当前时间毫秒数x1000000再加上一个递增值的Long类型作为主键，适用于对主键要求比较简单的场合。  
用@TimeStampId注解来标注在字段上，与其等效的Java配置方法是timeStampId()。  
这个标记对DDL生成没有影响，但是ORM工具可以用dialect.getNexID方法来获取这个Long类型的主键值。  

#### SortedUUID
这种主键策略可以生成类似如下格式的主键, 即由一个1开头且递增的数字打头，后面跟一串随机字符：
10001nmpqhegly8eozssq2p1b  
10002dligkilfiskjf23klsdf  
10003lvbifi35dfjia31kdsfg   
因为这种主键生成方式比较少用，只有Java配置方式，没有注解，用法示例如下：
```
tableModel.sortedUUIDGenerator("sortedId1", 5, 20); 
table.column("id").STRING(20).pkey().idGenerator("sortedId1");
```
sortedUUIDGenerator方法的第一个参数为主键生成器名，第二个参数为递增数字的位数，第三个参数为随机字符的位数，随机字符采用Base36编码。  
这个Java主键生成策略内部引用了Auto主键生成策略，将视数据库是否支持Sequence而生成不同的DDL。ORM工具可以用dialect.getNexID方法来获取生成的主键值。 

#### 默认ID生成策略
当一个列被标记为主键，但是没有为它标记任何主键生成策略时，jDialect不做任何事，即假定被标为主键的列的值由外部程序来赋值。
