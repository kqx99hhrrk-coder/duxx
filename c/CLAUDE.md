# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此仓库中工作时提供指导。


## 限制
- 回复用户使用中文
- 代码注释使用中文
## 项目概述

这是一个基于浏览器的**斗地主 Roguelike 卡牌游戏**，使用原生 JavaScript、HTML5 Canvas 和 localStorage 构建。这是一个单人解谜模式，玩家必须在有限的回合内使用斗地主牌型清空手牌，游戏包含 roguelike 元素，如永久升级和随机事件。

## 开发命令

### 运行游戏
```bash
# 无需构建步骤 - 直接打开 HTML 文件即可
# Windows 上:
start index.html

# 或使用本地服务器（推荐用于测试）:
python -m http.server 8000
# 然后访问 http://localhost:8000
```

### 开发流程
1. 编辑 `js/` 文件夹中的 JavaScript 文件或 HTML/CSS 文件
2. 刷新浏览器查看更改（强制刷新：Ctrl+F5 绕过缓存）
3. 使用浏览器 DevTools Console 调试（游戏实例可通过 `window.game` 访问）

### 清除存档数据
游戏使用 localStorage 进行持久化。测试期间重置方法：
```javascript
// 在浏览器控制台中:
localStorage.removeItem('doudizhu_rogue_save');
localStorage.removeItem('doudizhu_rogue_stats');
location.reload();
```

## 架构

### 模块组织

代码库遵循模块化的基于类的架构，具有清晰的关注点分离：

| 文件 | 主要类 | 职责 |
|------|----------------|----------------|
| [js/game.js](js/game.js) | `Card`, `PatternDetector`, `GameState` | 核心游戏逻辑、牌型检测、状态管理 |
| [js/renderer.js](js/renderer.js) | `UIRenderer`, `AnimationManager` | Canvas 渲染、动画、像素艺术风格 |
| [js/items.js](js/items.js) | `Item`, `ItemFactory`, `Shop` | 道具定义和商店系统 |
| [js/level.js](js/level.js) | `LevelManager`, `SaveManager` | 关卡进度和存档/读档 |
| [js/input.js](js/input.js) | `InputHandler` | 鼠标/按钮事件、UI 交互 |
| [js/audio.js](js/audio.js) | `AudioManager` | 音效（Web Audio API） |
| [js/main.js](js/main.js) | `Game` | 主游戏循环和初始化 |

### 游戏循环流程

```
main.js:Game.gameLoop (requestAnimationFrame)
  ├─> 检查特殊规则超时
  ├─> animationManager.update(deltaTime)
  └─> render()
       ├─> renderer.drawTopBar(gameState)
       ├─> renderer.updateLeftSidebar(gameState)
       ├─> renderer.drawPlayArea(lastPlayed, lastScore)
       ├─> renderer.drawHandCards(cards, selectedIndices)
       └─> animationManager.render(ctx)
```

**关键模式**：`GameState` 是唯一的真实来源。所有游戏逻辑都会改变这个状态，而渲染器从中读取。InputHandler 触发状态变化，但从不直接修改状态。

### 状态管理

`GameState`（位于 [js/game.js](js/game.js)）管理：
- 手牌、牌堆牌、已打出的牌
- 关卡、回合、分数、连击倍数
- 行动点（当前值、最大值、各牌型消耗）
- 弃牌点（当前值、最大值、递增消耗）
- 道具（临时、永久）
- 特殊规则（时间限制、双倍消耗）
- 锁定/封印的牌型

**关键状态转换**：
1. `playCards()`：验证牌型、扣除行动点、移除卡牌、增加连击
2. `endRound()`：重置行动点、连击、弃牌消耗；抽 3 张牌；检查游戏结束
3. `dealCards()`：用基于公式 `13 + (level - 1) * 2` 的卡牌数量初始化新关卡

### 牌型检测

[js/game.js](js/game.js) 中的 `PatternDetector.detectPattern(cards)` 实现了斗地主规则：
- 对选中的卡牌返回 `{ valid: true/false, name, score, cards }`
- 牌型：单张、对子、三张、三带一/二、顺子（5+ 张连续）、双顺（3+ 对连续）、飞机（2+ 组连续三张 ± 带牌）、炸弹（4 张同点数）、火箭（双王）
- **重要**：顺子和连续牌型不能包含 2 或大小王（value >= 15）

### 行动点系统

