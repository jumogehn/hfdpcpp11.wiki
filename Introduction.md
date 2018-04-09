Things I've done from [Glenn's original version](https://hfdpcpp.codeplex.com/)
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
* Singlton pattern in it is especially not good. It is bad.
