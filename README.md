# JADAN · 交互式 GitHub Pages 作品集

## 本版内容

作品集以「数芽 AI · 数学森林」为**主打产品**（教师端 × 学生端的端到端在线系统），并保留两个早期原型作为迭代前身。

| 文件 | 说明 |
|---|---|
| `index.html` | 首页：主打产品 + 精选项目 + 经历 + 关于 |
| `product.html` | **主打案例**：数芽 AI·数学森林，教师端 / 学生端双端展示 |
| `teacher.html` | 早期原型：班主任工作台（迭代前身） |
| `math.html` | 早期原型：森林数学探险（迭代前身） |
| `resume.html` | 在线简历 |
| `style.css` / `script.js` | 样式与导航脚本 |
| `assets/student-home.png` | 学生端真实界面截图 |
| `assets/admin-login.png` | 教师端登录入口真实截图 |
| `assets/teacher-dashboard.png` | 早期班主任工作台截图 |

## 关键实现说明（一定要看）

1. **交互区为什么用 iframe**：「数芽 AI·数学森林」是带后端的真实在线系统，后端 API 的跨域（CORS）白名单只允许产品自己的线上域名，GitHub Pages 域名无法直连；而云端页面本身允许被 iframe 嵌入。所以 `product.html` 里嵌入的是**真实运行的线上应用**，访客能真实操作学生端、看到教师端登录页。这不是把源码搬到 GitHub Pages 直接跑——那样会因跨域失败。
2. **线上产品地址**：
   - 学生端：<https://organic-monkey-d9gjgibpm458b34e5-1552294126.tcloudbaseapp.com/>
   - 教师端：<https://organic-monkey-d9gjgibpm458b34e5-1552294126.tcloudbaseapp.com/admin.html>（需账号登录）
3. **教师端演示账号**：作品集不公开账号密码。访客如需完整体验教师端，请通过页面邮箱联系作者开通只读演示账号。
4. **早期原型的 AI 待办**：`teacher.html` 内嵌的 `teacher-demo.html` 用的是本地规则模拟器，不调用大模型；GitHub Pages 也无法运行 Node/Python 后端。已在页面标注，不声称真实 AI 调用。
5. **隐私**：学生以班级 + 学号匿名标识，不采集真实姓名与联系方式；作品集不展示任何真实学生数据，截图均为演示内容。

## 发布到 GitHub Pages

1. 建立仓库 `你的GitHub用户名.github.io`（Public）。
2. 把本目录**全部文件上传到仓库根目录**（含 `assets/` 文件夹）。
3. 仓库 Settings → Pages → Source: Deploy from a branch → `main` → `/(root)` → Save。
4. 访问 `https://你的GitHub用户名.github.io/`，点击项目卡片验证；重点确认 `product.html` 的两个 iframe 能加载线上应用。

> 说明：若线上应用日后加了 `X-Frame-Options` 或 CSP `frame-ancestors` 禁止嵌入，作品集里的 iframe 会变空白，此时页面上的「全屏打开」链接仍可用。是否允许嵌入由线上站点决定，作品集无法控制。

## 字体与 CDN

作品集样式不依赖海外字体 CDN 时会使用系统字体回退；如需统一视觉，可自行把字体文件放入本地并改用 `@font-face`。
