* ## ItemStackBase获取Item
  ![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/ItemStackBase%E8%8E%B7%E5%8F%96Item1.png)  

 👓**实现原理：**
  - 从伪源代码中可以知道   
  - 物品的Item就存储在 物品实例的第8个字节开始  
  - 类似于 LocalPlayer 在 GameMode的第八个字节一样  

```
Item::getFullItemName  
Item::use   虚表 84  
Item::buildDescriptionName(a1,a2,a3);   a1 Item类可以由base+8获得，a2 返回的字符串 ，  a3 base  
Item::getSerializedName  
```

