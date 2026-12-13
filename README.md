# Arachne-embed

把 Arachne 看板娘嵌入任意网页：一行不用改，复制下面的代码，贴到页面 `</body>` 前即可。

在线说明页（即本仓库的 `index.html`，由 GitHub Pages 发布）：<https://uymmer.github.io/Arachne-embed/>

打开后点「复制嵌入代码」，即可一键复制与下面相同的代码；该页面本身也运行着看板娘，可直接预览效果。

## 嵌入方法

1. 复制下面整段代码（或到在线说明页点「复制嵌入代码」）。
2. 粘贴到目标网页的 `</body>` 标签前。常见位置：
   - WordPress：主题 `footer.php`，或「自定义 HTML」小工具
   - Hexo / Hugo：主题的布局模板
   - AList：管理后台的「自定义内容（body）」
3. 保存并发布，刷新页面。页面左下角出现看板娘，即嵌入成功。

```html
<!-- Arachne 看板娘 -->
<style>#waifu-tips{font-family:system-ui,-apple-system,'PingFang SC','Microsoft YaHei',sans-serif}</style>
<script>
function loadExternalResource(url, type) {
  return new Promise((resolve, reject) => {
    let tag;
    if (type === 'css') {
      tag = document.createElement('link');
      tag.rel = 'stylesheet';
      tag.href = url;
    } else if (type === 'js') {
      tag = document.createElement('script');
      tag.type = 'module';
      tag.src = url;
    }
    if (tag) {
      tag.onload = () => resolve(url);
      tag.onerror = () => reject(url);
      document.head.appendChild(tag);
    }
  });
}
(async () => {
  const live2d_path = 'https://fastly.jsdelivr.net/npm/live2d-widgets@1.0.1/dist/';
  await Promise.all([
    loadExternalResource(live2d_path + 'waifu.css', 'css'),
    loadExternalResource('https://fastly.jsdelivr.net/gh/uymmer/Arachne@327b852/waifu-tips.js', 'js')
  ]);
  initWidget({
    waifuPath: 'https://fastly.jsdelivr.net/gh/uymmer/Arachne@6c42257/waifu-tips.json',
    cubism2Path: live2d_path + 'live2d.min.js',
    cubism5Path: 'https://cubism.live2d.com/sdk-web/cubismcore/live2dcubismcore.min.js',
    tools: ['hitokoto', 'asteroids', 'switch-model', 'photo', 'info', 'quit'],
    drag: true,
    logLevel: 'warn'
  });
})();
</script>
```

## 说明

- **免部署、免改代码**：模型、提示文案与样式都从 jsDelivr CDN 加载，贴上即用，无需在自己的服务器上放任何文件。
- **工具栏**：每日一句、打飞机小游戏、切换模型、拍照、关于、关闭；`drag: true` 表示看板娘可拖动。
- **版本已钉死**：`live2d-widgets@1.0.1`、`uymmer/Arachne@327b852`（waifu-tips.js）、`uymmer/Arachne@6c42257`（waifu-tips.json）。上游更新不会突然改变已嵌入的页面；如需升级，改代码里的版本号 / 提交号即可。
- **首次加载约 12 MB**（模型与贴图），之后走浏览器与 CDN 缓存。
- **不含 AList 增强**：本代码没有 AList 增强（文件夹文案、点击下载提示等）。如需该版本，请到 Arachne 仓库取对应代码：<https://github.com/uymmer/Arachne>
- 代码开头的 `<style>` 把提示气泡字体设为系统字体（`#waifu-tips` 的 `font-family`），可按需调整或删除。

## 本仓库文件

- `index.html`：在线说明页（由 `Arachne-embed.html` 上传后重命名），含嵌入步骤、一键复制按钮，并实际运行看板娘供预览。
- `README.md`：本说明。
