加油哦 看好你哦
多看书 多学习 多思考 少刷今日头条噢~~

很早之前就在想的UGC平台现在既然也在做UGC了准备好好思考下如果我来做自己的UGC平台会怎么做。

## 用什么引擎Unity or UE？

Unity的好处就是之前做Unity的时间比较长，比较熟悉一点，而且对Unity有天然的亲近感和好感。UE总觉得有点不舒服，觉得有点繁杂。不过这点是很主观的感受，比较上并不客观。UGC其实UE已经做好的游戏挺多了，所以客观讲，可能UE比较合适点。再着，现在主要的工具是UE，再加上UE5的出现，我决定还是用UE，并且是UE5去做这件事情。

## 怎么开始

既然准备做了，那要从哪里开始呢？首先还是再回顾下之前尼尔公园的设想。其实发现所有的内容和CoreGame如出一辙。我觉得可以好好研究下CoreGame，再好好看下哪些点目前不适合国内或者和我的设想不是很符合。即：研究参考对象。

## 开始UGC编辑器开始实现

首先用蓝图实现基本功能，后续根据效率情况转换成C++

设计思路及随想#基础框架逻辑基本流程各类原始资源-》UGC物件配置-》编辑态UGC物件-》游玩态UGC物件原始资源 美术资源，策划配置资源UGC物件配置 在UGC编辑态可用的预制资源 可修改一定参数编辑态UGC物件 玩家在编辑态修改后的物件配置 游玩态会加载该配置信息游玩态UGC物件 根据上一步的配置信息执行不同的行为

数据格式数据分为两部分 配置数据 和 实例数据配置数据即是UGC物件的静态配置 在编辑态时不会变化的配置项实例数据即是编辑态 玩家修改后得到的UGC物件配置信息

序列化 存储和更新 同步方式BaseObject 序列化和反序列化接口 将当前物件中的参数进行序列化生成地图数据片段，所有的物件片段拼接出地图数据。反序列化时，读取地图数据，根据数据片段生成Object，解析出数据。运行时和编辑态使用相同参数。编辑态 游玩态物件实现不同BaseObjectComponent 大部分的解析和序列化逻辑都是在功能组件中。

数据不同分类 Common EditorUI EditorScene GamePlay结构数据中分为 配置参数 和 可修改参数配置

配置数据AssetIdBaseAssetId 如果是玩家自定义的配置，该字段保存原始Asset配置实例数据InstanceIdAssetIdTransform

CustomAssetConfigs 玩家修改配置后保存的配置信息？

编辑态和游玩态是否使用不同的BaseObject？编辑态物件作用 和玩家交互，生成序列化地图数据 是否复用游玩态逻辑 如何支持复用游玩态逻辑 如何支持复用物件解析逻辑 不同编辑态物件有不同编辑态基类 组件功能解析游玩态物件作用 反序列化地图数据，执行地图逻辑使用相同的Object根据不同的阶段执行不同的AssetComponent逻辑AssetComponent是配置和逻辑的真正拥有和执行者

配置数据ExportConfigDataImportConfigData实例数据ExportLevelDataImportLevelData

编辑态 游玩态LoadLevelData

# 系统机制多人编辑 不需组队，可随时增加减少玩家支持不同类型游戏模式编辑态直接切换游玩态实时体验

# 交互视角 自由视角|简单主视角角色 自由飞行 相机臂可变很长

一些问题物件太多时的加载和内存消耗问题 客户端大量物件渲染问题数据版本问题 玩家最在乎的是自己创作的地图数据断线重连时 ds先给重连玩家发送当前地图数据文件，然后开始记录其他玩家的操作，修改放入变化队列 断线重连玩家登录后推送变化数据 超时清除大量物件的配置问题

编辑态的易用性 玩家能否方便快捷的搭建出自己的地图场景物件的丰富性和可用性 玩家可以使用的物件数量和种类 玩法装置的功能是否丰富等

开发计划基本架构基本类型定义BaseObjectActor 物件类型基类 主要承载序列化逻辑等BaseAssetComponent 物件组件基类，实现序列化ObjectActor 物件基类，游戏逻辑AssetComponent 组件，游戏逻辑

地图信息序列化导出和导入反序列化角色头顶位置放置物件PuerTS和蓝图绑定逻辑

UI

基本交互

基本物件

-------------local InJoy = {Structs = {AssetConfig = {Common = {AssetId = 1,BaseAssetId = 2,},},Instance = {Common = {InstanceId = 1,Transform = 2,AssetId = 3,},},BaseComponent = {ComponentName = 1, -- 组件名称ActiveState = 2, -- 启用阶段 编辑态 游玩态Params = 3, -- 参数列表 组件参数EditableParams = 4, -- 可编辑参数列表 可以编辑的参数相关信息},ParamItem = {ParamName = 1, -- 参数名 字符串ParamType = 2, -- 参数类型 枚举ParamValue = 3, -- 参数值 字符串 通过类型解析},ParamEditableItem = {-- 是否可编辑 放置场景后是否可编辑生成实例值ParamName = 1, -- 参数名 字符串ParamDefaultValue = 2, -- 参数默认值ParamValueRange = 3, -- 参数设置范围-- ui展示相关ParamTitle = 11, -- 显示的参数文本描述ParamTips = 12, -- 参数作用提示ParamEditType = 13, -- 参数编辑类型 UI上如何展示编辑方式ParamShowIndex = 14, -- 参数在UI上显示的次序}},EventSystem = {Trigger = {TriggerEvent = 1, -- 事件名 字符串 过滤字符串 内部增加前缀TriggerDelay = 2, -- 延迟xx秒执行TriggerFunction = 3, -- 执行行为 列出当前物件的可执行行为}},}

## 资源编辑器

点击加载配置修改配置参数点击导出配置

打开是加载默认配置 AssetId为1设置完AssetId后 可以加载对应配置 Load也可直接修改配置内容 然后保存 Save

设置完可以刷新 并在编辑器中显示出相关配信息的逻辑 Visualize

右侧列表显示参数和当前组件及其参数可以直接编辑 编辑完 刷新可以更新当前Actor的表现，对应组件实现相关逻辑 包括编辑器中表现

AssetConfig ={[100001] ={-- CommonAssetId = 100001,BaseAssetId = 0,BasedObject = "",-- EditorUIName = "",Icon = "",-- Place

}}

## 事件系统以字符串事件名为基础 触发事件

# 组件逻辑任务积分UI管理 提示 显示某个界面