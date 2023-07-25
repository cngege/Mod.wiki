* ## Mob::setSprintingEx 
（直接用原生的虚表函数就可以了）  
原虚表函数：  
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/Mob_setSprintingEx1.png)  
获取到这个对本地玩家有效的 ::setSprinting  
函数原型：  
char __fastcall sub_1407EAF10(Mob a1, bool a2)  
目标函数伪代码1.19.22.01  
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/Mob_setSprintingEx2.png)  
首先找到 Mob::setSprinting 原生的虚表函数  
然后断点找调用  
就是我们要找的目标函数  
然后制作特征码  
：`48 89 5C 24 ? 57 48 83 EC ? 48 8B 81 ? ? ? ? 0F B6 DA`  
或者  
这个虚表函数是A函数，函数的结尾是jmp跳转  
到B函数  
我们找到B函数的偏移（也就是这个虚表函数结尾跳转到的函数）  
在IDA上搜索这个函数，右键函数找调用，一般第一个就是  
目标函数：   
![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/Mob_setSprintingEx3.png)  
