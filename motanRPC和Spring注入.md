## 首先得有个接口：
![interface DisTest](https://raw.githubusercontent.com/lbjfish/learn/master/lee20170816/images/DisTEst.PNG)
## 还有这个接口的实现类：
![class CisTest](https://raw.githubusercontent.com/lbjfish/learn/master/lee20170816/images/CisTest.PNG)
## 然后motan-server.xml写的内容：（这里一般是service实现类所在的那个module里，本文是dao实现类）
![serverXML](https://raw.githubusercontent.com/lbjfish/learn/master/lee20170816/images/motan_rpc_server.PNG)
**里面ref="cisTest" 这个对应 CisTest那个类，因为用注解了，所以这里是首字母小写cisTest。**
**当然还有一种方式：**
`<bean id="cisTest" class="cn.getgrid.common.datacenter.impl.resources.CisTest" />`
**这样也能做到一样的效果，这就是Spring注解的作用。**
## 然后motan-client.xml写的内容：（这里一般是service-api接口所在的那个mosule里，本文是dao接口）
![clientXML](https://raw.githubusercontent.com/lbjfish/learn/master/lee20170816/images/motan_rpc_client.PNG)
## 最后是测试类：
![testClass](https://raw.githubusercontent.com/lbjfish/learn/master/lee20170816/images/InkedzhujieTest.jpg)

* **这里用了`@Autowired`和@`Qualifier("def")`组合，因为图中`<motan:referer id="def"` 是def，所以`@Qualifier("def")`引入def，**
* **当然这里用`@Resource`最好，为什么最好，看图：（因为`@autowired`只能按类型匹配，不能按名称匹配，加入`@Qualifier`才能按名称匹配。而`@Resource`默认按名称匹配，不行就按类型匹配，所以`@Resource`更好）**
![@Autowired和@Resource区别](https://raw.githubusercontent.com/lbjfish/learn/master/lee20170816/images/Autowired%E5%92%8CResource.PNG)

***

> # 最后Client端输出： nide---说的就是卡了
> # Server端输出： aaaaaa---说的就是卡了
