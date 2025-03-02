# Sample Code

```c++
#include "CLIEngine_core.hpp"

int main()
{
    // set terminal color theme with blue character and yellow background
    CLIEngine::setPalette(CLIEngine::Color::BLUE, CLIEngine::Color::YELLOW);
    std::cout << "Hello CLIEngine!";

    // reset default terminal color theme; white character and black background
    CLIEngine::setPalette();
    std::cout << " ";

    // set terminal color theme with red character and green background
    CLIEngine::setPalette(CLIEngine::Color::RED, CLIEngine::Color::GREEN);
    std::cout << "This is the sample code which changes the terminal color theme!" << std::endl << std::endl;

    // reset default terminal color theme; white character and black background
    CLIEngine::setPalette();

    return 0;
}
```
# Result

![image](https://github.com/user-attachments/assets/b3ae47a9-73ca-41e9-9d88-af3856c16758)

