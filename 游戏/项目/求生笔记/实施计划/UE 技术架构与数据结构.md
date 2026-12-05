---
created: 2026-12-05
tags: [tech, unreal, game]
type: note
---

# UE 技术架构与数据结构

> 原文的数据结构基本保留（你在笔记里已经写出来了），补了其中的坑。

## 一、常量表

```cpp
// 时间比例
const float TIME_REALITY_GAME_RATE = 10.0f;   // 真实 1 分钟 = 游戏 10 分钟

// 属性上限
const float HP_MAX                    = 100.0f;
const float HEALTH_MAX                = 100.0f;
const float HEALTH_EFFECT_THRESHOLD   = 50.0f;   // 健康度阈值线
const float ENERGY_MAX                = 100.0f;
const float HUNGER_MAX                = 100.0f;
const float THIRSTY_MAX               = 100.0f;
```

> 坑：这些不该是 `const`。一旦写死，调平衡必须改代码重编。**全部挪到 `UDataAsset` / 配置文件**，运行时热加载。

## 二、单位

```cpp
USTRUCT()
struct FUnit {
    FString   Id;
    EUnitType UnitType;   // Human / Animal（原文写 Humandroid，建议拆成 Human + Android）
};
```

## 三、玩家属性

```cpp
USTRUCT()
struct FPlayerStats {
    float HP;        // 生命值，归零死亡
    float Health;    // 健康度，> 50 回血、< 50 掉血
    float Energy;    // 能量，行动消耗
    float Hunger;    // 饥饿，初始 0
    float Thirsty;   // 饥渴，初始 0
};
```

**注意**：原文把 `HPValue` 和 `Health` 并列，但没写清两者的更新顺序。建议明确：

```
每帧：
  1. Hunger / Thirsty 按时间上涨
  2. Health += (Health > 50 ? +regen : -max(Hunger,Thirsty) * k)
  3. HP    += (Health > 50 ? Health * 0.01 : -Health * 0.01)
  4. HP <= 0 → 死亡
```

顺序错了会出现"健康度很高但还在掉血"这种 bug。

## 四、主玩家

```cpp
USTRUCT()
struct FMainPlayer : public FPlayerStats {
    TArray<FSkill> Skills;          // SkillId + SkillExp
    int32 Generation        = 1;    // 代数（原文用 float，建议改 int）
    float GameSurvivalTime  = 0;    // 在线生存时长
    float RealSurvivalTime  = 0;    // 含离线，真实时间
};
```

## 五、其他玩家

```cpp
USTRUCT()
struct FOtherPlayer : public FPlayerStats {
    FSuit   Equipment;    // Head / Coat / Shirt / Trousers / Shoes，各自 Id + Durability
    FString CustomMark;   // 我给这个玩家打的标记（仅本地可见）
    FString RealName;     // 空 = 还没认识；有值 = 已通过交互得知
};
```

> `RealName` 为空这个状态是关键——它是**匿名社交的数据表达**。头顶显示什么、能不能打标记，全部由它是否是空串决定。

## 六、物品

```cpp
USTRUCT()
struct FItem {
    FString ItemDefId;     // 指向数据表里的定义
    float   Durability;    // 当前耐久
    float   MaxDurability; // 上限（修得差会降）
    float   Weight;        // 单件重量
    int32   StackCount = 1;// 默认 1（不叠加），仅子弹等例外
};
```

**核心原则：定义（Definition）与实例（Instance）必须分离。**
- 定义放 `DataTable`：名字、图标、基准重量、基准耐久、可制作配方
- 实例存玩家身上：耐久、位置、自定义名称

不分离的话，存档会变成一坨，而且改一个数值要把所有旧存档全改。

## 七、推荐的系统架构

| 系统 | 方案 | 理由 |
| --- | --- | --- |
| 属性 / Buff | **GAS（Gameplay Ability System）** | 天然支持网络同步与 buff/debuff 叠加 |
| 物品 | C++ 底层 + 蓝图 UI | 数据驱动，便于扩展 |
| NPC AI | 行为树 + 黑板 + PawnSensing | UE 标准做法，学习资料多 |
| 网络 | Server-Authoritative + RPC 验证 | 反作弊必需 |
| 时间 | 全局 GameState 子系统 | 统一时钟，便于切在线/离线比例 |
| 地图 | World Partition / Level Streaming | 支持六边形地块动态加载 |

## 八、你已经在 UE 里做到的（笔记原文）

> 导入商城模型和动画，实现了移动和攻击以及捡起动作

这是很好的起点。下一步按 [[单机 MVP 里程碑与任务拆解]] 走 W3（属性系统）最稳——因为属性是后面所有系统的地基，而它恰好是最容易验证"好不好玩"的部分。

## 九、三个容易踩的坑

1. **不要在 Actor 里存属性**，存到 PlayerState / 组件里。Actor 会被销毁重建，属性跟着丢。
2. **时间比例做成浮点乘数，不要用定时器硬编码**。`SetTimer(1.0f)` 这种写法在改比例时会全线出错。
3. **耐久不要用 int**。修复会降上限（-10%），如果用整数，修两三次就归零了。

## 关联

- [[单机 MVP 里程碑与任务拆解]]
- [[属性与时间系统]]
- [[背包与物品耐久]]
