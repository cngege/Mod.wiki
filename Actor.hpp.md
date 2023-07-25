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

* ## Actor::getHealth
auto getHealth()->float  
首先在Player虚表中找到 respawn（重生） 这个方法  
因为这个方法里面有调用 本函数  
通过对比 服务端的i64 文件 和 win10端的i64文件  
找到 getHealth 方法的调用处，发现它并非是直接调用getHealth这个函数   
从服务器版可以知道 getHealth 这个函数内容做了三件事调用了三个函数  
```
__int64 __fastcall Actor::getHealth(Actor *this) 
{ 
  AttributeInstance *v1; // rax 
  float CurrentValue; // xmm0_4 
  v1 = (AttributeInstance *)(*(__int64 (__fastcall **)(Actor *, void *))(*(_QWORD *)this + 1656i64))( 
                              this, 
                              &SharedAttributes::HEALTH); 
  CurrentValue = AttributeInstance::getCurrentValue(v1); 
  return mce::Math::ceil(CurrentValue); 
} 
```
第一个被优化了，看不到函数名，不过猜测是获取和血量有关的 实体能力单例  
第二步从这个单例里面获取值  
第三步，将这个值向上取整  
，win10端直接将这个函数的内容插入到了 重生方法中  
于是从这个call调用处 取特征码   
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/Actor_getHealth1.png)  
1.19.22.01：  
`FF 90 ? ? ? ? F3 0F 10 88 ? ? ? ? F3 0F 2C C9 66 0F 6E C1 0F 5B C0 8D 41 ? 0F 2F C1`    
+2 则是（ServerPlayer）虚表函数的个数，经过断点找this，发现是ServerPlayer的虚表函数   
+10 的这个int值则是上面 AttributeInstance::getCurrentValue(v1); 这个函数的实现方法   
所以获取到了这两个值则自己实现 getHealth()方法   
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/Actor_getHealth2.png)  
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/Actor_getHealth3.png)  
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/Actor_getHealth4.png)  


