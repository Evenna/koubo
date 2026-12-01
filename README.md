# 口播

文稿 → 分镜 → 代码动画成片 → 发布，全部放在这一个仓里，和别的项目没有关系。

- 网页入口：https://evenna.github.io/koubo/
- 文稿工作台（每期的稿子 / 分镜 / 发布包）：https://evenna.github.io/koubo-studio/
- 技能：`skills/koubo-motion-edit/`（口播动画剪辑，Skill ②）

## 结构

```
skills/koubo-motion-edit/   技能本体：模板、字体、BGM/音效、setup.sh、渲染与发布脚本
xiaodou/                    成片：小豆 Personal Agent（竖版 49 镜 4:22）+ 分镜页 + 源码
fde-talk/                   成片：FDE 前线部署工程师（横版 29 镜 2:31）+ 分镜页 + 源码
demo/                       引擎样片（3 镜 10 秒），装完技能跑出来的效果
```

每个成片目录里：`index.html` 是分镜页（含播放器、每镜 4 帧条、音效打点），
`src/` 是能直接跑的动画源码（`player.html` 可拖进度实时预览），mp4 是成片。

## 装技能

```bash
git clone https://github.com/Evenna/koubo.git
cp -r koubo/skills/koubo-motion-edit ~/.hermes/skills/video/     # 或任意位置都能跑
bash ~/.hermes/skills/video/koubo-motion-edit/scripts/setup.sh   # 装 puppeteer / numpy / 检查 ffmpeg
```

然后按 `skills/koubo-motion-edit/SKILL.md` 走：建工程 → 备素材 → 写 shots.js → 自检渲染 →
混音 → 出片 → `publish.py` 推到自己的仓库（改工程里 `koubo.config.json` 的 `repo` 即可）。

## 发布到别的仓库

`publish.py` 不认死仓库，读的是工程根目录的 `koubo.config.json`：

```json
{ "repo": "用户名/仓库", "branch": "main", "sitePath": "这一期的目录名",
  "pagesUrl": "https://用户名.github.io/仓库" }
```

token 用环境变量 `GITHUB_TOKEN`、`~/.config/koubo/token`、或 `gh auth login` 任一种。
要给协作者推这个仓的权限：GitHub 仓库 Settings → Collaborators 加人，对方用自己的 token 推。