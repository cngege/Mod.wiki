### 首先确定你要找哪个虚表地址
**比如我要找 `ClientInstance`的虚表**
_首先我肯定没办法通过BDS符号找到对应的地方_

* 第一步我们要先获取Win10基岩版 ida的伪c代码， 并按下 `Ctrl+F5` 保存单文件
* 然后我们通过`ClientInstance` 的地址值 获取它的虚表`*(uintptr_t**)ClientInstance`
* 比如这里是:`7FF71BAE7AE8`
* 好，我们复制这个值，打开CE，进入内存视图，（或者直接减去基址）
* 右键前往地址，粘贴:`7FF71BAE7AE8` 回车
* 这样我们就能看到偏移，比如：`Minecraft.Windows.exe + 5007AE8`
* 我们复制 `5007AE8`
* 进入伪c代码文件
* 查找：（如果不能找到就把第一个5去掉，但一般不用）
* 正常就能找到比如类似 `off_145007AE8` 这样的值
* 我们看这是在哪个函数中，比如：`_QWORD *__fastcall sub_140379B00(__int64 a1)`
* 我们复制 `379B00` 然后在前面加上 `Minecraft.Windows.exe +`  变成： `Minecraft.Windows.exe +  379B00`
* 复制，再次来到 CE的内存视图，进入这个地址：往下找，
* 记得虚表地址 是`7FF71BAE7AE8`，偏移写法是 `Minecraft.Windows.exe + 5007AE8`
* 我们往下看哪个是 `lea xxx,[Minecraft.Windows.exe + 5007AE8]`
* 就能用特征码定位 虚表地址了