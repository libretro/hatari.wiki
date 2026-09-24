**webOS:**

```
/usr/bin/cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE="<your toolchain root>/share/buildroot/toolchainfile.cmake" \
	-DENABLE_LIBRETRO=ON -DENABLE_HATARI=OFF -DENABLE_LIBRETRO_STATIC_DEPS=ON . -B"build/webos-armv7a"
/usr/bin/cmake --build "build/webos-armv7a" --target hatari_libretro --config Release -- -j16
```

**Windows:**

```
export PKG_CONFIG_LIBDIR=/usr/x86_64-w64-mingw32/lib/pkgconfig
export PKG_CONFIG_PATH=/usr/x86_64-w64-mingw32/share/pkgconfig
cmake -B build/win64-ming-release -DCMAKE_BUILD_TYPE=Release -DENABLE_LIBRETRO=ON \
	-DENABLE_HATARI=OFF -DENABLE_TOOLS=OFF -DENABLE_STATIC_ZLIB=ON -DENABLE_STATIC_CAPSIMAGE=ON -DCMAKE_TOOLCHAIN_FILE=../toolchain-mingw64.cmake -G Ninja
```

**Linux x64:**

```
cmake ../.. -DENABLE_LIBRETRO=ON -DENABLE_HATARI=OFF -DENABLE_TOOLS=OFF -DENABLE_STATIC_ZLIB=ON -DENABLE_STATIC_CAPSIMAGE=ON
```

**Android:**

```
cmake -DCMAKE_BUILD_TYPE=Release -DENABLE_LIBRETRO=ON -DENABLE_HATARI=OFF -DENABLE_TOOLS=OFF -DENABLE_STATIC_ZLIB=ON -DENABLE_STATIC_CAPSIMAGE=ON \
	-DANDROID_PLATFORM=android-21 -DCMAKE_TOOLCHAIN_FILE=$NDK_ROOT/build/cmake/android.toolchain.cmake -DANDROID_STL=c++_static -DANDROID_ABI=arm64-v8a . -Bbuild/android-arm64-v8a
cmake --build build/android-arm64-v8a --target hatari_libretro --config Release -- -j16
```

**PS Vita:**

```
cmake -DENABLE_LIBRETRO=ON -DENABLE_HATARI=OFF -DENABLE_TOOLS=OFF -DENABLE_STATIC_ZLIB=OFF -DENABLE_STATIC_CAPSIMAGE=OFF . -Bbuild/vita -DCMAKE_BUILD_TYPE=Release -DLIBRETRO_STATIC=ON -DLIBRETRO_SUFFIX=_vita -DCMAKE_TOOLCHAIN_FILE=${VITASDK}/share/vita.toolchain.cmake
cmake --build build/vita --target hatari_libretro --config Release -- -j16
```