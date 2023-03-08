## 创建四方向动画
#### 动画树
**目的：实现四方向动画切换** <br>
1，**CreateState - FromNewBlendTree** <br>
2，创建两个变量 **InputX** **InputY** 用来记录键盘输入 <br>
![image](https://user-images.githubusercontent.com/57084810/223601663-7bc8e348-9638-496d-874a-f868a9465bb8.png) <br>
3，设置如下图 <br>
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