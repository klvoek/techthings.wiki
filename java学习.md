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
公司
#### 用途二、通用的调用多个实现
#### 用途三、依赖倒置。调用方负责描述自己的需求，具体实现逻辑交由运行时决定。