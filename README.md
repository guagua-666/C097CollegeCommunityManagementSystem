<p><h1 align="center">97.高校社团管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于jsp+servlet的高校社团管理系统：有配套报告文档，前端 jsp、jquery、bootstrap，后端 servlet、jdbc，角色分为管理员、用户；集成社团展示、社团风采、社团活动、在线申请等功能于一体的系统。

### 访问与账号

- 用户端首页：http://localhost:8080/team/f?action=index
- 管理后台：http://localhost:8080/team/mui/login.jsp
- 用户：stu2 123456
- 管理员：sys 123456

### 技术实现

- 前端：Bootstrap / JSP
- 后端：Servlet + JDBC
- 数据访问：JDBC
- 项目类型：JSP / Servlet Web 应用

### 核心代码模块

- 核心类：ActiveStuController、DownloadController、FrontController、MenuController、MessageController、MoneyMangerController、RoleController、SiteNewsController、StudentController、TeamApplayController、TeamsController、UserController
- 页面文件：index.jsp、applayTeam.jsp、detail.jsp、login.jsp、myActives.jsp、myTeams.jsp、myTeamsList.jsp、regit.jsp、sendMsg.jsp、siteNewsList.jsp

### 主要功能

#### 用户

- 基本功能：登录、注册、安全退出
- 个人中心：个人信息查看与修改，成立社团，我的社团，申请加入社团，申请参加社团
- 网站首页：导航栏，公告，最新活动，最新新闻，社团风采，社团列表滚动展示，推荐活动
- 社团列表：社团列表导航展示，社团详情页面
- 社团风采：社团风采主题文章，标题搜索
- 社团活动：活动列表展示，活动详情，活动在线申请
- 新闻列表：新闻列表展示，新闻详情页面
- 留言：在线留言发布

#### 管理员

- 财务管理：财务信息的增删改查，条件查询
- 社团管理：社团列表查询，编辑，删除，支持富文本编辑，社团审核通过与不通过
- 社团风采：风采信息的增删改查
- 社团活动：活动信息的增删改查，审核机制，申请列表查看，申请信息的编辑与删除
- 活动申请：申请信息列表查询，编辑与删除
- 学生管理：学生信息的增删改查
- 社团申请：社团信息列表查询，审核，删除

## 环境

- <b>IntelliJ IDEA 2009.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)