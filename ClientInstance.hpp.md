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

***

### ClientInstance::getLocalPlayer()
**这个函数大概在 ClientInstance虚表第27号位置**
**函数的内容的汇编与反汇编代码内容：**

![](https://cngege.github.io/raw/Mod/img/ClientInstance_getLocalPlayer1.png)
![](https://cngege.github.io/raw/Mod/img/ClientInstance_getLocalPlayer2.png)

jmp后

![](https://cngege.github.io/raw/Mod/img/ClientInstance_getLocalPlayer3.png)
![](https://cngege.github.io/raw/Mod/img/ClientInstance_getLocalPlayer4.png)

***

### ClientInstance::Tick()
**这个函数大概在 ClientInstance虚表第19号位置**
**内容**

![](https://cngege.github.io/raw/Mod/img/ClientInstance_Tick1.png)
![](https://cngege.github.io/raw/Mod/img/ClientInstance_Tick2.png)

已知版本偏移：19  
偏移处特征码：//48 8B 02 4C 8B C2 48 8B 51 ? 49 8B C8 48 8B 80 ? ? ? ? 48 +16  
> 关于这个特征码是怎么来的，  
> 先讲一下 tick调用的汇编中的流程  
> 一般来说，虚表函数的调用者在调用时使用 this 变为 虚表指针， 然后加偏移 X 定位到虚表函数  
> 但这个Tick比较特殊，通过断点可以找到Tick的调用处  


> 但我们在调用处下断点可以发现，它并没跑到这个tick位置  
> 所以这个调用处的函数，并不是某个单一功能的函数，而是共享函数（多个不同的函数共享一套代码）  

调用处代码：
```
Minecraft.Windows.exe+2803E0 - 48 89 5C 24 08        - mov [rsp+08],rbx
Minecraft.Windows.exe+2803E5 - 57                    - push rdi
Minecraft.Windows.exe+2803E6 - 48 83 EC 30           - sub rsp,30
Minecraft.Windows.exe+2803EA - 48 8B FA              - mov rdi,rdx
Minecraft.Windows.exe+2803ED - 48 89 54 24 20        - mov [rsp+20],rdx
Minecraft.Windows.exe+2803F2 - 48 8B 99 D0090000     - mov rbx,[rcx+000009D0]
Minecraft.Windows.exe+2803F9 - 48 8B 1B              - mov rbx,[rbx]
Minecraft.Windows.exe+2803FC - 80 7B 19 00           - cmp byte ptr [rbx+19],00
Minecraft.Windows.exe+280400 - 75 73                 - jne Minecraft.Windows.exe+280475
Minecraft.Windows.exe+280402 - 48 8B 4F 38           - mov rcx,[rdi+38]
Minecraft.Windows.exe+280406 - 48 85 C9              - test rcx,rcx
Minecraft.Windows.exe+280409 - 0F84 95000000         - je Minecraft.Windows.exe+2804A4
Minecraft.Windows.exe+28040F - 48 8B 01              - mov rax,[rcx]
Minecraft.Windows.exe+280412 - 48 8B 53 28           - mov rdx,[rbx+28]
Minecraft.Windows.exe+280416 - 48 8B 40 10           - mov rax,[rax+10]
Minecraft.Windows.exe+28041A - FF 15 20683D04        - call qword ptr [Minecraft.Windows.exe+4656C40]
Minecraft.Windows.exe+280420 - 48 8B 43 10           - mov rax,[rbx+10]
// 最后一个call 就是需求跳转
```
> 这个调用者函数函数 在进入call（并不是某个固定call）后 会更具参数 jmp到不同的位置 然后在这个位置（tick的虚表偏移就在这个位置） 再次jmp跳到目标代码  

偏移处代码： 
```
Minecraft.Windows.exe+2C3720 - 48 8B 02              - mov rax,[rdx]
Minecraft.Windows.exe+2C3723 - 4C 8B C2              - mov r8,rdx
Minecraft.Windows.exe+2C3726 - 48 8B 51 08           - mov rdx,[rcx+08]
Minecraft.Windows.exe+2C372A - 49 8B C8              - mov rcx,r8
Minecraft.Windows.exe+2C372D - 48 8B 80 98000000     - mov rax,[rax+00000098]
Minecraft.Windows.exe+2C3734 - 48 FF 25 05353904     - jmp qword ptr [Minecraft.Windows.exe+4656C40]
Minecraft.Windows.exe+2C373B - CC                    - int 3 
Minecraft.Windows.exe+2C373C - CC                    - int 3 
Minecraft.Windows.exe+2C373D - CC                    - int 3 
// mov rax,[rax+00000098] 98 就是tick的虚表偏移 /8 十进制就是 19
```

**为了 好区分我们把三处代码称为 调用处, 偏移处，原函数处 。**  
**为了后面在tick函数特征码失效后依旧能够 定位了这个tick**  
**我们在这三处制作特征码互补**  

* 调用处 1.20.31：48 8B 01 48 8B 53 ? 48 8B 40 ? FF // FF 就是call的开头
* 偏移处 1.20.31：48 8B 02 4C 8B C2 48 8B 51 ? 49 8B C8 48 8B 80 ? ? ? ? 48 //+16
* 原函数处 1.20.31：48 89 5C 24 ? 48 89 74 24 ? 57 48 83 EC ? 48 8B 05 ? ? ? ? 48 33 C4 48 89 44 24 ? 48 8B DA 48 8B F9 0F 57 C0 0F 11 44 24 ? 0F

> 问题是怎么找到偏移处 因为虚表偏移在偏移处

1. 我们看上面偏移处的代码
1. 从后往前看 mov rax,[rax+00000098]
1. 赋值后的rax 肯定就是 函数的地址了
1. 赋值前的就是 虚表指针了
1. 我们往上看 谁把值赋给rax
1. 第一行 mov rax,[rdx]
1. rdx的值 = rax = CI虚表指针
1. 所以我们知道 rdx = CI
1. 也就是调用处 call前的rdx就是CI ，假如我们已知CI地址就是123456
1. 我们看调用处 从后往前找
1. 在rdx赋值后 call调用前，也就是15行，或者16行
1. 断点条件跟踪：启动条件：RDX == 0x123456
1. 断点触发后我们就能找到了 偏移处了

***

### 鼠标/光标
* auto grabMouse(void) -> void;
* auto releaseMouse(void) -> void;
* auto refocusMouse(void) -> void;

> 该怎么在 ClientInstalce 中找到这三个函数？  
> 首先 grabMouse 在1.20中的虚表位置是 306 如果后续版本有了更改，可以在上下10个函数中找找它  
> 首先要知道 这三个函数在MC中是紧紧挨着的，在ClientInstance的虚表中也是挨着的，且顺序一致  
> 而且这三个函数的汇编代码很像（按顺序）  

![](https://cngege.github.io/raw/Mod/img/CI_Mouse1.png)
![](https://cngege.github.io/raw/Mod/img/CI_Mouse2.png)
![](https://cngege.github.io/raw/Mod/img/CI_Mouse3.png)

> 很像对吧，只是第三个函数的区别稍微有点大，  
> 后续可以根据这些特征，找到这三个函数的虚表位置，如果虚表位置变了，可以根据特征码定位看看，  
> 这里1.20直接做个特征码放在这：  

```c
//grabMouse：
//40 53 48 83 EC ? 48 8B 01 48 8B D9 48 8B 80 ? ? ? ? FF ? ? ? ? ? 84 C0 74 ? 48 8B 8B ? ? ? ? 48 8B 01 48 8B 80 ? ? ? ? 48 83 C4
//refocusMouse：
//48 89 5C 24 ? 57 48 83 EC ? 48 8B 01 0F B6 FA 48 8B D9 48 8B 80
```

> 如果找不到 可以先定位到 306号虚表函数  
> 然后从前10-20个函数往下断点，  
> 先打开背包，断点  
> 看看是否是只有在关闭背包的时候触发断点的，再实验其他几种情况是否在”取消显示鼠标“的时候触发断点了，就能找到这三个函数  
> 另外： 如果断点上面第一个函数的第一行（1.20：Minecraft.Windows.exe+244120 ），那么 第三行的mov rax,[rcx], 这里rcx的值就是 CI  
> rax就是CI的虚表  

![](https://cngege.github.io/raw/Mod/img/CI_Mouse4.png)

> 当然要先 选择第四行，确保第三行的代码被执行才行  


***

### 视频矩阵的扫描：

> 单浮点 - 未知的初始数值 变动的数值，未变动的数值， -2 ~ 2之间（实际是-1~1之间）  
> 玩家位置移动  矩阵不变  
> 打开关闭望远镜，拉弓，只要不转动视角，矩阵都不会变  
> 扫描不好扫，但是可以先找到CI的地址，然后看内存（显示为单浮点），边移动视角边往下找  
> 大概就能看到 一移动视角就有很多值在变的地址群，取第一个就可以了 第一个到CI之间的偏移就是CI到视频矩阵的偏移  


***

### ClientInstance  中到鼠标位置相关的信息

> 首先肯定要找到 ClientInstance 这个指针  
> 存储鼠标位置的地方大概在 世界矩阵下面一点，也可以从这个指针往下找  
> 首先从这个指针处浏览内存，显示为单浮点  
> 然后边往下找，边将鼠标从游戏窗口上悬浮移动，看到哪两个数明显动了  
> 且，在鼠标靠近左上角的时候 数值就趋近为0，  
> 把这个数所在的指针位置 - CI的指针  
> 这就是ClientInstance指针到鼠标位置数据的偏移  
> 如何用特征码定位偏移  
> // F3 0F 11 89 ? ? ? ? F3 0F 11 91 ? ? ? ? F3 0F 11 99 ? ? ? ? C3  
> 在这个找到了鼠标位置 右键 “将此地址添加到列表”，然后右键找访问（其实找写入应该也是一样的，都是同一个）  
> 会只在鼠标悬浮游戏窗口上时出现一条记录  
> 进入这个记录，会发现 汇编结构很简单，像这样：  

```
Minecraft.Windows.exe+244240 - F3 0F11 89 98040000   - movss [rcx+00000498],xmm1
Minecraft.Windows.exe+244248 - F3 0F11 91 9C040000   - movss [rcx+0000049C],xmm2
Minecraft.Windows.exe+244250 - F3 0F11 99 A0040000   - movss [rcx+000004A0],xmm3
Minecraft.Windows.exe+244258 - C3                    - ret 
```

> 定位特征码，能够定位到  
> 这里+4偏移，也就是上面的额 498 就是CI到鼠标指针的偏移了  


***

### 世界转换矩阵
> 这个很难通过特征码去定位它, 因为在代码中 它的偏移总不是从CI开始的  
> 怎么找到它：  
> 首先找到 CI地址，看内存, 单浮点  
> 边转动视角 边往下滑，直到找到第一个看似矩阵的地方，就是了  
> 还有个特点就是，往下滑又能看到一个矩阵，而这个矩阵下面就是存储鼠标位置信息的地方  


