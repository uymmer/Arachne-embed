# Arachne-embed

把 Arachne 看板娘嵌入任意网页：一行不用改，复制下面的代码，贴到页面 `</body>` 前即可。默认半身显示，工具栏有半身按钮可切回全身。

在线说明页（即本仓库的 `index.html`，由 GitHub Pages 发布）：<https://uymmer.github.io/Arachne-embed/>

打开后点「一键复制代码」，即可一键复制与下面相同的代码；该页面本身也运行着看板娘，可直接预览效果。

## 嵌入方法

1. 复制下面整段代码（或到在线说明页点「一键复制代码」）。
2. 粘贴到目标网页的 `</body>` 标签前。常见位置：
   - 普通静态站 / 博客主题：贴到页脚模板 `</body>` 前
   - WordPress：外观 → 主题文件编辑器 → footer.php，或用「页脚代码」类插件
   - Hexo / Hugo：贴到主题的 layout 页脚模板里
   - AList：设置 → 全局 → 自定义头部
3. 保存并发布，刷新页面。页面右下角出现看板娘（默认半身），即嵌入成功。

```html
<!-- Arachne 看板娘（默认半身，工具栏可切全身） -->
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

  // 半身（同 Alist @6c42257 配置）：默认半身，换装后自动半身，
  // 工具栏半身按钮可切回全身；手动切到全身后轮询不会覆盖，直到下次换装。
  let halfBody = true;
  let manualFullFor = null; // 手动切全身时对应的 modelId
  let lastModelId = null;
  let appliedKey = null;    // 已应用的 modelId + 半身/全身状态
  let applying = false;
  const halfPath = p => p.replace(/\.model3\.json$/, '-half.model3.json');
  async function syncHalf(widget) {
    const key = widget.modelId + ':' + halfBody;
    if (key === appliedKey || applying) return;
    const model = widget.models && widget.models[widget.modelId];
    const full = model && (Array.isArray(model.paths) ? model.paths[0] : model.paths);
    if (!full) return;
    appliedKey = key;
    applying = true;
    try {
      await widget.cubism5model.changeModel(halfBody ? halfPath(full) : full);
    } catch (e) {
      console.warn('Arachne 半身切换失败', e);
    }
    applying = false;
  }
  function addHalfButton() {
    const tool = document.getElementById('waifu-tool');
    if (!tool || document.getElementById('waifu-tool-half')) return;
    const btn = document.createElement('span');
    btn.id = 'waifu-tool-half';
    btn.title = '半身 / 全身';
    btn.innerHTML = '<img src="https://fastly.jsdelivr.net/gh/uymmer/Arachne@6c42257/bust-icon.png" alt="半身" style="width:24px;height:24px;object-fit:contain;vertical-align:middle">';
    // 捕获阶段先同步手动状态，避免轮询把手动全身覆盖回半身
    btn.addEventListener('click', async () => {
      halfBody = !halfBody;
      const widget = window.__arachneWidget;
      manualFullFor = halfBody ? null : (widget ? widget.modelId : null);
      if (widget && !widget.loading) await syncHalf(widget);
    }, true);
    tool.appendChild(btn);
  }
  // 轮询 modelId：首次加载完成自动半身；换装（modelId 变化）后自动半身
  setInterval(async () => {
    addHalfButton();
    const widget = window.__arachneWidget;
    if (!widget || widget.loading || !widget.cubism5model || !widget.models) return;
    if (widget.modelId !== lastModelId) {
      const first = lastModelId === null;
      lastModelId = widget.modelId;
      if (!first && manualFullFor !== widget.modelId) {
        halfBody = true;
        manualFullFor = null;
      }
      // 刚加载完的模型本身是全身，手动全身时无需再切换
      if (!halfBody) appliedKey = widget.modelId + ':' + halfBody;
    }
    await syncHalf(widget);
  }, 500);
})();
</script>
```

## 说明

- **免部署、免改代码**：模型、提示文案与样式都从 jsDelivr CDN 加载，贴上即用，无需在自己的服务器上放任何文件。7 套服装可换（战衣 / 女仆 / 日常 / 旗袍 / 和服 / 晚礼服 / 运动装），台词 1010 条。
- **半身（同 Alist @6c42257 配置）**：默认半身显示；换装后自动半身；工具栏的半身按钮（图标 `bust-icon.png` @6c42257）可切回全身，手动切全身后不会被自动覆盖，下次换装再自动半身。实现方式是轮询 widget 的 `modelId`，模型加载完成后自动 `changeModel` 到对应的 `-half.model3.json` 路径。
- **工具栏**：每日一句、打飞机小游戏、换装、拍照、关于、关闭，外加代码追加的半身按钮；`drag: true` 表示看板娘可拖动。
- **版本已钉死**：`live2d-widgets@1.0.1`、`uymmer/Arachne@327b852`（waifu-tips.js）、`uymmer/Arachne@6c42257`（waifu-tips.json 与半身图标）。上游更新不会突然改变已嵌入的页面；如需升级，改代码里的版本号 / 提交号即可。
- **首次加载约 12 MB**（模型与贴图），之后走浏览器与 CDN 缓存。
- **不含 Alist 版表情按钮**：那是站长自留的增强版；半身切换与默认半身已与 Alist @6c42257 配置一致。Arachne 仓库：<https://github.com/uymmer/Arachne>
- 代码开头的 `<style>` 把提示气泡字体设为系统字体（`#waifu-tips` 的 `font-family`），可按需调整或删除。

## 本仓库文件

- `index.html`：在线说明页（由 `Arachne-embed.html` 上传后重命名），含嵌入步骤、一键复制按钮，并实际运行看板娘供预览；展示的代码与页面实装代码一致，均含半身逻辑。
- `README.md`：本说明。
