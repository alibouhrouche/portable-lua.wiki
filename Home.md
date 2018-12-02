Welcome to the portable-lua wiki!
## Getting Started
Hello.lua
```lua
print("Hello, World!");
```
Build.lua
```lua
hello = plua.new(1); -- Create A New Portable Lua File with One Section
hello:setconf(1); -- Set Configuration To 1
hello:setfile(1,"hello.lua"); -- Add hello.lua to the section
hello:SetCharacteristics(1,1); -- Set this section as executable
hello:rename(1,"hello"); -- rename the section
hello:savefile("hello.out"); -- Save The Portable lua File
```
Build
```
C:\> lua Build.lua
C:\> copy /b lua.exe+hello.out hello.exe
lua51.exe
hello.lua
        1 file(s) copied.
C:\> hello.exe
Hello, World!
```