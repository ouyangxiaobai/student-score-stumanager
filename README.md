# 学生成绩查询与教学管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/52094) · [GitHub](https://github.com/ouyangxiaobai/student-score-stumanager) · [Gitee](https://gitee.com/asdfasdasdfe/student-score-stumanager)

教学管理模块将课程、成绩与通知串联。BaseCourseController 维护课程基础数据，CourseController 处理开课信息，NoticeController 负责公告。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 校园登录

![校园登录](docs/1.png)

### 管理首页

![管理首页](docs/2.png)

### 课程查询

![课程查询](docs/3.png)

### 条件筛选

![条件筛选](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 8 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE stumanager CHARACTER SET utf8mb4;
USE stumanager;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8，将 src 设为源码及资源目录，WebContent 设为 Web 根目录。按依赖清单补齐类库后部署到 Tomcat 8.5。 新建师生账号的初始密码已随机化，需自行配置本地密码发放流程。将 config 加入类路径，修改 [数据库配置](config/db.properties)。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/ssm_stumanager`，访问 `http://localhost:8080/ssm_stumanager/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

创建一门课程并分配虚构学生，录入模拟分数。按课程筛选后从学生端复查，确认只显示当前账号的记录。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
ant-1.9.6.jar
ant-launcher-1.9.6.jar
aopalliance-1.0.jar
asm-5.1.jar
aspectjweaver-1.8.4.jar
cglib-3.2.4.jar
commons-codec-1.10.jar
commons-collections4-4.1.jar
commons-dbcp-1.4.jar
commons-fileupload-1.3.1.jar
commons-io-2.4.jar
commons-logging-1.2.jar
commons-pool-1.6.jar
curvesapi-1.04.jar
fastjson-1.2.6.jar
freemarker-2.3.21.jar
javassist-3.21.0-GA.jar
javax.servlet-api-3.1.0.jar
junit-4.12.jar
log4j-1.2.17.jar
log4j-api-2.3.jar
log4j-core-2.3.jar
mybatis-3.4.2.jar
mybatis-spring-1.3.1.jar
mysql-connector-java-5.1.40-bin.jar
ognl-3.1.12.jar
poi-3.17.jar
poi-examples-3.17.jar
poi-excelant-3.17.jar
poi-ooxml-3.17.jar
poi-ooxml-schemas-3.17.jar
poi-scratchpad-3.17.jar
slf4j-api-1.7.22.jar
slf4j-log4j12-1.7.22.jar
spring-aop-4.3.6.RELEASE.jar
spring-aspects-4.3.6.RELEASE.jar
spring-beans-4.3.6.RELEASE.jar
spring-context-4.3.6.RELEASE.jar
spring-context-support-4.0.2.RELEASE.jar
spring-core-4.3.6.RELEASE.jar
spring-expression-4.3.6.RELEASE.jar
spring-jdbc-4.3.6.RELEASE.jar
spring-tx-4.3.6.RELEASE.jar
spring-web-4.3.6.RELEASE.jar
spring-webmvc-4.3.6.RELEASE.jar
xmlbeans-2.6.0.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
