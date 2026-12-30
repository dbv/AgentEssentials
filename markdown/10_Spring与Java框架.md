# Spring 与 Java 框架学习笔记

> **一句话定位**：Spring 用 IOC 管对象、AOP 管横切、事务管一致性；Spring Boot 用约定优于配置与自动装配把 Spring 工程化；Spring Cloud / Dubbo / MyBatis / Netty / Tomcat / Spring AI 各自补齐微服务、持久化、网络通信、Web 容器与 AI 应用开发的一层能力。
> **记忆锚点**：**「IOC 交权 → Bean 四阶段 → AOP 走代理 → 事务靠代理 → Boot 靠装配 → 框架各司其职」**——创建权反转给容器；Bean「实例化 → 属性填充 → 初始化 → 销毁」；AOP 与事务都只在**经过代理对象**时生效；自动配置读取 `AutoConfiguration.imports` + 条件装配；MyBatis 半自动管 SQL，Netty 异步事件驱动管网络，Dubbo 管 RPC 与服务治理。

## 知识地图

| 章节 | 核心问题 | 关键术语 |
|---|---|---|
| 1. Spring 核心与设计思想 | Spring 是什么？IOC/DI 为什么解耦？反射与注解底层是什么？ | IOC、DI、反射、@Retention、Spring 6、设计模式 |
| 2. Bean 定义、作用域与依赖注入 | 如何定义 Bean？单例线程安全吗？@Autowired 与 @Resource 怎么选？ | BeanDefinition、@Import、四大金刚、懒加载、@Primary、@Qualifier |
| 3. Bean 生命周期与循环依赖 | 初始化回调顺序怎么排？三级缓存为什么必须三级？ | BeanPostProcessor、@PostConstruct、三级缓存、ObjectFactory、AOP 代理 |
| 4. AOP 与动态代理 | AOP 怎么运行？代理绕过为什么会踩坑？ | JDK 动态代理、CGLib、AspectJ、PointcutAdvisor、@Around、Ordered |
| 5. Spring 事务与一致性 | @Transactional 为什么失效？传播机制与回滚规则怎么配？ | AOP 代理、REQUIRED/REQUIRES_NEW、rollbackFor、编程式事务 |
| 6. Spring Boot 与自动装配 | Boot 与 Spring 差在哪？自动配置、启动、优化与 Web 坑点？ | 起步依赖、AutoConfiguration.imports、条件装配、事件广播、Actuator |
| 7. Spring 6/7、Boot 3/4 与 GraalVM | AOT 提前编译做了什么？RuntimeHints 解决什么问题？ | AOT、GraalVM、编译期扫描、@Reflective、RuntimeHintsRegistrar |
| 8. Spring Cloud 与 Gateway | 微服务治理链路怎么串？Gateway 过滤器怎么分类与自定义？ | Eureka/Nacos、负载均衡、熔断、GlobalFilter、GatewayFilterFactory |
| 9. 生态框架：Tomcat / MyBatis / Dubbo / Netty | 各解决什么问题、核心机制与线上排障要点？ | Servlet、半自动 ORM、动态数据源、RPC、Reactor、ByteBuf、粘包拆包 |
| 10. Spring AI 与 AI 时代 Java 开发 | 如何用 Spring AI 与 Spring AI Alibaba 构建智能对话？ | ChatClient、ChatModel、百炼、RAG、Function Calling、MCP |

---

## 1. Spring 核心与设计思想

### 1.1 什么是 Spring：IOC 与 DI

- **是什么**：Spring 是 Java 主流轻量级企业级应用框架/技术栈，本质是**帮你管理业务对象（创建对象、属性赋值、调用方法）**的 IOC 容器，并在此基础上提供 AOP、事务、MVC 等能力，让代码解耦、易扩展。
- **IOC（控制反转）**：一种设计思想。传统代码里 `OrderService` 自己 `new PaymentService()`，与具体实现死绑，换支付渠道要改源码；IOC 把**创建与管理依赖对象的控制权从业务代码反转给容器**。
  - 语料类比（餐厅点餐）：没有 IOC 时食客要自己买菜、洗菜、炒菜（亲自控制获取依赖全过程）；IOC 下坐下来点菜「我要牛排」，厨房做好端上来，食客不关心牛排怎么来的。
- **DI（依赖注入）**：IOC 最核心的实现方式——容器在运行时动态把依赖对象注入到目标对象的字段、构造器或方法参数中。IOC 是「思想」，DI 是「行为」，没有 DI 则 IOC 只是空概念。
- **好处**：高层模块依赖抽象而非具体实现；测试时可注入 Mock 实现，上线换真实实现；对象的组装像搭积木。
- **Spring 的好处之「自动执行方法」**：容器在 Bean 生命周期各阶段自动回调 Aware 接口、`@PostConstruct`、`InitializingBean`、BeanPostProcessor、初始化方法等，也通过 AOP 自动在方法前后执行增强逻辑与事务，业务无需手写调用调度。
- **为什么学 Spring 6 / 市场占有率**：Spring 是 Java Web 的事实标准（语料引用统计报告中 Spring Boot + Spring MVC 占主流 Web 框架 76% 左右），Spring Boot、Spring Cloud 都建在它之上；Spring 6 基于 **JDK 17**，三大特性为 **IOC、AOP、AOT**。
- **Spring 中的设计模式（结合底层，不裸罗列）**：工厂模式（`BeanFactory`/`FactoryBean` 造对象）、单例（默认单例 Bean）、代理模式（AOP 与事务的动态代理）、模板方法（`JdbcTemplate`、`TransactionTemplate`）、观察者（事件广播 `ApplicationListener`）、适配器（处理器适配器）、装饰器/责任链（过滤器链、拦截器链）。

### 1.2 Spring 为什么用反射、怎么用反射

- **反射是什么**：编译期 Spring 的源码先于你的业务代码编译，根本不知道你将来会写 `OrderService` 还是 `UserService`；反射赋予 Java **运行时自我审视**的能力——看结构（类名/字段/方法/注解，含 private）、造对象（凭类名字符串调构造器）、搞事情（调用方法、修改字段，`setAccessible(true)`）。
- **Spring 怎么用（员工名册类比）**：Spring 是 HR，反射是员工名册，业务类是员工。启动时扫描包 → 找到带组件注解的类 → 生成 BeanDefinition（记类名、作用域、构造参数）→ 实例化时拿到 `Class` 对象通过反射调构造器创建实例。**构造器推断策略**：只有一个构造器就直接用；多个则找带 `@Autowired` 的那个；都没有再回退无参构造。
- **依赖注入**：读到 `@Autowired` 时也不知道具体实现类，靠反射在运行时解析类型并注入。
- **代价与演进**：反射灵活但启动期扫描与反射调用慢，且 GraalVM 原生镜像需要提前知道反射目标 → 催生 Spring 6/Boot 3 的 AOT 与 RuntimeHints（见第 7 章）。

### 1.3 Java 注解原理：不是「反射」一句话

- **本质**：注解（`@interface`，JDK 1.5 引入）是**标签/元数据**，本身不执行任何逻辑、不改变业务代码，只给编译器、字节码工具或运行期框架传信息。
- **三种保留策略（`@Retention`）**：

