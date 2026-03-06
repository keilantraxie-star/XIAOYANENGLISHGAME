Vercel 发布与后续更新教程（极简版）

一、首次发布
1. 把本文件夹上传到 GitHub 新仓库
2. 登录 Vercel
3. 点击 Add New -> Project
4. 选择你的 GitHub 仓库并导入
5. Framework Preset 选 Other
6. Build Command 留空
7. Output Directory 留空
8. 点击 Deploy

二、后续更新（正式链接不需要重新发）
1. 修改 index.html
2. 提交并 push 到 GitHub 主分支
3. Vercel 会自动重新部署
4. 正式域名继续沿用同一个生产链接

三、建议工作流
- 主分支 main：正式版本
- 其他分支：预览版本
- 想先预览就开新分支提交
- 确认没问题再合并到 main

四、这次包内文件
- index.html：网页主文件
- vercel.json：Vercel 配置
- README.txt：本说明
