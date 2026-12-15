# 基于SpringBoot+Vue的博物馆数字藏品与线上展厅系统

**项目编号** `NEW-043`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-043，基于SpringBoot+Vue的博物馆数字藏品与线上展厅系统」。具体材料以回复为准。

## 项目简介

建立文物数字档案（多角度影像、三维模型、年代与工艺信息），按主题组织线上展厅，支持按年代、材质、出土地检索，并可生成分享卡片。

博物馆的文物大多躺在库房，展柜空间有限。线上展示多是几张图片，缺少三维观感与背景解读，观众看完就忘。

#### 适用角色

- **观众**　浏览展厅、检索文物、查看三维模型。
- **策展人**　组织展厅、编排展线、撰写解读。
- **文物管理员**　录入文物档案、上传影像与模型。
- **馆长**　审核发布、统计观展数据。

#### 核心功能

**文物档案**

- **信息录入**　年代、材质、出土地、尺寸、描述。
- **影像与模型**　多角度图 + 三维模型上传。
- **标签检索**　按年代、材质、出土地组合筛选。

**展厅编排**

- **展线编排**　拖拽排序，划分单元。
- **解读与语音**　逐件撰写解读，可录语音。

**观众端**

- **沉浸浏览**　按展线顺序浏览，支持模型旋转。
- **分享**　生成分享卡片，带二维码。

#### 业务流程与规则

**核心业务流程**

文物管理员录入文物基本信息与多角度影像、三维模型。按年代、材质、出土地打标签，形成可检索档案。策展人创建展厅，选择文物并编排展线顺序。撰写单元解读与语音导览，提交馆长审核。审核通过后发布，观众可在线观展并分享。统计各展厅访问、停留与分享数据。

**关键业务规则**

展厅发布前必须完成每件文物的解读文字。三维模型单文件不超过 50MB，超出需压缩。分享卡片访问量按 token 去重统计。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **文物档案**　相关记录包括文物编号、名称、年代、材质、出土地、尺寸、文物描述。
- **线上展厅**　相关记录包括展厅名、主题、封面、前言、策展人、草稿、待审、已发布、已下线。
- **展线编排**　相关记录包括展厅、文物、顺序、所属单元、解读文字、语音导览。
- **观展记录**　相关记录包括展厅、观众、进入时间、停留秒数、查看文物数。
- **分享卡片**　相关记录包括文物、卡片图、分享令牌、访问量。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用文物档案、线上展厅、展线编排定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-043/10.jpg)

### 功能要点

- 文物档案

- 展厅编排

- 观众端

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-043」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
