# 小小步 v1.0

一个奶油色、浅粉、浅绿风格的生活习惯与工作任务打卡 PWA。

## 功能
- 生活习惯 / 工作任务分类
- 点击打卡、取消打卡
- 新增、编辑、删除项目
- 查看与补记历史日期
- 月历、连续打卡、本月完成数和完成率
- 浏览器本地保存（localStorage）
- JSON 导出与导入备份
- PWA 安装及离线使用

## 最简单的试用方式（Windows）
双击 `index.html`，用 Edge 或 Chrome 打开。打卡记录会保存在这个浏览器中。

## 正式跨设备使用
PWA 安装和离线缓存需要通过 HTTPS 网站访问。可把本文件夹部署到任意静态网站托管平台（GitHub Pages、Netlify、Vercel 等）。

- Windows：用 Edge/Chrome 打开网址，点击地址栏中的“安装应用”。
- iPhone/iPad：用 Safari 打开网址，点“分享” → “添加到主屏幕”。

## 数据说明
v1 不包含账号和云同步。Windows 与 iPhone/iPad 的记录不会自动同步；请在“我的”中导出 JSON 备份，再在另一台设备导入。

## 本地开发预览
在本目录运行：

```bash
python -m http.server 8080
```

然后打开 http://localhost:8080
