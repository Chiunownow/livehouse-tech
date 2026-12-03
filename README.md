# livehouse-tech

通用 Livehouse 场馆技术对接技能介绍页 —— 让 AI 记住你的场馆。

- **场馆建档**：设备清单（xlsx / pdf / docx / 扫描件）→ 一轮集中问答 → 本地场馆档案（`~/.livehouse-tech`）
- **Rider 批注回复**：PDF / docx / xlsx 黄底红字只标例外，满足项零打扰，原件不动
- **场地版通道单**：一份 `show.json` → 可编辑单页 HTML，盒号自动分配、并排合计、超配标红
- **校对页 / 批注编辑器**：纯前端单文件，拖拽修改批注，浏览器直接导出 PDF

介绍页为纯静态单文件，可直接托管于 GitHub Pages。开启 Pages 后访问 <https://chiunownow.github.io/livehouse-tech/>。

开启方式：仓库 Settings → Pages → Source 选择「Deploy from a branch」→ 分支 `main`、目录 `/ (root)` → Save。
