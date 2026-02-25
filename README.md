# OpenClawConfig

由天翼云桌面中提取出来的 OpenClaw 配置工具

**OpenClawConfig.desktop**
```OpenClawConfig.desktop
[Desktop Entry]
Name=OpenClawConfig
Exec=/opt/OpenClawConfig/openclawconfig %U
Terminal=false
Type=Application
Icon=openclawconfig
StartupWMClass=OpenClawConfig
Comment=A fast, desktop software development framework
Categories=Utility;
```

**GUI**<img width="1000" height="711" alt="image" src="https://github.com/user-attachments/assets/69205874-4f98-40b7-9310-aeed92c6fde7" />

## OpenClaw 安装

注意: 首次启动需要提取 token

```bash

# 安装
npm install -g openclaw@latest

# 提取 token
grep -n '"token"' ~/.openclaw/openclaw.json
```

**openclaw.desktop**
```openclaw.desktop
[Desktop Entry]
Name=OpenClaw
Name[zh_CN]=OpenClaw
Comment=openclaw gateway address
Comment[zh_CN]=openclaw web UI 网址
Exec=sh -c 'xdg-open "http://127.0.0.1:18789/?token=$(jq -r ".gateway.auth.token" /home/ctyun/.openclaw/openclaw.json)"'
Icon=/usr/share/icons/hicolor/128x128/apps/openclaw.png
StartupNotify=true
Terminal=false
Type=Application
Categories=Application;
```

## 常用指令列表
```bash
# 局域网访问
openclaw gateway --bind lan

# 查看状态
openclaw status

# 健康检查
openclaw health

# 网关
openclaw gateway start
openclaw gateway stop
openclaw gateway restart
openclaw gateway status

# 查看配置
openclaw config get
     
# 设置网关端口
openclaw config set gateway.port 18789
```
