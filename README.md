# Web Demos

前端交互 Demo 集合，均为可直接用浏览器打开的单文件 HTML。

| Demo | 文件 | 说明 |
| --- | --- | --- |
| Liquid Glass | [`liquid-glass-demo.html`](liquid-glass-demo.html) | 仿 Apple 液态玻璃效果，包含 SVG 折射、色散、高光与弹性动画。 |
| Google Antigravity 3D 粒子交互 | [`antigravity-3d-particles.html`](antigravity-3d-particles.html) | 3D 粒子失重交互体验；页面通过 CDN 加载 Tailwind CSS 和 Inter 字体。 |

## 运行方式

直接用 Chrome、Edge 或其他现代浏览器打开对应 HTML 文件即可。

```bash
# 例如在当前目录启动本地静态服务
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/liquid-glass-demo.html` 或 `http://localhost:8000/antigravity-3d-particles.html`。
