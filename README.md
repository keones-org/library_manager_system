# springboot-libraryManageSystem

> 图书管理系统，使用当前最为流行的 SpringBoot 框架，可作为 Spring Boot 的入门项目练习使用，也可稍加改进做一个毕业设计项目。

## 一、相关技术栈

| 层次       | 技术                                 |
| ---------- | ------------------------------------ |
| **前端**   | Thymeleaf、Layui、Ajax、JQuery       |
| **后端**   | Spring Boot 2.3、MyBatis             |
| **数据库** | MySQL 5.7+                           |
| **开发环境** | JDK 1.8、IDEA、Maven               |

### 默认用户

当您运行初始脚本后，默认存在以下用户，便于测试：

| 登录名 | 密码   | 用户角色 |
| :----- | :----- | :------- |
| user1  | 123456 | 普通用户 |
| user2  | 123456 | 普通用户 |
| admin  | 123456 | 管理员   |

## 二、项目结构

```
library_manager_system/
├── src/
│   ├── main/
│   │   ├── java/com/zbw/
│   │   │   ├── DemoApplication.java           # 应用启动类
│   │   │   ├── controller/
│   │   │   │   ├── AdminController.java       # 管理员控制器
│   │   │   │   ├── BookController.java        # 书籍控制器
│   │   │   │   ├── BorrowingController.java   # 借阅记录控制器
│   │   │   │   └── UserController.java        # 用户控制器
│   │   │   ├── domain/                        # 实体类（含 Example 查询构造器）
│   │   │   │   ├── Admin.java                 # 管理员实体
│   │   │   │   ├── Book.java                  # 书籍实体
│   │   │   │   ├── BookCategory.java          # 书籍分类实体
│   │   │   │   ├── BorrowingBooks.java        # 借阅记录实体
│   │   │   │   ├── Department.java            # 部门实体
│   │   │   │   ├── User.java                  # 用户实体
│   │   │   │   └── Vo/                        # 视图对象（VO）
│   │   │   │       ├── BookVo.java            # 书籍展示对象
│   │   │   │       └── BorrowingBooksVo.java  # 借阅详情展示对象
│   │   │   ├── mapper/                        # MyBatis Mapper 接口
│   │   │   ├── service/                       # 业务逻辑接口
│   │   │   │   └── impl/                      # 业务逻辑实现
│   │   │   └── utils/                         # 工具类（分页等）
│   │   └── resources/
│   │       ├── application.yml                # 主配置文件
│   │       ├── db/
│   │       │   └── library-manager-system.sql # 数据库初始化脚本
│   │       ├── mapper/                        # MyBatis XML 映射文件
│   │       ├── static/                        # 静态资源（CSS、JS、图片）
│   │       └── templates/                     # Thymeleaf 模板页面
│   │           ├── index.html                 # 登录页
│   │           ├── admin/                     # 管理员页面
│   │           └── user/                      # 用户页面
├── pom.xml                                     # Maven 依赖配置
└── README.md
```

## 三、主要功能

![架构图](assets/架构图.jpg)

### 功能模块说明

**用户端：**
- 用户登录/注册
- 书籍搜索与浏览
- 借阅书籍 / 归还书籍
- 查看借阅记录
- 个人信息管理

**管理员端：**
- 管理员登录
- 书籍管理（增删改查）
- 书籍分类管理
- 用户管理（增删改查）
- 借阅记录查询
- 管理员信息修改

### 主要接口

| 接口路径                  | 方法   | 说明           |
| ------------------------- | ------ | -------------- |
| `/userLogin`              | POST   | 用户登录       |
| `/adminLogin`             | POST   | 管理员登录     |
| `/userBorrowingBook`      | GET    | 用户借书       |
| `/userReturnBook`         | GET    | 用户还书       |
| `/userBorrowBookRecord`   | GET    | 查看借阅记录   |
| `/addUser`                | GET    | 添加用户       |
| `/deleteUser`             | GET    | 删除用户       |
| `/addBookPage`            | GET    | 添加书籍页面   |
| `/showBooksPage`          | GET    | 查询书籍页面   |
| `/addCategoryPage`        | GET    | 添加分类页面   |
| `/showUsersPage`          | GET    | 用户管理页面   |

