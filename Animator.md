## 创建四方向动画
#### 动画树
**目的：实现四方向动画切换** <br>
**创建：CreateState - FromNewBlendTree** <br>
创建两个变量 **InputX** **InputY** 用来记录键盘输入 <br>
![image](https://user-images.githubusercontent.com/57084810/223601663-7bc8e348-9638-496d-874a-f868a9465bb8.png) <br>
![image](https://user-images.githubusercontent.com/57084810/223603749-479116fb-b067-42ff-9f08-de33032b602f.png)

#### 动画树切换
**目的：如实现四方向的待机和移动动画切换** <br>
添加切换条件变量 **IsMoving(bool)** <br>
![image](https://user-images.githubusercontent.com/57084810/223604815-08b279bf-0f4e-4ec0-b4a8-a48a0b14e990.png)

#### 动画树套动画树
**目的：如实现四方向的走路和跑步动画切换**  <br>
![image](https://user-images.githubusercontent.com/57084810/223606281-4f3a2dca-6e42-40b5-8d1c-d64db8bcfe17.png) <br>
![image](https://user-images.githubusercontent.com/57084810/223606034-f4e1a1b8-2ad7-4588-b5ab-76e7b23920ed.png) <br>
![image](https://user-images.githubusercontent.com/57084810/223606186-fc721cee-f3da-4498-a936-9850da314f35.png) <br>

## AnimatorOverrideController
#### 创建对应的 OverrideController
**目的：在运行时更改动画片段** <br>
**不改变基本的 Animator结构，创建更多的变体。例如，在四方向时使用工具的动画，就是复用移动的 Animator结构，只需要更换对应的动画即可**  <br>
[UnityAPI - AnimatorOverrideController](https://docs.unity3d.com/ScriptReference/AnimatorOverrideController.html) <br>
**创建：Create - Animator Override Controller** <br>
![image](https://user-images.githubusercontent.com/57084810/223608212-d8036ad7-013a-456f-9d28-c5a4154b47d1.png)

#### 运行时切换 OverrideController
![image](https://user-images.githubusercontent.com/57084810/223638874-de2dec36-a916-4ee6-b280-bb4df2e677da.png)
* **AnimatorOverride.OnItemSelectedEvent()** <br>
点击时，判断是否选择了物品，如果选择了就判断物品类型并显示对应的世界图标，切换对应的那组动画 <br>
* **AnimatorOverride.SwitchAnimator()** <br>
根据传入的物品类型，遍历配置好的身体各个部分对应各种类型物品相应的动画，当存在与传入的物品类型一致的，全身更换 <br>