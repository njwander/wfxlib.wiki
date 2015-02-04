JeeSite是一个 开源的企业信息管理系统 基础框架。主要定位于“企业信息管理”领域，可用作企业信息管理类系统、网站后台管理类系统等。JeeSite是非常强调开发的高效性、健壮性和安全性的。软件地址：http://jeesite.com/

JeeSite这个框架是在2013年开始开发的，大量的使用到了spring的一些功能，学习这个框架，对spring的一些特性有了很好的了解。

## 配置文件

### web.xml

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

Druid是阿里巴巴开源平台上的一个项目，整个项目由数据库连接池、插件框架和SQL解析器组成。该项目主要是为了扩展JDBC的一些限制，可以让程序员实现一些特殊的需求，比如向密钥服务请求凭证、统计SQL信息、SQL性能收集、SQL注入检查、SQL翻译等，程序员可以通过定制来实现自己需要的功能。 项目地址：https://github.com/AlibabaTech/druid

druid的详细介绍，可以参考这篇文章：http://www.iteye.com/magazines/90

	  <servlet>
		<servlet-name>DruidStatView</servlet-name>
		<servlet-class>com.alibaba.druid.support.http.StatViewServlet</servlet-class>
		<init-param>
		  <param-name>allow</param-name>
		  <param-value>127.0.0.1</param-value>
		</init-param>
	  </servlet>

* CKFinder-CKFinderConnectorServlet

CKFinder是一个强大而易于使用的Web浏览器的Ajax文件管理器。项目地址：http://cksource.com/ckfinder

* ValidateCodeServlet

用于随机验证码的生成和校验

* 后台异常的统一处理

	  <error-page>
		<exception-type>java.lang.Throwable</exception-type>
		<location>/WEB-INF/views/error/500.jsp</location>
	  </error-page>
	  <error-page>
		<error-code>500</error-code>
		<location>/WEB-INF/views/error/500.jsp</location>
	  </error-page>
	  <error-page>
		<error-code>404</error-code>
		<location>/WEB-INF/views/error/404.jsp</location>
	  </error-page>

---

### spring-context*.xml文件分析

* placeholder 加载配置属性文件

	<context:property-placeholder ignore-unresolvable="true" location="classpath*:/jeesite.properties" />

* component-scan 使用Annotation自动注册Bean，解决事物失效问题：在主容器中不扫描@Controller注解，在SpringMvc中只扫描@Controller注解。

	<context:component-scan base-package="com.thinkgem.jeesite"><!-- base-package 如果多个，用“,”分隔 -->
		<context:exclude-filter type="annotation" expression="org.springframework.stereotype.Controller"/>
	</context:component-scan>

* validator

	<bean id="validator" class="org.springframework.validation.beanvalidation.LocalValidatorFactoryBean" />

* EhCache

EhCache 是一个纯Java的进程内缓存框架，具有快速、精干等特点，是Hibernate中默认的CacheProvider。项目地址：http://ehcache.org/

	<!-- 缓存配置 -->
	<bean id="cacheManager" class="org.springframework.cache.ehcache.EhCacheManagerFactoryBean">
		<property name="configLocation" value="classpath:${ehcache.configFile}" />
	</bean>

* Shiro

	<!-- 安全认证过滤器 -->
	<bean id="shiroFilter" class="org.apache.shiro.spring.web.ShiroFilterFactoryBean">
		<property name="securityManager" ref="securityManager" />
		<property name="loginUrl" value="${adminPath}/login" />
		<property name="successUrl" value="${adminPath}" />
		<property name="filters">
            <map>
                <entry key="authc" value-ref="formAuthenticationFilter"/>
            </map>
        </property>
		<property name="filterChainDefinitions">
			<value>
				/static/** = anon
				/userfiles/** = anon
				${adminPath}/login = authc
				${adminPath}/logout = logout
				${adminPath}/** = user
		 	</value>
		</property>
	</bean>



