![Version](https://img.shields.io/badge/Version-v0.4.1-blue)

# Simple usage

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

## Result

![choices](https://github.com/user-attachments/assets/29f646e7-adcd-4660-bc42-0e19688a1d7f)

# Template usage: `Choices` of `Choices`

Simply, define Choices which manages single digit, bind up and down direction keys, and combine the Arabic numeral sprites provided by Asset to create a "digit dial".

Using the versatility of template here, define Choices to manage the "digit dial" type, bind the left and right direction keys, and put the created "digit dials" as an option to become n-digit "digit dial" - combination lock.

```cpp
#include "CLIEngine/assets/numbers.hpp"
#include "CLIEngine/widgets/choices.hpp"

int main()
{
    CLIEngine::Choices<std::shared_ptr<CLIEngine::Choices<intP>>> lock{
        CLIEngine::Key::RIGHT, CLIEngine::Key::LEFT, CLIEngine::Key::SELECT
    };
    for (intP d = 0; d < 4; ++d) {
        std::shared_ptr<CLIEngine::Choices<intP>> digit = std::make_shared<CLIEngine::Choices<intP>>(
            CLIEngine::Key::UP, CLIEngine::Key::DOWN, CLIEngine::Key::SELECT
        );
        for (intP i = 0; i < 10; ++i) {
            digit->add(i, {10 * d + 1, 2}, CLIEngine::Assets::sprites_arabicnumbers_8x5_font1[i], {{}, {}, {}});
        }
        
        lock.add(
            digit,
            {10 * d, 1},
            {
                {
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          "
                },
                {
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          "
                },
                {
                    "GGGGGGGGGG",
                    "G        G",
                    "G        G",
                    "G        G",
                    "G        G",
                    "G        G",
                    "GGGGGGGGGG"
                }
            },
            {
                {
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          "
                },
                {
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          ",
                    "          "
                },
                {
                    "XXXXXXXXXX",
                    "X        X",
                    "X        X",
                    "X        X",
                    "X        X",
                    "X        X",
                    "XXXXXXXXXX"
                }
            }
        );
    }

    std::vector<intP> password{0, 0, 0, 0};
    
    std::cout << "Set your password (4 digit): ";
    
    intP input;
    std::cin >> input;
    if (input < 0 || input > 9999) {
        throw std::runtime_error("password should 4 digit integer.");
    }
    for (int d = 3; d >= 0; --d) {
        password[d] = input % 10;
        input /= 10;
    }

    for (intP index = lock.index(); index < lock.size(); ++index) {
        lock.get()->draw();
        ++lock;
    }
    
    std::vector<intP> trial{0, 0, 0, 0};
    CLIEngine::moveCursor({0, 8});
    std::cout << "Current trial: " << trial[0] << trial[1] << trial[2] << trial[3];

    while (true) {
        auto digit = lock.input(CLIEngine::getKey());
        lock.draw();

        if (digit.has_value()) { // digit selected
            while (true) {
                auto number = digit.value()->input(CLIEngine::getKey());
                digit.value()->draw();
                if (number.has_value()) {
                    trial[lock.index()] = number.value();
                    CLIEngine::moveCursor({0, 8});
                    std::cout << "Current trial: " << trial[0] << trial[1] << trial[2] << trial[3];
                    break;
                }
            }
        }

        if (password == trial) {
            CLIEngine::moveCursor({0, 9});
            std::cout << "You solved password!";
            break;
        }
    }
}
```

## Result

![combination_lock](https://github.com/user-attachments/assets/ec7381de-8367-4999-8bd2-4c99811e9b75)