## 四、数据库表结构设计

![db_table](assets/db_table.jpg)

### 核心表说明

| 表名               | 说明       | 主要字段                                         |
| ------------------ | ---------- | ------------------------------------------------ |
| `user`             | 用户表     | userId, userName, userPwd, userEmail              |
| `admin`            | 管理员表   | adminId, adminName, adminPwd, adminEmail          |
| `book`             | 书籍表     | bookId, bookName, bookAuthor, categoryId          |
| `book_category`    | 书籍分类表 | categoryId, categoryName                          |
| `borrowing_books`  | 借阅记录表 | id, userId, bookId, date                          |
| `department`       | 部门表     | deptId, deptName                                  |

## 五、界面设计

### ①、登录界面

![login](assets/login.jpg)

### ②、管理员界面

管理员首页

![admin_index](assets/admin_index.jpg)

添加书籍

![add_book](assets/add_book.jpg)

新建书籍类别

![book_category](assets/book_category.jpg)

查询书籍

![searchBook](assets/searchBook.jpg)

用户管理

![user_manager](assets/user_manager.jpg)

![addUser](assets/addUser.jpg)

借阅信息

![allRecord](assets/allRecord.jpg)

管理员信息修改

![adminInfo](assets/adminInfo.jpg)

### ③、用户运行界面

用户登录首页

![user_index](assets/user_index.jpg)

用户借书记录

![借书记录](assets/借书记录.jpg)

![借阅书籍](assets/借阅书籍.jpg)

## 六、项目部署启动

### ①、部署环境准备

- JDK 1.8
- MySQL 5.7+
- Maven 3.x

### ②、具体部署

#### 数据库配置【必须】

1. 本地安装 MySQL 环境，所需版本为 `5.7+`

2. 创建数据库名为 `library-manager-system`，数据库编码采用 `utf8mb4`，排序规则为 `utf8mb4_general_ci`

   ```sql
   CREATE DATABASE IF NOT EXISTS `library-manager-system` DEFAULT CHARSET utf8mb4 COLLATE utf8mb4_general_ci;
   ```

3. 导入项目中 `/src/main/resources/db/library-manager-system.sql` 到数据库。

   **使用 source 命令**（也可通过图形化软件进行导入，如 Navicat）

   ```sql
   USE `library-manager-system`;
   SOURCE /your/path/library-manager-system.sql;
   ```

4. 编辑 `application.yml` 文件，修改数据库连接信息。

   ```yaml
   spring:
     datasource:
       driverClassName: com.mysql.cj.jdbc.Driver
       url: jdbc:mysql://localhost:3306/library-manager-system?useUnicode=true&serverTimezone=UTC&characterEncoding=utf-8&useSSL=false
       username: root
       password: 123456
   ```

#### 编译与启动

```bash
# 编译项目
mvn clean package

# 运行应用
mvn spring-boot:run
```

启动后访问 http://localhost:80 即可进入系统登录页面。

> **提示**: 默认端口为 80，可在 `application.yml` 中修改 `server.port` 配置。

## 七、常用命令

| 命令                          | 说明               |
| ----------------------------- | ------------------ |
| `mvn clean package`           | 编译打包           |
| `mvn spring-boot:run`         | 运行应用           |
| `mvn clean install`           | 编译并安装到本地仓库 |
| `mvn mybatis-generator:generate` | 生成 MyBatis 代码  |

## 八、参考文档

- [Spring Boot 官方文档](https://docs.spring.io/spring-boot/docs/2.3.x/reference/html/)
- [MyBatis 官方文档](https://mybatis.org/mybatis-3/zh/index.html)
- [Thymeleaf 官方文档](https://www.thymeleaf.org/documentation.html)
- [Layui 官方文档](https://layui.dev/docs/)
