# 念头 V0.1（PWA）

一个以语音/文字为入口的个人念头花园。当前版本不接入 AI、不使用云端账号；文字与录音保存在当前设备浏览器的 IndexedDB 中。

## 功能
- 语音录制并保存音频（需要 HTTPS 和麦克风权限）
- 手动录入文字、标题、分类和标签
- 念头列表、分类筛选和关键词搜索
- 对历史念头追加生长记录
- 手动关联两个念头
- JSON 导出/导入（当前 JSON 备份不包含音频）

## 部署到 iPhone 的推荐方式：GitHub Pages
1. 在电脑上解压 `niantou_v01.zip`。
2. 登录 GitHub，新建一个 Public repository，例如 `niantou`。
3. 将本项目中的 `index.html`、`styles.css`、`app.js`、`manifest.webmanifest`、`sw.js`、`icons/` 上传到仓库根目录（不要只上传 zip）。
4. 打开仓库 Settings → Pages。
5. 在 Build and deployment 中选择 `Deploy from a branch`，Branch 选择 `main`，文件夹选择 `/ (root)`，保存。
6. 等待 GitHub Pages 发布，访问类似 `https://你的用户名.github.io/niantou/` 的网址。
7. 用 iPhone 的 Safari 打开该网址 → 点底部分享按钮 → 选择“添加到主屏幕” → 添加。
8. 从主屏幕打开“念头”。首次录音时允许 Safari 使用麦克风。

## 重要说明
- 必须通过 HTTPS 网站打开，不能直接双击本地 HTML 文件，否则 PWA/录音能力可能不可用。
- 当前数据仅保存在安装时使用的浏览器站点存储中。不要清理 Safari 网站数据；建议定期在“我的”页面导出 JSON 备份。
- JSON 备份不包含音频文件；录音目前保存在本机浏览器数据库中。
- iOS 对网页录音、后台运行和存储有系统限制。录音时请保持页面在前台，不要锁屏或切换应用。
- V0.1 暂不支持云同步、AI 自动转写、Apple Watch 原生录音、账号登录。
- 生产使用前建议设置私有 GitHub 仓库或使用其他可信 HTTPS 静态托管；公开仓库中的源代码不含你的个人记录。
