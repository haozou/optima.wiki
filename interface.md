## LOAD DATA
request:
* column_name     
{"id":"int"}      
表的名字，默认为String类型，如果用户改了类型，把改的那个字段传过来。
* file            
byte[]            
文件字节，通过文件拿到文件名字作为表名，文件第一行是字段名字。

response：
  