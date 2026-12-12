# InstaBox 免费档云服务器使用实测

InstaBox 免费档实测：1 台 4 vCPU / 8 GiB / 20 GiB 机器，不绑卡、不用邀请码，支持 SSH、Docker 和 5 个快照，出站流量 100 GiB/月。

![概览](01-overview.png)

## 使用步骤

1. 打开 instabox.sh，GitHub 或 Google 一键登录注册。
2. 控制台 Machines → Create Machine，默认规格即免费档上限 4核8G/20G。
3. 机器详情 Connect → Create Token 创建 SSH token，用 `ssh -p 2222 <token>@ssh.instabox.sh` 连接。

![步骤](02-steps.png)

## 限制说明

- 空闲 30 分钟自动暂停，数据保留。
- 单次连续运行最长 2 小时起，随使用增长到 8 小时。
- 每天最多启动 100 次。
- 没有签到、任务或邀请奖励机制，免费额度固定。

适合临时构建、测试和短任务；需要 24 小时常驻服务时，它替代不了常开服务器。重要数据请做好备份。

![限制](03-limits.png)
