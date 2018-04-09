hfdpcpp11
=========

hfdpcpp11 means Headfirst Design Patterns' sample source codes for C++ 11 (C++ 0x).

Originally this work has begun by [Glenn Puchtel](https://hfdpcpp.codeplex.com/). I just added some more to it. Please feel free to contact me if you have any idea.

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