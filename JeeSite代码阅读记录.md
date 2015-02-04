JeeSite是一个 开源的企业信息管理系统 基础框架。主要定位于“企业信息管理”领域，可用作企业信息管理类系统、网站后台管理类系统等。JeeSite是非常强调开发的高效性、健壮性和安全性的。软件地址：http://jeesite.com/

JeeSite这个框架是在2013年开始开发的，大量的使用到了spring的一些功能，学习这个框架，对spring的一些特性有了很好的了解。

## 配置文件

#### web.xml

* <servlet-name>default</servlet-name>

激活Tomcat的defaultServlet来处理静态文件，对性能的提升有很大的好处。定义在`$CATALINA_BASE/conf/web.xml`中，详情见：http://tomcat.apache.org/tomcat-6.0-doc/default-servlet.html