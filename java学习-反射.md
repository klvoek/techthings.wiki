## 基本概念
反射：java代码是通过jvm解析执行的，jvm会加载要执行java代码，把java代码中定义的类、接口、字段等信息解析出来，然后按照代码指令进行执行。这个过程中，jvm把其对代码的解析执行过程开放给了java代码使用，而这些能力就叫做反射。这种能力常用在运行时解析对象类型和修改对象，最常见的就是spring框架注入对象的实现。
### 基本语法相关
因为反射不是编码规则，而是jvm开放的一种能力，所以其没有语法，而是反射的相关类。
反射机制的相关类
| 类名 |	用途 |
|  ----  | ----  |
| Class类 |	代表类的实体，在运行的Java应用程序中表示类和接口|
| Field类 |	代表类的成员变量（成员变量也称为类的属性）|
| Method类 |	代表类的方法 |
| Constructor类 |	代表类的构造方法 |

## 常见使用
### 动态获取对象类型
```
package com.hangzhou.life;

public class DaoInitialTest {


    public interface TestDao{
        int updateRecord(String testDesc);
    }

    public static class MySqlTestDao implements TestDao{

        public int updateRecord(String testDesc) {
            System.out.println("test mysql" + testDesc);
            return 1;
        }
    }

    public static class OracleTestDao implements TestDao{

        public int updateRecord(String testDesc) {
            System.out.println("test oracle" + testDesc);
            return 1;
        }
    }

    public static void main(String[] args) {
        TestDao testDao = null;
        if(useMysqlDB()){
            testDao = new MySqlTestDao();
        }else if(useOracleDB()){
            testDao = new OracleTestDao();
        }
        System.out.println(testDao.getClass().getName());
        // 这一行的输出是：com.hangzhou.life.DaoInitialTest$OracleTestDao
    }


    private static Boolean useMysqlDB(){
        // 这里要根据配置检查是否使用mysql，演示代码
        return Boolean.FALSE;
    }
    private static Boolean useOracleDB(){
        // 这里要根据配置检查是否使用mysql，演示代码
        return Boolean.TRUE;
    }
}
```
### 不感知对象类型的前提下设置对象的某些字段值
```

    public static class OracleTestDao implements TestDao{

        private String DB_URL = "NONE";

        public int updateRecord(String testDesc) {
            System.out.println("test oracle" + testDesc);
            return 1;
        }

        public String getDbUrl(){
            return DB_URL;
        }
    }

    public static void main(String[] args) {
        OracleTestDao testDao = new OracleTestDao();
        try {
            System.out.println("before:" + testDao.getDbUrl());
            Class clazz = testDao.getClass();
            Field field = clazz.getDeclaredField("DB_URL");
            field.setAccessible(Boolean.TRUE);
            field.set(testDao, "Modify DB URL");
            System.out.println("after:" + testDao.getDbUrl());
        }catch (Exception ex){

        }
    }
```
### 动态调用指定方法
```
package com.hangzhou.life;

import java.lang.reflect.Field;
import java.lang.reflect.Method;

public class DaoInitialTest {


    public interface TestDao{
        int updateRecord(String testDesc);
    }

    public static class MySqlTestDao implements TestDao{

        public int updateRecord(String testDesc) {
            System.out.println("test mysql" + testDesc);
            return 1;
        }
    }

    public static class OracleTestDao implements TestDao{

        private String DB_URL = "NONE";

        public int updateRecord(String testDesc) {
            System.out.println("test oracle" + testDesc);
            return 1;
        }

        public String getDbUrl(){
            return DB_URL;
        }

        public String checkDbUrl(){
            if("NONE".equalsIgnoreCase(DB_URL)){
                return "NotSet";
            }
            return "SetTo:" + DB_URL;
        }
    }

    public static void main(String[] args) {
        OracleTestDao testDao = new OracleTestDao();
        try {
            Method method = OracleTestDao.class.getDeclaredMethod("checkDbUrl");
            String checkVal = (String)method.invoke(testDao);
            System.out.println("before:" + checkVal);
            testDao.DB_URL = "CHANGE";
            checkVal = (String)method.invoke(testDao);
            System.out.println("after:" + checkVal);
        }catch (Exception ex){

        }
    }

}
```
### 动态创建对象
```
package com.hangzhou.life;

import java.lang.reflect.Field;

public class DaoInitialTest {


    public interface TestDao{
        int updateRecord(String testDesc);
    }

    public static class MySqlTestDao implements TestDao{

        public int updateRecord(String testDesc) {
            System.out.println("test mysql" + testDesc);
            return 1;
        }
    }

    public static class OracleTestDao implements TestDao{

        private String DB_URL = "NONE";

        public int updateRecord(String testDesc) {
            System.out.println("test oracle" + testDesc);
            return 1;
        }

        public String getDbUrl(){
            return DB_URL;
        }
    }

    public static void main(String[] args) {
        OracleTestDao testDao = null;
        Class clazz = OracleTestDao.class;
        try {
            testDao = (OracleTestDao)clazz.newInstance();
            System.out.println("before:" + testDao.getDbUrl());
            clazz.newInstance();
            Field field = clazz.getDeclaredField("DB_URL");
            field.setAccessible(Boolean.TRUE);
            field.set(testDao, "Modify DB URL");
            System.out.println("after:" + testDao.getDbUrl());
        }catch (Exception ex){

        }
    }

}

```