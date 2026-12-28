---
outline: 2
---

# 更新日志 - 正式版本

::: tip 说明
更新前请自行备份，务必查看[**更新教程及版本说明**](./update.md)，**beta版本更新日志请[点此查看beta版本更新日志](./update_log_beta.md)**
:::

[Github Releases](https://github.com/hslr-s/sun-panel/releases)



<!-- 
快捷连接
https://github.com/hslr-s/sun-panel/pull/xx

-->

<!-- ----

Docker 离线镜像：[夸克网盘](https://pan.quark.cn/s/bb1fb7c54d9a) （不保证实时更新和长期维护）

二进制可运行文件下载包：[夸克网盘](https://pan.quark.cn/s/854bb164adfc) （不保证实时更新和长期维护） -->

> [!CAUTION] 重要说明
> 1. docker 部署版本从 `v1.3.0` 及之前升级到最新版前请务必先阅读 [更新说明](https://github.com/hslr-s/sun-panel/discussions/98)
> 2. 如果要在容器中查看docker状态，挂载时需加：`-v /var/run/docker.sock:/var/run/docker.sock` （部分设备可能不支持）
> 3. 如果更新后出现任何异常请尝试强制刷新页面（ctrl+shift+R），如果无法解决可以尝试清除浏览器缓存（ctrl+shift+del）
> 4. 如果升级到 V2，出现空屏的情况，请到个性化设置里重置一下数据。详见 [V1 升级到 V2 常见问题及解决方法](/zh_cn/faq/faq.html#v1_to_v2_upgrade_troubleshooting)。

## v2.0.3 <Badge type="tip" text="2026-12-28" /> {#v2.0.3}

### 新增
- **OpenAPI V2**：全新 `v2` 协议，增加卡片详细配置参数、分组、图库图片上传与查询、备份与版本接口；卡片创建、更新和批量更新支持指定 `sort` 排序值，卡片详情返回当前排序值；设置页支持 v1/v2 接口地址切换与 v2 限流提示 [详见文档](/zh_cn/openapi/v2/)
- **分组管理**：支持按公开模式/全部模式隐藏分组，隐藏字段迁移为独立数据库列
- **首页 / 侧栏目录组件**：单分组模式支持滚动到顶/底部后继续滚动（鼠标滚轮或触屏滑动）切换分组
- **会话持久化**：登录会话支持持久化储存，重启后无需重新登录
- **命令行**：新增 `-import-share` 分享配置导入命令，三方集成后一键导入卡片数据 [详见文档](/zh_cn/usage/import_share_zip.html)；新增 `-v` 参数，仅输出当前版本号后退出（供桌面端壳读取）
- **桌面版**：新增服务套壳桌面版可执行文件（Windows、Mac、Linux），免命令行可视化配置和启动服务及自启设定
- **生态**：
    - 新增 OpenAPI V2 MCP [AI 助手玩转 使用说明](/zh_cn/usage/mcp.html)；
    - 微信小程序支持查看 Sun-Panel 最新资讯以及导航面板分组批量操作等功能 [详见](/zh_cn/openapi/v2/ecosystem.html#mini-program)

### 优化与安全
- **安全**：提升账号密码与登录信息的安全性，补齐账号与上传限制并定期清理冗余数据，**强烈建议更新**
- **导入导出**：修正分组背景字段并优化筛选性能
- **多语言**：更新弹窗打开选项的提示文案，搜索框占位符增加 `/` 快捷键提示，补齐各语言 v2 相关文案
- **构建与发布**：新增 Windows arm64 构建；发布包按平台选择压缩格式并供桌面版打包，降低发版 Artifact 占用并自动清理；Docker 基础镜像与 Go、Alpine 版本升级

### 修复（v2.0.2 遗留问题）
- **数据库 / MySQL**：修复 MySQL 环境下迁移后无法启动、部分卡片无法正常加启动的问题（感谢 @q群`小虎`、[#475](https://github.com/hslr-s/sun-panel/issues/475)）
- **系统监控**：修复使用 Redis 时部分场景导致监控异常的问题
- **卡片与分组管理**：禁止图标地址存储 base64 图片数据；仅在唯一名称非空时校验重名；修复重复打开分组编辑弹窗表单为空、排序失败误报成功、请求失败 loading 不消失的问题
- **微应用窗口**：修复窗口尺寸配置异步加载导致系统默认方式打开时部分功能不可用的问题

### 其他
- MCP 更新至 v1.0.3
- 浏览器扩展更新 v0.1.7-beta [更新日志](/zh_cn/browser_extension/update_log.html)
- 诸多细节优化

## v2.0.2 <Badge type="tip" text="2026-11-26" /> {#v2.0.2}

::: warning V2 正式版升级必读
- 可直接采用直接升级到 v2 版本，不会丢失数据，但是避免意外情况建议先使用 V1 导出的备份包或手动备份挂载目录
- 升级后如何回退到 v1 ,请参考 [回退到 v1 版本](/zh_cn/faq/faq.html#v2_rollback_v1)
- 更多可见 [更新教程及版本说明](/zh_cn/faq/faq.html)
:::

> 感谢v2**微应用初期参与开发测试**微应用的小伙伴 `@Madrays`,[`@YM与末`](https://appstore.sun-panel.top/author/3),[`@xx77xx`](https://appstore.sun-panel.top/author/17),[`@xiaodong`](https://appstore.sun-panel.top/author/5),[`@潘潘`](https://appstore.sun-panel.top/author/17),[`@ddapan`](https://appstore.sun-panel.top/author/7)
>
> 感谢参与图标与布局设计以及开发了数款优质微应用的 [`@liteyais`](https://appstore.sun-panel.top/author/17)
>
> 感谢应用商店的每一位开发者 [`@wm88990`](https://appstore.sun-panel.top/author/4),[`@浮生`](https://appstore.sun-panel.top/author/8),[`@Corelift`](https://appstore.sun-panel.top/author/10),[`@gjhlmy`](https://appstore.sun-panel.top/author/11),[`@trae-小茗同学`](https://appstore.sun-panel.top/author/16),[`@周三岁`](https://appstore.sun-panel.top/author/18),[`@Cheering`](https://appstore.sun-panel.top/author/19),[`@anyi`](https://appstore.sun-panel.top/author/22),[`@千羽凛`](https://appstore.sun-panel.top/author/23),[`@hehe9011`](https://appstore.sun-panel.top/author/25),[`@guzian`](https://appstore.sun-panel.top/author/26),[`@Neko`](https://appstore.sun-panel.top/author/27),[`@优淳`](https://appstore.sun-panel.top/author/29) 的支持与奉献
> 
> 感谢所有参与测试的小伙伴和提出建议和提出 BUG 的小伙伴

### 🏠 V2 全新架构 {#v2-architecture}

- **[新增]** 重构导航页面布局：单支持不同尺寸卡片混用（1x1/1x2/2x1/2x2/2x4/1x屏宽）、跨分组拖拽。手机端布局完美适配
- **[新增]** 优化首屏加载速度、主题与桌面组件**圆角**样式
- **[新增]** 在中文、英文的基础上新增更多语言支持（繁体中文、日语、韩语、俄语、法语、西班牙语）
- **[新增]** 优化 Docker 卡片状态显示，支持 2x2 风格卡片，支持显示容器试试网络状态
- **[新增]** 系统状态采用微应用小部件方案来实现

### 🧩 微应用 / 小部件 {#v2-micro-app}

- **[新增]** 全新微应用 / 小部件框架：支持灵活安装、卸载、清除数据、检查更新与版本升级，并且部分支持快捷启动
- **[新增]** 适配微应用商店：海量微应用都可以在应用商店安装

### 🎬 视频壁纸 {#v2-video-wallpaper}

- **[新增]** 支持任意上传视频壁纸作为背景，让你的导航页**更酷炫**，不单调

### 🌐 智能网选选择 <Badge type="warning" text="BETA" /> {#v2-smart-network}

- **[新增]** 采用自定义识别规则方案
    - 实现原理：优先按照规则逐行匹配当前导航页访问的地址，每行为一组，当某组匹配成功。将会按照此组规则匹配图标卡片下的地址（内网地址、所有自定义地址），点击图标后优先跳转第一个成功匹配的地址，若无成功匹配的地址将跳转默认地址。

### 🔗 卡片自定义地址 {#v2-custom-address}

- **场景 1**：当有多个网段的内网环境，搭配**智能网选选择**功能，可根据当前导航页访问地址智能识别打开地址
- **场景 2**：可作为多文件夹功能使用，右键点击图标可以看到所有填入的地址，可以分别使用本窗口打开、新窗口打开、页面内弹窗打开（iframe，需要三方网站支持）

### 📑 侧栏目录导航组件 {#v2-toc}

- **[新增]** 移植 v1 的 JS 侧栏目录组件，并增加支持单分组模式，页面上仅显示选中的分组

### 🐳 Docker 管理器 {#v2-docker}

- 采用卡片布局，手机端更友好的显示

### 📦 配置导入导出/分享 {#v2-import-export}

- **[增强]** 全新导入导出（分享）功能：采用 .zip 分享文件与选择性导入卡片绑定的图库图标文件。
    - 选择分组导入导出
    - 导出文件可供其他部分微应用导入使用
    - 支持非同一套搭建项目，可导入导出，分享给好友更方便

### 💾 备份 {#v2-backup}

- **[修复]** v1 部分情况下无法创建备份和恢复失败的问题

### ⚙️ 系统 / 其他 {#v2-other}

- **[新增]** 图库支持批量删除
- **[增强]** 全新自定义代码片段管理器与代码片段市场入口
- **[新增]** 首次全新运行支持通过环境变量 `SUN_PANEL_ADMIN_USERNAME`、`SUN_PANEL_ADMIN_PASSWORD` 创建管理员账号
- **[新增]** 登录失败后展示"忘记密码？"引导
- **[新增]** 新增 Mac 端（arm64/amd64）二进制支持，采用纯 Go SQLite 库
- **[新增]** 普通卡片新增备注功能，可以把一些需要容易忘记的内容，写在上面。**如果使用了自定义代码和微应用，不建议写账号密码**
- **[优化]** 诸多细节优化与稳定性提升


## v1.8.1 <Badge type="tip" text="2025-12-31" /> {#v1.8.1}

- **首页项目卡片**
    - [新增] 顶部新增加载条。此加载状态与数据接口绑定，与缓存数据是否加载完毕无关（如已开启卡片缓存开关，可能会看到卡片从缓存加载完成，但是加载条还未结束的场景）。
    - [新增] 卡片右键菜单增加图标
    - [新增] docker 卡片右键菜单重启容器功能
    - [优化] 项目卡片整体加载速度，并减少接口调用
    - [优化] docker卡片优化状态加载速度，并减少接口调用`大优化`
    - [优化] 更合理分配项目卡片本地缓存空间
    - [修复] 因docker容器卡片过多导致页面严重卡顿多的bug
- **Docker 管理器**
    - [新增] 刷新按钮
    - [优化] 提升状态加载速度
- **OpenAPI**
    - [修复] `/item/update` 只修改部分参数会导致原有`iconUrl`(图标地址)参数丢失的bug [感谢B站大佬`AI老G`提出]
- **其他**
    - 项目域名后输入路径`/clear`,可进入清理本地缓存数据，清理数据后需要重启登录，一般出现异常的时候使用



## v1.8.0 <Badge type="tip" text="2025-10-28" /> {#v1.8.0}

- **搜索栏组件**
  - 搜索引擎支持排序

- **项目图标卡片**
    - [新增] 右键菜单显示所有已填入的地址（目前为：默认地址/内网地址，后期可能增加更多自定义类型的地址），并且支持以不同形态一键打开（新窗口打开、当前页面小窗口打开、当前页面直接打开）
    - [删除] 右键菜单显示当前网络环境相反的地址打开功能

- **迁移、备份** `PRO`
  - 管理账号可以备份整个项目的重要数据包含所有账号上传的图标与壁纸、账号配置、数据库、自定义样式目录（不含单独使用了mysql数据库的数据） [更多及重要说明](/zh_cn/usage/backup.md)

- **图库、公共图库**
  - **图库（原上传文件管理）**
    - 极致优化，提升整体图片列表的加载速度，支持按分类（图标，壁纸）查看
    - 上传图片，并支持批量按图片分类（图标，壁纸）上传
    - 简易图床，可复制链接到外部使用
    - 快捷选择，所有可以上传图标、壁纸处支持从图库中选择图片
  - **支持公共图库 `PRO`**
    - 可实现图库的所有的功能
    - 仅管理账号可上传图片，提供给所有账号在所需处选择使用
   
- **网络环境切换组件**
    > 由于开启自动选择功能，会出现一些已知问题，如果后期没有好的解决方案，将取消自动选择卡片地址打开功能 [[已知问题说明](https://github.com/hslr-s/sun-panel/discussions/345)]
    - [优化] 开启自动选择功能后，增加一些现有问题的提示

- **其他**
  - [增加] 关于页面快速点击 logo 5次，在浏览器控制台（快捷键 F12）打印运行信息（可以看到二进制可执行文件信息等，仅限管理账号点击有效）
  - [优化] 分组排序样式效果
  - [优化] 部分系统内置应用及功能的提示
  - [优化] 账号长度限制改为至少两个字符
  - [修复] 硬盘和内存卡片的空闲数据，小数点精度不准的问题
  - [修复] 启动后命令行和日志在没有错误，但是产生一个报错的BUG
  - [修复] 删除唯一管理账号时拦截失败的BUG


## v1.7.0 <Badge type="tip" text="2025-03-26" /> {#v1.7.0}

- **系统状态组件**

    - [增加] 单击卡片**内容**查看详细信息(如：CPU，硬盘，内存使用信息)，原点击编辑功能移动到右键菜单中
    - [优化] CPU 状态取值，改为取所有 CPU 的平均值
    - [修复] 编辑窗口在小屏幕会超出可视区域展示不友好的问题
    - [修复] 详情模式在部分尺寸屏幕下，进度条总长度没有100%显示的问题，以及某些情况下因文字过多导致进度条变形问题

- **个性化设置**

    - [新增] 增加导航页logo、时钟是否显示的开关，在“个性化设置”操作

- **图标项目卡片**

    - [新增] 当添加的网站获取到多个图标时，支持让用户选择
    - [新增] 智能选择内网地址和默认地址打开 `BETA`
    - [优化] 简化操作逻辑，点击添加时默认为普通卡片，部分不常用功能进行隐藏，可以点击`更多选项`编辑隐藏项
    - [优化] 支持在内置应用启动器和docker管理器中快速创建内置应用卡片和docker容器卡片
    - [优化] 卡片编辑整体样式调整
    - [修复] 内置应用卡片排序互换位置之后，因缓存，打开仍是换位置之前的内置引用的问题


- **docker管理、docker容器卡片、docker权限**
    - [新增] 不再对账号角色为‘普通’ 的账号开放，普通账号无法查看容器列表和管理容器
    - [新增] 账号角色为‘普通’的账号，不再支持新添加 docker 类型的卡片，已经添加的 docker 卡片仍支持状态显示，不支持开关容器
    - [优化] docker 卡片在没有填入任何地址的时候，点击将不跳转页面

- **原生`https`支持**
    
    https 默认端口为：3003，如需修改在项目配置文件(`conf/conf.ini`) 中配置，证书配置项`[cert]`，旧版本升级到此版本，参考 [启用HTTPS](/zh_cn/advanced/https)

- **全局站点设置**

    - [优化] 修改站点标题和ico图标保存后刷新及时生效，并且标题不再闪烁Sun-Panel字样

- **OpenAPI开放接口**

    - [新增] 卡片分组相关接口：创建分组接口、获取分组列表接口、获取分组详情接口
    - [新增] 添加项目卡片支持参数支持：保存图片到项目本地、绑定分组ID或唯一名字（Sun-Panel BE 浏览器扩展已经跟进此 API 支持）
    - [新增] 获取当前自托管的 Sun-Panel 版本号（一般用于连通测试）
    - [优化] 修改项目卡片信息不修改的参数可以不传


- **其他** 

    - [新增] 上传图标/图片会自动根据上传的位置进行分类，项目图标、壁纸等，为以后开发图片选择器做准备
    - [新增] web根目录支持存放其他文件或者文件夹支持访问，例如：`robots.txt`等文件，存放后需要重启项目生效 (建议来自：[#151](https://github.com/hslr-s/sun-panel/issues/151))
    - [优化] 登录验证码为中文输入法的时候回车直接跳转的问题
    - [优化] 登录页当已经为登录状态进入登录页面直接跳转到首页
    - [优化] 一些提示信息
    - [优化] 更新日志支持区分 beta 与正式版本
    - [修复] 某些情况下页面超出可视范围 `(感谢Q群：Mr.Huang提出并帮助调试)`


## v1.6.1 <Badge type="tip" text="2024-12-23" /> {#v1.6.1}

> [!CAUTION] 重要说明
> 1. docker版本从 `v1.3.0` 及之前升级到此版本前请务必先阅读 [更新说明](https://github.com/hslr-s/sun-panel/discussions/98)
> 2. 如果要在容器中查看docker状态，挂载时需加：`-v /var/run/docker.sock:/var/run/docker.sock` （部分设备可能不支持）
> 3. 如果更新后出现任何异常请尝试强制刷新页面（ctrl+shift+R），如果无法解决可以尝试清除浏览器缓存（ctrl+shift+del）

- [优化] 因网络原因、图标卡片过多导致卡片首次加载延迟的问题



## v1.6.0 <Badge type="tip" text="2024-11-10" />

<div class="badge-box">

视频说明：

[![Bilibili](https://img.shields.io/badge/Bilibili-123456?logo=bilibili&logoColor=fff&labelColor=fb7299)](https://www.bilibili.com/video/BV1Xem6YZEmz/)
[![YouTube](https://img.shields.io/badge/YouTube-123456?logo=youtube&labelColor=ff0000)](https://youtu.be/lhnZvxGosVI)

</div>

> [!CAUTION] 重要说明
> 1. docker版本从 `v1.3.0` 及之前升级到此版本前请务必先阅读 [更新说明](https://github.com/hslr-s/sun-panel/discussions/98)
> 2. 如果要在容器中查看docker状态，挂载时需加：`-v /var/run/docker.sock:/var/run/docker.sock` （部分设备可能不支持）
> 3. 如果更新后出现任何异常请尝试强制刷新页面（ctrl+shift+R），如果无法解决可以尝试清除浏览器缓存（ctrl+shift+del）

- [增加] 多账号切换功能 (`应用启动器` - `我的信息` - `已登录账号` - `添加其他账号`，当已登录账号大于一个的时候，导航页右上角会显示 ‘切换按钮’ )
- [增加] 重构内置弹窗页面-支持拖拽移动、改变尺寸，多窗口显示，移动端全屏显示
- [增加] 登录验证码功能 `PRO`
- [增加] 导航页面按下键盘 “/” 键可以快速聚焦到搜索栏
- [增加] docker管理器支持按'状态'列排序
- [优化] 应用启动器-应用加载失败页面增加 '返回到登录页面' 按钮
- [优化] 公开模式下隐藏搜索引擎的 '设置' 按钮
- [修复] 重置配置文件异常的问题
- **docker卡片**
    - [优化] 原loading层仅在操作（启动、关闭）容器的时候显示
    - [修复] 编辑卡片之后所有的修改未及时生效
- **开发相关**
    - [优化] 项目卡片 增加唯一id属性 命名规则为 `item-card-name-xx` （xx 为卡片设置中的唯一标识）




## v1.5.3 <Badge type="tip" text="2024-09-30" />

> [!CAUTION] 版本说明
> 此版本为 `v1.5.2` 的修复Bug版本，不包含 `v1.6.0-betaXX` 的新功能。如果已经升级到了 `v1.6.0-betaXX` ，避免出现未知的问题，不推荐降级到此版本。

> [!CAUTION] 重要说明
> 1. docker版本从 `v1.3.0` 及之前升级到此版本前请务必先阅读 [更新说明](https://github.com/hslr-s/sun-panel/discussions/98)
> 2. 如果要在容器中查看docker状态，挂载时需加：`-v /var/run/docker.sock:/var/run/docker.sock` （部分设备可能不支持）

- [修复] Docker管理器 分页下开启关闭容器控制串页、异常的问题
- [优化] Docker管理器 容器启动失败错误原因提醒
- [优化] Docker管理器 取消分页并支持按容器名称排序
- [优化] Docker管理器 页面优化

## v1.5.2 <Badge type="tip" text="2024-08-28" />

<div class="badge-box">

视频说明：

[![Bilibili](https://img.shields.io/badge/Bilibili-123456?logo=bilibili&logoColor=fff&labelColor=fb7299)](https://www.bilibili.com/video/BV1bpHYeXEx1/)
[![YouTube](https://img.shields.io/badge/YouTube-123456?logo=youtube&labelColor=ff0000)](https://youtu.be/ioB0YvQUyz4?si=xsTFpkDnNuhiPX0f)

</div>

> [!CAUTION] 重要说明
> 1. docker版本从 `v1.3.0` 及之前升级到此版本前请务必先阅读 [更新说明](https://github.com/hslr-s/sun-panel/discussions/98)
> 2. 如果要在容器中查看docker状态，挂载时需加：`-v /var/run/docker.sock:/var/run/docker.sock` （部分设备可能不支持）

- [增强] 自定义页脚支持 `<script>` js的代码和引用外部js文件
- [增强] docker 容器列表在部分设备上加载速度
- [增强] 项目卡片数据支持本地缓存，提升加载过程
- [增强] 公开模式下可以切换搜索引擎（仅限当次访问有效，页面刷新后恢复原搜索引擎）
- [优化] 在 `iframe` 框架中本页打开时，将使用父窗口打开
- [优化] docker 管理器样式、移动端显示效果
- [优化] docker 卡片绑定的容器在更新后会自动匹配更新同名容器（为安全考虑，仅在登录状态下生效）
- [优化] 一些细节更新
- [修复] 搜索栏在 Mac OS 下 Safari 浏览器中文输入兼容性问题

---

- [JS插件] [侧栏目录插件](https://github.com/hslr-s/sun-panel-js-plugins/tree/master/toc) （需自行安装）


## v1.5.1 <Badge type="tip" text="2024-07-12" />



<div class="badge-box">

视频说明：

[![Bilibili](https://img.shields.io/badge/Bilibili-123456?logo=bilibili&logoColor=fff&labelColor=fb7299)](https://www.bilibili.com/video/BV1A6421f7Gy/)
[![YouTube](https://img.shields.io/badge/YouTube-123456?logo=youtube&labelColor=ff0000)](https://youtu.be/74GcQ7Z9mZM?si=3qKYE418vi_MoiVP)

</div>


> [!CAUTION] 重要说明
> 1. docker版本从 `v1.3.0` 及之前升级到此版本前请务必先阅读 [更新说明](https://github.com/hslr-s/sun-panel/discussions/98)
> 2. 如果要在容器中查看docker状态，挂载时需加：`-v /var/run/docker.sock:/var/run/docker.sock` （部分设备可能不支持）

- `v1.5.0` 所有功能
- [修复] 普通图标卡片因鼠标中键新窗打开地址导致无法拖动排序
- [修复] 风格设置搜索栏组件默认文字颜色为空的问题


## v1.5.0 <Badge type="tip" text="2024-07-11" />

<div class="badge-box">

视频说明：
[![Bilibili](https://img.shields.io/badge/Bilibili-123456?logo=bilibili&logoColor=fff&labelColor=fb7299)](https://www.bilibili.com/video/BV1A6421f7Gy/)
[![YouTube](https://img.shields.io/badge/YouTube-123456?logo=youtube&labelColor=ff0000)](https://youtu.be/74GcQ7Z9mZM?si=3qKYE418vi_MoiVP)

</div>

> [!CAUTION] 重要说明
> 1. docker版本从 `v1.3.0` 及之前升级到此版本前请务必先阅读 [更新说明](https://github.com/hslr-s/sun-panel/discussions/98)
> 2. 如果要在容器中查看docker状态，挂载时需加：`-v /var/run/docker.sock:/var/run/docker.sock` （部分设备可能不支持）

- [新增] 简单的 docker 管理器（非 `PRO` 可查看状态，不可控制开启和关闭容器）
- [新增] 重构图标卡片，增加 docker 应用和内置应用图标卡片
- [新增] 搜索框组件 
    - 样式自定义
    - 支持增加自定义搜索引擎（非 `PRO` 支持额外创建两个）([常用搜索引擎及图标](https://pan.quark.cn/s/fab31d6b6274))
- [新增] 在线检查新版本（不支持在线升级）
- [新增] 卡片编辑窗口支持删除卡片
- [新增] 隐藏所有的 PRO 功能徽章以及说明的开关 `PRO`
- [新增] 系统状态->磁盘卡片 自定义显示标题
- [新增] 鼠标中键新窗口打开项目卡片的地址
- [美化] 鼠标悬浮在图标卡片上，跟随背景色模拟发光效果
- [优化] 分组风格支持独立设置，并可以设置公开模式隐藏
- [优化] 启动器等部分窗口支持拖拽移动
- [优化] 可在配置文件配置登录过期时长（并将原72小时过期改为168小时，仍延续自动续期机制）[参考说明](../faq/faq.html)
- [修复] `v1.5.0-beta24-07-03` 系统状态磁盘小图卡片不显示自定义标题 
- [修复] 上传文件管理删除文件失败的问题
- [其他] 项目卡片分组新增唯一标识，并在导航页分组样式的class类体现，配合自定义页脚、css、js可以实现更灵活的功能和丰富的样式 [更多说明](../advanced/landscap.md)
- [其他] 更多可以参考之前 **v1.5.0-beta\*** 版本更新日志


## v1.4.0 <Badge type="tip" text="2024-04-26" />

> [!CAUTION] 重要说明
> 从v1.3.0及之前升级到此版本前请 **认真备份** 数据❗❗❗此版本简化了docker挂载目录，但是仍然兼容旧版本的路径挂载方式。如果您是docker用户想尝试最新的挂载方式，请务必先阅读[更新说明](https://github.com/hslr-s/sun-panel/discussions/98)（文章下面有中文版本说明）

- [新增] OpenAPI开放接口`beta功能`，开发者可以通过调用API接口来实现一些功能 ([文档说明](/zh_cn/openapi/v1/apis.html))
- [新增] 全局站点设置：自定义站点标题 `PRO`、自定义站点图标 `PRO`、自定义登录页面背景图
- [新增] 在线编辑全局自定义 index.js 和 index.css 文件 `PRO`（非PRO用户依旧可以从程序安装目录中修改）
- [新增] 背景图支持heic、avif格式上传 [ [#77](https://github.com/hslr-s/sun-panel/issues/77) ]（仅对avif进行测试了）
- [修复] `v1.4.0-beta24-04-12` 旧版用户升级不兼容在线编辑js、css的问题
- [优化] 禁用referrer 。解决部分网站跳转后（例：qBittorrent）无法打开 [[#64](https://github.com/hslr-s/sun-panel/issues/64), [#127](https://github.com/hslr-s/sun-panel/issues/127)]
- [优化] 获取三方网站图标
- [优化] 编辑项目时网址检测未以 `http/https` 开头并进行提醒
- [优化] 修改系统状态[详情图标]显示格式，包含硬盘和内存的信息格式[已使用量/总量]
- [其他] docker版本精简挂载目录为一个 `./conf` 具体参考（[说明](https://github.com/hslr-s/sun-panel/discussions/98)） [ [#45](https://github.com/hslr-s/sun-panel/issues/45) ]
- [其他] 更多可以参考之前 **v1.4.0-beta\*** 版本更新日志


## v1.3.0 <Badge type="tip" text="2024-01-30" />

> 支持上个正式版本直接升级无需特殊处理

- [新增] 国际化适配（增加英文支持）
- [新增] 系统状态模块（支持CPU、内存、磁盘）
- [新增] 深色模式适配
- [新增] 网络模式切换按钮显示开关
- [新增] **全局** 自定义JS和CSS（实验性功能，后期可能调整）[参考说明](../advanced/custom_js_css.md)
- [新增] **账号** 自定义页脚 [备案号示例](../usage/custom_footer.md)
- [新增] 自定义壁纸的图片地址
- [优化] 优化搜索框样式(增加css hover效果，改善翻译) [#62](https://github.com/hslr-s/sun-panel/pull/62) (By[Tang Jing Hang](https://github.com/keyboardreamer))
- [优化] 获取站点图标缓存到服务器，可以在上传文件中管理 [#74](https://github.com/hslr-s/sun-panel/issues/74)
- [优化] 登录过期提示消息过多的问题
- [优化] 搜索栏支持快捷键 `Esc` 清空关键字
- [其他] 更多可以参考之前 **v1.3.0-beta\*** 版本更新日志


## v1.2.1 <Badge type="tip" text="2023-12-28" />

- [新增] 增加最大宽度设置、左右边距设置
- [优化] 上传文件管理空白增加提示
- [优化] 分组标题增加阴影
- [修复] 刷新后掉登录
- [修复] 无法获取图标部分网站图标


## v1.2.0 <Badge type="tip" text="2023-12-28" />

> 包含`1.2.0-beta*`版本更新内容，支持上个正式版本直接升级无需特殊处理

**(从v1.1.0升级的登录后刷新后掉登录的，需要手动退出一下，再次登录恢复正常)**

- [新增] 添加网站图标支持获取非标准路径图标地址
- [优化] 优化导入导出提示语，文件管理加loading
- [修复] beta23-12-20：未开启快捷图标搜索，仍能搜索
- [修复] beta23-12-20：上传文件管理url地址bug

## v1.1.0
> 支持上个版本直接升级无需特殊处理

- [新增] 增加分组，拖拽排序
- [新增] 搜索框
- [新增] 应用图标支持URL外链
- [新增] 图标支持纯透明
- [新增] 壁纸背景增加遮罩设置
- [新增] 右键菜单新增打开局域网或者互联网地址
- [优化] 网址输入框增加https/http提示
- [优化] 小图标模式，鼠标悬浮显示详情，支持隐藏图标标题
- [优化] 详情图标样式，支持隐藏描述信息
- [优化] 添加用户密码时限制字符
- [其他] 新增arm版本docker支持。[DockerHub](https://hub.docker.com/r/hslr/sun-panel)直接拉取即可
- [其他] 新增多平台二进制文件运行。[Releases](https://github.com/hslr-s/sun-panel/releases)

<style>

.badge-box {
    display: flex;
    align-items: center;
}


.badge-box p{
    margin:0;
    display: flex;
    align-items: center;
}

</style>
