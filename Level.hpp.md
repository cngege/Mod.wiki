* ## Level::forEachPlayer 找这个函数 
👓**查找方法:**  
  - 首先进去朋友房间（共两人）房间有其他生物  
  - 找到本地玩家地址，找查找  
  - 调用次数从多到少排列  
  - 反汇编后找指令访问的地址。当只有本地玩家或记录包括生物地址的指令排除掉。  
  - 调用次数是一样的则只记录第一个（排列后）  
  - 然后符合条件的地址 进去找调用  
  - 大概第五个左右是Level::forEachPlayer  
  - 看看 BDS的Level::forEachPlayer函数的源代码，大概就能过滤出 Level::forEachPlayer 和 Dimension::forEachPlayer的源代码（虽然这时还不知道是哪个函数）  
  - 具体怎么区分 Level::forEachPlayer 和 Dimension::forEachPlayer 在 ida中对比源代码  
  - 两者的源代码很像，不过可以看大概 13-20行左右的地方  
  `v3 = *(const struct WeakStorageEntity **)(a1 + 112); `  
  `v4 = *(const struct WeakStorageEntity **)(a1 + 120); `  
  - 有这个+112 和 +120 的是Level的函数  
  - 然后取特征码即可  

* ## Level::tick 
👓**查找方法:**  
  - 首先从 Level虚表中可以知道 该函数在虚表中的位置为101 
  - 然后用Actor::getLevel() 获取 level实例 再获取Level虚表 便能获取该函数的地址了 
  - 然后记录特征码 
  - 从虚表获取函数地址可以用 Utils::GetVTFPtr 方法 