### 创建Tilemap

1. 创建正常的方形瓦片地图：**2D Object-Tilemap-Rectangular**
2. 创建自定义地图层。人物处于 **Instance** 层，所以处于 **Instance** 以上的层都会被人物踩到脚下。以及用来绘碰撞关系的地图层：**Collision**
3. 为每一层设置对应的 **Sorting Layer**，顺序保持一致
4. 设置地图属性空节点：**Grid Properties**，在其下创建不同用途的瓦片地图（例如：用于种植、丢弃、NPC寻路等）。并设置 **Sorting Layer**：**Collision**
