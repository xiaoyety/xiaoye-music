# 博客个人音乐插件

在博客左下角嵌入小叶的音乐播放器。点击侧边箭头展开，支持歌单、切歌、进度、音量、滚动歌词和播放记忆。

[主页演示](https://xiaoyety-github-io.vercel.app/) · [独立音乐页](https://xiaoyety-github-io.vercel.app/music)

## 一行嵌入

把下面的代码加到允许自定义 JavaScript 的 HTML 页面中，无需 jQuery。

```html
<script defer src="https://xiaoyety-github-io.vercel.app/music/dock.js"></script>
```

该地址加载小叶托管的播放器和歌单。点击播放才会出声。脚本使用 Shadow DOM 和 iframe 隔离样式，重复引入只创建一个实例。若网站设置了内容安全策略，需允许该域名的 script-src 和 frame-src。浏览器可能限制跨站播放记忆。

## 使用自己的歌单

1. 将此仓库部署到支持 Node.js Functions 的 Vercel 项目根目录，保留 vercel.json。纯静态托管无法运行 api 目录中的服务。
2. 在 config.json 中填写公开网易云歌单的数字 ID。music/snapshot.js 是首次加载和离线时显示的示例列表，换歌单时可一并替换。music/index.html 中可更换标题及返回主页的地址。
3. 在部署项目中配置环境变量 LEAF_CATALOG_URL，指向自己的公开 HTTPS 曲库索引，再部署。下例中的歌曲 ID 和路径仅供示范，音频相对索引地址解析。

```json
{
  "123456": {
    "audio": "audio/123456.mp3",
    "lrc": "[00:00.00]示例文本"
  }
}
```

4. 在自己的站点引用部署域名下的 /music/dock.js。若博客与播放器部署在不同域名，请使用完整的 HTTPS 地址。

歌单同步只提供曲目信息。直接播放需要你提供可公开使用的音频，歌词字段可省略。请只使用有权分享的内容。仓库不含歌曲文件、歌词文件、上传工具或存储密钥。不要把私密凭据放入前端代码或公开索引。