| 级别 | 存活阶段 | 谁能处理 | 典型例子 |
|---|---|---|---|
| `SOURCE` | 仅源码，编译完丢弃，`.class` 中不存在 | 编译器（注解处理器） | `@Override`、`@SuppressWarnings`——**与反射毫无关系** |
| `CLASS` | 写入 `.class`，JVM 默认不加载到反射可见范围 | 字节码增强工具（编译期/类加载期） | Lombok 生成 getter、ASM 修改字节码 |
| `RUNTIME` | 一直活到运行期 | 框架通过**反射**读取 | Spring `@Autowired`、`@Transactional`、`@Component` |

- **自定义注解**：用 `@interface` 定义，成员属性形似无参抽象方法（类型限基本类型、String、Class、枚举、注解及它们的数组），可设 `default`；通常配合 `@Retention` 与 `@Target`（元注解）限定生命周期与作用目标，再由框架/切面解析生效。
- **面试话术**：「注解只是元数据，是否靠反射取决于 `@Retention`；只有 RUNTIME 级注解才与反射绑定，`@Override` 是 SOURCE 级，由编译器检查。」

---

## 2. Bean 定义、作用域与依赖注入

### 2.1 定义 Bean 的几种方式与 BeanDefinition

| 方式 | 说明 |
|---|---|
| 组件扫描注解 | `@Component` 及语义化派生「四大金刚」：`@Controller`（Web 层）、`@Service`（业务层）、`@Repository`（持久层） |
| `@Bean` | 在配置类方法中返回对象，Bean 名为方法名，类型为返回类型；适合第三方库类 |
| `@Import` | 导入配置类、`ImportSelector`、`ImportBeanDefinitionRegistrar`，常用于框架扩展与自动装配 |
| `BeanDefinition` 编程式 | `GenericBeanDefinition` 或 `BeanDefinitionBuilder` 直接定义 Bean 的类型、作用域、懒加载、注入模型、初始化方法等；注解是声明式，BeanDefinition 是编程式，最终都归一为容器内部的 BeanDefinition |

- **`@Bean` 写不写 `@Configuration` 的区别**：`@Configuration` 是 `@Component` 派生，配合 CGLib 增强配置类，保证 `@Bean` 方法间互相调用时**仍从容器取同一个单例 Bean**；不写 `@Configuration`（如仅 `@Component`）时配置类不被 CGLib 代理，内部直接调用 `@Bean` 方法会 `new` 出新对象，破坏单例。建议总加上。
- **Bean 的依赖查找**：按类型 `getBean(Class)`、按名称 `getBean(String)`，以及按类型 + 注解限定查找；找不到抛 `NoSuchBeanDefinitionException`，找到多个抛 `NoUniqueBeanDefinitionException`。
- **懒加载 `@Lazy`**：默认单例 Bean 在容器启动时实例化，加 `@Lazy` 后改为首次使用时创建，可缩短启动时间，但问题会在运行时才暴露。

### 2.2 作用域与单例 Bean 的线程安全

| 作用域 | 含义 |
|---|---|
| `singleton`（默认） | 每个 Spring 容器（IoC 容器实例）内一个共享实例，不是「JVM 全局唯一」 |
| `prototype` | 每次获取都创建新实例，容器不负责销毁 |
| `request` / `session` | Web 环境下按一次 HTTP 请求 / 一个会话创建一个实例 |

- **单例 Bean 是绝对线程安全的吗？** 不是。Spring 只管 Bean 的生命周期，不管 Bean 内部字段的并发访问。**无状态 Bean**（Service、DAO 一般不持有可变实例字段）天然安全，所以默认单例能扛高并发；一旦单例 Bean 持有可变成员变量（如计数器、缓存 Map、当前用户信息）且被多线程读写，就出现线程安全问题。
- **正确做法**：优先设计成无状态；有状态改用 `prototype`、方法内局部变量、ThreadLocal（注意 finally remove）或线程安全容器/锁。
- **「单例 Bean 真的全局只有一个实例吗」**：不一定——一个 JVM 里可以有多个容器（如父子容器、Spring MVC 子容器与 Root 容器），每个容器各持有一份；同一个容器里还可能因不同 BeanDefinition 注册而存在多个同类型 Bean。

### 2.3 `@Autowired` 与 `@Resource` 的核心区别

| 维度 | `@Autowired` | `@Resource` |
|---|---|---|
| 来源 | Spring 框架自己提供，脱离 Spring 无意义 | Java 标准（JSR-250），语义更通用，Spring 兼容支持 |
| 默认查找顺序 | **先 byType → 再 byName** | **先 byName → 再 byType** |
| 无名称属性时 | 按字段/参数类型找唯一 Bean；多个同类型时用字段名/参数名匹配 Bean 名 | 未写 `name` 时取字段名或 setter 属性名作 Bean 名查找 |
| 多实现冲突解决 | `@Qualifier("beanName")` 指定名称；某实现加 `@Primary` 设首选 | 直接 `@Resource(name = "beanName")` |

- **易错点**：容器里同类型只有一个 Bean 时，字段名随便写都能注入；一旦出现多个同类型 Bean，字段名匹配不上就抛 `NoUniqueBeanDefinitionException`。

---

## 3. Bean 生命周期与循环依赖

### 3.1 Bean 生命周期完整顺序（面试必排）

**四大阶段**：实例化 → 属性填充（依赖注入）→ 初始化 → 销毁。

**初始化阶段精确顺序**：

```
1. 实例化（反射调构造器 / 工厂方法）
2. 属性填充（@Autowired / @Resource 依赖注入）
3. Aware 接口回调：BeanNameAware / BeanFactoryAware / ApplicationContextAware / EnvironmentAware ...
4. BeanPostProcessor.postProcessBeforeInitialization（前置处理）
5. @PostConstruct（JSR-250）
6. InitializingBean.afterPropertiesSet()
7. BeanDefinition 中指定的 init-method
8. BeanPostProcessor.postProcessAfterInitialization（后置处理）── AOP 代理对象在此生成并替换原始 Bean
9. 使用阶段（调用业务方法时实际走代理对象）
10. 销毁：@PreDestroy → DisposableBean.destroy() → destroy-method
```

- **顺序口诀**：「**Aware → Before → PostConstruct → afterPropertiesSet → init-method → After（代理）**」。
- **AOP 与自定义 BPP 谁先生效**：Spring 允许 BeanPostProcessor 实现 `PriorityOrdered` / `Ordered` 排优先级，负责 AOP 的 `AnnotationAwareAspectJAutoProxyCreator` 本身就是一个 BeanPostProcessor，通过控制顺序决定增强叠加次序。
- **Spring Bean 启动时报错排查**：`NoSuchBeanDefinitionException`（未扫描/未定义）→ 检查组件扫描路径与 `@Import`；循环依赖 → 看是否构造器注入；初始化顺序问题（如 Bean A 依赖 Bean B，而 B 的 `@PostConstruct` 里又调用 A 的方法）→ 拆分回调、延迟查找或用事件机制解耦。

