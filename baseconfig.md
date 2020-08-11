## 配置
mvc组件中，配置用于描述组件加载行为，以及配置相关的上下文和定义执行循序，以及扩展组件
## plugin.mvc中全部采用hocon配置
* 组件自带一个配置，名为mvc.yc，位于com.yanan.framework.webmvc.conf下，用于约定默认web行为
* plugins中描述了webmvc组件的接口定义，核心调配器，默认响应工具集，参数验证工具，参数注入
* mvc:为webmvc配置扩展，其基本格式为
```java
	mvc:{
		key:value
	}
```
* * mvc.server:此配置用于描述web环境的默认调配器，比如
```java
	mvc:{
		server:{
				tomcat:[
					{ ## 默认调配器
						class:org.apache.catalina.servlets.DefaultServlet,
						priority:2,
						signlton:true,
						attribute:"*",
						service:javax.servlet.Servlet
					},
					{ ## 默认JSP调配器
						class:org.apache.jasper.servlet.JspServlet,
						priority:1,
						signlton:true,
						attribute:".jsp",
						service:javax.servlet.Servlet
					},
				]
			},
```
此处用于描述当web容器为tomcat时，当核心调配器不处理的请求根据请求后缀来调用jspServlet或DefaultServelt进行处理
* * mvc.response:用于描述响应信息
* * mvc.packages:用于描述扫描的包的位置的集合
* * mvc.token: 用于描述token的相关信息
* * mvc.security:用于描述和安全相关的行为