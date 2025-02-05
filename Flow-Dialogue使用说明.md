## Dialogue Flow Asset创建

首先我们需要一个专门给Dialogue使用的Flow Asset，**在修改后的Flow Graph插件中，我们可以在创建Flow Asset的时候选择FA的类。**在内容浏览器中右键，找到Flow类别，点击Flow Asset，我们就会弹出一个选择类的窗口，这里我们选择FlowAsset_Dialogue类。

![image-20250205190516943](https://github.com/user-attachments/assets/0b4b53df-fc49-4792-8166-2bf7eb385cfd)

创建完毕后，如同正常的Flow Graph使用即可，这里展示一个Dialogue Flow的简单示例。我制作了一个路标板子，玩家可以查看这个板子，但是如果玩家在另外一面，就没办法看到路标上面的信息，这时我们就需要判断展示出来的Dialogue内容。一定要连接Finish节点，才能让Dialogue正常结束。

![image-20250205190753405](https://github.com/user-attachments/assets/555bc50a-0737-4698-98c0-c93c5e2c5093)

注意左侧蓝框中的类默认值细节面板，我添加了一个Dialogue类别，里面有一些参数：

* Identity Tags决定你要检查附近哪些Tag的Dialogue Component
* Radius决定半径
* Center Actor Tag决定以哪位Dialogue参与者为搜索半径（一般只能设置Player或者Dialogue Owner，因为其他参与者还没有被搜索）

## Dialogue Flow Asset中的自定义节点

注意中间黄框中的Flow Graph主要视图，我们可以在这里添加任何我们想要的逻辑，以路牌为例，首先我们会通过“Check Direction”节点检查玩家与路牌之间的相对位置，而这个节点的蓝图如下：

![image-20250205191332581](https://github.com/user-attachments/assets/4595b200-84b3-4856-a675-e0525235aa1f)

图上可以一目了然得知该节点的逻辑，我这里的这个Check Direction节点对FlowAsset_Dialogue强依赖，大家也可以根据项目情况做出自己的修改。检查完后调用对应的Dialogue节点。

## Dialogue节点

Dialogue节点的参数如下图这些：

![image-20250205191608079](https://github.com/user-attachments/assets/db397388-26f0-49b6-8c54-da02b9ffe370)

* Text顾名思义，就是当前对话内容
* Options代表有没有选项
* Dialogue Camera Calculation则是一个实例化对象，你可以定义在当前对话内容中，相机是如何计算的
* Dialogue Animation数组则是用于修改当前对话参与者们的动画与变形目标
* Dialogue Extra Behaviors也是实例化对象，表示我们希望对话参与者有什么额外的逻辑与互动

在这个例子中，我希望Gameplay Tags中的对话参与者都望向Look at Tag中代表的对话参与者。关于具体的Dialogue Extra Behavior和Dialogue Camera Calculation的具体实现，则根据项目具体情况实现。

## Dialogue Camera Calculation

Dialogue Camera Calculation可以复写以下这些函数：

* Spawn New Camera：这不是函数，这是个Bool变量，用来决定是否生成一个新的Spring Camera Actor给你使用

* Setup Variables：在Dialogue Node开始执行时执行
* Clear Camera：在Dialogue Node结束时执行
* Get Ignore Actors：复写相机做射线检测时需要忽略的Actors（我修改了一个Spring Camera组件，让它可以接受忽略Actors，也就是上面提到的Spring Camera Actor）
* Get View Actor：复写当前所观看的Actor（你需要给Player Camera Manger实现Dialogue Camera Interface，然后实现SetNewViewTarget这个函数才能工作）
* Calculate Camera：该函数仅在SpawnNewCamera为True时启用计算
* Calculate Camera Postprocess：该函数仅在SpawnNewCamera为True时启用计算

## Dialogue Extra Behavior

Dialogue Extra Behavior可以复写两个函数：

* On Dialogue Node Start：同Dialogue Node执行时机
* On Dialogue Node End：同Dialogue Node执行时机

## Animation

该功能区块仍在开发中，可能会有意想不到的需求与执行结果，可以通过参数名称知道对应的功能。

* Key代表需要执行Animation的对话参与者Tag
* Value代表需要执行的动画参数

## UI

你需要自己制作一个UI，我为Dialogue Component编写了几个Delegate，你可以绑定Delegate然后在UI中使用。

![image-20250205193833577](https://github.com/user-attachments/assets/13b787f9-0336-4887-9593-678f407f0597)

在Dialogue Component中有设置Dialogue Widget的参数，我们可以在角色蓝图中的这个组件设置这个参数，这样在进入对话时就会自动创建。

## 进入对话

在编写完自己的交互逻辑后，我们就可以调用Start Dialogue节点来开始对话，需要注意的是，你要为你的交互系统传递一个Player的值，让Start Dialogue节点知道是哪位玩家开启的对话。

![image-20250205194038789](https://github.com/user-attachments/assets/c6e9382f-ca91-4ae1-bb5b-186dba26a56f)

## 调用继续对话

在我的工程中，我使用了Gameplay Ability来调用继续对话的函数，因为它可以帮我管理RPC事件，还有其他的一些好处。Optional Object是Dialogue Flow的拥有者，Magnitude是选项值。

![image-20250205194223669](https://github.com/user-attachments/assets/14fd5170-bc25-4028-8898-376074a7750d)

在UI中，我是这么实现的，在有选项的情况下，传递的是0及以上的值，如果没有选项，就是-1。

![image-20250205194417775](https://github.com/user-attachments/assets/c8ceb887-b26a-4bc6-9880-3ae5ca247675)

## Dialogue Component

这个Component可以给任意一个Actor使用，如果你需要这个Actor能与你对话。

在角色蓝图中，记得调用Setup Variables函数，用来设置需要用到的Component与Socket，Component一般为角色主要的网格体，用来播放动画，Socket用来让其他对话参与者望向该对话参与者时，所锁定的Socket位置。可以蓝图化，你可以自己修改并使用。