### 3.2 循环依赖与三级缓存

- **什么是循环依赖**：Bean A 依赖 B、Bean B 又依赖 A，互相等待对方创建完成而卡死。
- **三级缓存**（都在 `DefaultListableBeanFactory` 中）：

| 缓存 | 存放内容 | 作用 |
|---|---|---|
| 一级 `singletonObjects` | 完全创建好的成品单例 Bean | 正常使用直接取 |
| 二级 `earlySingletonObjects` | 提前暴露的半成品对象（尚未完成属性填充/初始化） | 循环依赖时先给对方一个引用 |
| 三级 `singletonFactories` | `ObjectFactory`（延迟生成对象的工厂，可在需要时生成 AOP 代理） | 关键：兼顾「提前暴露」与「AOP 代理一致性」 |

- **创建 A 的简化链路**：A 实例化后把 `ObjectFactory` 放入三级缓存 → 填充属性发现需要 B → 转去创建 B → B 填充属性需要 A → 按三级 → 二级顺序查找，调用三级缓存的 `ObjectFactory.getObject()` 得到 A 的早期引用（若需要 AOP 则此刻生成代理），放入二级缓存给 B → B 创建完成回到 A → A 完成初始化，最终放入一级缓存（若已生成代理则存代理对象）。
- **为什么必须三级，不能只用二级**：如果只有二级提前暴露**原始对象**，当 A 需要 AOP 代理时，B 手里拿到的仍是原始对象，而容器最终存放的是代理对象，两者不一致，AOP/事务增强对 B 的调用失效。三级缓存存 `ObjectFactory`，**延迟到真正发生循环依赖时才决定返回原始对象还是代理对象**，既解决循环依赖又保证引用一致性。
- **三级缓存的边界（并非万能）**：
  - **构造器注入的循环依赖无法解决**：实例化阶段还没完成，无法提前暴露引用，Spring 直接启动报错；可改setter/字段注入或拆分 Bean。
  - **多例（prototype）Bean 的循环依赖不处理**：prototype 不进单例缓存。
  - 主动关闭循环依赖支持（`allowCircularReferences=false`）报错时，要顺着依赖链定位并拆解。
  - 老项目循环依赖治理：从入口按依赖链逐层拆分为「抽象接口 + 事件解耦 + 延迟注入」，避免一次性大改。

---

## 4. AOP 与动态代理

### 4.1 AOP 概念与核心术语

- **是什么**：AOP（Aspect Oriented Programming，面向切面编程），把日志、权限、事务、性能统计等**横切关注点**从业务代码中抽出来统一管理，避免 100 个接口复制 100 遍鉴权代码；与 OOP 互补而非替代。
- **术语**：
  - **切面（Aspect）**：统一处理的逻辑模块（权限切面、日志切面）。
  - **连接点（JoinPoint）**：程序执行中的特定点（方法调用、异常抛出）。
  - **通知（Advice）**：切面在连接点执行的时机与逻辑，共 5 种：前置、后置、返回、异常、**环绕（`@Around`）**。
  - **切入点（Pointcut）**：一组匹配条件，决定哪些连接点被增强（如所有 Service 中以 save 开头的方法）。
  - **织入（Weaving）**：把切面应用到目标对象并创建代理对象的过程，可在编译期、类加载期或运行期完成。

### 4.2 Spring AOP 如何运行：两种动态代理

| 代理方式 | 触发条件 | 实现机制 | 限制 |
|---|---|---|---|
| **JDK 动态代理** | 目标类实现了接口 | 生成实现相同接口的代理类，反射调用 InvocationHandler | 只能代理接口方法，不能用实现类类型接收 |
| **CGLib 代理** | 目标类未实现接口（或强制配置） | 生成目标类的子类，重写方法并织入增强 | `final` 类/`final` 方法无法重写，增强失效 |

- **执行流程**：容器为Bean生成代理对象 → 外部调用代理方法 → 代理在目标方法前织入增强（如开启事务）→ 调用目标方法 → 根据结果/异常执行后置增强（提交或回滚）。
- **关键边界**：**只有通过代理对象调用方法，AOP 增强才会生效**；直接调用原始对象的方法不触发增强。这正是 `@Transactional` 加在 `private` 方法上 IDE 标红（`methods annotated with @Transactional must be overridable`）以及同类自调用事务失效的根因。
- **`@Around` 的特殊使用**：环绕通知是唯一能**完全控制目标方法是否执行、执行前后逻辑、修改返回值与吞掉/抛出异常**的通知，必须显式调用 `proceed()`，否则目标方法根本不执行，常用于分布式锁、限流、耗时统计。
- **多个 `PointcutAdvisor`**：可定义多个 Advisor Bean，各自绑定不同 Pointcut 与 Advice，对不同方法施加不同代理逻辑；配合 `@EnableAspectJAutoProxy` 与 AspectJ 切点表达式（`@Aspect`/`@Pointcut`/`@Before` 等）使用。

---

## 5. Spring 事务与数据一致性

### 5.1 事务的本质与生效根基

- **Spring 事务是什么**：对数据库事务的封装与增强，本身不是独立事务组件，底层依赖 JDBC 事务或 ORM 框架能力，通过 **AOP 动态代理**在目标方法前后自动开启、提交或回滚，保证一组 DB 操作满足 ACID。
- **生效根基**：`@Transactional` 只是标记；容器为目标 Bean 生成代理对象，外部通过代理调用 **public** 方法时才进入事务增强链。是否生效取决于**调用是否经过代理、方法权限与 final 修饰、异常类型与捕获方式、传播属性、数据库引擎与事务管理器配置**。

### 5.2 事务失效的 8 种典型场景与底层原因

| # | 失效场景 | 底层原因 | 解决办法 |
|---|---|---|---|
| 1 | 方法非 `public`（private/protected/包权限） | 代理只能拦截 public 方法，注解标在 private 方法 IDE 直接标红 | 改 public，或把事务边界放到调用它的 public 方法上 |
| 2 | 方法被 `final` 修饰 | CGLib 通过生成子类重写方法，final 无法重写 | 去掉 final |
| 3 | **同类内部自调用**（`this.methodB()`） | 走的是原始对象而非代理对象，AOP 完全拦截不到 | 拆到另一个 Spring Bean；或注入自身代理对象 / `AopContext.currentProxy()` |
| 4 | 异常被 `try-catch` 吃掉 | 代理捕获不到异常，认为正常返回→提交 | 向外抛出异常，或手动设回滚状态 |
| 5 | 抛出受检异常（Checked Exception） | 默认只对 `RuntimeException` 和 `Error` 回滚 | 配 `@Transactional(rollbackFor = Exception.class)` |
| 6 | 数据库引擎不支持事务 | 如 MySQL MyISAM | 换 InnoDB |
| 7 | 传播属性配错 / 未开启注解驱动 | 如 `SUPPORTS` 在无事务环境下不开启事务；缺 `@EnableTransactionManagement` | 对齐传播行为，开启事务注解驱动 |
| 8 | 多线程调用 / 手动获取 Connection 混用 | 事务绑定在线程上，子线程不纳入主线程事务；手动提交与声明式事务冲突 | 避免跨线程共享事务边界；统一用编程式事务模板管理 |

