# OF 低光子集构建总计划（教师指挥官版）

文档版本：v1.0  
更新时间：2026-02-21（北京时间，基于 2026-02-20 UTC 实测）  
适用目录：`/root/autodl-tmp/Po/CodexDev/Feasibility/plan.md`

---

## 1. 任务全景（先把“要做什么”讲明白）

你当前的需求不是“训练模型”，而是**先把 OpenForensics（OF）重组为低光相关子集**，用于后续实验。按需求原文，目标是把 OF 分成：

- `OF-NaturalLow`：原始 OF 中直接筛出的低光图（再细分 `CFL` / `MFL`）。
- `OF-Synthlow`：对不满足条件的图做人为退化后，再筛出的低光图（再细分 `CFL` / `MFL`）。
- `OF-Normal`：最终仍不属于低光集合的原图（保留原始未退化图像作为 normal）。

核心抓手是两个阈值：

- `T1`：全图亮度阈值（来自 LoL v1 synthetic 低光图亮度分布的 95 分位）。
- `T2`：人脸欠曝光占比阈值（在 25/30/35/40% 做敏感性分析后选平衡点）。

---

## 2. 你给的原始需求，我翻译成工程动作

### 2.1 需求原文中的关键硬约束（已提炼）

1. 用 LoL v1 synthetic（你们已确认是 900+100 对）先算亮度统计，得到 `T1`。  
2. 在 OF 上计算：
   - 全局平均亮度（与 `T1` 比较）；
   - 人脸欠曝光像素占比（与 `T2` 比较）。
3. 自然筛选规则：
   - `OF-NL-CFL`：全图 `< T1` 且**所有人脸**欠曝光占比 `> T2`；
   - `OF-NL-MFL`：全图 `< T1` 且存在“有人脸 `>T2`、也有人脸 `<T2`”，且该人脸尺寸 `>32x32`。
4. 不满足自然筛选的图，做人为退化：
   - 线性域压暗（`gamma=2.2` 逆伽马后乘 `K`）；
   - 加异方差噪声（Brooks CVPR2019 的 shot/read 模型）；
   - clip 到 `[0,1]`，再转回 sRGB。
5. 退化后按同样 `T1/T2` 再筛，形成：
   - `OF-SL-CFL` / `OF-SL-MFL`。
6. 记录每张退化图参数：`image_id, K, lambda_shot, lambda_read, seed(optional)`。
7. 必交付图表：
   - LoL 1000 张低光亮度直方图 + `T1` 标线；
   - OF 随机 1000 张亮度直方图 + `T1` 标线 + 人脸欠曝光统计；
   - 人工退化子集与筛选子集的亮度直方图 + 噪声方差统计。

### 2.2 需求中的一个口径冲突（已统一）

- 图示里曾提“LoL 取 500 对算 K”，聊天最终口径是“用 **LoL v1 synthetic 900+100 对**”。
- 执行建议：**以你们最终确认口径为准**，即 1000 对 synthetic 计算 `K` 分布。

---

## 3. 概念速懂（给小白和新 Codex）

### 3.1 亮度 `Y`（BT.709）

统一在 RGB 归一化到 `[0,1]` 后计算：

\[
Y = 0.2126R + 0.7152G + 0.0722B
\]

### 3.2 欠曝光占比

