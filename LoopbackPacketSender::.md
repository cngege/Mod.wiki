### 构造函数：

```c
// LoopbackPacketSender::LoopbackPacketSender 参数
LoopbackPacketSender::LoopbackPacketSender(uchar,NetworkHandler &)
LoopbackPacketSender::LoopbackPacketSender(v30, *((_BYTE *)this + 1224), a3);

// ClientInstance::init 参数
unsigned __int64 __fastcall ClientInstance::init(
        ClientInstance *this,
        int a2,                                 // Core::FilePathManager
        NetworkHandler *a3,
        __int64 a4,                             // Timer
        __int64 a5,                             // Timer
        __int64 a6,                             // gsl::not_null<Bedrock::NonOwnerPointer<Social::IUserManager>> const&
        unsigned int a7,
        __int64 a8)                             // IGameModuleApp &
```
- 首先通过字符串`"A client task group"` 定位 `ClientInstance::init`   
- 往下10行左右， 找到一个函数 有三个参数，第三个参数是 a3
- 这个函数就是 `LoopbackPacketSender::LoopbackPacketSender`