- **底层追问**：「为什么非 public 不行」「同类调用为什么绕开代理」「抛了异常为什么不回滚」——答案都归到**一句话：Spring 事务是 AOP 代理，不是编译器魔法，任何绕过代理或让代理看不到异常的路径都会静默失效**。

### 5.3 回滚规则与传播机制

- **默认回滚规则**：仅 `RuntimeException` 与 `Error`；`rollbackFor` 可指定受检异常也回滚，`noRollbackFor` 可排除特定异常。未抛异常正常提交（注：`@Transactional` 并非「只有抛异常才回滚」，配 `rollbackFor` 或手动 `setRollbackOnly` 时也可回滚）。
- **传播机制（语料案例：下单送积分，钱扣了、库存没还、日志全空）**：
  - `CreateOrder` 开启主事务，调用 `DeductStock`、`DeductBalance`、`SaveOrderLog` 三个子方法。
  - **坑一 · 自调用使 `REQUIRES_NEW` 失效**：`this.deductStock()` 绕开代理，标注的 `Propagation.REQUIRES_NEW` 从未生效，库存并未独立事务回滚。
  - **坑二 · 传播机制选反**：操作日志本应独立记录（`REQUIRES_NEW`）却配成 `REQUIRED`，主事务回滚把日志一起回滚，导致「日志全空」；反之扣库存/扣余额必须与主事务同生共死。
  - 结论：先确保调用经过代理，再按业务选传播级别；日志、审计等需要「主事务失败仍留痕」的操作走 `REQUIRES_NEW`。
- **编程式事务兜底**：核心资金链路（订单支付、库存扣减、账户余额）采用**声明式 + 编程式（`TransactionTemplate`）双兜底**，精准控制事务边界，避免注解式静默失效；弱一致场景（统计、日志）可用柔性事务最终一致，不强套大事务拖慢性能。

---

## 6. Spring Boot 与自动装配

### 6.1 Spring Boot 与 Spring 的关系

- **定位**：**Spring 是底层能力框架**（IOC、AOP、事务、MVC，解决「怎么写代码、怎么管对象与解耦」）；**Spring Boot 是建立在 Spring 之上的工程化脚手架**，不是升级版也不是替代品，解决「怎么快速把 Spring 项目跑起来、少写配置、打包直接部署」。
- **类比**：Spring 像自己攒电脑（主板 CPU 全给你，怎么插线自己拍板）；Spring Boot 像品牌整机（开箱插电即用，不满意再换配件），机器里装的仍是 Spring 那套核心。
- **核心哲学**：**约定优于配置** + **起步依赖（Starter）** + **内嵌服务器**。引入 `spring-boot-starter-web` 即自动带上 Tomcat 与 Spring MVC 依赖、自动配置好 Web 所需一切，写一个 `@RestController` 和 main 方法就能跑，无需 `web.xml` 与一堆 XML，直接打成可执行 jar。
- **为什么是微服务时代默认**：Spring Cloud 全家桶基于 Spring Boot 构建，开箱即用、配置统一管理、快速启动部署，成为 Java 微服务的事实起点。

### 6.2 自动装配（Auto Configuration）原理

严格说「自动装配」常指 `@Autowired` 依赖注入，Spring Boot 的机制官方叫 **Auto Configuration（自动配置）**。

```
@SpringBootApplication
  = @SpringBootConfiguration
  + @ComponentScan（默认扫描启动类所在包及子包）
  + @EnableAutoConfiguration
        └─ @Import(AutoConfigurationImportSelector.class)
              ├─ Spring Boot 2.x：读取 META-INF/spring.factories
              └─ Spring Boot 3.x：读取 META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
                    └─ 加载候选自动配置类（@AutoConfiguration）
                          └─ @ConditionalOnBean / @ConditionalOnClass / @ConditionalOnMissingBean 等条件装配
```

- **自动配置到底有什么用**：按 ClassPath 上有哪些库「读心式」帮你配好 Bean。例如发现 HikariCP 就配 DataSource，引入 Web Starter 就配内嵌 Tomcat 与 Spring MVC；且都是**条件装配**——用户自定义了同名 Bean 时自动配置退让，不覆盖业务配置。
- **排除某个自动配置**：`@SpringBootApplication(exclude = XxxAutoConfiguration.class)`、配置 `spring.autoconfigure.exclude`，或用 `@ConditionalOnMissingBean` 自己定义 Bean 顶替。
- **加载顺序控制**：`@AutoConfigureBefore` / `@AutoConfigureAfter` / `@AutoConfigureOrder`；自定义 Starter 的自动配置类**不必放在主启动类子包下**，因为是通过 imports 文件加载而非组件扫描。
- **排查自动配置不生效**：开启 `--debug` 看条件评估 report，检查 imports 文件是否声明、条件注解（缺 Class/缺 Bean/属性未配）是否满足、是否被 exclude。
- **自定义 Starter 三步**：建独立模块 → 编写自动配置类与条件注解 → 在 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 中登记全限定名。

### 6.3 启动流程、配置加载与事件广播机制

- **启动流程七步（从 main 到内嵌 Tomcat）**：`SpringApplication.run()` → ① 推断应用类型（Servlet/Reactive）→ ② 加载 `ApplicationContextInitializer` 与 `ApplicationListener` → ③ 准备环境（读取配置文件、Profile、命令行参数）→ ④ 创建 ApplicationContext → ⑤ 刷新前处理（广播 `ApplicationStartingEvent`/`ApplicationEnvironmentPreparedEvent`）→ ⑥ `refresh()` 刷新容器（Bean 扫描实例化、自动配置、内嵌 Web 服务器启动）→ ⑦ 广播 `ApplicationReadyEvent`，执行 `ApplicationRunner`/`CommandLineRunner`。
- **配置文件加载顺序**：命令行参数 > Java 系统属性 > 环境变量 > 当前目录/外部 config 目录的 `application.yml/properties` > classpath 内 `application.yml/properties` > Profile 专属配置（`application-{profile}.yml`）；高优先级覆盖低优先级。
- **事件广播：顶级解耦内力**：Nacos 能在「连 Bean 都还没创建」时把远程配置精准塞进项目、MyBatis 能在 XML 里写错 SQL 语句启动时立刻报错，二者都没有改 Spring Boot 一行核心源码——靠的是**Spring Boot 的事件广播机制**（监听器监听启动各阶段事件），外挂自己的初始化逻辑。这是「Spring 扩展点」的底层思维：扩展点是 **Bean 生命周期的插槽**。

### 6.4 Spring 扩展点连环（阿里一面 6 问）

| 中间件能力 | 依赖的扩展点 |
|---|---|
| Nacos 启动自动注册/加载配置 | `ApplicationListener`（监听启动阶段事件） |
| `@LoadBalanced` 让 RestTemplate 负载均衡 | `SmartInitializingSingleton`（所有单例 Bean 初始化完成后回调） |
| Feign 接口没有实现类也能注入 | `ImportBeanDefinitionRegistrar` + `FactoryBean`（动态注册代理 BeanDefinition） |
| Sentinel 规则动态加载 | 同样是 `ImportBeanDefinitionRegistrar` / `FactoryBean`，但用法不同 |
| Seata 全局事务织入 | `AbstractAutoProxyCreator` + `MethodInterceptor`（自动生成代理并拦截） |

