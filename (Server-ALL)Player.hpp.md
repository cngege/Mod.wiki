* ## Player::teleportTo 
 > `null`

首先找到玩家坐标Y  
然后找访问  
然后tp玩家  
一般会有两条记录  
第一条是Tick不用管  
第二个一般很少，只在TP时计数才增加  
进入第二条  
断点找调用，记录数量设置1000  
tp玩家  
发现断点成功  
最里面一层call是  Actor::_refreshAABB   
第二层call是Actor::setPos  
第三次call是 Actor::teleportTo  
第四层最外面一层call是 Player::teleportTo   

* ## ServerPlayer::checkFallDamage
 > `public: virtual void __cdecl ServerPlayer::checkFallDamage(float,bool) __ptr64 `  

先获取抗摔落伤害的指针  
找改写 一般有三个tick  
第一个计数较少，另外两个较多  
进第一个反汇编  
可以看到触发位置离改函数结尾较近，往上面找这个函数的开头  
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/ServerPlayer_checkFallDamage1.png)  
如果找改写时，尝试跳跃过  
可以看到在落地时也会有一条语句触发，进入反汇编  
这条语句所在的函数就是  
[原型] public: virtual void __cdecl ServerPlayer::normalTick(void) __ptr64  

![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/ServerPlayer_checkFallDamage2.png)  
或者找访问，跳一下  
可以看到非Tick中有四条记录  
但其中一二两条的地址非常接近，三四的地址也非常接近  
说明这四条记录其实是两个函数发出来的  
这两条函数分别是  
ServerPlayer::checkFallDamage  
ServerPlayer::normalTick  
BDS中地址较小的是前者  

* ## END