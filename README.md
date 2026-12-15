# 基于SpringBoot+Vue的鲜管家生鲜冷链电商平台设计与实现

**项目编号** `A-215`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-215，基于SpringBoot+Vue的鲜管家生鲜冷链电商平台设计与实现」。具体材料以回复为准。

## 项目简介

基于Spring Boot的"鲜管家"生鲜冷链电商平台，面向生鲜电商商家的后台管理系统。

为管理员提供商品、订单、仪表盘、角色、退款、用户等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　生鲜商品规格、冷链温区标注、批次与保质期、购物车下单、配送时段选择、冷链交接记录。

后端由 ProductCategoryController 承载，对应前端页面 1 个。

#### 适用角色

- **超级管理员（admin）**　拥有所有权限，可管理角色、菜单。
- **商家（merchant）**　商品管理、订单管理、数据看板。

#### 核心功能

**用户模块**

商家注册（用户名、密码、手机号、邮箱、商家名称）。个人信息管理（修改个人信息、修改密码、上传头像并同步右上角显示）。

**商品模块**

- **商品信息管理**　增删改查（名称、价格、图片上传、描述、保质期、适宜存储温度、分类、库存量、状态）。
- **商品上下架**　在售/下架状态切换。
- **库存预警**　库存阈值设置、低库存预警提醒。
- **商品分类管理**　多级分类（蔬菜/水果/肉类/海鲜等）。

**订单模块**

- **订单详情**　展示商品明细、金额、收货地址、支付方式、配送方式。
- **订单管理**　订单列表与筛选，按订单状态筛选（待付款/待发货/待收货/已完成/已取消）。
- **订单处理操作**　可对订单进行取消等操作。
- **退款退货处理**　审核用户退款/退货申请，同意/拒绝。

**系统管理模块**

- **菜单管理**　菜单CRUD（隐藏菜单管理选项本身）。
- **角色管理**　角色CRUD、为角色分配菜单权限。
- **菜单动态获取**　根据用户角色动态获取菜单。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　订单编号 / 所属商家ID / 下单买家ID / 订单总额 / 实付金额 / 收货人姓名 / 收货人电话 / 收货地址。
- **展示列**　订单ID / 订单编号 / 退款金额 / 退款原因 / 退款状态(0待审核 1同意 2拒绝) / 审核备注 / 创建时间 / 审核时间。
- **展示列**　分类名称 / 父分类ID / 分类图标 / 排序 / 状态(1启用 0禁用) / 创建时间 / 更新时间。
- **展示列**　商品名称 / 分类ID / 售价 / 原价 / 商品图片 / 商品描述 / 保质期 / 存储温度。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

**技术要求**

图片使用上传组件，不使用URL。登录注册页面样式优化，符合生鲜主题，有主题背景图。SQL每个表有充足测试数据，创建时间分布真实。配色不用紫色和橙色，要专业商业化。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/02.jpg)

[![演示视频 01:22](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/03.jpg)
[![演示视频 01:37](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/04.jpg)

[![演示视频 02:26](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-215/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-215」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