### 6.5 启动 90 秒优化与 Web 常见坑

- **启动耗时定位与优化（先定位再决策）**：引入 Actuator 并暴露 `startup` 端点（Spring Boot 2.4+），看各阶段实测耗时（语料示例：Bean 初始化 52 秒、数据源连接 18 秒、ApplicationRunner 6 秒）→ 头号嫌疑人通常是 Bean 初始化。
  1. **排除无关包**：启动类 `@ComponentScan(excludeFilters = ...)` 排除用不到的 SDK 自动配置包（示例：Bean 数从 1200 降到 800，启动从 78 秒降到 55 秒）；
  2. **懒加载**：`spring.main.lazy-initialization=true`，从「开门把 100 道菜全做好」改为「点菜再做」；
  3. 再视情况排查数据源连接、慢初始化逻辑与依赖扫描。
- **接口参数接收踩坑（uid vs userId）**：JSON 传 `uid` 报错、传 `userID` 正常，根因是 Jackson 按 JavaBean 命名规范找 setter：`private String uid` 的 setter 生成为 `setUID()`（大小写缩写规则），与 JSON key `uid` 匹配不上；`userId` 的 setter 是 `setUserId()` 则一一对应。用 `@JsonProperty("uid")` 显式指定可解决。
- **过滤器与拦截器的本质区别**（三处语料一致结论）：

| 维度 | 过滤器 Filter | 拦截器 Interceptor |
|---|---|---|
| 归属 | Servlet 规范 / Web 容器（Tomcat）调用，与 Spring 无关 | Spring 框架提供，由 `DispatcherServlet` 调度，依赖 IOC 容器 |
| 请求时机 | 请求到达 `DispatcherServlet` **之前**，最外层 | 确定目标 Controller/Handler **之后**，中间层 |
| 能拿到的信息 | 原始 HTTP 请求/响应（URL、Header、参数、状态码） | Handler 方法、方法参数、注解、返回值 |
| 作用范围 | 按路径匹配，包括静态资源 | 可精细排除路径、针对具体 Handler |
| 典型用途 | 统一字符编码、请求头改写、跨域、访问日志 | 登录鉴权、权限校验、方法级日志与耗时统计 |

请求链路：`请求 → Filter（前） → DispatcherServlet → Interceptor（preHandle） → Controller → Interceptor（postHandle/afterCompletion） → Filter（后） → 响应`。

- **大文件上传：分片、断点续传、秒传**：大文件一次性 HTTP 上传易超时、网络抖动要重头再来、占满服务器内存带宽。做法是**分片**（如每片 5MB，带文件唯一标识、分片序号、总分片数，逐片传临时目录，全部到齐后合并）→ **断点续传**（服务端记录已收到分片，重连时前端先查询已传列表，只补缺失分片）→ **秒传**（服务端已有相同文件标识则直接返回成功，无需重复传）。
- **流式输出 `SseEmitter` 与 Tomcat 线程**：Servlet 栈的 Spring MVC 用 `SseEmitter`（浏览器 EventSource 原生支持断线重连），但大模型生成 60 秒就**占用 Tomcat 一个工作线程 60 秒**，200/2000 用户同时提问会耗尽线程；WebFlux 响应式栈改用 `Flux` + `ServerSentEvent` 由框架处理背压；需要双向通信（语音对话）才用 WebSocket。必须配套超时、断线处理与异步线程池治理，不能只抄一段 demo。
- **热部署三种方式**：① IDEA + Spring Boot **DevTools**（监听 classpath 变化，用独立类加载器重载，需 Build Project 触发，适合改 Controller/Service/配置）；② **JRebel** 商业工具（JVM 层字节码增强替换类定义，覆盖方法签名/Bean 结构变更，更快但要付费且受 JDK 版本约束）；③ IDEA 自带 Update Classes and Resources（轻量）。热部署是开发工具链，不是生产方案。
- **Spring Boot 混淆**：Java 字节码可读性强，可对 Spring Boot 应用做代码混淆以保护核心逻辑，属工程安全实践（语料提及，不展开具体工具配置）。

---

## 7. Spring 6 / Boot 3 / Boot 4 与 GraalVM / AOT

### 7.1 Spring 6 与 Spring Boot 3

