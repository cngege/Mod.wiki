### Block::playerDestroy

> 调用流程： Block::playerDestroy -> XXXXXXBlock::playerDestroy(LeavesBlock::playerDestroy) -> BlockLegacy::playerDestroy  

* 首先通过 BlockSource找到 Block
* （Block虚表和BlockLegacy虚表连着的）
* 要么通过 Block虚表  186 定位到 BlockLegacy::playerDestroy
* 要么通过 Block获取BlockLegacy，
* 然后直接 通过 BlockLegacy虚表184定位到BlockLegacy::playerDestroy
* 其实这时候的BlockLegacy::playerDestroy 并不是 BlockLegacy::playerDestroy
* 而是继承于BlockLegacy的子类 的复写BlockLegacy::playerDestroy方法
* 也就是上面调用流程的 XXXXBlock::playerDestroy
* 所以只要找到 它的调用者就是 Block::playerDestroy
* 至于 Block到BlockLegacy
* 从 Block::keepState 函数就可以确定
* (BlockLegacy *)*((_QWORD *)this + 6);