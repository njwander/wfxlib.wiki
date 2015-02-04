JeeSite是一个 开源的企业信息管理系统 基础框架。主要定位于“企业信息管理”领域，可用作企业信息管理类系统、网站后台管理类系统等。JeeSite是非常强调开发的高效性、健壮性和安全性的。软件地址：http://jeesite.com/

JeeSite这个框架是在2013年开始开发的，大量的使用到了spring的一些功能，学习这个框架，对spring的一些特性有了很好的了解。

## 配置文件

#### web.xml

* <servlet-name>default</servlet-name>

激活Tomcat的defaultServlet来处理静态文件，对性能的提升有很大的好处。定义在`$CATALINA_BASE/conf/web.xml`中，详情见：http://tomcat.apache.org/tomcat-6.0-doc/default-servlet.html

* contextConfigLocation 定义spring加载的上下文。

	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>
			classpath*:/spring-context*.xml
		</param-value>
	</context-param>

* shiroFilter 定义权限相关的，shiro是apache下面的一个开源权限框架，此框架没有细看。

	  <filter>
		<filter-name>shiroFilter</filter-name>
		<filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
		<init-param>
		  <param-name>targetFilterLifecycle</param-name>
		  <param-value>true</param-value>
		</init-param>
	  </filter>

* SiteMesh

Sitemesh 是一个网页布局和修饰的框架，基于 Servlet 中的 Filter，类似于 ASP.NET 中的‘母版页’技术。项目地址：https://github.com/sitemesh/sitemesh3

	  <filter>
		<filter-name>sitemeshFilter</filter-name>
		<filter-class>com.opensymphony.sitemesh.webapp.SiteMeshFilter</filter-class>
	  </filter>

* druid

Druid是阿里巴巴开源平台上的一个项目，整个项目由数据库连接池、插件框架和SQL解析器组成。该项目主要是为了扩展JDBC的一些限制，可以让程序员实现一些特殊的需求，比如向密钥服务请求凭证、统计SQL信息、SQL性能收集、SQL注入检查、SQL翻译等，程序员可以通过定制来实现自己需要的功能。 项目地址：https://github.com/AlibabaTech/druid，druid的详细介绍，可以参考这篇文章：http://www.iteye.com/magazines/90

	  <servlet>
		<servlet-name>DruidStatView</servlet-name>
		<servlet-class>com.alibaba.druid.support.http.StatViewServlet</servlet-class>
		<init-param>
		  <param-name>allow</param-name>
		  <param-value>127.0.0.1</param-value>
		</init-param>
	  </servlet>


