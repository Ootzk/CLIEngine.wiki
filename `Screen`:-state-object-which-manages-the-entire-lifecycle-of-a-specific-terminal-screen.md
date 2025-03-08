![Version](https://img.shields.io/badge/Version-v0.4.1-blue)

# Usage

I'll explain `Screen` class with making a simple project:
- keep current screen if no event occurs
- if you press a specific button, switches to corresponding screen
- also visualize some information from the previous screen

Below is the goal flowchart.
```mermaid
flowchart LR
    C((Screen C))
    L((Screen L))
    I((Screen I))

    C -- press right --> L
    C -- press left --> I
    L -- press right --> I
    L -- press left --> C
    I -- press right --> C
    I -- press left --> L
```

# Sample Code

NavigationScreen a implementation of screen including `Choices` which manages(navigating) the next screen.

```cpp
#include "CLIEngine/assets/logo.hpp"
#include "CLIEngine/screens/navigation_screen.hpp"

int main()
{
    CLIEngine::Sprite spriteMenu{
        {
            "      <sample>      ",
            "  navigation_screen ",
            "                    ",
            "    choice screen   ",
            "                    ",
            "          C         ",
            "          L         ",
            "          I         ",
            "                    ",
            "                    "
        },
        {
            "                    ",
            "                    ",
            "                    ",
            "                    ",
            "                    ",
            "          R         ",
            "          B         ",
            "          G         ",
            "                    ",
            "                    "
        },
        {
            "                    ",
            "                    ",
            "                    ",
            "                    ",
            "                    ",
            "                    ",
            "                    ",
            "                    ",
            "                    ",
            "                    "
        }
    };

    auto menu = std::make_shared<NavigationScreen>("Menu", spriteMenu, CLIEngine::Choices<std::shared_ptr<CLIEngine::Screen>>{});
    auto C = std::make_shared<NavigationScreen>("Screen_C", CLIEngine::Assets::sprite_logo_C, CLIEngine::Choices<std::shared_ptr<CLIEngine::Screen>>{});
    auto L = std::make_shared<NavigationScreen>("Screen_L", CLIEngine::Assets::sprite_logo_L, CLIEngine::Choices<std::shared_ptr<CLIEngine::Screen>>{});
    auto I = std::make_shared<NavigationScreen>("Screen_I", CLIEngine::Assets::sprite_logo_I, CLIEngine::Choices<std::shared_ptr<CLIEngine::Screen>>{});

    menu->add_choice(
        C,
        CLIEngine::Coordinate{8, 5},
        CLIEngine::Sprite{{"> C <"}, {"RRRRR"}, {"     "}},
        CLIEngine::Sprite{{"  C  "}, {"RRRRR"}, {"     "}}
    );
    menu->add_choice(
        L,
        CLIEngine::Coordinate{8, 6},
        CLIEngine::Sprite{{"> L <"}, {"BBBBB"}, {"     "}},
        CLIEngine::Sprite{{"  L  "}, {"BBBBB"}, {"     "}}
    );
    menu->add_choice(
        I,
        CLIEngine::Coordinate{8, 7},
        CLIEngine::Sprite{{"> I <"}, {"GGGGG"}, {"     "}},
        CLIEngine::Sprite{{"  I  "}, {"GGGGG"}, {"     "}}
    );
    C->add_choice(
        menu,
        CLIEngine::Coordinate{0, 0},
        CLIEngine::Sprite{{}, {}, {}},
        CLIEngine::Sprite{{}, {}, {}}
    );
    L->add_choice(
        menu,
        CLIEngine::Coordinate{0, 0},
        CLIEngine::Sprite{{}, {}, {}},
        CLIEngine::Sprite{{}, {}, {}}
    );
    I->add_choice(
        menu,
        CLIEngine::Coordinate{0, 0},
        CLIEngine::Sprite{{}, {}, {}},
        CLIEngine::Sprite{{}, {}, {}}
    );

    std::shared_ptr<CLIEngine::Screen> current = menu;
    CLIEngine::ScreenTransition msg = { current, current, {} };
    while (true) {
        msg = current->loop(msg);
        current = msg.to;
    }
    return 0;
}
```

# Result

![navigation screen](https://github.com/user-attachments/assets/c79d1294-2bf2-4c70-9c02-5a243c32c788)
