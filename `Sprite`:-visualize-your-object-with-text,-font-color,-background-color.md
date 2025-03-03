- 1st list of string indicates text, which will be written on terminal
- 2nd list of string indicates font color, text on same location (row and col) will be written with corresponding color code.
- 3rd list of string indicates background color, background on same location (row and col) will be drawn with corresponding color code

> [!WARNING]
> when you use \ (backslash), it is considered as escape character, so you have to write it twice.

# Sample Code 1: CLIEngine logo

```cpp
#include "CLIEngine/core.hpp"

int main()
{
    CLIEngine::Sprite logo(
        {
            "_____ _      _____ ______             _             ",
            "/ ____| |    |_   _|  ____|           (_)           ",
            "| |   | |      | | | |__   _ __   __ _ _ _ __   ___ ",
            "| |   | |      | | |  __| | '_ \\ / _` | | '_ \\ / _ \\",
            "| |___| |____ _| |_| |____| | | | (_| | | | | |  __/",
            "\\_____|______|_____|______|_| |_|\\__, |_|_| |_|\\___|",
            "                                  __/ |             ",
            "                                 |___/              "
        },
        {
            "RRRRRRBBBBBBBGGGGGGXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "RRRRRRBBBBBBBGGGGGGXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "RRRRRRBBBBBBBGGGGGGXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "RRRRRRBBBBBBBGGGGGGXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "RRRRRRBBBBBBBGGGGGGXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "RRRRRRBBBBBBBGGGGGGXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "RRRRRRBBBBBBBGGGGGGXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "RRRRRRBBBBBBBGGGGGGXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
        },
        {
            "                   aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
            "                   aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
            "                   aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
            "                   aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
            "                   aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
            "                   aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
            "                   aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
            "                   aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
        }
    );

    while (true) {
        logo.draw();
        Sleep(1000); // update every 1000ms = 1s
    }
}
```

# Sample Code 1 Result

![image](https://github.com/user-attachments/assets/3a47d6fa-dec7-4bd4-b397-b8b8490e6f5b)

# Sample Code 2: smile face

This example shows that using only background color (empty text and font colors) can express clear drawing.

```cpp
#include "CLIEngine_core.hpp"

int main()
{
    CLIEngine::Sprite smile_face(
        {
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
        },
        {
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
            "                                        ",
        },
        {
            "WWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWW",
            "WWWWWWWWWWWWWWXXXXXXXXXXXWWWWWWWWWWWWWWW",
            "WWWWWWWWWWXXXXXXYYYYYYYXXXXXXWWWWWWWWWWW",
            "WWWWWWWWXXXXXYYYYYYYYYYYYYYXXXXXWWWWWWWW",
            "WWWWWWXXXXYYYYYYYYYYYYYYYYYYYYXXXXWWWWWW",
            "WWWWWXXXYYYYYYYYYYYYYYYYYYYYYYYYXXXWWWWW",
            "WWWWXXXYYYYYYYYXXYYYYYYXXYYYYYYYYYXXWWWW",
            "WWWXXYYYYYYYYYXXXXYYYYXXXXXYYYYYYYYXXWWW",
            "WWWXXYYYYYYYYXXYXXYYYYXXYXXYYYYYYYYXXWWW",
            "WWXXYYYYYYYYYYXXXXYYYYXXXXYYYYYYYYYYXXWW",
            "WWXXYYYYXXYYYYYYYYYYYYYYYYYYYYXXYYYYXXWW",
            "WWXXYYYYXXXYYYYYYYYYYYYYYYYYYXXXYYYYXXWW",
            "WWWXXYYYYXXXXYYYYYYYYYYYYYYXXXXYYYYXXWWW",
            "WWWXXXYYYYYXXXXXXYYYYYYXXXXXXYYYYYXXXWWW",
            "WWWWXXXYYYYYYXXXXXXXXXXXXXXYYYYYYXXXWWWW",
            "WWWWWXXXYYYYYYYYYYYYYYYYYYYYYYYYXXXWWWWW",
            "WWWWWWWXXXXYYYYYYYYYYYYYYYYYYXXXXWWWWWWW",
            "WWWWWWWWWXXXXXXYYYYYYYYYYXXXXXXWWWWWWWWW",
            "WWWWWWWWWWWWXXXXXXXXXXXXXXXXWWWWWWWWWWWW",
            "WWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWW"
        }
    );
    while (true) {
        smile_face.draw();
        Sleep(1000); // update every 1000ms = 1s
    }

    return 0;
}
```

# Sample Code 2 Result

![image](https://github.com/user-attachments/assets/af0fc2f9-f51d-4793-8af7-f142af68f167)
