* ## LocalPlayer虚表
RemotePlayer::RemotePlayer  
首先按上面的方法找到Player::Player  
如果玩家虚表定位的特征码可用的话，可直接特征码定位，然后往上找到函数开头  
 

找到Player::Player 函数执行结尾ret  
到游戏主界面  
断点，（不是断点后跟踪，断点后跟踪会跑到ServerPlayer 构造函数里面去）  
进入本地存档  
断点触发后 点击运行  
第二次触发后 步过 即可找到调用处 即LocalPlayer::LocalPlayer  
往上找到这个函数开头  
Hook验证后即可发现第一个参数就是本地玩家指针   
这个函数即是 LocalPlayer构造函数  
可能的特征码：`40 55 53 56 57 41 54 41 55 41 56 41 57 48 8D AC 24 ? ? ? ? 48 81 EC ? ? ? ?  48 8B 05 ? ? ? ? 48 33 C4 48 89 85 ? ? ? ? 4C 89 4D ? 4C 89 45 ? 48 8B DA`  
第二种方法  
找到Player::Player后 断点找调用  
然后进入一个没有人的服务器，  
断点只会触发一次，那就是LocalPlayer::LocalPlayer触发  
 

按照第二种方法，断点后 进入已经有一个玩家的服务器  
第一次触发的是LocalPlayer  
点击运行  
第二次断点触发后  
直接点击调式工具栏的 “走出”  
即可进入到调用者函数  
即RemotePlayer::RemotePlayer   

对照idapro 即可找到虚表赋值   
可能的特征码：`48 8D 05 ? ? ? ? 48 89 06 48 8D 8E ? ? ? ? 48 8B 86 ? ? ? ? 4C 8B 80 ? ? ? ? 48 8B D6`  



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

* ## 设置玩家人称视角 Perspective (第n人称视角)
（其实并不是设置, 此函数的第二个参数的传入值直接影响客户端玩家显示）  
`void __fastcall sub_141211260(__int64 a1, int a2) `  
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/%E8%AE%BE%E7%BD%AE%E7%8E%A9%E5%AE%B6%E4%BA%BA%E7%A7%B0%E8%A7%86%E8%A7%92Perspective1.png)  

A1 未知  
A2 int 0-2  
(1.19.30.04:Minecraft.Windows.exe+1211260 )  
寻找：  
先游戏中的玩家人称视角顺序，依次搜0 、1 、2  
只有一个有效结果  
找改写  
修改视角后 只有一条  
反汇编，则该函数即是目标函数，  
找改写无法将功能放到程序里面  
要找调用  
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/%E8%AE%BE%E7%BD%AE%E7%8E%A9%E5%AE%B6%E4%BA%BA%E7%A7%B0%E8%A7%86%E8%A7%92Perspective2.png)  
Hook这个调用的TICK函数  
我手动的根据需要，去给他返回0-2，以修改玩家视角  

* ## 空气跳 模块 
首先搜索空气跳地址  16777473  
AIRJump   
然后找查找 大概是第二个Tick记录  
特征码:`80 BF ? ? ? ? 00 74 ? 80 7B ? ? 74 ? 83 7B`  
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/%E7%A9%BA%E6%B0%94%E8%B7%B3%E6%A8%A1%E5%9D%97.png)  
第一个定位不了特征码  
从 80 BF开始设计特征码，然后从第三个字节处取出int类型的整数，这就是本地玩家空气跳的偏移  
不知道这个偏移是否对Mob有效，当然了对ServerPlayer应该没效，所以设计成函数放在localplayer里面  


* ## END