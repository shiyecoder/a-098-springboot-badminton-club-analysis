# 基于SpringBoot+Vue的基于springboot海博锐斯羽毛球俱乐部管理信息系统分析与设计

**项目编号** `A-098`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-098，基于SpringBoot+Vue的基于springboot海博锐斯羽毛球俱乐部管理信息系统分析与设计」。具体材料以回复为准。

## 项目简介

海博锐斯羽毛球俱乐部管理信息系统是一个面向羽毛球俱乐部的综合管理平台，基于 SpringBoot + Vue3 + MySQL 技术栈开发。系统包含四种用户角色：游客、会员、教练员、管理员，通过RBAC权限管理实现不同角色的功能差异化。

为管理员提供课程、用户、预约、角色、Coach Info、场馆等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **游客**　未注册用户，可浏览公开信息，可注册成为会员。
- **会员**　注册用户，可购买课程、预约课程/场地、管理个人信息。
- **教练员**　教学服务提供者，可管理个人信息、查询学员和课程信息。
- **管理员**　系统最高权限，可管理所有业务数据和系统配置。

#### 核心功能

会员、教练员、管理员通过账号密码登录。

填写用户名、密码、手机号、姓名等信息。

**个人信息管理**

查看/修改个人基本信息（姓名、手机号、邮箱等）。上传/更换头像（图片上传组件）。维护个人简介、资质证书、教学特长等。

**综合信息浏览**

浏览课程信息列表（课程名称、教练、价格、课时等）。浏览教练信息列表（教练姓名、简介、资质、特长等）。

填写注册信息完成会员注册。

查看课程详情（价格、课时、教练、介绍等）。

对已购课程进行上课时间预约。

查看订单状态（待支付/已支付/已完成/已取消/退款中）。

选择场地和时间段进行预约。

**系统公告浏览**

查看俱乐部发布的公告通知。接收俱乐部的教学安排、培训通知等。

**首页数据统计（仪表盘）**

- **图表1**　会员增长趋势折线图（近12个月）。
- **图表2**　课程销售排行柱状图（TOP10）。
- **图表3**　场地预约统计饼图（各场地使用率）。
- **图表4**　收入统计折线图（近12个月）。
- **图表5**　会员活跃度统计柱状图（近7天预约量）。
- **图表6**　教练课时排行柱状图。

新增课程（名称、类型、教练、价格、课时、图片、描述等）。

场地列表管理（新增/编辑/删除场地）。

**系统管理**

菜单管理（新增/编辑/删除菜单，菜单管理选项在分配时隐藏）。角色管理（新增/编辑/删除角色）。角色菜单分配（为角色分配菜单权限，菜单管理选项在分配时隐藏）。菜单根据角色权限动态获取。

- **展示列**　类型名称 / 描述 / 可预约时段，逗号分隔，如 09:00-10:30,14:00-15:30 / 授课场地 / 0:禁用 1:启用 / 创建时间。

- **展示列**　场地名称 / 位置描述 / 容纳人数 / 场地图片 / 场地描述 / 每小时价格 / 1:可用 0:维护中 / 创建时间。

- **展示列**　标题 / 内容 / 1:活动通知 2:课程调整 3:重要公告 / 发布人ID / 1:已发布 0:草稿 / 创建时间 / 更新时间。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/01.jpg)
[![演示视频 00:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/02.jpg)

[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/03.jpg)
[![演示视频 00:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/04.jpg)

[![演示视频 00:26](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/05.jpg)
[![演示视频 00:45](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/06.jpg)

[![演示视频 01:43](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-098/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-098」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