- **Spring 6**：基线升级到 **JDK 17**，三大特性 IOC、AOP、**AOT（Ahead-Of-Time，提前编译）**。
- **Spring Boot 3**：基于 Spring 6，要求 JDK 17；自动配置注册文件从 `spring.factories` 换成 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`；GraalVM 原生镜像支持更成熟；提供 `@Reflective` 等注解。

### 7.2 编译期扫描优化与 GraalVM

- **启动慢在哪**：JVM 启动之外，Spring Boot 启动时要运行时扫描组件、反射解析、条件装配判断，复杂项目启动几分钟。
- **Spring Boot 3 编译期扫描优化**：构建插件（如 `spring-boot-maven-plugin` 的 `process-aot` 阶段）会调用 `ApplicationAotProcessor`，**把原本运行时做的 Bean 扫描、条件判断等工作提前到编译期**，生成对应的类与元数据，启动时不再重复扫描，从而加速启动，也为 GraalVM 原生镜像铺路。
- **GraalVM 是什么**：可以当更强的 JVM 使用（下载解压、配 JAVA_HOME/PATH，Boot 3 需匹配 JDK 17），更重要的能力是 **AOT 编译为原生可执行文件**，启动快、内存占用低，适合 Docker 容器与 Serverless；Spring Boot 4 更进一步把运行时反射与条件判断由 AOT 提前编译机制颠覆，解决 Java 在 AI 时代「笨重、启动慢」的痛点。
- **GraalVM 存在的问题**：原生镜像构建时「闭世界假设」要求提前知道所有反射、动态代理、资源与序列化目标；运行期动态反射的类若未登记，原生镜像运行时会报找不到构造器/方法。
- **解决手段**：
  1. **`@Reflective`**：在类上声明需要反射访问的目标；
  2. **实现 `RuntimeHintsRegistrar`**：在 `registerHints(RuntimeHints hints, ClassLoader classLoader)` 中用 `hints.reflection().registerConstructor(...)` 显式注册要保留的构造方法等元数据，并通过 `@ImportRuntimeHints` 导入该类，让 GraalVM 把对应机器指令打进可执行文件。语料示例中注册 `UserService` 无参构造后原生可执行文件不再报错。

---

## 8. Spring Cloud 与 Gateway

### 8.1 Spring Cloud 是什么与组件链路

- **是什么**：基于 Spring Boot 的**微服务治理全家桶**，不是单一框架，是一系列工具集合，解决微服务落地时的经典难题：服务注册与发现、远程调用、负载均衡、熔断降级、配置管理、网关路由。
- **组件链路**（不要死记名字，按「服务怎么找到彼此 → 怎么调 → 怎么保护 → 怎么统一入口」串）：
  1. **注册中心（Eureka / Nacos）**：服务启动上报地址与状态，调用方订阅服务列表，实例扩缩容/宕机自动同步，避免手写 IP；
  2. **远程调用 + 负载均衡（OpenFeign / Ribbon / LoadBalancer）**：面向接口声明式调用，从实例列表按策略选一台；
  3. **熔断降级限流（Sentinel / Resilience4j / Hystrix）**：下游慢或挂时快速失败、隔离、降级，防雪崩；
  4. **配置中心（Nacos Config / Spring Cloud Config）**：集中管理多环境配置并动态刷新；
  5. **网关（Spring Cloud Gateway）**：统一入口、路由转发、鉴权、限流、日志。
- **Spring Cloud 与 Dubbo 的区别**：Spring Cloud 是一整套微服务治理生态，默认基于 HTTP/REST，组件丰富、跨语言友好；Dubbo 是高性能 Java **RPC** 框架，自定义二进制协议性能更高，自带服务注册发现、负载均衡与流量管控，服务治理更聚焦于 RPC 调用本身。

### 8.2 Gateway 过滤器与自定义

- **是什么**：在请求路由过程中对请求/响应进行处理与修改的组件，可做参数校验、修改请求头、权限认证、日志输出、流量监控、协议转换、修改响应内容等。
- **分类**：按时机分 **Pre（请求转发到微服务之前）** 与 **Post（微服务返回后）**；按作用范围分 **全局（GlobalFilter）** 与 **局部（GatewayFilter，针对特定路由）**。内置过滤器有 30 多种，大多开箱即用。
- **自定义两件事**（鉴权示例：首次登录发放 token，后续请求校验 token 加解密是否有效）：
  1. 自定义全局过滤器实现 `GlobalFilter` + `Ordered`，重写 `filter(exchange, chain)`，完成 token 校验逻辑后调用 `chain.filter(exchange)` 放行下游；`Ordered` 控制执行顺序；
  2. 需要按路由生效时，定义过滤器工厂类继承 `AbstractGatewayFilterFactory`，在配置中按路由声明。

### 8.3 两个应用各带一份 Spring 为什么不冲突

Servlet 容器（如 Tomcat）中部署多个 Web 应用，一个用 Spring 5、一个用 Spring 6，若严格按双亲委派由父加载器先加载，两边只能用同一版本，另一个起不来。解决办法正是各应用用独立的 `WebAppClassLoader` **先自己加载** WEB-INF 下的类（打破双亲委派）实现类隔离，而 Servlet API 等公共类仍由上层共享（详见 09 笔记第 2 章）。

---

## 9. 生态框架：Tomcat / MyBatis / Dubbo / Netty

### 9.1 Tomcat：Java Web 的 Servlet 容器

- **是什么**：Apache 开源的 **Java Servlet 容器 / Web 应用服务器**，实现 Servlet 与 JSP 规范。Java 业务程序不能直接和网络通信，需要 Tomcat 这个「门口店员」接收 HTTP 请求、找到对应 Servlet 执行、把结果包装成 HTTP 响应返回。
- **为什么离不开它**：没有 Tomcat 就得自己实现网络监听、HTTP 协议解析、线程管理、会话管理。
- **工作流程**：监听端口（默认 8080）→ 解析请求头与路径 → 找到对应 Servlet/JSP（JSP 会被自动转换为 Servlet 再执行，因为 JVM 只认 Servlet）→ 执行业务逻辑 → 包装 HTTP 响应返回浏览器。
- **与 JDK 线程池区别**：Tomcat 拥有自己的线程池实现（与 JDK `ThreadPoolExecutor` 在任务队列与扩容策略上有差异，语料提到「Tomcat 线程池与 JDK 线程池区别」为高频考点），核心是处理 HTTP 连接接入与请求执行，参数需按连接数与 RT 单独调优。

### 9.2 MyBatis 与 MyBatis-Plus

- **是什么**：Java 主流**半自动 ORM 持久层框架**，前身 iBatis；封装 JDBC 加载驱动、建立连接、创建 Statement、遍历结果集、关闭资源等重复步骤，开发者只需写 SQL 和映射规则，框架自动把结果映射为 Java 对象/集合。
- **半自动 vs 全自动（Hibernate）**：全自动 ORM 从 Java 对象自动生成 SQL，简单 CRUD 省事，但复杂关联、统计报表、历史表结构不规范时生成的 SQL 难优化、易被框架绑架；MyBatis 把 SQL 写在 XML 或注解里由开发者精确控制，SQL 可评审、可优化、可测试，适合 SQL 能力强、性能敏感的系统；缺点是简单 CRUD 也需写大量重复 SQL 与映射。
- **核心组件**：`SqlSessionFactory`（启动时读配置构建）→ `SqlSession`（运行时打开）→ `Mapper` 接口（通过 `getMapper` 获取代理执行 SQL）→ Executor / StatementHandler 等完成参数绑定与结果映射。
- **MyBatis-Plus**：MyBatis 的**增强工具而非替代品**，核心是「减少但不替代」——内置通用 CRUD、条件构造器、分页插件等，减少重复 SQL，同时保留自定义 SQL 的能力。
- **动态数据源切换（读写分离 / 多租户）**：MyBatis 执行 SQL 前通过 `SqlSession` 从 `DataSource` 拿 Connection；要动态切换，就用 Spring 提供的 **`AbstractRoutingDataSource`** 作路由中介，内部管理多个真实数据源，`determineCurrentLookupKey()` 从 **`ThreadLocal`** 中取当前数据源标识，再配合 **AOP 切面**在方法执行前根据注解/业务规则设置 key、执行后清理。失效常见原因：ThreadLocal 未清理导致串库、事务已开启后连接已绑定无法切换、异步线程丢失上下文。

### 9.3 Dubbo：RPC 与服务治理

- **是什么**：高性能 Java **RPC 框架 / 服务治理框架**，让「服务 A 像调用本地方法一样调用另一台机器上的服务 B」，屏蔽网络传输、序列化、连接管理细节。
- **五大角色**：服务提供者（Provider）、服务消费者（Consumer）、注册中心（Registry）、监控中心（Monitor）、配置中心（Config）。
  - 提供者启动注册到注册中心；消费者启动订阅服务列表；调用时按负载均衡策略选一台提供者；注册中心感知实例上下线，消费者自动避开故障节点，比手写 IP 更易维护。
- **一次调用链路**：消费者持有接口代理 → 方法名/参数类型/参数值打包 → 序列化为字节流 → 网络传输 → 提供者反序列化 → 反射调用实现 → 结果序列化返回。自定义二进制协议相比 HTTP 开销更低。
- **为什么「配了超时还是超时失败」**：Dubbo 超时配置有**层级优先级**：**方法级 > 接口级 > 服务端 > 客户端 > 全局级**。只调大客户端或全局超时，若方法级/接口级仍有更短配置就不生效；还要排查重试次数放大下游压力、序列化耗时、连接池与线程池排队、网络抖动与服务实际 RT 分布，不能一句「超时时间设太短」或「调大就行」。

### 9.4 Netty：异步事件驱动网络框架

- **是什么与定位**：基于 Java NIO 的**异步、事件驱动**网络应用框架，面向协议服务器/客户端开发，只处理数据传输层，让业务挂到处理流程里。原生阻塞 IO 一连接一线程扛不住高并发；原生 NIO 要自己维护 Selector、Channel、Buffer、半包粘包、断线重连、编解码与事件分发，门槛极高，Netty 把这些复杂度集中封装。
- **核心三层**：
  1. **线程模型（主从 Reactor 多线程）**：Boss Group 只负责接受新连接，注册给 Worker Group；每个 Worker 对应一个 `EventLoop`，内部绑定一个线程与 Selector，轮询多个 Channel 的读写事件，实现「少量线程服务大量连接」。餐厅类比：门口一个领位员（Boss）带客入座，有限服务员团队（Worker）轮流巡视哪些桌需要服务。
  2. **处理管道（Pipeline）**：`Channel` 是连接抽象，每个 Channel 绑定一条 `ChannelPipeline`，串联多个 `ChannelHandler`（编解码器、业务处理器）形成责任链。
  3. **异步机制**：所有 IO 操作返回 `ChannelFuture`，通过回调/监听器处理结果，不阻塞 EventLoop 线程。
- **ByteBuf 相比 JDK ByteBuffer 的优势**：JDK `ByteBuffer` 只有单一 position 指针，读写切换必须显式调用 `flip()`，忘调就出 bug；Netty `ByteBuf` **读写指针分离**（`readerIndex` / `writerIndex`），无需显式翻转，读写切换更直观，性能更高、操作更灵活，支持容量自动扩容、零拷贝与池化。
- **内存池机制**：依赖 `PooledByteBufAllocator`，预先申请大块内存再切分为小块分配，线程从池中借还，避免每次分配/释放 ByteBuf 与频繁 GC，降低内存分配回收开销。
- **心跳与闲置连接处理**：长连接长期无数据收发需检测存活、清理死连接。三步：① 添加 `IdleStateHandler`，内部定时任务检测读空闲/写空闲/读写空闲并触发事件；② 自定义 Handler 重写 `userEventTriggered()` 处理空闲事件（发送心跳包或关闭连接）；③ 业务层根据心跳应答维护连接状态。
- **粘包与拆包**：TCP 是字节流，无消息边界。粘包 = 发送方两条消息被接收方当成一条解；拆包 = 一条消息被拆成多次接收。解决办法：
  - 固定长度解码器 `FixedLengthFrameDecoder`；
  - 行解码器 `LineBasedFrameDecoder`；
  - 分隔符解码器 `DelimiterBasedFrameDecoder`；
  - 自定义长度字段解码器 `LengthFieldBasedFrameDecoder`（自定义协议要**校验长度字段并设上限**，防止恶意长度直接分配内存引发 OOM；半包与粘包叠加要处理好缓冲区累积）。
- **无锁串行化**：同一个 Channel 的所有 IO 事件始终由**同一个 EventLoop 单线程串行处理**，因此 Channel 内的 Handler 无需加锁，避免锁竞争；耗时业务必须投递到业务线程池，不能阻塞 EventLoop。
- **用到的设计模式**：Reactor（事件驱动）、责任链（Pipeline/Handler）、工厂（Channel/ByteBuf 创建）、装饰器、单例、观察者（Future 回调）、适配器等。
- **线上网络故障排查三层认知**：不要以为「加个自带解码器收发消息」就是会用 Netty；要能对比各解码器在协议适配、解析效率、异常容错与大报文场景的优劣，核查长度字段校验与上限保护、半包粘包叠加正确性，以及高并发短连接端口耗尽、断线重连、数据错乱的全链路治理。

---

## 10. Spring AI 与 AI 时代 Java 开发

### 10.1 Spring AI 创建项目与智能对话

- **Spring AI**：为 Java/Spring 生态提供大模型接入的统一抽象，屏蔽不同模型厂商接口差异；可创建 Spring Boot 应用引入对应模型 Starter 实现对话、嵌入、图片、语音等能力。
- **接入三步（语料案例）**：① 引入对应模型依赖（如 DeepSeek、OpenAI 兼容接口或阿里云百炼）；② 在配置文件中指定模型名称与 `API Key`（用环境变量管理）；③ 注入 **`ChatClient`** 发起对话。
- **模型抽象关系**：
  - `ChatModel`：输入一系列消息（提示词对象），与大模型交互，返回 `ChatResponse`（Spring AI 根据请求转换并解析出文本）；
  - `ImageModel`：文本 → 图片；`AudioModel`：文本 → 语音；
  - **`ChatClient` 是对 `ChatModel` 的封装**，提供更易用的链式对话 API。

### 10.2 Spring AI Alibaba 实战体系

- **是什么**：阿里官方**基于 Spring AI 构建**、与阿里云**百炼模型平台**深度集成的框架，可接入通义千问、DeepSeek、Kimi 等模型，适合国内 Java 开发者构建 AI 应用。
- **覆盖核心场景**：大模型集成、**RAG（检索增强生成）**、**Function Calling / Tool Calling**、**MCP 协议**、智能体（Agent），并以「智能客服」作为完整项目实战。
- **课程/学习路径三阶段**：基础入门（接入模型、搭建聊天机器人）→ 进阶实战（ChatClient 定制、RAG、工具调用、MCP）→ 智能客服项目实战；前置基础为 Spring Boot、Maven、MySQL、Redis。

---

## 高频面试问答速查

| 问题 | 答题要点（关键词） |
|---|---|
| 什么是 Spring？IOC 与 DI 关系？ | 轻量级企业级框架/IOC 容器；IOC 是控制反转思想，DI 是其核心实现方式；餐厅点餐比喻 |
| Spring 为什么用反射？ | 编译期不认识业务类；运行时扫描、反射调构造器实例化、处理 @Autowired 注入 |
| 注解原理是反射吗？ | 注解是元数据；只有 RUNTIME 级靠反射读取，SOURCE 级（@Override）由编译器处理 |
| 定义 Bean 有哪些方式？ | @Component 四大金刚、@Bean、@Import、BeanDefinition 编程式；@Bean 配 @Configuration 防单例破坏 |
| 单例 Bean 线程安全吗？为什么能扛高并发？ | 容器不保证线程安全；无状态 Bean 天然安全，有状态需 prototype/局部变量/ThreadLocal |
| @Autowired 与 @Resource 区别？ | Spring vs JSR-250；byType→byName vs byName→byType；@Qualifier/@Primary vs name |
| Bean 生命周期与初始化顺序？ | 实例化→属性填充→Aware→BPP before→@PostConstruct→afterPropertiesSet→init-method→BPP after（代理）→销毁 |
| 循环依赖为什么用三级缓存？ | 二级缓存只能暴露原始对象，AOP 代理引用不一致；三级 ObjectFactory 延迟生成代理；构造器注入与多例不支持 |
| AOP 两种代理与生效边界？ | JDK 接口代理 / CGLib 子类代理（final 不可重写）；只有经代理对象调用才生效 |
| @Transactional 为什么失效？ | 本质是 AOP 代理；非 public、final、同类自调用、异常被吞、受检异常、引擎不支持、传播错配、多线程 |
| 事务只有抛异常才回滚吗？ | 默认 RuntimeException/Error 回滚；配 rollbackFor 或 setRollbackOnly 也可回滚 |
| 传播机制踩坑？ | 自调用让 REQUIRES_NEW 失效；日志需独立 REQUIRES_NEW 否则主事务回滚致日志全空 |
| Spring Boot 与 Spring 区别？ | 框架 vs 脚手架；约定优于配置、起步依赖、内嵌服务器；不替代 Spring |
| 自动装配原理？ | @SpringBootApplication → @EnableAutoConfiguration → AutoConfigurationImportSelector 读 imports（Boot2 是 spring.factories）→ 条件装配 |
| Spring Boot 启动 90 秒怎么优化？ | Actuator startup 端点定位 → 排除无关包 → 懒加载 → 数据源/初始化逻辑优化 |
| 过滤器与拦截器区别？ | Servlet 容器 vs Spring 框架；DispatcherServlet 之前 vs 之后；HTTP 层 vs 方法层 |
| DevTools / JRebel / IDEA 热部署怎么选？ | DevTools 独立类加载器重载；JRebel 字节码增强覆盖更多变更且付费 |
| Spring 6 / Boot 3 / AOT / GraalVM？ | JDK17 基线；AOT 把扫描与条件判断提前到编译期；RuntimeHintsRegistrar/@Reflective 注册反射目标 |
| RuntimeHintsRegistrar 解决什么？ | 原生镜像闭世界假设下保留反射/资源元数据，避免运行期找不到构造方法 |
| Spring Cloud 与 Dubbo 区别？ | 微服务治理全家桶（HTTP/REST）vs 高性能 Java RPC 与服务治理 |
| Gateway 过滤器分类与自定义？ | Pre/Post、全局/局部；实现 GlobalFilter+Ordered，或继承 AbstractGatewayFilterFactory |
| MyBatis 为什么是半自动 ORM？ | 手写 SQL 精确控制 + 自动映射结果；比 JDBC 省模板代码，比全自动 ORM 更可控 |
| MyBatis 动态数据源切换？ | AbstractRoutingDataSource + ThreadLocal 存 lookup key + AOP 切面设置与清理 |
| Dubbo 配了超时为何还超时？ | 优先级 方法>接口>服务端>客户端>全局；重试、序列化、排队、下游 RT 都要查 |
| Netty 线程模型？ | 主从 Reactor 多线程：Boss 接连接、Worker EventLoop 绑定 Selector 串行处理 Channel 事件 |
| ByteBuf 比 ByteBuffer 优势？ | 读写指针分离免 flip；池化、扩容、性能更高 |
| Netty 粘包拆包怎么处理？ | 固定长度/行/分隔符/自定义长度字段解码器；长度字段要校验设上限防 OOM |
| Netty 心跳与无锁串行化？ | IdleStateHandler + userEventTriggered；单 Channel 由单 EventLoop 串行处理故无锁 |
| SseEmitter 流式输出为什么有坑？ | 占用 Tomcat 工作线程直到生成结束；WebFlux 用 Flux+SSE 背压，配超时断线 |
| Spring AI / Spring AI Alibaba？ | ChatClient 封装 ChatModel；百炼平台接入通义/DeepSeek；RAG、Function Calling、MCP |

---

## 易错点与避坑清单

1. **`@Override` 不是靠反射**：它是 `SOURCE` 级注解，编译完就没了。
2. **`final` 方法加 `@Transactional` 不生效**：CGLib 子类无法重写。
3. **同类自调用绕过代理**：不只事务失效，`@Async`、缓存等所有基于 AOP 的增强都会失效。
4. **单例 Bean 不等于线程安全**：Spring 管生命周期，不管你 Bean 里的可变字段。
5. **「单例」是每容器一个**，不是 JVM 全局唯一，父子容器可能各有一份。
6. **三级缓存只为单例 setter/字段注入循环依赖服务**：构造器注入与 prototype 循环依赖无解。
7. **`@Bean` 方法不写 `@Configuration`**：方法间调用不会走代理，可能破坏单例。
8. **`@Autowired` 与 `@Resource` 查找顺序相反**：多实现冲突时尤其要分清。
9. **默认只回滚 `RuntimeException` 和 `Error`**：受检异常要 `rollbackFor`，异常被 catch 则完全不回滚。
10. **`REQUIRES_NEW` 写在自调用方法上等于没写**：先保证经过代理，再谈传播机制。
11. **Spring Boot 3 自动配置不再读 `spring.factories`**，而是 `META-INF/spring/...AutoConfiguration.imports`。
12. **自定义 Starter 不必放在主启动类子包下**：靠 imports 文件加载而非组件扫描。
13. **Filter 在 DispatcherServlet 之前、Interceptor 之后**：编码/Header 用 Filter，方法鉴权/参数日志用 Interceptor。
14. **GraalVM 原生镜像反射未登记会运行期报错**：需用 `@Reflective` 或 `RuntimeHintsRegistrar`。
15. **`SseEmitter` 占 Tomcat 线程**：高并发流式输出要评估线程与连接容量，考虑 WebFlux。
16. **Netty 自定义长度解码器不校验长度**：恶意大 length 直接分配内存可致 OOM；耗时业务绝不能阻塞 EventLoop。
17. **Dubbo 超时调全局无效**：方法级/接口级优先级更高；重试还会放大下游压力。
18. **MyBatis 动态数据源在事务开启后切不动**，ThreadLocal 不清理会串库。

---

## 速记卡片

- **Spring 一句话**：IOC 管对象、AOP 管横切、事务靠代理。
- **Bean 四阶段**：实例化 → 属性填充 → 初始化 → 销毁；初始化顺序「Aware → Before → PostConstruct → afterPropertiesSet → init-method → After（代理）」。
- **三级缓存**：一级成品、二级半成品、三级 ObjectFactory 延迟造代理；构造器注入无解。
- **事务失效八字**：「非公、final、自调用、吞异常」+ 受检异常、引擎、传播、多线程。
- **Boot 自动装配**：`@SpringBootApplication` → `@EnableAutoConfiguration` → imports 文件 → 条件装配。
- **Filter vs Interceptor**：「容器在前看 HTTP，Spring 在后看方法」。
- **Spring 6 / Boot 3**：JDK 17 + AOT；GraalVM 用 RuntimeHints 补反射元数据。
- **MyBatis**：半自动 ORM，SQL 归你、映射归它；动态数据源 = AbstractRoutingDataSource + ThreadLocal + AOP。
- **Dubbo 超时优先级**：方法 > 接口 > 服务端 > 客户端 > 全局。
- **Netty 四句**：主从 Reactor 分工、ByteBuf 双指针、Pipeline 责任链、单 EventLoop 无锁串行。
- **粘包拆包四解码器**：固定长度、按行、分隔符、长度字段（务必校验上限）。
- **Spring AI**：ChatClient 封装 ChatModel；Spring AI Alibaba 接百炼，覆盖 RAG / Function Calling / MCP。
