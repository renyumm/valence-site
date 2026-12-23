# VALENCE Site

VALENCE 企业级 AI 智能协作与专业工作台（及 ION · VALENCE · REACTOR 三产品体系）官方展示站。

## 2026-12-23 更新概览

- **对齐 `Valence v1.6.12` / `Windows v0.4.59` 最新宣讲双稿**：保留深色科技感视觉基调与 `ION · VALENCE · REACTOR` 三产品格局，突出已全线投产的 7 大签名专业工作台、企业自研 MCP 沙盒、Windows 本机离线脱敏保护、四道安全合规底线与 **2 周真实试点**路径。
- **零外链阻塞**：移除 Google Fonts 外部请求，采用系统无延迟字体栈；全部实机截图与 14 页最新 CIO 推介手册均已转为高清 WebP，内嵌最新 PDF（`assets/brochure/VALENCE-brochure.pdf`）。
- **国内留资与兜底**：联系弹窗支持 `hello@valence.chat` 一键复制、FormSubmit AJAX 投递至 `strrenyumm@gmail.com`，并内置网络失败时的一键 `mailto:` 客户端兜底。

## 本地预览

```bash
python3 -m http.server 8080
```

访问 `http://127.0.0.1:8080`。追加 `?lang=en` 可直接预览英文页面。

## 资产目录

- `assets/screens/`：12 张零客户泄漏的 Valence 真机实拍 WebP 截图（主协作空间、实验台画廊与自研沙盒、N01–N09 七大专业工作台、Windows 本机离线脱敏、零代码白标与离线商业授权）。
- `assets/brochure/`：最新 14 页 CIO 推介手册逐页 WebP（`page-01.webp`–`page-14.webp`）及完整 PDF（`VALENCE-brochure.pdf`）。
- `assets/og-cover.jpg`：社交媒体与微信分享卡片封面图（`1200×630`）。

## 容器部署

```bash
podman build --no-cache -t valence-site:latest .
podman rm -f valence-site 2>/dev/null || true
podman run -d --name valence-site --restart=always \
  -p 127.0.0.1:8080:80 \
  valence-site:latest
```
