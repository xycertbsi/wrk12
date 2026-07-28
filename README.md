
## WRK(Windows Research Kernel) compiling
If you want to build the WRK v1.2 you need a **Windows** machine, thats 
all, and a command prompt.

The WRK contents to kernels:
- x86: for the Windows Server 2003 - **Works.**
- amd64: for the Windows XP - **I cant get it to work.** - *im working on it*

To get started you need the WRK v1.2 source code, have a lot of it and i get the right content from all and i created a github repo that have the fixed files and the right tools.
```batch
git clone https://github.com/xycertbsi/wrk12
```
After that go into the downloaded git repo folder.
```batch
cd wrk12
```
To initalize the enverimoment for the building the kernel.
```batch
wrkenv.bat
```
thats just add the tools folder to the PATH.

### x86(Windows Server 2003) kernel compiling
1. You need to make sure the toolchain(tools folder) is in the PATH.
Run this command after the wrkenv.bat.
If thats writes out this: *`YEY im hereeeeee. LETS COMPILEEEE`* its ok.
```batch
okwrkpath
```

2. Go into the  `base\ntos` folder, thats the kernel source folder:
```batch
cd base\ntos
```
List out the folder, its needs to look like this(this is from `dir` command):
```batch
2026. 07. 26.  21:45    <DIR>          build
2026. 07. 26.  21:05    <DIR>          cache
2026. 07. 26.  21:05    <DIR>          config
2026. 07. 26.  21:05    <DIR>          dbgk
2026. 07. 26.  21:05    <DIR>          ex
2026. 07. 26.  21:05    <DIR>          fsrtl
2026. 07. 26.  21:05    <DIR>          fstub
2026. 07. 26.  21:05    <DIR>          inc
2026. 07. 26.  21:05    <DIR>          init
2026. 07. 26.  21:05    <DIR>          io
2026. 07. 26.  21:05    <DIR>          ke
2026. 07. 26.  21:05    <DIR>          lpc
2026. 07. 26.  21:54             1 488 makefile
2026. 07. 26.  21:05    <DIR>          mm
2026. 07. 26.  21:05    <DIR>          ob
2026. 07. 26.  21:05    <DIR>          perf
2026. 07. 26.  21:05    <DIR>          ps
2026. 07. 26.  21:05    <DIR>          raw
2026. 07. 26.  21:05    <DIR>          rtl
2026. 07. 26.  21:05    <DIR>          se
2026. 07. 26.  21:05    <DIR>          vdm
2026. 07. 26.  21:05    <DIR>          verifier
2026. 07. 26.  21:05    <DIR>          wmi
```
If everything right you can start now the compiling.
3. Compileing:
```
nmake x86=
```
The `x86=` stands for the Windows Server 2003 kernel compiling.
You can clear out the Windows Server 2003 kernel compiling files:
```
nmake x86= clean
```
If you see a lot of like this:
```
 Assembling: ..\i386\debug2.asm
 Assembling: ..\i386\stringsp.asm
 Assembling: ..\i386\ioaccess.asm
 Assembling: ..\i386\largeint.asm
 Assembling: ..\i386\movemem.asm
 Assembling: ..\i386\raise.asm
 Assembling: ..\i386\stkwalk.asm
 Assembling: ..\i386\xcptmisc.asm
 Assembling: ..\i386\slist.asm
```
**THATS veryyy GOOD!**
Thats takes like a 5-6 for me.
After that you do thats all you need to find a `wrkx86.exe` in the `BUILD\EXE` folder.
Like this:
```
2026. 07. 28.  09:49            44 540 wrkx86.def
2026. 07. 28.  09:49         2 253 824 wrkx86.exe
2026. 07. 28.  09:49           260 412 wrkx86.exp
2026. 07. 28.  09:49           396 104 wrkx86.lib
2026. 07. 28.  09:49         1 011 937 wrkx86.map
2026. 07. 28.  09:49         7 113 728 wrkx86.pdb
```
Now you need a **HAL(Hardware Abstraction Layer)** for that you can get these from the `(github repo root)\w2003hals`
Here what are these HALs for:

- **halacpim.dll** - **ACPI PIC (Multi-Processor)**
- **halmacpi.dll** - **ACPI APIC (Multi-Processor)**
- **halmps.dll** - **MPS (Multi-Processor)**

I used **halmacpi.dll**.

### And thats it YOU successfully compiled the Windows Server 2003 Kernel! GG.

If you want to use it, install a normal Windows Server 2003
Link to iso: https://archive.org/download/en_win_srv_2003_r2_standard_with_sp2_cd1_X13-04790
After the installation, you need to copy the your compiled kernel(wrkx86.exe)  and the choosed HAL file(i recommend halacpim.dll) to your windows2003's `windows\system32` 
After that you just open a **Command Prompt**, type in:
```batch
notepad C:\boot.ini
```
You find this:
```
[boot loader]
timeout=30
default=multi(0)disk(0)rdisk(0)partition(1)\WINDOWS
[operating systems]
multi(0)disk(0)rdisk(0)partition(1)\WINDOWS="Windows Server 2003, Standard" /noexecute=optout /fastdetect
```
You add to the and:
```
multi(0)disk(0)rdisk(0)partition(1)\WINDOWS="WRK kernel" /kernel=wrkx86.exe /hal=halacpim.dll /fastdetect
```
To look like this:
```
[boot loader]
timeout=30
default=multi(0)disk(0)rdisk(0)partition(1)\WINDOWS
[operating systems]
multi(0)disk(0)rdisk(0)partition(1)\WINDOWS="Windows Server 2003, Standard" /noexecute=optout /fastdetect
multi(0)disk(0)rdisk(0)partition(1)\WINDOWS="MY kernel" /kernel=wrkx86.exe /hal=halacpim.dll
```
### amd64(Windows XP) kernel compiling
***not now but i working on it!***
