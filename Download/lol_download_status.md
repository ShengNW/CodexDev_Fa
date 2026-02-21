# LoL 下载状态（AutoDL）

更新时间：2026-02-21T14:35:44+08:00

## 1) 下载是否完成
- 结论：**是**（已完成下载、校验、解压与索引）

## 2) 三类数据状态
- LOw Light paired dataset (LOL)
  - 来源：official_baidu（BMVC 官方 Baidu 链接）
  - 文件：`LOLdataset.zip`（1 个，`347426968` bytes）
  - 内容统计：`our485` 配对 485，`eval15` 配对 15
  - 校验：md5 通过（`b9f64b10fe26b6c7eccf841b1eca8acc`）
- Synthetic Image Pairs from Raw Images
  - 来源：official_baidu（BMVC 官方 Baidu 链接）
  - 文件：`BrighteningTrain.zip`（1 个，`466146617` bytes）
  - 内容统计：synthetic 配对 1000（覆盖 900+100）
  - 校验：md5 通过（`406bfce8f8037749b88ac1dc7c644a84`）
- Testing Images
  - 来源：official_baidu（BMVC 官方 Baidu 链接）
  - 文件：`Test.zip`（1 个，`94051972` bytes）
  - 内容统计：测试图像 335
  - 校验：md5 通过（`8c1b22a1ec760fa4deaff229fad782b8`）

> 镜像情况：本次未触发 Zenodo 回退（官方 Baidu 可用）。

## 3) 关键路径
- raw: `/root/autodl-tmp/datasets/LoL_v1/raw`
- extracted: `/root/autodl-tmp/datasets/LoL_v1/extracted`
- manifests: `/root/autodl-tmp/datasets/LoL_v1/manifests`
- logs: `/root/autodl-tmp/datasets/LoL_v1/logs`
- scripts: `/root/autodl-tmp/datasets/LoL_v1/scripts`

## 4) 关键日志与 PID
- 成功后台日志：`/root/autodl-tmp/datasets/LoL_v1/logs/download_20260221_143428.log`
- PID 文件：`/root/autodl-tmp/datasets/LoL_v1/logs/download.pid`（PID=`6146`，当前状态：not running，任务已结束）

监控命令：
```bash
tail -f /root/autodl-tmp/datasets/LoL_v1/logs/download_20260221_143428.log
ps -fp $(cat /root/autodl-tmp/datasets/LoL_v1/logs/download.pid)
```

## 5) 一键继续 / 一键复验
- 一键继续：
```bash
nohup /root/autodl-tmp/datasets/LoL_v1/scripts/download_lol.sh > /root/autodl-tmp/datasets/LoL_v1/logs/download_$(date +%Y%m%d_%H%M%S).log 2>&1 & echo $! > /root/autodl-tmp/datasets/LoL_v1/logs/download.pid
```
- 一键复验：
```bash
/root/autodl-tmp/datasets/LoL_v1/scripts/verify_lol.sh
```

## 6) 是否可进入下一步“LoL 统计与 T1 计算”
- **yes**

## 7) 文档落盘
- 运行手册：`/root/autodl-tmp/Po/CodexDev/docs/lol_download_runbook.md`
- 状态文件：`/root/autodl-tmp/Po/CodexDev/Download/lol_download_status.md`
