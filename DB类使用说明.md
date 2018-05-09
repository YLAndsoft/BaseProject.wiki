## DB类使用说明
 ### DBManageHelper.java:
1.创建数据库
``` java 
   //建议在程序启动的时候创建(MyAppLication中创建)
  //参数1：数据库名称   参数2.数据库存储地址  参数3：更新数据库监听，不想监听就传null
   DBManageHelper.initDB(@NonNull String dbName, @NonNull String dbPath, DbManager.DbUpgradeListener listener);
```
2.增加：
``` java 
    /**
     * 增加单个
     * @param  data 添加的数据 User
     * @param  clazz 增加的类型 User.class/String.class
     * @return 返回所有对象
     */
   DBManageHelper.insert(@NonNull T data,@NonNull Class<T> clazz)
    /**
     * 增加集合
     * @param list 增加的集合 List<User>/List<String>
     * @param  clazz 增加的数据类型 User.class/String.class
     * @return 返回所有对象
     */
   DBManageHelper.insert(@NonNull List<T> list,@NonNull Class<T> clazz)
```
3.查询
``` java 
    /**
     * 查询所有
     * @param clazz 查询的类型
     * @return 返回所有对象
     */
    DBManageHelper.queryAll(Class<T> clazz)
    /**
     * 单个查询
     * @param clazz 查询的类型
     * @param index 查询第几条数据
     * @return 对象
     */
    DBManageHelper.queryClazz(Class<T> clazz, int index)
    /**
     * 根据key，values查询
     * @param clazz 查询的实体类类型
     * @param key appUrl
     * @return
     */
    DBManageHelper.queryClazzKeyValue(Class<T> clazz,String key,String values)
```
4.修改
``` java 
    /**
     * 修改单个对象
     * @param data 修改的数据
     * @param clazz 修改数据的类型
     * @return 返回所有数据column
     */
    DBManageHelper.update(T data,Class<T> clazz)
    /**
     * 修改单个对象的指定列
     * @param data
     * @param column
     * @param clazz
     * @return
     */
    DBManageHelper.updateColumn(T data,String column,Class<T> clazz)
```
5.删除
``` java 
    /**
     * 删除表中所有的clazz对象
     * @TODO 【慎用】
     * @param clazz 删除的数据类型
     * @return 返回所有对象
     */
    DBManageHelper.deleteAll(Class<T> clazz)
    /**
     * //删除第position个对象
     * @param clazz 删除的类型，
     * @param position 第几个对象
     * @return 返回所有对象
     */
    DBManageHelper.deleteById(Class<T> clazz,int position)
    /**
     * //删除指定对象
     * @param clazz 删除的类型，
     * @param  t 指定的对象
     * @return 返回所有对象
     */
    DBManageHelper.deleteEntity(Class<T> clazz,T t)
    /**
     * 删除对象集合
     * @param clazz 删除的类型，
     * @param list 对象集合
     * @return 返回所有对象
     */
    DBManageHelper.deleteById(List<T> list,Class<T> clazz)

```









