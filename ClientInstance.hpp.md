* ## ClientInstance::init 和 ClientInstance 虚表指针
  🍥**关于和获取**：
    - 在ida中按Shift+F12 打开字符串列表页面
    - Ctrl+F搜索 `A client task group` 有一条结果后双击
    - 会定位到 `aAClientTaskGro db 'A client task group',0` 这样一条数据， 鼠标选中前面的aAClientTaskGro 按下x 
    - 会弹出引用处列表（如图） 双击
    - 进入后所在的函数便是 ClientInstance::init 可按下F5查看伪代码 F5进入
    - 鼠标选中开头的函数名 按下x 如图 选第二个有offset的
    - 如图就能看到 ClientInstance的虚表了，网上第三个左右就能看到 ClientInstance的虚表指针了


![图片](https://github.com/user-attachments/assets/894d5325-9289-4c89-84ad-1e849a121d6f)
![图片](https://github.com/user-attachments/assets/868959e3-88fa-42d8-9b6a-2cff4deaef10)
![图片](https://github.com/user-attachments/assets/9fa9f372-5e83-4113-b46c-9fff0644b9d9)


***  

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

***

### ClientInstance::GetTopScreenName
**结构: `(int)(ClientInstance*,std::string*)`**  
`1.20.31`中的虚表位置: 141
> 怎么找到这个函数：  
以下是该函数的伪源码，从中搜索特征（其中` + 864) + 150000000LL <`只出现一处，`) + 150000000LL <`出现两处） 

```c
//GetTopScreenName
//ClientInstance::GetTopScreenName
__int64 __fastcall sub_141333620(__int64 a1, __int64 a2)
{
  __int64 perf_frequency; // rbx
  __int64 perf_counter; // rax
  __int64 v6; // rax
  double v7; // xmm0_8
  _OWORD *v8; // rbx
  float v9; // xmm1_4
  __int64 v10; // rax
  _QWORD *v11; // r12
  volatile signed __int32 *v12; // r13
  __int64 v13; // rdi
  __int64 v14; // rbp
  __int64 v15; // rcx
  float v16; // xmm0_4
  __int64 v17; // rax
  _OWORD *v18; // rcx
  __int64 v19; // rax
  _QWORD *v20; // rbx
  bool v21; // al
  __int64 v22; // rbx
  __int64 v23; // rax
  __int64 v24; // rdi
  _QWORD *v25; // r14
  _QWORD *i; // rbx
  __int64 v27; // r8
  char v28; // al
  _BYTE *v29; // rax
  bool v30; // cl
  bool v31; // al
  __int64 v32; // rbx
  PSRWLOCK SRWLock[2]; // [rsp+28h] [rbp-B0h] BYREF
  __int128 v36; // [rsp+38h] [rbp-A0h]
  __int128 v37; // [rsp+48h] [rbp-90h]
  _QWORD v38[4]; // [rsp+58h] [rbp-80h] BYREF
  char v39; // [rsp+78h] [rbp-60h]
  __int64 v40; // [rsp+80h] [rbp-58h]

  v38[0] = 7LL;
  v38[1] = &off_144E3DB70;
  v38[3] = 0LL;
  v38[2] = 0LL;
  perf_frequency = _Query_perf_frequency();
  perf_counter = _Query_perf_counter();
  if ( perf_frequency == 10000000 )
    v6 = 100 * perf_counter;
  else
    v6 = 1000000000 * (perf_counter / perf_frequency) + 1000000000 * (perf_counter % perf_frequency) / perf_frequency;
  v39 = 1;
  v40 = v6;
  v7 = sub_143E8A110();
  v8 = (_OWORD *)(a1 + 2704);
  v9 = v7 - *(double *)(a1 + 2696);
  sub_1406F3EC0(a1 + 2704, v9);
  *(double *)(a1 + 2696) = v7;
  v37 = 0LL;
  v10 = *(_QWORD *)(a2 + 64);
  if ( v10 )
    _InterlockedIncrement((volatile signed __int32 *)(v10 + 8));
  v11 = *(_QWORD **)(a2 + 56);
  *(_QWORD *)&v37 = v11;
  v12 = *(volatile signed __int32 **)(a2 + 64);
  *((_QWORD *)&v37 + 1) = v12;
  if ( v11 )
  {
    v13 = *(_QWORD *)(a1 + 512);
    v14 = *(_QWORD *)(a1 + 520);
    if ( v13 != v14 )
    {
      do
      {
        sub_140A48180((__int64 *)(v13 + 8));
        v13 += 32LL;
      }
      while ( v13 != v14 );
      *(_QWORD *)(a1 + 520) = *(_QWORD *)(a1 + 512);
    }
    *(_QWORD *)(a2 + 172) = *(_QWORD *)(a1 + 1532);
    *(_DWORD *)(a2 + 180) = *(_DWORD *)(a1 + 1540);
    *(_QWORD *)(a2 + 160) = *(_QWORD *)(a1 + 1544);
    *(_DWORD *)(a2 + 168) = *(_DWORD *)(a1 + 1552);
    *(_OWORD *)(a2 + 184) = xmmword_145A66928;
    *(_QWORD *)(a2 + 200) = qword_145A66938;
    v15 = *(_QWORD *)(a1 + 464);
    if ( v15 < 0 )
    {
      v17 = *(_QWORD *)(a1 + 464) & 1LL | ((unsigned __int64)v15 >> 1);
      v16 = (float)(int)v17 + (float)(int)v17;
    }
    else
    {
      v16 = (float)(int)v15;
    }
    *(float *)(a2 + 8) = v16;
    v18 = (_OWORD *)(a2 + 224);
    v19 = 3LL;
    do
    {
      *v18 = *v8;
      v18[1] = v8[1];
      v18[2] = v8[2];
      v18[3] = v8[3];
      v18[4] = v8[4];
      v18[5] = v8[5];
      v18[6] = v8[6];
      v18 += 8;
      *(v18 - 1) = v8[7];
      v8 += 8;
      --v19;
    }
    while ( v19 );
    *v18 = *v8;
    v18[1] = v8[1];
    v18[2] = v8[2];
    v18[3] = v8[3];
    v18[4] = v8[4];
    v18[5] = v8[5];
    *((_QWORD *)v18 + 12) = *((_QWORD *)v8 + 12);
    *(_QWORD *)(a2 + 16) = a1 + 512;
    *(_OWORD *)SRWLock = 0LL;
    v36 = 0LL;
    sub_1401ABA30((__int64)SRWLock);
    v20 = (_QWORD *)v36;
    v21 = (_QWORD)v36
       && *(_QWORD *)v36
       && (*(unsigned __int8 (__fastcall **)(_QWORD))(**(_QWORD **)v36 + 8LL))(*(_QWORD *)v36)
       && (*(unsigned __int8 (__fastcall **)(_QWORD))(*(_QWORD *)*v20 + 432LL))(*v20);
    *(_BYTE *)(a2 + 216) = v21;
    v22 = _Query_perf_frequency();
    v23 = _Query_perf_counter();
    if ( v22 == 10000000 )
      v24 = 100 * v23;
    else
      v24 = 1000000000 * (v23 % v22) / v22 + 1000000000 * (v23 / v22);
    v25 = *(_QWORD **)(a1 + 456);
    for ( i = (_QWORD *)*v25; i != v25; i = (_QWORD *)*i )
    {
      v27 = i[8];
      if ( v27 )
      {
        v28 = *(_BYTE *)(v27 + 856);
        if ( v28 )
        {
          if ( v28 == 1 )
            goto LABEL_30;
        }
        else if ( *(_QWORD *)(v27 + 864) + 150000000LL < v24 )
        {
          *(_BYTE *)(v27 + 856) = 1;
LABEL_30:
          *(_WORD *)(a2 + 213) = 257;
          *(_BYTE *)(a2 + 212) = 1;
          v29 = (_BYTE *)(v27 + 935);
          v30 = *(_BYTE *)(v27 + 934) || *v29;
          *(_BYTE *)(a2 + 213) = v30;
          *(_BYTE *)(a2 + 214) = v30;
          v31 = *(_BYTE *)(v27 + 934) || *(_BYTE *)(v27 + 936) || *v29;
          *(_BYTE *)(a2 + 214) = v31;
          sub_14083B690(v11, (float *)a2, v27, 0);
        }
      }
    }
    v32 = *(_QWORD *)(*(_QWORD *)(a2 + 40) + 24LL);
    *(_BYTE *)(v32 + 120) = 1;
    sub_14391FDF0(
      (_QWORD *)(v32 + 64),
      *(_QWORD *)(*(_QWORD *)(v32 + 72)
                + 8 * ((*(_QWORD *)(v32 + 88) + *(_QWORD *)(v32 + 96) - 1LL) & (*(_QWORD *)(v32 + 80) - 1LL))));
    *(_BYTE *)(v32 + 120) = 1;
    if ( *(_BYTE *)(v32 + 112) && (unsigned __int64)(*(_QWORD *)(v32 + 96) - 1LL) <= *(_QWORD *)(v32 + 104) )
      *(_BYTE *)(v32 + 112) = 0;
    if ( (*(_QWORD *)(v32 + 96))-- == 1LL )
      *(_QWORD *)(v32 + 88) = 0LL;
    if ( *((_QWORD *)&v36 + 1) )
      sub_1400E93C0(*((volatile signed __int32 **)&v36 + 1));
    if ( LOBYTE(SRWLock[1]) )
      sub_143F4AFA0(SRWLock[0]);
  }
  if ( v12 )
    sub_1400E93C0(v12);
  return sub_1426E73B0(v38);
}
```
`1.21.30` 开始源代码有所变化：  
```c
__int64 __fastcall ClientInstance::getTopScreenName(__int64 a1, __int64 a2)
{
  volatile signed __int32 *v4; // rdi
  __int64 *v5; // r14
  __int64 *v6; // rax
  __int64 v7; // rcx
  __int64 v8; // rax
  volatile signed __int32 *v9; // rax
  volatile signed __int32 *v10; // rcx
  volatile signed __int32 *v11; // rcx
  __int64 v13; // [rsp+28h] [rbp-50h] BYREF
  volatile signed __int32 *v14; // [rsp+30h] [rbp-48h]
  __int64 v15; // [rsp+38h] [rbp-40h] BYREF
  volatile signed __int32 *v16; // [rsp+40h] [rbp-38h]
  __int64 v17; // [rsp+48h] [rbp-30h] BYREF
  volatile signed __int32 *v18; // [rsp+50h] [rbp-28h]
  __int64 v19; // [rsp+58h] [rbp-20h]
  volatile signed __int32 *v20; // [rsp+60h] [rbp-18h]

  v4 = 0LL;
  v5 = (__int64 *)(*(__int64 (__fastcall **)(__int64, __int64 *))(*(_QWORD *)a1 + 2016LL))(a1, &v15);
  v6 = (__int64 *)(*(__int64 (__fastcall **)(__int64, __int64 *))(*(_QWORD *)a1 + 2040LL))(a1, &v13);
  v7 = v6[1];
  if ( v7 )
    _InterlockedIncrement((volatile signed __int32 *)(v7 + 8));
  v17 = *v6;
  v18 = (volatile signed __int32 *)v6[1];
  v8 = v5[1];
  if ( v8 )
    _InterlockedIncrement((volatile signed __int32 *)(v8 + 8));
  v19 = *v5;
  v20 = (volatile signed __int32 *)v5[1];
  sub_1402381A0(&v17, a2);
  if ( v20 )
    sub_1400E5EB0(v20);
  if ( v18 )
    sub_1400E5EB0(v18);
  v13 = 0LL;
  v9 = v14;
  v10 = 0LL;
  v14 = 0LL;
  if ( v9 )
  {
    sub_1400E5EB0(v9);
    v10 = v14;
  }
  if ( v10 )
    sub_1400E5EB0(v10);
  v15 = 0LL;
  v11 = v16;
  v16 = 0LL;
  if ( v11 )
  {
    sub_1400E5EB0(v11);
    v4 = v16;
  }
  if ( v4 )
    sub_1400E5EB0(v4);
  return a2;
}
```
> 搜索字符串`world_loading_progress_scree`所在的函数，会找到多个，1.21.30是最下面的一个  
> 如果反汇编后 往上能看到 类似 We failed to allocate %zu bytes. 的字符串，且不再有其他的字符串 就找对了  
> 回到这个函数的虚表，往下再找 5 个虚函数就差不多是 getTopScreenName 了  

// 第二种方法  
搜索字符串 
- `disconnectionScreen.connectionLost`
- `disconnectionScreen.badPacket`
- `ClientSimTick`
- `ServerRealTick`
- `ClientRealTick`

定位到函数开头之后 能看到 `off_144E3DB70` 而 ClientInstance::GetTopScreenName 函数的开头也能看到 `off_144E3DB70`
复制 `off_144E3DB70`, 寻找函数，大概能找到20个左右，然后找伪C结构和上述函数差不多的即时ClientInstance::GetTopScreenName


// 第三种方法（未完成
`start_screen`
在主界面 CE搜索此字符串，大概会有27个结果，但一般第一个结果的地址和其他地址的区别非常大
这个地址就是关键地址 因为切换界面后，内容变化还能变回来的就这一个
但怎么依靠这个地址找到 关键函数还没法找到
