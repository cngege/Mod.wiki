* ## 从LocalPlayer获取ClientInstance 
  🍳**关于和获取**：
    - 从安卓ida伪源码 LocalPlayer::getClientInstance 可以知道  
    - LocalPlayer指针到ClientInstance的偏移值X  
    - 然后到LocalPlayer构造函数，可以找到this偏移X后的值是从第二个参数a2来的，由此判断a2是ClientInstance*参数，  
    - 然后到Win10 版的ida文件源码中找到LocalPlayer构造函数伪源码，  
    - 往下找到this经过偏移后从第二个参数进行赋值的位置，查看汇编，如图：  
    ![](https://github.com/cngege/cngege.github.io/blob/master/raw/Mod/img/%E4%BB%8ELocalPlayer%E8%8E%B7%E5%8F%96ClientInstance.png)  
    - 第一行是 赋值虚函数表指针处   
    - 最后一行是赋值第二个参数也就是ClientInstance*处  
    - 前面虚表赋值已经找到了特征码，假设获取的位置是P  
    - 则向后寻找 48 89 BE 三个关键字字节，假设找到时的指针是P1  
    - 则P1 + 3 就是本地玩家到ClientInstance*指针的int类型偏移  
    - ClientInstance Tick  首先找到ClientInstance指针 找访问，找最多次数访问  
    - 反汇编，然后从反汇编处开始算特征码，作为函数Hook   
    - `void (ClientInstance*,void*)`  


