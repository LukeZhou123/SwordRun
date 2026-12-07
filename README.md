# Sword Run · 剑人行走

> 剑越来越长，城堡越来越高。

一个像素风攀爬游戏。**没有跳跃键，也不能走路**——只能靠剑尖撑地，一步一步把自己撬上去。穿过四层城堡，最后把剑插进王座大厅地板上的裂缝。

- 引擎：Canvas 2D + ES Modules（纯前端）
- 最新版本：`v0.1.0`

---

## 核心机制

### 剑是唯一的腿

- 角色不能行走，也没有跳跃键。**唯一能做的事是把剑往地上压**。
- 按住 `A` / `D`，骑士把剑朝那一侧甩；剑尖一旦顶到地面或台阶，就会产生反作用力，把人撬起来。
- 剑越长，撑得越高、也越远——所以每过一层，你都会变强一点。

### 物理

- 骑士是一个小圆，剑是一根刚性长杆，焊在手上，全程参与碰撞。
- 鞋底很滑，剑尖抓地很牢，所以想把身体荡出去，靠的是剑尖的支撑而不是脚。
- 剑越长越沉，挥动的手感会随之变钝。

### 成长

每一层通关后，剑都会变长：

| 层数 | 楼层 | 剑长 |
|---|---|---|
| 第 1 层 | 断墙外廊 | 24 |
| 第 2 层 | 钟楼栈道 | 36 |
| 第 3 层 | 地窖深井 | 50 |
| 第 4 层 | 王座大厅 | 66 |

### 操作

| 按键 | 动作 |
|---|---|
| `A` / `D` | 把剑撑向这一侧 |
| 按住方向 | 剑撑地，身体荡过去 |
| `Esc` | 暂停 |

### 结局

到了王座大厅，地板上有一道裂缝。**没有自动演出**：你得自己用 `A` / `D` 把剑尖一点点对准裂缝，插进去，大门才会开。

---

## 下载与运行

### 下载

到 [Releases](https://github.com/LukeZhou123/SwordRun/releases) 页面下载最新版 `sword-run-0.1.0.zip`，解压后需要一个本地静态服务器才能玩（ES Modules 不能直接用 `file://` 打开）：

```bash
cd sword-run-0.1.0
python3 -m http.server 8124
```

然后浏览器打开 <http://127.0.0.1:8124/index.html>。

### 直接玩网页版

```bash
git clone https://github.com/LukeZhou123/SwordRun-dev.git
cd SwordRun-dev
python3 -m http.server 8124
```

源码仓库：<https://github.com/LukeZhou123/SwordRun-dev>

---

## 问题反馈

遇到卡关、穿模、撑不起来之类的问题，请到 [Issues](https://github.com/LukeZhou123/SwordRun/issues) 用 Bug 模板反馈，附上所在楼层和复现步骤最好定位。

## 许可

见 [LICENSE](https://github.com/LukeZhou123/SwordRun/blob/main/LICENSE)。
