# JAVA 知识点
- 访问属性
- 接口Interface
- 反射Reflect
- 注解Annotate

## 访问属性
`private` 私有的，只能在类自己的内部使用。
`protected` 受保护的，只能在自己或自己的子类中使用。
`public` 公共的，可以在类外部使用。

## 接口Interface
### 语法
代码中用interface定义一个接口。定义类和接口的固定格式： `pubilc interface InterfaceName{}`。接口中可以定义常量，方法。在类中定义字段和方法可以声明成private或protected，但因为接口定义的就是对象的统一公共访问特性，所以接口中的常量和方法的访问属性默认都是public的。
```java
package com.hangzhou.life;


/**
 * 日常生活接口
 */
public interface DailyWorkInLife {

    String EXPENSE_HOUR = "EXPENSE_HOUR";
    String EXPENSE_MONEY = "EXPENSE_MONEY";

    /**
     * 返回日常生活消耗的费用类型
     * @return
     */
    String expenseType();

    /**
     * 执行日常生活
     * @param workKind
     */
    void doWork(String workKind);
} 
```
### 用途
接口用来定义对象上公用的统一的方法，即接口不是用来定义方法的具体实现，而是对方法的实现进行限定和约束，将方法的定义和实现进行剥离。实现了某个接口的对象，就会按照接口的要求实现接口定义的公用方法。
#### 基本用途一、定义与实现分离
公司需要实现一个新的证券交易，快速证券交易。小王在实现的时候发现自己负责交易主逻辑的开发工作之外还要实现对外部证券信息的查询，因为工期紧张，需要将查询逻辑交给另外的同事小李开发，为了让小李明确开发的查询需要满足什么需求，小王决定定义一个接口给小李。
```java
package com.hangzhou.life;

public class NewTrade {

    public class TradeInfo{
        String tradeCode;
        String tradeType;
    }

    public interface TradeInfoQueryService{
        
        TradeInfo queryInfo(String tradeCode);
    }
    
    

    public static void main(String[] args) {
        TradeInfoQueryService tradeInfoQueryService = null; // 先留空，等小李实现了我再接入进来

        String tradeCode = "NewFund";
        
        // 交易主流程
        TradeInfo tradeInfo = tradeInfoQueryService.queryInfo(tradeCode);
        
        // 以下是小王开发的主要内容
        
        // 检查交易参数
        checkTradeParam(tradeInfo);
        
        // 执行交易
        executeTrade(tradeInfo);
        
    }
    
    private static void checkTradeParam(TradeInfo tradeInfo){
        
    }
    
    private static void executeTrade(TradeInfo tradeInfo){
        
    }
}
```
#### 用途二、通用的调用多个实现
这种常见与参数检查诉求、任务链模式下使用。即主流程实现一个对接口实现对象实例的循环调用。注意：循环是有默认顺序的，即从头到尾。那么对象被调用的顺序就取决于对象加入被循环列表的顺序。
```java
    
    public interface ParamChecker{
        void check(TradeInfo check);
    }
    
    public static class TradeCodeChecker implements ParamChecker{

        public void check(TradeInfo check) {
            System.out.println("检查交易参数");
        }
    }

    public static class TradeTimeChecker implements ParamChecker{

        public void check(TradeInfo check) {
            System.out.println("检查交易时间");
        }
    }



    private static void checkTradeParam(TradeInfo tradeInfo){
        for(ParamChecker checker : loadCheckers()){
            checker.check(tradeInfo);
        }
    }
    
    private static List<ParamChecker> loadCheckers(){
        List<ParamChecker> checkerList = new ArrayList<ParamChecker>();
        checkerList.add(new TradeTimeChecker());
        checkerList.add(new TradeCodeChecker());
        return checkerList;
    }
```
#### 用途三、依赖倒置。调用方负责描述自己的需求，具体实现逻辑交由运行时决定。
这种最常见的就是spring框架的bean加载注入机制，mybatis dao的定义和注入场景。如下示例代码演示了这种代码在执行的时候根据动态检查的配置确定使用哪种实现的使用模式，spring的加载机制是另外的实现。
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
        TestDao testDao;
        if(useMysqlDB()){
            testDao = new MySqlTestDao();
        }else if(useOracleDB()){
            testDao = new OracleTestDao();
        }
        testDao.updateRecord("test now");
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