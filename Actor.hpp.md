* ## Actor::setSize
 > `public: virtual void __cdecl Actor::setSize(float,float) __ptr64 `  

（虚表函数 240）  
设置实体大小  
获取方法，先找到实体的大小 活0.6 死亡0.2  
找改写，游泳的时候会有修改  
反汇编  
这条汇编语句所在的call就是。  

* ## Actor::setPos
 > `public: virtual void __cdecl Actor::setPos(class Vec3 const & __ptr64) __ptr64 `

先找到玩家Y坐标 
然后找改写 
丢末影珍珠 
传送后有条语句变动，反汇编  即找到了 Actor::_refreshAABB 
接着断点 找调用 
既是Actor::setPos 

* ## Actor::_move 
 > `public: static void __cdecl Actor::_move(struct IActorMovementProxy & __ptr64,class Vec3 const & __ptr64)`

先找到玩家坐标Y  
然后找访问 丢珍珠  
一般共有三条记录，第一个调用很多的tick，不用  
第二个只有一个，可能和珍珠有关  
第三个就是要找到，有两个记录  
反汇编，这时候的call是Actor::setAABB  
断点找调用，正常他会马上触发  
找到进入后发现往上找很长才到函数头的时候就是要找的  
Actor::_move  

