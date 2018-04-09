hfdpcpp11
=========

hfdpcpp11 means Headfirst Design Patterns' sample source codes for C++ 11 (C++ 0x).

Originally this work has begun by [Glenn Puchtel](https://hfdpcpp.codeplex.com/). But it is not written in C++ 11. And it only supports Windows Visual Studio. So I added some advancements there. It is [my earlier version](https://github.com/Jeonghum/hfdpcpp_s). Specially I drew many UML diagrams with it. Then C++ is improved to C++ 11/14/17/and now it is still being upgraded. While I study new C++ 11 specs, I reworked with [my earlier version](https://github.com/Jeonghum/hfdpcpp_s). And finally I open this.

Please feel free to contact me if you have any opinion.

Things I've done from Glenn's original version
* C++11 specifications applied
* [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) applied
* Multi platform support implemented via [cmake](https://cmake.org/)
* Tested with Visual Leak Detector and confirmed no memory leak (One singlton sample has minor sort of leak but the other singlton sample solves it)
* UML diagrams added

Things I've done from [my earlier version](https://github.com/Jeonghum/hfdpcpp_s)
* C++11 specifications applied
* [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) applied
* Tested with Visual Leak Detector and confirmed no memory leak (One singlton sample has minor sort of leak but the other singlton sample solves it)

I don't recommend to refer [my earlier version](https://github.com/Jeonghum/hfdpcpp_s) any more. Because
* It includes many memory leaks.
* Singlton pattern in it is specially not good.

Jeonghum