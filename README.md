# micropy-convert
A source to source compiler tool based on Clang Libtooling to convert Arduino Sketches(C/C++) to MicroPython. Developed for Arduino during Google Summer of Code 2020.

## Currently supported code transformations
- **Digital I/O:** digitalRead(), digitalWrite(), pinMode()
- **Analog I/O:** analogRead(), analogWrite()
- **Advanced I/O:** pulseIn()
- **Time:** delay(), delayMicroseconds(), micros(), millis()
- **Math:** pow(), sqrt(), cos(), sin(), tan()
- **Characters:** isAlpha(), isAlphaNumeric(), isAscii(), isDigit(), isLowerCase(), isPunct(), isSpace(), isUpperCase(), isWhitespace()
- **Constants:** INPUT, OUTPUT, INPUT_PULLUP, PI, EULER
- **Sketch:** loop(), setup(), for(), if(), curly braces {}

## Installation Instructions

To run the tool you require a full install of both Clang/LLVM and Libtooling along with the **Ninja** build generator (not a linker — linkers such as `lld` or `gold` work alongside Ninja). You can use the instructions on [this page](https://clang.llvm.org/docs/LibASTMatchersTutorial.html). The download+build process may take anywhere from 1.5 hours to 5+ hours depending on your computer, and may consume up to 16 GB of RAM.

Using `-DCMAKE_BUILD_TYPE=Release` and `-DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra"` in the CMake step is required so `clang-tools-extra` targets are configured and built quickly.

1.) Clone this repository.

2.) Place the `micropy-convert` folder inside the `clang-tools-extra` directory:
  
    $ cp -r micropy-convert clang-llvm/llvm-project/clang-tools-extra/

3.) Register `micropy-convert` in `clang-llvm/llvm-project/clang-tools-extra/CMakeLists.txt` by adding the following line at the end of that file (otherwise CMake/Ninja will skip building `build/bin/micropy-convert`):

    add_subdirectory(micropy-convert)

4.) Place the `Arduino-headerfiles` folder inside the `llvm-project` directory:
    
    $ cp -r Arduino-headerfiles clang-llvm/llvm-project/

5.) Configure (if not already configured) and build the tool by running **ninja** from inside the `build` directory:
    
    $ cd clang-llvm/llvm-project/build
    $ ninja micropy-convert

This produces the binary at `clang-llvm/llvm-project/build/bin/micropy-convert`.
    
## Using the tool

Place the file which has to be translated into the Arduino-headerfiles folder. Make sure it has a **.cpp** extension and has #include "Arduino.h" header. This forces the tool to use our modified header files. Then type:

    $ ~/clang-llvm/llvm-project/build/bin/micropy-convert FILENAME.cpp --
    
The converted output will be visible on the terminal, as well as an output.txt file located within the same folder.

For more information on how to modify and build the tool with more nodes, read [Report.md](https://github.com/AshutoshPandey123456/micropy-convert/blob/master/Report.md)

![Example](https://github.com/AshutoshPandey123456/micropy-convert/blob/master/Example.png)
