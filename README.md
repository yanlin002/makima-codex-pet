# Makima Pet for Codex

一个给 Codex 桌面端使用的 Q 版玛奇玛风格桌宠。

这个仓库只保留安装自定义桌宠所需的最小文件：

```text
makima-pet/
  pet.json
  spritesheet.webp
```

## 安装方式

把 `makima-pet` 文件夹复制到你的 Codex pets 目录：

```text
%USERPROFILE%\.codex\pets\makima-pet
```

然后重启 Codex。重启后，在桌宠/头像选择入口里选择 `Makima Pet`。

## 文件说明

`pet.json` 是宠物清单，包含宠物 ID、显示名称、描述和图集路径。

`spritesheet.webp` 是真正的动画图集。Codex 读取它来播放桌宠的不同状态。

## 状态说明

这个桌宠使用 Codex 标准宠物动画行：

| Codex 状态 | 视觉表现 |
| --- | --- |
| `idle` | 默认待机，轻微呼吸 |
| `waving` | happy，克制地优雅招手 |
| `waiting` | calm，双手背后安静观察 |
| `review` | smile，半眯眼神秘微笑 |
| `jumping` | surprised，点击后的轻微惊讶小跳 |
| `failed` | clicked，满意微笑加小红心/控制环触碰效果 |
| `running` | 思考/处理中，更完整的慢节奏思考循环 |
| `running-right` / `running-left` | 桌面移动或拖拽时的左右移动 |

注意：`pet.json` 和 `spritesheet.webp` 只定义宠物外观和动画素材。具体什么时候播放哪一行，由 Codex 桌面端内部逻辑决定；不是所有状态都会在普通使用中频繁触发。

## 预览

![Makima Pet animated preview](assets/preview.gif)
