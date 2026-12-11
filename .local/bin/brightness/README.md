# brightness

屏幕亮度控制脚本：`brightness-up` / `brightness-down` / `brightness-step`。

## 用法

```sh
brightness-up                  # 提亮一档（+10%）
brightness-down                # 调暗一档（-10%）
brightness-step +30            # 指定百分比步长，正数提亮、负数调暗（也可写 +30%）
```

默认步长为 10（即 10%），改 `brightness-step` 顶部的 `STEP` 即可。

## 行为

- 背光设备自动探测：优先 `nvidia_wmi_ec_backlight`，不存在时取 `/sys/class/backlight/` 下
  第一个可用设备，按 `max_brightness` 换算百分比步长（同时兼容 `100` 与 `65535` 量程）。
- 写入通过 systemd-logind 的 `SetBrightness` 完成，活动本地会话即可，无需 root / `sudo`。
- 结果钳在 `1 … max_brightness`，不会调到全黑。
- 有通知守护进程时（`notify-send`）弹一个当前百分比，作为按键生效的即时反馈。
- 若 `weir-blocks.sh` 在运行（`$XDG_RUNTIME_DIR/weir-blocks.pid`），会发信号 `38`（`RTMIN+4`）让状态栏立即重新读取亮度。

## 绑定按键

river（只用组合键，避免输入 F7/F8 时误调亮度）：

```sh
riverctl map normal Super XF86MonBrightnessDown spawn 'brightness-step -10'
riverctl map normal Super XF86MonBrightnessUp   spawn 'brightness-step +10'
```

F 行若处于"功能键优先"模式，按键上报的是 `F7`/`F8`，此时再各加一条：

```sh
riverctl map normal Super F7 spawn 'brightness-step -10'
riverctl map normal Super F8 spawn 'brightness-step +10'
```

其他合成器 / 桌面环境沿用各自的键位配置，命令相同。

注意：不要绑**无修饰**的 `XF86MonBrightness*`，否则单键就会调亮度；调用时也不要写成
`. $HOME/...` 的 source 形式，`$0` 会变成 `sh` 导致脚本内路径解析失效并静默失败。

## 依赖

`busctl`（systemd）。