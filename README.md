# 今日头条批量发布管理系统

## 功能特性

### 核心功能模块

- **头条号管理**: 管理多个头条号账号，查看收入、阅读量等统计数据，支持批量操作
- **作品管理**: 查看和管理所有账号的作品，支持筛选和批量操作
- **素材发布**: 管理创作素材，支持多账号多个文章批量多线程发布，根据账号文章标签智能分配算法
- **任务管理**: 管理发布任务，查看进度、结果等任务信息
- **软件设置**: 主题设置、日志设置、软件信息
- **运行日志**: 查看系统运行日志

### 系统特性

- **🎨 主题切换**: 支持亮色/暗色主题切换，适应不同使用环境
- **⚙️ 系统设置**: 完善的设置页面，主题偏好自动保存
- **📊 数据统计**: 实时显示收入、阅读量等关键指标
- **🔧 批量操作**: 支持多选、全选、反选等批量管理功能

### 头条号管理

##### 界面
<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/a5410e1a-d5e9-4471-92ed-16fd91b36b9d" />

##### 添加账号

自动调起浏览器打开头条号登录页面，登陆后即可自动导入账号

<img width="1884" height="887" alt="image" src="https://github.com/user-attachments/assets/7d29e003-a428-4e1c-9f77-9afe572f703b" />


##### 设置标签

双击账号标签列，即可设置对应账号的类型标签，方便智能分配对应标签的素材

<img width="1613" height="895" alt="image" src="https://github.com/user-attachments/assets/7b256039-687b-4561-b516-66051dca9a74" />


##### 查看账号

右键点击账号，可以浏览器免登录打开该账号的今日头条后台

<img width="1606" height="891" alt="image" src="https://github.com/user-attachments/assets/30004f00-ab51-4b07-af60-53b2e1c5f44e" />


##### 信用分

双击信用分，即可查看账号的信息状态以及违规文章信息

<img width="1613" height="893" alt="image" src="https://github.com/user-attachments/assets/883792cf-a618-4eae-9e8f-2cbefe8a4966" />


### 作品管理

##### 界面

<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/39febbd8-5248-47c8-9371-742de9189f0c" />


##### 违规查看

双击违规，即可查看作品违规详情

<img width="1614" height="894" alt="image" src="https://github.com/user-attachments/assets/1bfe429e-2edc-461f-9f4d-0a46648b6a98" />


### 素材发布

注意：素材发布功能依赖头条号管理页面的选中账号，所有进入素材发布页面需要先在头条号管理页面勾选账号

##### 素材导入

点击选择文件夹，即可导入对应目录下的所有docx文件作为待发布的素材

<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/e5a57c56-a144-4460-a21c-8b861a6e6669" />


##### 平均分配

不勾选“启用按标签匹配发布”，则按照文章数量和勾选的账号数量平均分配

<img width="387" height="218" alt="image" src="https://github.com/user-attachments/assets/213b9b1c-f301-45bf-a8f5-d04c7cddcc34" />


##### 智能分配

勾选“启用按标签匹配发布”，并点击开始分配，即可进行按照标签的智能分配

<img width="1614" height="895" alt="image" src="https://github.com/user-attachments/assets/1ed8714c-2124-48fc-8bba-416a35af79ae" />


##### 手动分配

智能分配或平均分配后，还可以手动选择文章要发布到哪个账号，可以灵活调整

<img width="779" height="364" alt="image" src="https://github.com/user-attachments/assets/739341d0-45cb-4b7d-b18c-00520877b758" />


##### 发布配置

发布类型：可选文章/微头条

<img width="514" height="92" alt="image" src="https://github.com/user-attachments/assets/0488ead2-8100-477d-b2cd-a381a8cb3b34" />


修改发布配置中的基础设置，限制单账号最大发布数和发布线程

<img width="477" height="79" alt="image" src="https://github.com/user-attachments/assets/6bb88843-2f75-4fd8-a1f7-880a4af9d1fe" />


修改发布配置中的内容设置，作为文章发布时的具体配置

<img width="477" height="175" alt="image" src="https://github.com/user-attachments/assets/97655d44-ad6f-46ee-9088-0bc913af7ae2" />



##### 开始发布

点击开始发布，进行具体发布确认

<img width="1614" height="897" alt="image" src="https://github.com/user-attachments/assets/5f573163-753f-4088-96d1-9c13c17d7fac" />


点击确认后，或创建任务并跳转到任务管理页面，任务直接启动，调起浏览器自动按照配置进行发布

<img width="580" height="272" alt="image" src="https://github.com/user-attachments/assets/66b4c75f-819c-45b9-8aea-f0e996348c18" />


### 任务管理

##### 界面

<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/ed4c29dc-fa43-4a41-bac7-1827e9ce52aa" />


选中对应任务可以查看任务详情

<img width="1373" height="320" alt="image" src="https://github.com/user-attachments/assets/fe67fb3a-5402-49fd-8239-90d643a8c3c8" />



### 软件设置

<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/f1fdc7f1-954d-4916-ab82-b2b349063a1d" />


### 运行日志

<img width="1616" height="898" alt="image" src="https://github.com/user-attachments/assets/460c7780-1458-4e42-8fc4-7e5667c5755a" />




### Vx交流群

软件使用等信息可以加V交流

<img width="1110" height="1491" alt="image" src="https://github.com/user-attachments/assets/23169c87-02a2-4359-b609-26fa44048d35" />
