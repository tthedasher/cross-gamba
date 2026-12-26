# HIGH / LOW
A simple console gambling game developed by Malcolm Trude in C++, and ported to Linux (and theoretically, other systems) by Tony Groves.

Made and tested with visual studio 2026 community edition (Windows) and `vim` + `g++` (Ubuntu-based Linux).
<img width="301" height="182" alt="image" src="https://github.com/user-attachments/assets/defa73a0-2680-4085-a798-0984ee0196a8" />

Rules: Out of 100, guess if the random number will be either 51 to 100 (HIGH) or 1 to 50 (LOW).

Controls: Type numbers when the program prompts you and press enter to submit.

To play on Windows, go into the release tab and download the `.exe` file.
To play on Linux (requires `g++` for compilation), either download the binary executable or compile from source by running:
```
g++ -std=c++11 Source.cpp -o gamba
chmod +x gamba
./gamba
```
