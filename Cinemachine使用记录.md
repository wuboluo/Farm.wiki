### 一、添加扩展
![image](https://user-images.githubusercontent.com/57084810/222703119-d8910e8c-5ded-4bb0-8f19-f4cd146d953a.png)

### 二、使用 PixelPerfectCamera(像素完美相机)
**需要上面添加的 CinemachinePixelPerfect 扩展** <br>
根据图片资源比例，设置 **Assets Pixels Per Unit**，项目中为 **20** <br>
设置绘制参考比例 **Reference Resolution**，项目中为 **640*360** <br>

### 三、边界限制
**需要上面添加的 CinemachineConfiner 扩展** <br>
![image](https://user-images.githubusercontent.com/57084810/223007152-73164991-7d06-43dc-ac64-3a80aecca51a.png) <br>
![image](https://user-images.githubusercontent.com/57084810/223007340-e1938e2e-b20f-4419-b93a-58caca5ffbef.png) <br>
在更换场景时，需要找到新场景中的 **边界Collider**，去更新给 **BoundingShape2D** 属性上 <br>
**注意**：在运行时更新，需要先清除缓存，需要执行此代码 `CinemachineConfiner.InvalidatePathCache();`  <br>
[详见 Cinemachine代码手册](https://docs.unity3d.com/Packages/com.unity.cinemachine@2.8/api/Cinemachine.CinemachineConfiner.html)
