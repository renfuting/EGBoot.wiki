
EGBoot是一个轻量级的企业快速开发平台，其设计目标是开发迅速、学习简单、轻量级、易扩展。
包含：管理员列表、角色管理、菜单管理、定时任务、参数管理、代码生成器、日志管理、云存储、API模块(APP接口开发利器)、前后端分离等。

框架说明

是一个轻量级的，前后端分离的Java快速开发平台，能快速开发项目并交付。
支持MySQL、Oracle、SQL Server、PostgreSQL等主流数据库

具有如下特点

* 友好的代码结构及注释，便于阅读及二次开发
* 实现前后端分离，通过token进行数据交互，前端再也不用关注后端技术
* 灵活的权限控制，可控制到页面或按钮，满足绝大部分的权限需求
* 页面交互使用Vue2.x，极大的提高了开发效率
* 完善的代码生成机制，可在线生成entity、xml、dao、service、vue、sql代码，减少70%以上的开发任务
* 引入quartz定时任务，可动态完成任务的添加、修改、删除、暂停、恢复及日志查看等功能
* 引入API模板，根据token作为登录令牌，极大的方便了APP接口开发
* 引入Hibernate Validator校验框架，轻松实现后端校验
* 引入云存储服务，已支持：七牛云、阿里云、腾讯云等
* 引入swagger文档支持，方便编写API接口文档

项目结构

_renren-fast_
_├─db  项目SQL语句_
_│_
_├─common 公共模块_
_│  ├─aspect 系统日志_
_│  ├─exception 异常处理_
_│  ├─validator 后台校验_
_│  └─xss XSS过滤_
_│ _
_├─config 配置信息_
_│ _
_├─modules 功能模块_
_│  ├─app API接口模块(APP调用)_
_│  ├─job 定时任务模块_
_│  ├─oss 文件服务模块_
_│  └─sys 权限模块_
_│ _
_├─RenrenApplication 项目启动类_
_│  _
_├──resources _
_│  ├─mapper SQL对应的XML文件_
_│  └─static 静态资源_