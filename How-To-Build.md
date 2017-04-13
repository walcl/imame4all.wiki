

# TroubleShooting

## error: 'UINT8' does not name a type

rename `sysroot/usr/include/memory.h` to `sysroot/usr/include/memorys.h`
 
edit `sysroot/usr/include/stdlib.h`. 

\<memory.h\> -> \<memorys.h\>

[issue link](https://github.com/walcl/imame4all/issues/261)

## cp: prec-build/file2str: No such file or directory

```bash
cd src/build/
gcc file2str.c -o file2str
mkdir ../../prec-build
cp file2str ../../prec-build/
cp file2str ../../obj/droid-ios/mame64/build/
```

[issue link](https://github.com/walcl/imame4all/issues/242)

## build m68kmake

save to src/emu/cpu/m68000/makefile

```makefile
# extension for executables
EXE :=

ifeq ($(OS),Windows_NT)
EXE := .exe
endif
ifeq ($(OS),os2)
EXE := .exe
endif

ifndef verbose
  SILENT = @
endif
CC  = gcc
CXX = g++

.PHONY: all clean

all : m68kmake$(EXE) m68kops.c

clean:
	@echo Cleaning...
	-@rm -f m68kmake$(EXE)
	-@rm -f m68kmake.o
	-@rm -f m68kops.*
	
m68kmake.o: m68kmake.c
	$(SILENT) $(CC) -x c++ -std=c++11 -o "$@" -c "$<"

m68kmake$(EXE) : m68kmake.o
	@echo Linking $@...
	$(SILENT) $(CXX) -lstdc++ $^ -o $@

m68kops.c: m68kmake$(EXE) 	m68k_in.c
	@echo Generating M68K source files...
	$(SILENT) ./m68kmake$(EXE) . m68k_in.c

```

Convert m68k_in.c format to Unix
```
$ dos2unix m68k_in.c
```

Run make command

```bash
$ cd src/emu/cpu/m68000
$ make
```

[issue link](https://www.supermodel3.com/Forum/viewtopic.php?f=5&t=1118)

## build tmsmake

```bash
$ cd src/emu/cpu/tms57002
$ gcc tmsmake.c -o tmsmake -I ../../../osd
```
## Get png2bdc
Copy png2bdc.py&png.py from mame project