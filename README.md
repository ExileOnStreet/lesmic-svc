# 《悲惨世界》完整版同步试听站点（Les Misérables Full-Song SVC Sync Player）

这是一个完全独立、零外部依赖的静态站点包（共 17 个文件，单文件严格 `< 24 MB`），可直接推送至独立 GitHub 仓库并通过 GitHub Pages 部署。

## 包含内容

- `index.html`：默认深色模式的完整版（04:43.7）Audio-Master PLL 音画同步播放器与全音色客观指标表。
- `media/full_video_silent.mp4`：720p H.264 无声电影画面（`+faststart` 流式优化）。
- `media/audio/*.m4a`：统一平衡至 `-16.0 LUFS` 的 AAC-LC `128 kbps / 48 kHz` 立体声音轨（电影原声 + 筛选后的 SVC 混音音轨）。
- `.nojekyll`：禁用 Jekyll 处理，确保静态资源原样直出。

## 部署到独立 GitHub Pages 仓库

1. 在 GitHub 新建一个独立仓库（例如 `lesmis-svc`）。
2. 在本目录内初始化并推送到 GitHub：

```bash
git init -b main
git add .
git commit -m "Publish LesMis full-song SVC sync player"
git remote add origin https://github.com/<你的用户名>/lesmis-svc.git
git push -u origin main
```

3. 打开该 GitHub 仓库页面：**Settings → Pages → Build and deployment**：
   - **Source** 选择 **Deploy from a branch**
   - **Branch** 选择 **`main`** 与 **`/ (root)`**，点击 **Save**。
4. 约 1–2 分钟后即可通过 `https://<你的用户名>.github.io/lesmis-svc/` 访问。

## 本地静态预览

```bash
python3 -m http.server 8088
```

随后在浏览器打开 `http://127.0.0.1:8088/`。

## 版权与可见性提醒

原片视频与电影原声音频源自《悲惨世界》（*Les Misérables*, 2012, Universal Pictures）。在将本静态包上传至公开 GitHub Pages 仓库前，请自行评估公开可见性与版权合规风险。
