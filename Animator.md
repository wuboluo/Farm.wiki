## 创建四方向动画
#### 动画树
1，**Animator面板空白处 - CreateState - FromNewBlendTree** <br>
2，创建两个变量 **InputX** **InputY** 用来记录键盘输入 <br>
![image](https://user-images.githubusercontent.com/57084810/223601663-7bc8e348-9638-496d-874a-f868a9465bb8.png) <br>
3，设置如下图 <br>
![image](https://user-images.githubusercontent.com/57084810/223603749-479116fb-b067-42ff-9f08-de33032b602f.png)

#### 动画树切换
如实现四方向的 **Idle** 和 **Move** 动画切换，添加切换条件变量 **IsMoving(bool)** <br>
![image](https://user-images.githubusercontent.com/57084810/223604815-08b279bf-0f4e-4ec0-b4a8-a48a0b14e990.png)
