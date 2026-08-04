# Komari 工具

## komari-traffic-interactive.sh

交互式修正 Komari Agent 当前流量周期的历史用量，支持：

1. 双向计费，提供入站与出站明细；
2. 双向计费，只提供已使用总量；
3. 单向计费，提供入站与出站明细；
4. 单向计费，只提供已使用总量。

单向计费可选择入站（RX）或出站（TX）。流量重置日直接回车会保持 Agent 当前设置，输入 `1-31` 才会更新 `--month-rotate`。

### 使用方法

```bash
curl -O https://raw.githubusercontent.com/DeraDream/yalescript/main/linux/komari/komari-traffic-interactive.sh
chmod +x komari-traffic-interactive.sh
sudo ./komari-traffic-interactive.sh
```

脚本执行前会显示本次修改内容并要求确认，同时备份 systemd 服务配置和 `net_static.json`。

### 环境要求

- Linux 与 systemd
- Bash 4 或更高版本
- Python 3
- systemd 服务名为 `komari-agent`