\[
r_{under} = \frac{\#(Y < 0.2)}{\text{像素总数}}
\]

对全图可算一个 `r_under_img`，对每个人脸区域可算 `r_under_face`。

### 3.3 CFL / MFL 含义

- `CFL`（Consistent Face Low）：人脸都偏暗（“一致暗”）。
- `MFL`（Mixed Face Low）：同一张图里有人脸暗、有人脸不暗（“混合暗”）。

---

## 4. 数据与论文来源（官方入口）

### 4.1 LoL / Retinex-Net（官方）

- BMVC 2018 项目页（含 LoL 与 synthetic 下载入口）：  
  https://daooshee.github.io/BMVC2018website/
- RetinexNet 官方代码：  
  https://github.com/weichen582/RetinexNet
- arXiv（Retinex 论文）：  
  https://arxiv.org/abs/1808.04560

官方论文信息（用于口径）：

- LoL real 共 500 对；常用 485 训练 + 15 测试。
- 网络训练中使用 1000 synthetic pairs。

### 4.2 OpenForensics（官方）

- 官方仓库：  
  https://github.com/ltnghia/openforensics
- 官方数据发布（Zenodo, v1.0.0）：  
  https://zenodo.org/records/5528418
- arXiv：  
  https://arxiv.org/abs/2107.14480
- ICCV 2021 OpenAccess：  
  https://openaccess.thecvf.com/content/ICCV2021/html/Le_OpenForensics_Large-Scale_Challenging_Dataset_for_Multi-Face_Forgery_Detection_and_Segmentation_ICCV_2021_paper.html

论文/仓库口径：

- 约 115K 图像、334K 人脸；
- face-wise 标注含 bbox/mask/landmarks 等；
- 适合直接做人脸区域欠曝光统计（优先用标注，少走弯路）。

### 4.3 噪声模型论文（你需求中指定）

- Brooks et al., CVPR 2019（Unprocessing Images for Learned Raw Denoising）：  
  https://openaccess.thecvf.com/content_CVPR_2019/html/Brooks_Unprocessing_Images_for_Learned_Raw_Denoising_CVPR_2019_paper.html

关键采样式（自然对数）：

\[
\log(\lambda_{shot}) \sim U(\log 0.0001,\ \log 0.012)
\]
\[
\log(\lambda_{read})\mid\log(\lambda_{shot}) \sim \mathcal{N}(2.18\log(\lambda_{shot})+1.2,\ 0.26)
\]

---

## 5. 国内 AutoDL 下载可行性调研（实测结论）

实测环境：当前容器（AutoDL），测试时间 2026-02-20 UTC。  
测试方法：`curl -IL --max-time 15 --connect-timeout 6 <url>`。

| 站点/链接 | 用途 | AutoDL 实测 | 结论 |
|---|---|---|---|
| `daooshee.github.io/BMVC2018website` | LoL 官方入口 | HTTP 200 | 可访问 |
| `drive.google.com`（含 LoL GDrive 链接） | LoL 下载 | 连接超时/拒绝 | 基本不可用 |
| `pan.baidu.com`（LoL 链接） | LoL 下载 | HTTP 200 | 可访问（LoL 主链接需提取码 `acp3`） |
| `github.com/ltnghia/openforensics` | OF 文档/工具 | HTTP 200 | 可访问 |
| `zenodo.org/records/5528418` | OF 数据下载 | HTTP 200 | 可访问 |
| `sites.google.com/...openforensics` | OF 项目页 | 超时 | 基本不可用 |
| `openaccess.thecvf.com` | 论文 | HTTP 200 | 可访问 |
| `huggingface.co` | 备选镜像 | 超时 | 当前环境不可用 |

补充实测：

- Zenodo 支持断点续传（Range 206），20MB 抽样下载速度约 `5.8 MB/s`（单连接样本值）。
- OF Zenodo 总体量约 `52.49 GB`（18 个文件）；仅 Train+Val 约 `22.07 GB`。

**结论一句话**：  
你这个任务在国内 AutoDL **可以做**，但要走 **Baidu + Zenodo** 主通道，**不要依赖 Google Drive / Google Sites / HuggingFace**。

---

## 6. 全流程作战图（Mermaid，可在 GitHub/Typora 渲染）

```mermaid
flowchart TD
    A[阶段0: 数据下载与校验] --> B[阶段1: 计算 LoL 低光分布并得到 T1]
    B --> C[阶段2: OF 全量统计\n全图Y均值 + 人脸欠曝光占比]
    C --> D[阶段3: T2敏感性分析\n25/30/35/40]
    D --> E[阶段4: 自然筛选\nOF-NL-CFL / OF-NL-MFL]
    E --> F[阶段5: 对其余样本做人为退化]
    F --> G[阶段6: 退化后复筛\nOF-SL-CFL / OF-SL-MFL]
    G --> H[阶段7: 归档 OF-Normal + 参数日志]
    H --> I[阶段8: 产出全部图表与报告]
```

```mermaid
flowchart TD
    X[单张OF图像] --> Y{全图均值Y < T1?}
    Y -- 否 --> N1[进入退化候选]
    Y -- 是 --> Z{人脸尺寸>32x32的人脸集合}
    Z --> C1{所有人脸 r_under > T2 ?}
    C1 -- 是 --> O1[OF-NL-CFL]
    C1 -- 否 --> C2{存在人脸 >T2 且 存在人脸 <T2 ?}
    C2 -- 是 --> O2[OF-NL-MFL]
    C2 -- 否 --> N1
    N1 --> D1[线性域压暗+异方差噪声]
    D1 --> R1{复筛满足 CFL/MFL ?}
    R1 -- 是 --> O3[OF-SL-CFL / OF-SL-MFL]
    R1 -- 否 --> O4[OF-Normal 保留原图]
```

---

## 7. 关键公式与实现口径（避免写错）

### 7.1 `T1` 计算（LoL synthetic 低光图）

1. 读取 1000 张 low 图（900+100）。  
2. 每张图计算全图平均亮度 `mean(Y)`。  
3. 对 1000 个均值取 95 分位，得到 `T1`。  
4. 输出直方图并画 `T1` 竖线。

### 7.2 `K` 计算（亮度压低系数）

对每对 low/normal：

\[
I_{linear}=I_{sRGB}^{2.2}
\]
\[
L_{low} = mean(Y(I_{linear}^{low})),\quad L_{norm}=mean(Y(I_{linear}^{norm}))
\]
\[
K = \frac{L_{low}}{L_{norm}}
\]

执行时建议：保留每对 `K`，形成经验分布；退化时从该分布随机采样 `K`（或按需求使用逐对映射策略）。

### 7.3 人为退化（逐像素、逐通道）

1. `I_linear = I_sRGB^2.2`  
2. `I_scaled = I_linear * K`  
3. 采样 `lambda_shot`, `lambda_read`（Brooks 公式）  
4. 逐像素采样噪声：
\[
y \sim \mathcal{N}(I_{scaled}, \lambda_{read} + \lambda_{shot}I_{scaled})
\]
5. `y = clip(y, 0, 1)`  
6. 回到 sRGB：
\[
I_{sRGB}' = y^{1/2.2}
\]

> 注意：需求明确除最终保存到 8bit `[0,255]` 外，计算阶段统一 `[0,1]`。

---

## 8. 数据组织与交付物（下一位 Codex 直接接手）

建议目录：

```text
project_root/
  data/
    lol_v1/
      low/
      normal/
      pairs.csv
    openforensics/
      train/
      val/
      annotations/
  outputs/
    stats/
      t1_lol_stats.csv
      t2_sensitivity.csv
      of_face_underexposure.csv
      degradation_params.csv
    subsets/
      OF-NL-CFL/
      OF-NL-MFL/
      OF-SL-CFL/
      OF-SL-MFL/
      OF-Normal/
    plots/
      lol_hist_t1.png
      of_random1000_hist_t1.png
      of_face_underexp_hist.png
      synth_subset_hist.png
      noise_var_stats.png
  logs/
    run_*.log
```

`degradation_params.csv` 字段建议：

- `image_id`
- `source_split`（train/val/test-dev/test-challenge）
- `k`
- `lambda_shot`
- `lambda_read`
- `seed`
- `mean_y_before`
- `mean_y_after`
- `passed_after_degrade`（bool）

---

## 9. 分阶段执行计划（教师指挥官视角）

### 阶段A：数据准备与连通性（D1）

- 拉取 LoL（优先 Baidu，避开 Google Drive）。
- 拉取 OpenForensics（优先 Zenodo，可先 Train+Val 做闭环）。
- md5 校验（Zenodo 提供 md5）。
- 建立统一 `image_id` 与元数据索引表。

### 阶段B：阈值确定（D1-D2）

- 算 LoL low 分布并固定 `T1`。
- 在 OF 上跑 1000 随机样本统计（固定 `seed`，例如 20260220）。
- 跑 `T2` 候选：25/30/35/40%，输出样本量、ACC 下降百分比。

### 阶段C：筛选与退化（D2-D4）

- 先做自然筛选得到 `OF-NL-*`。
- 对剩余样本退化并复筛得到 `OF-SL-*`。
- 未入选低光的样本归档为 `OF-Normal`。

### 阶段D：质检与交付（D4-D5）

- 完整图表产出（需求列出的全部图）。
- 参数日志齐全性检查（无空值、可复现）。
- 报告中明确样本数量闭环（总输入=四个低光子集+normal+可选失败记录）。

---

## 10. 必须提前锁定的评测口径（否则会反复返工）

1. `ACC下降` 是针对哪个任务与哪个固定模型？  
   - 建议：固定一个 baseline（同一验证集、同一权重、同一推理参数）。
2. 人脸区域按 `bbox` 还是 `mask` 统计欠曝光？  
   - 建议：优先 `mask`（更精确），并保留 `bbox` 对照。
3. `OF-Normal` 是否只保存原图（不保存退化失败图）？  
   - 建议：`OF-Normal` 只放原图；退化失败图另存 audit 目录便于追溯。

---

## 11. 风险与避坑（经验总结）

- **颜色通道坑**：OpenCV 读图是 BGR，亮度计算前要转 RGB。  
- **Gamma 口径坑**：需求已指定 `2.2`，不要混入 sRGB 分段 gamma。  
- **阈值漂移坑**：`T1/T2` 一旦确定就版本冻结，不要边跑边改。  
- **随机性坑**：所有采样（随机1000、`K`、噪声）必须存 seed。  
- **数据泄漏坑**：若后续要模型评估，先定义 train/val/test 的使用边界。  
- **网络坑**：Google 相关链接在 AutoDL 不稳定或不可达，流程必须走国内可达源。  
- **许可证坑**：OpenForensics GitHub 写“academic purpose only”，Zenodo 元数据显示 `CC-BY-4.0`，存在口径差异；对外发布前按“更严格条款”执行并请导师确认。

---

## 12. 给下一位 Codex 的最短执行清单

1. 先下载 OF 的 `Train/Val + json`（约 22.07GB）跑通全流程。  
2. 写 4 个脚本：`compute_t1.py`、`analyze_t2.py`、`filter_natural.py`、`degrade_and_refilter.py`。  
3. 所有中间统计落盘 CSV，避免反复重跑。  
4. 图表与参数日志一次性按需求清单对齐。  
5. 再扩展到 OF 全量（含 Test-Dev/Test-Challenge）。

---

## 13. 可复现实测命令（下载可行性）

```bash
# 连通性测试模板
curl -IL --max-time 15 --connect-timeout 6 https://daooshee.github.io/BMVC2018website/
curl -IL --max-time 15 --connect-timeout 6 https://drive.google.com/open?id=157bjO1_cFuSd0HWDUuAmcHRJDVyWpOxB
curl -IL --max-time 15 --connect-timeout 6 https://pan.baidu.com/s/1ABMrDjBTeHIJGlOFIeP1IQ
curl -IL --max-time 15 --connect-timeout 6 https://zenodo.org/records/5528418

# Zenodo 断点续传示例
wget -c "https://zenodo.org/api/records/5528418/files/Train_part_1.zip/content" -O Train_part_1.zip
```

---

## 14. 参考链接（本计划调研依据）

- 需求原文：`/root/autodl-tmp/CodexFile/DemandForCodex/newPlan.md`
- LoL 项目页：https://daooshee.github.io/BMVC2018website/
- RetinexNet 官方仓库：https://github.com/weichen582/RetinexNet
- Retinex 论文（arXiv）：https://arxiv.org/abs/1808.04560
- OpenForensics 官方仓库：https://github.com/ltnghia/openforensics
- OpenForensics 数据（Zenodo）：https://zenodo.org/records/5528418
- OpenForensics 论文（arXiv）：https://arxiv.org/abs/2107.14480
- OpenForensics ICCV OpenAccess：  
  https://openaccess.thecvf.com/content/ICCV2021/html/Le_OpenForensics_Large-Scale_Challenging_Dataset_for_Multi-Face_Forgery_Detection_and_Segmentation_ICCV_2021_paper.html
- 噪声模型论文（Brooks CVPR2019）：  
  https://openaccess.thecvf.com/content_CVPR_2019/html/Brooks_Unprocessing_Images_for_Learned_Raw_Denoising_CVPR_2019_paper.html
