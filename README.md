# 企业培训计划与学分管理系统

**项目编号** `049`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 049，企业培训计划与学分管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

面向中小企业人力资源与培训部门，管理培训需求、年度计划、课程资源、班次、报名审批、签到、考核、学分、证书和培训效果评价。系统围绕企业内部培训业务展开，不建设复杂在线学习视频平台和智能推荐功能。

#### 适用角色

- **员工**　浏览课程、提交报名、签到、参加考核、查看学分证书和评价课程。
- **部门负责人**　审核本部门报名、提交培训需求、查看部门完成情况。
- **讲师**　维护授课资料、查看学员、记录出勤、成绩和课堂总结。
- **培训管理员**　制定计划、发布班次、分配讲师、管理考核和统计。
- **系统管理员**　管理组织、用户、角色、菜单、字典、公告和日志。

#### 核心功能

**组织与员工档案**

维护公司、部门、岗位、员工编号、入职日期和在职状态。为岗位配置年度必修课程、最低学分和证书要求。

**培训需求征集**

部门负责人初审，培训管理员汇总、合并或驳回重复需求。记录需求来源、审批意见和是否纳入年度计划。

**年度培训计划**

计划支持草稿、部门会签、审批通过、执行中和已结束状态。执行中变更课程、预算或时间需产生变更记录。

维护内部/外部讲师档案、擅长方向、资质、可授课时间和评价。

**培训班次与报名**

按课程创建班次，设置讲师、时间、地点、容量、报名截止和对象范围。支持免审报名、部门审批、培训管理员复核和候补名单。

**签到与出勤管理**

讲师或管理员按名单记录签到、迟到、早退、请假和缺席。记录实际授课起止时间和课时，异常修改需填写原因。出勤比例不达标时不能获得完整学分，可按规则记零或部分学分。

支持管理员维护题库和组卷，也支持直接录入实操或线下考试成绩。

**学分与证书管理**

根据出勤、考试和课程规则自动生成员工学分明细。学分调整需管理员审批，不允许直接覆盖原记录。

**培训评价与效果跟踪**

学员对内容、讲师、组织和实用性评分并提出建议。讲师填写培训总结，部门负责人可记录培训后的应用效果。汇总低评分课程、重复需求和未达标部门，支持改进跟进。

**系统管理**

提供组织、用户、角色、菜单、字典、公告、参数和日志管理。部门负责人只能查看本部门，讲师只能管理本人授课班次。

**数据统计需求**

首页展示年度计划数、培训场次、参与人次、完成率、总学分和即将到期证书。图表包括月度培训趋势、课程类别占比、部门完成率、讲师评分、考试通过率、预算执行率和学分排行。

#### 业务流程与规则

**关键业务流程与规则**

需求征集 → 年度计划审批 → 课程班次发布 → 报名审批 → 签到学习 → 考核 → 学分证书 → 效果评价。学分必须由已结束班次产生，手工调整需保留正负变动记录。必修课、最低学分和证书要求按员工所属岗位进行判断。

- **主流程**　计划发布→员工选课→学习签到→考核登记→学分入账→年度确认。

#### 系统设计

**技术与运行要求**

前后端分离，统一响应、分页、校验、异常、时间格式和数据权限。课程封面、讲师头像、培训资料和证书附件使用上传组件。所有列表分页，角色菜单动态获取，计划审批与成绩修改保留日志。

#### 可演示的业务场景

**验收范围**

完成需求、计划、课程、班次、报名、签到、考核、学分、证书、评价和统计闭环。测试数据覆盖多部门、多岗位、报名冲突、候补、缺勤、补考和证书到期。不要求直播、视频点播、复杂防作弊、在线付费和智能推荐。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/049/10.jpg)

### 功能要点

- 组织与员工档案

- 培训需求征集

- 年度培训计划

- 课程与讲师管理

- 培训班次与报名

- 签到与出勤管理

- 考核与成绩管理

- 学分与证书管理

### 演示视频

原项目包含演示视频。联系时发送「购买项目 049」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
