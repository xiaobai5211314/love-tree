# 爱心树 项目规范与架构 (AGENTS.md)

## 1. 项目定位与服务信息
- **项目名称**：爱心树 · 恋爱时光纪念馆
- **线上访问路径**：`https://love.21212121.xyz/tree/`（作为《如何与女生相处》站点特设的浪漫彩蛋子入口）
- **技术栈**：HTML5 Canvas / Jscex / jQuery / CSS3
- **静态资产 CDN 加速**：
  - 前端依赖库（jQuery、Jscex 体系全套脚本与样式）已托管至又拍云 CDN：`https://guzhicdn.21212121.xyz/asite/assets/vendor/love_tree/`。
  - 背景音频大文件（`520.mp3`，2.84MB）已迁移至又拍云对象存储：`https://guzhicdn.21212121.xyz/asite/assets/audio/520.mp3`，杜绝播放器占用腾讯云服务器出网带宽。
- **生产服务器根目录**：`/www/wwwroot/love.21212121.xyz/tree/`
- **自动化部署**：通过 GitHub Actions 联动，代码提交至 `main` 分支后自动同步至生产环境。

## 2. 核心架构与功能说明
HTML5 Canvas 动态绽放爱心树与恋爱相伴时光计时器（自 2019-05-20 起），支持手机端动态缩放与触控交互。
左上角集成统一高质感半透明玻璃态品牌胶囊导航（`xb-brand-pill-container`），提供指向个人主博客（`https://21212121.xyz`）、站群全景导航（`https://nav.21212121.xyz`）以及女生相处指南主站（`https://love.21212121.xyz`）的无缝直达能力。

## 3. 规范与维护约定
- **单一规则源**：遵循本 `AGENTS.md`，严禁新增冗余规则文件。
- **自适应要求**：必须保持移动端（竖屏/横屏）与桌面端良好排版，触控目标不小于 44px。
- **整洁契约**：禁止提交备份脚本（*.bak、*.old），提交前确保本地与线上代码同步。

## 4. 相关文档
- [README.md](./README.md)
