![Version](https://img.shields.io/badge/Version-v0.4.1-blue)

Screen transition process works well in [`Screen` sample code](https://github.com/Ootzk/CLIEngine/wiki/%60Screen%60:-state-object-which-manages-the-entire-lifecycle-of-a-specific-terminal-screen).  
However, the transition process seems to depend too much on the implementation of a particular screen.  
This means, if the number of choices increases, the implementation will become more complex and maybe potentially buggy.

`CLIEngine` provides abstraction of the total process of 'choose one by your key input'.

Let's design our new sample program, which is little bit more complex than previous sample.

```cpp
#include "CLIEngine/assets/logo.hpp"
#include "CLIEngine/widgets/choices.hpp"

int main()
{
    CLIEngine::Choices<std::string> choices{
        CLIEngine::Key::RIGHT,
        CLIEngine::Key::LEFT,
        CLIEngine::Key::SELECT
    };

    choices.add("'Command' C  ", {0, 0}, CLIEngine::Assets::sprite_logo_C, {{}, {}, {}});
    choices.add("'Line' L     ", {0, 0}, CLIEngine::Assets::sprite_logo_L, {{}, {}, {}});
    choices.add("'Interface' I", {0, 0}, CLIEngine::Assets::sprite_logo_I, {{}, {}, {}});

    std::string cache{};
    while (true) {
        choices.input(CLIEngine::getKey());
        choices.draw();

        std::string choice = choices.get();
        if (cache != choice) {
            CLIEngine::Sprite sprite{
                {"your choice is " + choice},
                {"               " + std::string(choice.size(), ' ')},
                {"               " + std::string(choice.size(), ' ')}
            };
            sprite.draw({0, 9});
            cache = choice;
        }
    }
    return 0;
}
```

# Result

![choices](https://github.com/user-attachments/assets/29f646e7-adcd-4660-bc42-0e19688a1d7f)

# Reference

If you want to see the high-level usage of templated `Choices`, see: 