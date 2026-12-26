# Dexterous Hand Studio

用 Codex 从产品资料选定一套灵巧手样件，建立分件 CAD、关节树、可交互拆装和二维图，再检查模型与图纸是否一致。仓库包含一套可以改参数重新生成的 DH16 五指右手。

[Skill 入口](.agents/skills/dexterous-hand-studio/SKILL.md) · [图文实战](sample/README.md) · [工程图册](sample/output/atlas.pdf) · [视频](sample/output/demo.mp4) · [下载完整项目](https://github.com/likeastaraugust-bit/dexterous-hand-studio/archive/refs/heads/main.zip)

| 张开 | 拇食对指 | 爆炸分解 |
|---|---|---|
| ![张开](sample/open.png) | ![对指](sample/pinch.png) | ![分解](sample/explode.png) |

## 看样件

下载并解压仓库，打开根目录的 `index.html`。直接打开 `sample/output/index.html` 可以离线旋转模型、切换张开、握拳、对指与指向，按层装配，点击任一实例查图。3D 需要 WebGL2。GitHub 文件浏览器显示 HTML 源码。Chrome 离线打开 STEP 有时会显示文本，可右键另存或从 sample/output/parts 目录直接取用。

| 想做什么 | 文件 |
|---|---|
| 二次开发 | [整手 STEP](sample/output/hand.step) · [分件 STEP 与 STL](sample/output/parts) · [FreeCAD 实体](sample/output/hand.FCStd) |
| 对照接口 | [15 套 DWG 2018、DXF 和 PDF](sample/cad.zip) · [按图号查看](sample/output/drawings) · [实例 BOM](sample/output/BOM.csv) |
| 看运动学 | [URDF 连同相对路径网格](sample/robot.zip) · [关节与姿态](sample/output/kinematics.json) |
| 检查结果 | [49 个姿态](sample/output/verification.json) · [图纸读回](sample/output/sheets.json) · [独立审图](sample/drawing-review.json) · [改参试验](sample/skill-review.json) |

## 在 Codex 使用

保留隐藏目录 `.agents`，用 Codex 打开仓库根目录。示例请求如下。

~~~text
$dexterous-hand-studio 把 sample/right.json 复制到新批次，食指近节加长 2 mm。
重建 STEP 和 URDF，检查指尖距离与干涉，列出图号变化。
~~~

~~~text
$dexterous-hand-studio 读取我的灵巧手产品清单，按型号和左右手分组。
推荐一套可验证对掌的总成，让我选动画、图纸与模型。试做通过后等我确认整批范围。
~~~

## 命令行重建

在项目根目录执行。已验证环境为 macOS Apple Silicon、Python 3.12 和 Chrome。未安装 Chrome 时用 Playwright 安装 Chromium。

~~~sh
python3.12 -m venv .venv
P=.venv/bin/python
S=.agents/skills/dexterous-hand-studio/scripts
"$P" -m pip install -r "$S/requirements.txt"
"$P" -m playwright install chromium
"$P" "$S/hand.py" sample/right.json work/v1
"$P" "$S/check_hand.py" sample/right.json work/v1 12
"$P" "$S/atlas.py" sample/right.json work/v1
"$P" "$S/film.py" work/v1
~~~

另选新目录生成变体。安装 FreeCAD 后给 hand.py 增加 `--freecad`。生成 DWG 时给 atlas.py 增加 `--dwg`，内置桥接针对 Apple Silicon，依赖本地开发工具。详见[样件参数与依赖](.agents/skills/dexterous-hand-studio/references/hand.md)、[批次流程](.agents/skills/dexterous-hand-studio/references/run.md)和[制作要求](.agents/skills/dexterous-hand-studio/references/production.md)。

DH16 参考了智元公开的模块化手指与对掌构型，以及小鹏 IRON 的拟人设计方向。全部尺寸、结构细节与运动角度由本项目自行定义。16 个转动副代表数字运动学模型。未实现驱动、腱路、销轴防脱、触觉、负载与控制系统。图册只供设计评审，实物与加工要求待验证。[MIT](LICENSE) · [来源与第三方许可](NOTICE.md)
