# kme-demo · 动画源码

- `player.html` 直接打开可实时预览（拖进度条）
- `engine.js` / `shots*.js` 是全部动画代码
- `seq/` 是抽帧压缩后的实拍素材，`fonts/` `fx/` 是字体和颗粒层（真文件，不是软链接）

改动画：编辑 `shots*.js` → `node qa.js` → `node render.js frames 0 1` 重渲。
