# liquid-dsp Windows Build Instructions

## Prerequisites

| Architecture | Toolchain |
|--------------|-----------|
| x86, x64 | [MinGW-w64](https://www.mingw-w64.org/) (GCC) |
| arm32, arm64 | [llvm-mingw](https://github.com/mstorsjo/llvm-mingw/releases) |

CMake 3.10+ is required.

**Note:** MSVC is not supported due to lack of C99 complex number support.

## Build Commands

### x64 (64-bit Intel/AMD)

```cmd
mkdir build-x64 && cd build-x64
cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON ^
  -DBUILD_AUTOTESTS=OFF -DBUILD_BENCHMARKS=OFF -DBUILD_EXAMPLES=OFF ..
cmake --build . -j4
```

### x86 (32-bit Intel/AMD)

```cmd
mkdir build-x86 && cd build-x86
cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON ^
  -DCMAKE_C_FLAGS="-m32" -DCMAKE_CXX_FLAGS="-m32" ^
  -DBUILD_AUTOTESTS=OFF -DBUILD_BENCHMARKS=OFF -DBUILD_EXAMPLES=OFF ..
cmake --build . -j4
```

### arm32 (32-bit ARM)

Requires llvm-mingw. Adjust the path to your installation:

```cmd
set LLVM_MINGW=C:\llvm-mingw\bin
mkdir build-arm32 && cd build-arm32
cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON ^
  -DCMAKE_C_COMPILER=%LLVM_MINGW%\armv7-w64-mingw32-gcc.exe ^
  -DCMAKE_CXX_COMPILER=%LLVM_MINGW%\armv7-w64-mingw32-g++.exe ^
  -DBUILD_AUTOTESTS=OFF -DBUILD_BENCHMARKS=OFF -DBUILD_EXAMPLES=OFF ..
cmake --build . -j4
```

### arm64 (64-bit ARM)

Requires llvm-mingw. Adjust the path to your installation:

```cmd
set LLVM_MINGW=C:\llvm-mingw\bin
mkdir build-arm64 && cd build-arm64
cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON ^
  -DCMAKE_C_COMPILER=%LLVM_MINGW%\aarch64-w64-mingw32-gcc.exe ^
  -DCMAKE_CXX_COMPILER=%LLVM_MINGW%\aarch64-w64-mingw32-g++.exe ^
  -DBUILD_AUTOTESTS=OFF -DBUILD_BENCHMARKS=OFF -DBUILD_EXAMPLES=OFF ..
cmake --build . -j4
```

## Output

After building, copy artifacts to the appropriate folder:

| File | Description |
|------|-------------|
| `libliquid.dll` | Shared library |
| `libliquid.dll.a` | Import library (MinGW) |

To generate MSVC-compatible import library:

```cmd
llvm-dlltool -m arm64 -d libliquid.def -l libliquid.lib -D libliquid.dll
```

Replace `-m arm64` with `-m arm` for arm32, `-m i386:x86-64` for x64, or `-m i386` for x86.