每个牌型消耗行动点（在 `GameState.actionPointCosts` 中跟踪）：
- 单张：同一回合内第一次 2 点，后续 1 点
- 对子：2 点
- 炸弹：4 点（打出后返还 +1 点）
- 火箭：5 点（打出后返还 +3 点）

行动点每回合根据以下公式恢复：`基础点数 (7) + 关卡奖励 + 永久奖励 - 惩罚`

### 弃牌机制

玩家可以弃掉 1-5 张牌并抽取等量替换牌（加奖励）：
- 同一回合内消耗递增：第 1 次弃牌 = 1 点，第 2 次 = 2 点，第 3 次 = 3 点，以此类推
- 每回合重置
- 要求手牌数 > 5
- 从 `deckCards` 抽取（关卡开始时洗牌）
- 永久道具"弃旧图新"每次弃牌额外 +1 抽取

### 道具系统

道具在 `ItemFactory.ITEMS`（[js/items.js](js/items.js)）中定义，有三种类型：
- **正面**（消耗点数）：消耗品，如"配对指南针"（提示）、"火箭助推器"（移除 5 张最小的牌）
- **负面**（获得点数）：风险/奖励道具，如"赌徒骰子"（赌点数）、"时间加速"（减少回合换取点数）
- **永久**（昂贵）：跨局持久，如"行动点核心"（永久 +1 最大行动点）

道具效果是接收 `(gameState, selectedCards)` 并返回 `{ success, message, checkWin? }` 的闭包函数。

### 存档系统

使用 `localStorage`，有两个键：
- `doudizhu_rogue_save`：当前游戏状态（关卡、分数、永久道具、奖励、惩罚）
- `doudizhu_rogue_stats`：汇总统计（总游戏数、胜利数、最高关卡）

**重要**：当有现有存档时开始新游戏，永久道具会保留但关卡重置为 1（见 [js/main.js](js/main.js):72-104）。

### 渲染说明

Canvas 渲染（[js/renderer.js](js/renderer.js)）使用：
- 8 位像素艺术风格，`imageSmoothingEnabled = false`
- Google 字体 "Press Start 2P"（通过 HTML 中的 `<link>` 加载）
- **双排卡牌布局**：关卡 5+ 时，手牌分成两排以适应更大的手牌数
- 卡牌点击检测必须考虑双排布局（见 `getCardIndexAt()`）

### 特殊规则（关卡 4+）

每关卡有 30% 几率触发：
1. **时间限制**：每回合 30 秒倒计时，超时自动结束回合并受到惩罚
2. **双倍消耗**：随机牌型消耗 2 倍行动点

在 `LevelManager.nextLevel()`（[js/level.js](js/level.js):28-50）中实现。

## 常见任务

### 添加新牌型
1. 在 `PatternDetector.PATTERNS`（[js/game.js](js/game.js):38-52）中添加牌型定义
2. 在 `PatternDetector.detectPattern()`（[js/game.js](js/game.js):54-120）中实现检测逻辑
3. 在 `GameState.actionPointCosts`（[js/game.js](js/game.js):227-241）中添加行动点消耗
4. 在 `UIRenderer.updateLeftSidebar()`（[js/renderer.js](js/renderer.js):299-331）中更新侧边栏显示

### 添加新道具
1. 在 `ItemFactory.ITEMS`（[js/items.js](js/items.js)）中用 id、name、price、type、description、effect 定义道具
2. 效果函数接收 `(gameState, selectedCards)` 并且必须返回 `{ success, message }`
3. 对于永久道具，在 `GameState.applyPermanentBonuses()`（[js/game.js](js/game.js):501-531）中添加逻辑
4. 如果道具添加了新的状态属性，在 `SaveManager`（[js/level.js](js/level.js):116-143）中更新存档/读档

### 调试游戏状态
```javascript
// 在浏览器控制台中访问：
window.game.state              // 当前 GameState
window.game.state.handCards    // 当前手牌
window.game.state.actionPoints // 剩余行动点
window.inputHandler            // 输入处理器（点击处理器等）
window.audioManager            // 音频控制
```

## 设计文档

完整的游戏设计（中文）在 [游戏设计文档.md](游戏设计文档.md) 中，涵盖：
- 所有牌型及其分数和行动点消耗
- 完整道具目录（25+ 个道具）
- 关卡进度（10 个关卡，从 13 张牌增加到 31 张）
- 评级系统（基于完成回合数的 S/A/B 评级）
- 经济系统和平衡性考虑
