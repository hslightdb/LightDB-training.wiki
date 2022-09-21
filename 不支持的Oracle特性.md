1. insert all            -> insert ... values(),(),();
2. alter table modify    -> alter table change;
3. 自治事务语法，使用嵌套存储过程
4. pipeline管道函数
5. 可变长度数组  
6. SQL内联pl/sql函数(19c新特性)
7. 原生rowid，ctid模拟实现
8. 不支持的优化器提示：
9. alter table modify partition   ->使用drop partition/add partition代替
10. 22.3之前的版本，null和''语义不完全等价，22.3版本开始，null和''等价，和oracle行为一致。参见https://www.cnblogs.com/zhjh256/p/16694142.html