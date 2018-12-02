## Functions
`plua.load(filename)` Loading Plua File

`plua.new(number of sections)` Create A New Plua File

`plua.list()` List All Section `{{Name Of Section 1,Size,Characteristics},
{Name Of Section 2,Size,Characteristics}, ...}`

`plua.getn(Section Name)` Get The Number Of A Section

`plua.read(Section Number)` Read A Section As String

`plua.resetrequire()` Reset Module Loader To Local Plua File

`plua.loadlib(libname,function)` Load C Module From Local Plua file

## Plua File Interface
`pluaf:loadlib(libname,function)` Load C Module From Plua file

`pluaf:read(Section Number)` Read A Section As String

`pluaf:fread(Section Number,Type,Count,size)` Read A part Of A Section **File Isn't Seeked After Call**

`pluaf:fwrite(Section Number,Type,Size)` Write To A Section **File Isn't Seeked After Call**

    Type : 1 for string, 2 for Double, 3 for Integer

    Size : Required For String Only

`pluaf:fseek(Section Number, Position, From Top)` Seek Section To A Specific Position

`pluaf:getn(Section Name)` Get The Number Of A Section

`pluaf:getnofsec()` Get Number Of Sections Same As `#pluaf:list()`

`pluaf:getconf()` Get Plua File Config

`pluaf:setconf(conf)` Set Plua File Config **Need To Use bit.bor(values)**

`pluaf:SetCharacteristics(Section Number,value)` Set Section Characteristics **Need To Use bit.bor(values)**

`pluaf:isfile(Section Number)` Check if Section Point To A File

`pluaf:list()` List All Section `{{Name Of Section 1,Size,Characteristics},
{Name Of Section 2,Size,Characteristics}, ...}`

`pluaf:setrequire()` Set This File As Module Loader

`pluaf:rename(Section Number)` Rename A Section

`pluaf:alloc(Section Number,Size)` Allocate A Section **Only In plua.new(n) and 0<Section Number<n+1**

`pluaf:setfile(Section Number,filename)` Point A Section To File **Only In plua.new(n) and 0<Section Number<n+1**

`pluaf:savefile(filename)` Save New Created Plua File **Only In plua.new(n)**

`pluaf:close()` Close Plua File Handle

***

## Plua File Configuration
1 : Set Plua File As Executable Otherwise It Will Return To Lua Interpreter

2 : Load Plua Module

4 : Load Bit Module

8 : Allow C Module Memory Loading
## Section Characteristics
1 : Executable Section

2 : Lua Module

4 : Lua C Module

8 : Lua C Module Dependencies

16 : Same As The Last Section _Tell The Loader To Get The Offset And Size From The Section Before_

