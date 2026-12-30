# 基于SpringBoot+Vue的产业园区公寓管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向高新产业园区的公寓住房租赁与物业服务管理系统，针对园区房源状态不透明、入住审批与合同建档繁琐、月度租金水电核算困难及报修访客响应慢等痛点，打通“租前选房申请—租中合同履约—月度账单缴费—日常物业服务—后台运营决策”全业务闭环。

系统采用 Spring Boot + Vue 3 前后端分离架构与 JWT 无状态鉴权，划分园区租户（USER）、物业人员（PROPERTY）与管理员（ADMIN）三端角色，内置申请锁房、审核自动建档、退租释放房源及报修完工回传等业务规则，适合作为毕业设计与课程设计参考。

## 主要功能模块

- **统一认证与三端分流**：支持账号密码登录与园区租户自助注册（签发 JWT 令牌），结合后端 AuthInterceptor 实时核验账号状态与前端路由守卫实现租户（USER）、物业人员（PROPERTY）与管理员（ADMIN）三端视图隔离
- **租户首页与工作台**：首页展示公寓楼栋概览、可租房源与最新园区公告；工作台聚合当前履约房源、待缴账单总额、报修/访客/反馈服务进度及近期账单记录，支持一键直达办理
- **房源选房与入住申请**：支持按楼栋、户型、状态及关键词多维筛选房源并查看配套详情；仅空闲可租房源支持提交入住申请，提交后自动锁定房源为已预订状态防止重复申请
- **我的租约与自助退租**：集中管理个人租赁合同与入住申请进度，待审核申请支持取消并自动释放房源；履约中合同支持在线办理退租，确认后终止合同并自动释放房源为可租状态
- **月度账单与在线缴费**：支持按待缴费、已缴费、已逾期筛选账单并实时统计待缴总额，清晰核对房租、水费、电费与物业费明细，一键完成在线支付并记录缴费方式与时间
- **物业服务与满意度评价**：租户可上传现场图提交设施报修，查看完工照片并对已完成工单进行 1～5 星评价；支持预约访客通行（待审核可撤销）及带图提交投诉建议并查看处理回复
- **管理端数据看板与资产管理**：提供 KPI 核心指标卡片及 ECharts 楼栋入住、户型占比、月度收缴与报修分布图表；支持楼栋档案、封面图及房源户型、租金、押金与实景图集全生命周期管理
- **入住审核与租约账单闭环**：管理员审核通过入住申请后自动将房源置为已入住并生成履约合同，驳回则释放房源；支持新签合同与办理退租，按履约合同自动生成月度账单并支持线下收款核销
- **物业工作台与工单调度**：物业人员专属工作台实时统计待派单报修、处理中报修、今日访客与待回复反馈；支持房源只读查询与关联报修追溯、报修指派及完工照回传、门岗放行/离园登记与投诉回复
- **园区公告与用户权限管控**：管理员支持发布、编辑、置顶与草稿管理园区公告，检索全量用户档案并创建管理员、物业人员或租户账号，支持角色切换与账号启用/禁用拦截

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus 3.5.3.1 + JJWT 0.9.1 + Hutool 5.8.22
- **前端**：Vue 3.5 + TypeScript + Vite 5 + Element Plus 2.8 + Pinia + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E7%A7%9F%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="租户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E7%A7%9F%E6%88%B7%E5%B7%A5%E4%BD%9C%E5%8F%B0.png" alt="租户工作台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E6%88%BF%E6%BA%90%E9%80%89%E6%88%BF.png" alt="房源选房" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E7%AE%A1%E7%90%86%E5%91%98%E6%95%B0%E6%8D%AE%E7%9C%8B%E6%9D%BF.png" alt="管理员数据看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E6%88%BF%E6%BA%90%E7%AE%A1%E7%90%86.png" alt="房源管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E7%A7%9F%E7%BA%A6%E5%8F%B0%E8%B4%A6.png" alt="租约台账" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E7%89%A9%E4%B8%9A%E5%BE%85%E5%8A%9E%E5%B7%A5%E4%BD%9C%E5%8F%B0.png" alt="物业待办工作台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E7%89%A9%E4%B8%9A%E6%8A%A5%E4%BF%AE%E5%B7%A5%E5%8D%95.png" alt="物业报修工单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/parkapartment/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
