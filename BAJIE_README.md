# sam3：八界鞋子链路源码

此私有仓库供 [hsr_teleop_bajie](https://github.com/jie0530/hsr_teleop_bajie) 使用。

```bash
git clone https://github.com/jie0530/sam3.git
```

完整部署时，在主项目执行：

```bash
python3 scripts/grasp/fetch_third_party.py
python3 scripts/grasp/download_weights.py
```

第一个脚本从四个私有仓库拉取主项目锁定的提交，第二个脚本从 [jie530/eco](https://huggingface.co/jie530/eco/tree/main/shoe) 下载并校验权重。认证使用已有 Git 凭据或 SSH，以及 `HF_TOKEN` 环境变量；不在仓库地址或脚本中写入 token。

本仓库保留现有适配代码和原许可证；模型、离线缓存、编译产物、运行数据不进入 Git。主项目通过 `configs/shoe/third_party.lock.json` 固定本库版本。下面原 README 保留上游说明。
