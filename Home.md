
## Create: Cultivation Craft 配方数据

欢迎来到 Create: Cultivation Craft 的配方指南！本模组的配方由数据驱动，你可以通过创建数据包来添加、修改或删除配方。

本模组主要有两种类型的栽培配方：

1.  **阶段式栽培 (`cultivating`)**: 用于像小麦、胡萝卜、花卉或马铃薯这样，有明显生长阶段或需要“增殖”的植物。
2.  **堆叠式栽培 (`stacking_cultivating`)**: 用于像甘蔗、竹子、仙人掌这样，会垂直向上堆叠生长的植物。


-----

### 1\. 阶段式栽培 (`cultivating`)

这种配方是模组中最常见的类型，适用于绝大部分作物。

#### 示例 (马铃薯)

```json
{
  "type": "create_cultivation:cultivating",
  "crop_block": "minecraft:potatoes",
  "ingredients": [
    {
      "item": "minecraft:potato"
    }
  ],
  "processingDuration": 18000,
  "results": [
    {
      "count": 2,
      "id": "minecraft:potato"
    },
    {
      "chance": 0.5,
      "id": "minecraft:potato"
    },
    {
      "chance": 0.05,
      "id": "minecraft:poisonous_potato"
    }
  ]
}
```

#### 配方说明

  * `type` (必需): 必须是 `"create_cultivation:cultivating"`。
  * `ingredients` (必需): 一个数组，定义了种植需要哪些物品。通常情况下，这里只有一个物品，即“种子”。
  * `results` (必需): 一个数组，定义了收获时的产物。每个产物条目可以包含：
      * `id` (必需): 产物的物品ID。
      * `count` (可选, 默认为1): 产物的数量。
      * `chance` (可选, 默认为1.0): 产物的掉落概率。
  * `processingDuration` (必需): 此数值除以`20`即是成熟所需要的秒数。
  * `cropBlock` (必需): 一个方块的ID字符串。它决定了在培养罐中渲染出来的生长过程是基于哪个方块的。例如，小麦配方为 `"minecraft:wheat"`，可可豆配方则填 `"minecraft:cocoa"`。对于没有“年龄”属性的植物（如花卉），它会直接渲染这个方块的默认形态。

#### 特例：两格高的植物

阶段式配方有一个特殊的可选字段 `height`，用于处理像向日葵、玫瑰丛这样的两格高植物。

**示例 (向日葵)**:

```json
{
  "type": "create_cultivation:cultivating",
  "crop_block": "minecraft:sunflower",
  "height": 2,
  "ingredients": [
    {
      "item": "minecraft:sunflower"
    }
  ],
  "processingDuration": 15000,
  "results": [
    {
      "count": 2,
      "id": "minecraft:sunflower"
    },
    {
      "chance": 0.1,
      "id": "minecraft:sunflower"
    }
  ]
}
```

  * `height` (可选, 默认为1): 定义了该植物生长所需的最小培养罐高度。
      * 当 `height` 为 `2` 或更高时，则搭建一个至少有这么多格高的培养罐，才能正常生长和被收获。
      * 渲染时，会正确地渲染出两格高的植物模型。

-----

### 2\. 堆叠式栽培 (`stacking_cultivating`)

这种配方专门用于甘蔗、竹子等垂直生长的植物。

#### 示例 (竹子)

```json
{
  "type": "create_cultivation:stacking_cultivating",
  "block_to_render": "minecraft:bamboo",
  "ingredient": {
    "item": "minecraft:bamboo"
  },
  "maxHeight": 12,
  "processingDuration": 3600,
  "result": {
    "id": "minecraft:bamboo"
  }
}
```

#### 配方说明

  * `type` (必需): 必须是 `"create_cultivation:stacking_cultivating"`。
  * `ingredient` (必需): **注意是单数形式**。定义了种植需要哪个物品。
  * `result` (必需): 定义了每次收获时，每一节方块掉落的物品。
  * `processingDuration` (必需): 除以`20`为生长总秒数。
  * `maxHeight` (可选, 默认为3): 植物能长到的最大高度。
  * `blockToRender` (必需): 方块的ID。决定渲染出来的堆叠植物外观。例如 `"minecraft:bamboo"`，渲染器会用竹子的模型来堆叠。

-----

