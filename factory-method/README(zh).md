# 工厂方法模式（Java）：通过多态制造提升灵活性

创建型 封装 四人帮 实例化 对象组合 多态 约 3 分钟

---

## 此页内容

* 也称为
* 工厂方法设计模式的意图
* 结合真实世界示例的详细解释
* Java 中工厂方法模式的代码示例
* 何时在 Java 中使用工厂方法模式
* 工厂方法模式在 Java 中的实际应用
* 工厂方法模式的优点与权衡
* 相关的 Java 设计模式
* 参考与致谢

## 也称为

* 虚拟构造器（Virtual Constructor）

## 工厂方法设计模式的意图

使用工厂方法模式为创建对象定义一个接口，但让子类决定要实例化的具体类。这个创建型设计模式使一个类可以把实例化工作延迟到其子类，从而增强代码的灵活性与可维护性。

## 结合真实世界示例的详细解释

**真实世界示例**

> 想象一家物流公司需要投递不同类型的包裹：标准、加急和超大件。公司有一个中央系统来处理投递请求，但并不知道每种包裹类型是如何处理的细节。为了解决这个问题，公司使用了工厂方法模式。
>
> 在这个设置中，有一个中心的 `DeliveryRequest` 类，其中包含一个方法 `createPackage()`。该方法会在 `StandardDelivery`、`ExpressDelivery` 和 `OversizedDelivery` 等子类中被重写，每个子类都知道如何创建并管理各自的包裹类型。这样，中央系统就可以处理投递请求，而无需了解每种包裹类型是如何创建和处理的细节，从而实现灵活性并简化维护。

**通俗地说**

> 它提供了一种将实例化逻辑委托给子类的方式。

**维基百科说**

> 在基于类的编程中，工厂方法模式是一种创建型模式，它使用工厂方法来处理创建对象的问题，而无需指定将要创建的对象的确切类。这是通过调用工厂方法来创建对象实现的——要么在接口中指定并由子类实现，要么在基类中实现并可选择由派生类重写——而不是直接调用构造函数。

**序列图**

（工厂方法序列图）

## Java 中工厂方法模式的代码示例

工厂方法方法对于在 Java 设计模式中实现灵活且可维护的代码至关重要，如以下示例所示。

铁匠制造武器。精灵需要精灵武器，兽人需要兽人武器。根据当前客户的类型，会召唤出正确种类的铁匠。

首先，我们有一个 `Blacksmith` 接口及其一些实现：

```
public interface Blacksmith {
  Weapon manufactureWeapon(WeaponType weaponType);
}

public class ElfBlacksmith implements Blacksmith {
  public Weapon manufactureWeapon(WeaponType weaponType) {
    return ELFARSENAL.get(weaponType);
  }
}

public class OrcBlacksmith implements Blacksmith {
  public Weapon manufactureWeapon(WeaponType weaponType) {
    return ORCARSENAL.get(weaponType);
  }
}
```

当客户到来时，会召唤正确类型的铁匠并制造出所需武器：

```
public static void main(String[] args) {

    Blacksmith blacksmith = new OrcBlacksmith();
    Weapon weapon = blacksmith.manufactureWeapon(WeaponType.SPEAR);
    LOGGER.info(MANUFACTURED, blacksmith, weapon);
    weapon = blacksmith.manufactureWeapon(WeaponType.AXE);
    LOGGER.info(MANUFACTURED, blacksmith, weapon);
    blacksmith = new ElfBlacksmith();
    weapon = blacksmith.manufactureWeapon(WeaponType.SPEAR);
    LOGGER.info(MANUFACTURED, blacksmith, weapon);
    weapon = blacksmith.manufactureWeapon(WeaponType.AXE);
    LOGGER.info(MANUFACTURED, blacksmith, weapon);
}
```

程序输出：

```
06:40:07.269 [main] INFO com.iluwatar.factory.method.App -- The orc blacksmith manufactured an orcish spear
06:40:07.271 [main] INFO com.iluwatar.factory.method.App -- The orc blacksmith manufactured an orcish axe
06:40:07.272 [main] INFO com.iluwatar.factory.method.App -- The elf blacksmith manufactured an elven spear
06:40:07.272 [main] INFO com.iluwatar.factory.method.App -- The elf blacksmith manufactured an elven axe
```

## 何时在 Java 中使用工厂方法模式

在以下场景使用工厂方法模式：

* 类无法预见它必须创建的对象所属的具体类。
* 类希望由其子类来指定它所创建的对象。
* 类将职责委派给若干辅助子类中的一个，并且你希望把“选择哪个子类作为委派对象”的知识本地化。

## 工厂方法模式在 Java 中的实际应用

* `java.util.Calendar`
* `java.util.ResourceBundle`
* `java.text.NumberFormat`
* `java.nio.charset.Charset`
* `java.net.URLStreamHandlerFactory`
* `java.util.EnumSet`
* `javax.xml.bind.JAXBContext`
* 运行时动态配置并运行应用组件的框架。

## 工厂方法模式的优点与权衡

**优点：**

* 为子类提供“挂钩”，增强代码的灵活性与可维护性。
* 连接并行的类层次结构。
* 消除将应用特定类绑定到代码中的需要。代码只处理产品接口，因此它可以与任何用户自定义的具体产品类协同工作。

**权衡：**

* 可能需要通过添加新的子类来实现扩展的工厂方法，从而使代码复杂化。

## 相关的 Java 设计模式

* 抽象工厂（Abstract Factory）：工厂方法常常在抽象工厂模式内部被调用。
* 原型（Prototype）：返回某个原型类克隆实例的工厂方法。

## 参考与致谢

* *Design Patterns: Elements of Reusable Object-Oriented Software*
* *Head First Design Patterns: Building Extensible and Maintainable Object-Oriented Software*
* *Patterns of Enterprise Application Architecture*

MIT 许可

Copyright © 2025 iluwatar
