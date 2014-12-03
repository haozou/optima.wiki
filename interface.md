## LOAD DATA
request:
* column_name     
{"id":"int"}      
表的名字，默认为String类型，如果用户改了类型，把改的那个字段传过来。
* file            
byte[]            
文件字节，通过文件拿到文件名字作为表名，文件第一行是字段名字。

response：
  * The file content looks like the following:
/File starts/
userID,password,email,address,company,zipcode
sharp,sharp123,sharp@foryou-tech.com,beijing,foryoutech,11111
saohao,saohao,hao@foryou-tech.com,la,emc,22222
junjie,junjie@foryou-tech.com,tx,citi,33333
/File ends/
  * when you send the file content to me, it should be like array, first array is filed, following arrays are real data.