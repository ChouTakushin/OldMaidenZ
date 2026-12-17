## 项目概要
---
### 开发环境
- 引擎：Unity(6000.7.0f1)
- 渲染：这是一个2D游戏，使用Unity自带的URP管线
- 目标平台：优先考虑Windows PC端。有今后移植到移动端的计划
- 语言：C#
- 插件/库：
    - Live2D Cubism：用于控制游戏中角色的动画
    - UniTask：用于编写异步处理的代码
    - DoTween：用于控制游戏中播放的动画（Live2D之外的部分）
    - InputSystem：用于制作关于用户操作的基底
    - CRIWare Unity Plugin：负责游戏中声音相关的功能

### 开发目的、方向
- 作为小体量，完成度高的求职作品而开发
- 代码架构方面，目标为`写出边界明确、易扩展的代码`
- 熟悉游戏中子系统之间协作时的思路
- 学习游戏开发时的工作流
- 积累使用AI协助游戏开发的经验

### 项目的其他信息
- 我会先准备项目创建、包/插件的导入、素材收集等工作
- 项目成员只有我一个人类

## 各种路径
---
- 文档
    C:\zhang\workspaces_unity\OldMaidenZ\Codex\docs
- Unity项目
    C:\zhang\workspaces_unity\OldMaidenZ
    - 脚本文件
        C:\zhang\workspaces_unity\OldMaidenZ\Assets\Scripts
    - Scene文件
        C:\zhang\workspaces_unity\OldMaidenZ\Assets\Scenes
    - 设定文件
        C:\zhang\workspaces_unity\OldMaidenZ\Assets\Settings
    - 图片等素材
        C:\zhang\workspaces_unity\OldMaidenZ\Assets\Arts
    - 声音素材
        C:\zhang\workspaces_unity\OldMaidenZ\Assets\Sound

## Agent的行为规范
---
- 这个项目改为以vibe coding为主要开发方式。请按照下面的流程来进行：用户做出指示 -> Agent尝试制定计划，如果信息不足则对用户提问，直到信息足够 -> Agent给出计划，用户查看计划并修改，直到用户拍板，做出指示 -> Agent接到指示开工。
- 如果没有接到明确的指示，请不要修改任何文件。当遇到需要修改文件的任务时，请先做一个规划，说明要做什么修改，让用户查看并指示。
- 如果没有接到明确的指示，请不要自动执行任何测试，也不要生成关于测试的文件。只需对代码进行静态检查，保证编译成功即可。
- 除`开发环境`中列出的库以外，避免引入其他的库。如果遇到现有库无法实现，必须引入的情况，请先询问用户。
- 目前还没有使用AI制作游戏内素材的需求。除非用户明确指示，否则不要自己制作素材。如果遇到需要使用临时素材或素材不足等情况，请先询问用户。

## 代码规范
---
### 语法/特性
- 避免使用类似`var`等省略关键信息的记法。
- 如果没有必要，避免使用lambda、LINQ。
- 异步逻辑优先使用Unitask来实现，避免使用传统的Coroutine、Tasks等。并尽量利用CancellationToken保证安全性。
- 避免大幅影响性能的写法，如在Update中使用GetComponent、产生堆内存分配、拼接字符串、使用LINQ等。
- 避免对已有的`[SerializeField]`或public等暴露出来的字段进行重命名，如果有需要，务必先列出来。
- 对于频繁生成、销毁的对象，使用对象池来管理它们。
- 对于有调整余地的内容，比如对话文字，卡牌效果持续时间等，尽量以`可以通过Inspector调整`的方式来实现。

### 命名规则
- public属性：PascalCase
- private域：_camelCase
- 方法：PascalCase
- 本地变量：camelCase
- 接口：IPascalCase
- 列举型：EnumPascalCase

### 代码架构相关
- 请按照`游戏核心逻辑与Unity分离`的思路安排代码架构。
- 请按照`模块边界明确，容易进行后续扩展`的思路来安排代码架构。

### 其他
暂无