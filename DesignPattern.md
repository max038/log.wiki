# 设计模式所遵循的原则：
* [单一职责原则(Single Responsibility Principle)](http://blog.csdn.net/zhengzhb/article/details/7278174) 但是即便是经验丰富的程序员写出的程序，也会有违背这一原则的代码存在。为什么会出现这种现象呢？因为有**职责扩散**。所谓职责扩散，就是因为某种原因，职责P被分化为粒度更细的职责P1和P2。
* [里氏替换原则(Liskov Substitution Principle)](http://blog.csdn.net/zhengzhb/article/details/7281833) 子类可以扩展父类的功能，但不能改变父类原有的功能
* [依赖倒置原则(Dependence Inversion Principle)](http://blog.csdn.net/zhengzhb/article/details/7289269)  依赖倒置原则的核心就是要我们面向接口编程
* [接口隔离原则(Interface Segregation Principle)](http://blog.csdn.net/zhengzhb/article/details/7296921) 客户端不应该依赖它不需要的接口；一个类对另一个类的依赖应该建立在最小的接口上
* [迪米特法则(Law Of Demeter)](http://blog.csdn.net/zhengzhb/article/details/7296930) 一个对象应该对其他对象保持最少的了解
* [开闭原则(Open Close Principle)](http://blog.csdn.net/zhengzhb/article/details/7296944) 一个软件实体如类、模块和函数应该**对扩展开放，对修改关闭**  
说到这里，再回想一下前面说的5项原则，恰恰是告诉我们用抽象构建框架，用实现扩展细节的注意事项而已：单一职责原则告诉我们实现类要职责单一；里氏替换原则告诉我们不要破坏继承体系；依赖倒置原则告诉我们要面向接口编程；接口隔离原则告诉我们在设计接口的时候要精简单一；迪米特法则告诉我们要降低耦合。而开闭原则是总纲，他告诉我们要对扩展开放，对修改关闭。
# 类图
http://blog.csdn.net/zhengzhb/article/details/7187278
# Singleton
http://blog.csdn.net/zhengzhb/article/details/7331369
# Factory Method
http://blog.csdn.net/zhengzhb/article/details/7348707
# Abstract Factory
http://blog.csdn.net/zhengzhb/article/details/7359385
# Builder
http://blog.csdn.net/zhengzhb/article/details/7375966
# Prototype
http://blog.csdn.net/zhengzhb/article/details/7393528

# Other Resources
http://www.oodesign.com/
