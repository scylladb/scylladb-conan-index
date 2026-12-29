# scylladb-conan-index

Conan 2 recipes for ScyllaDB dependencies, laid out like
[conan-center-index](https://github.com/conan-io/conan-center-index).

## Using the index

Add a clone of this repository as a Conan remote:

```sh
git clone https://github.com/scylladb/scylladb-conan-index
conan remote add scylladb ./scylladb-conan-index --type local-recipes-index
```

Packages are then built from these recipes on demand (`--build=missing`).

## Layout

```
recipes/<name>/
├── config.yml        # version -> recipe folder
└── all/
    ├── conanfile.py
    └── test_package/
```

## Recipes

| Package | Version | Notes |
|---------|---------|-------|
| `antlr3` | 3.5.3 | ANTLR 3 tool (`antlr3` launcher + jar) and the header-only C++ runtime, with ScyllaDB's C++20 / gcc 14 header fixes. Fully vendored, since ANTLR 3 is no longer maintained upstream. Requires `openjdk` (Java ≥ 8 runs the tool) from ConanCenter, so the `conancenter` remote, or a mirror of `openjdk`, must be available. CMake: `find_package(ANTLR3)` → `ANTLR3::antlr3`. |
| `clock-bound` | 3.0.0-rc.0 | [AWS ClockBound](https://github.com/aws/clock-bound) at the commit ScyllaDB's `clock-bound` submodule points to. Client: `clockbound.h` and `libclockbound.a`, or `libclockbound.so` with `-o shared=True`. Service: the `clockbound` daemon, `cbctl`, systemd unit and sample configuration. **The package does not install the service**: the daemon must be installed and running on every host that uses the library, with the packaged `clockbound-install-service` script. See [recipes/clock-bound/README.md](recipes/clock-bound/README.md). Needs `cargo` (Rust ≥ 1.85) in `PATH` and access to crates.io when building. CMake: `find_package(clockbound)` → `clockbound::clockbound`. |
| `sccache` | 0.20.0 | [sccache](https://github.com/mozilla/sccache) compiler cache, packaged from upstream's prebuilt, statically linked (musl) release binaries, so no Rust toolchain is needed. Linux only, x86_64 and armv8. An application: use it as a `tool_requires`, which puts `sccache` in `PATH`. |

## Adding or testing a recipe

```sh
cd recipes/<name>/all
conan create . --version <version> --build=missing
```

## Prebuilt packages on Nexus

Binaries published to the `scylladb-conan` repository on Nexus
(<https://nexus.scylladb.com/repository/scylladb-conan/>), as of 2026-12-30:
60 recipe revisions, 75 x86_64 binaries, 45 armv8 binaries and 6
architecture-independent packages. Packages mirrored from ConanCenter
(`scylladb-conan-proxy`) are not listed.

- **Arch** `any`: header-only or architecture-independent package.
- **Package id** `(recipe only)`: the recipe is on Nexus, with no binary.
- `-` in a column: the setting or option is not part of the package id.

| Package | Version | Recipe revision | Package id | Arch | Compiler | cppstd | Build type | Shared |
|---------|---------|-----------------|------------|------|----------|--------|------------|--------|
| `abseil` | 20260107.1 | `883e95a7be2b767999f64669ac642e5d` | `03147766f6524f1a3d88ca829f04650324372c48` | armv8 | gcc 16 | gnu20 | Release | False |
| `abseil` | 20260107.1 | `883e95a7be2b767999f64669ac642e5d` | `838c313f1b7acdfd23b222f0156e7c264dcc2515` | x86_64 | gcc 13 | gnu17 | Release | False |
| `abseil` | 20260107.1 | `883e95a7be2b767999f64669ac642e5d` | `b2edc47b35eb9fe23c681c5d2314d90eb71a6113` | x86_64 | gcc 16 | 23 | Release | False |
| `antlr3` | 3.5.3 | `1517615c028fc78f2475ea27fc41d28c` | `da39a3ee5e6b4b0d3255bfef95601890afd80709` | any | - | - | - | - |
| `arrow` | 23.0.1 | `631f4fe3d08254a6c304a9b9c914803c` | `5c73f4e7bfa7a360bbb1134373c139d9f860bed1` | armv8 | gcc 16 | gnu20 | Release | True |
| `arrow` | 23.0.1 | `631f4fe3d08254a6c304a9b9c914803c` | `d6ecf86688b55933d7005e08a8d6e84349b9ae3c` | x86_64 | gcc 16 | gnu20 | Release | True |
| `arrow` | 26.0.1 | `49ba8cc9e532d8130a8683ec7f6572df` | `028c9ebe402106e5193fcae61bb3ee259e736650` | armv8 | gcc 16 | gnu20 | Release | True |
| `arrow` | 26.0.1 | `49ba8cc9e532d8130a8683ec7f6572df` | `05acebb0e71df688b3bb06afb0c3bca49248baa8` | x86_64 | gcc 13 | gnu20 | Release | False |
| `arrow` | 26.0.1 | `49ba8cc9e532d8130a8683ec7f6572df` | `1059d613292da6f96bc1e09018684194614cba1b` | x86_64 | gcc 16 | gnu20 | Release | False |
| `arrow` | 26.0.1 | `49ba8cc9e532d8130a8683ec7f6572df` | `296a7a22fae8d1ed06c1620f555703b2ba8397df` | armv8 | gcc 16 | gnu20 | Release | False |
| `arrow` | 26.0.1 | `49ba8cc9e532d8130a8683ec7f6572df` | `f0c09a5204387142728b640889a7746fc070e95a` | x86_64 | gcc 16 | gnu20 | Release | True |
| `autoconf` | 2.71 | `a6a1e72f3366123581564ecabba68b34` | (recipe only) | - | - | - | - | - |
| `automake` | 1.16.5 | `b91b7c384c3deaa9d535be02da14d04f` | (recipe only) | - | - | - | - | - |
| `b2` | 5.6.2 | `75c744212d9df41d9ba20226b3de735f` | `63fead0844576fc02943e16909f08fcdddd6f44b` | x86_64 | - | - | - | - |
| `benchmark` | 1.10.0 | `7fcf1950d0dfaeb2456561a379daa894` | `48fd85c179ddae5077011cfd8b3cf5f4a097d1c1` | armv8 | gcc 16 | gnu20 | Release | False |
| `benchmark` | 1.10.0 | `7fcf1950d0dfaeb2456561a379daa894` | `b9f787d17ef5bad341b94a8396aebe379bf83c14` | x86_64 | gcc 13 | gnu17 | Release | False |
| `bison` | 3.8.2 | `3a45a2c96da8e866d7c3e35855bae257` | `0bac0d80737a1d08ee8e5be908036190475e9b62` | x86_64 | - | - | Release | - |
| `boost` | 1.90.0 | `a4ba810ba2db855b251fd6b5f72c7ae9` | `69aeb9e0698e1660b7ce8e3732b2f4c45127696b` | armv8 | gcc 16 | gnu20 | Release | False |
| `boost` | 1.90.0 | `a4ba810ba2db855b251fd6b5f72c7ae9` | `c79920b2e513e43bc09c2a7f91b526cbe7abef32` | x86_64 | gcc 16 | gnu20 | Release | False |
| `boost` | 1.91.0 | `7e92e2351dbf6da6f064aed31c33a19b` | `69aeb9e0698e1660b7ce8e3732b2f4c45127696b` | armv8 | gcc 16 | gnu20 | Release | False |
| `boost` | 1.91.0 | `7e92e2351dbf6da6f064aed31c33a19b` | `c79920b2e513e43bc09c2a7f91b526cbe7abef32` | x86_64 | gcc 16 | gnu20 | Release | False |
| `bzip2` | 1.0.8 | `c470882369c2d95c5c77e970c0c7e321` | `432d7695adc526147073285e155d2ca0340bc76d` | x86_64 | gcc 13 | - | Release | False |
| `bzip2` | 1.0.8 | `c470882369c2d95c5c77e970c0c7e321` | `df8752aaeb75754746108b4983d748d3eab9be05` | armv8 | gcc 16 | - | Release | False |
| `c-ares` | 1.34.9 | `52c1c4a734d0a79cbf918dd72fbc6179` | `1c9933a9b6cef2b09395c88d5dcf6c2b7bb9688a` | armv8 | gcc 16 | - | Release | True |
| `c-ares` | 1.34.9 | `52c1c4a734d0a79cbf918dd72fbc6179` | `22644193f3ee9ac81944d49c4a84df7841239a37` | x86_64 | clang 22 | - | Release | True |
| `c-ares` | 1.34.9 | `52c1c4a734d0a79cbf918dd72fbc6179` | `34490223b0ff812317d099e844799adc5539655b` | armv8 | gcc 16 | - | Release | False |
| `c-ares` | 1.34.9 | `52c1c4a734d0a79cbf918dd72fbc6179` | `47c145dd28f761c25e8f32653b9212608868cf79` | x86_64 | gcc 13 | - | Release | False |
| `c-ares` | 1.34.9 | `52c1c4a734d0a79cbf918dd72fbc6179` | `e57f7969f86b490e2cf4b6b9051408b9b83c8e23` | x86_64 | gcc 16 | - | Release | False |
| `clock-bound` | 3.0.0-rc.0 | `0082193b9d6c1f4b0fdb3ff0022c7d08` | `c6693cd7cc29737791d002dccbe7f40e5e6d41b8` | x86_64 | - | - | - | False |
| `clock-bound` | 3.0.0-rc.0 | `0082193b9d6c1f4b0fdb3ff0022c7d08` | `cea2b46bc599083ec9f69af1869a0524737f0f0e` | armv8 | - | - | - | False |
| `clock-bound` | 3.0.0-rc.0 | `0082193b9d6c1f4b0fdb3ff0022c7d08` | `eaedb74c02200679b1a7aef716e5917fb41380a9` | x86_64 | - | - | - | True |
| `clock-bound` | 3.0.0-rc.0 | `200ec905ebb43e71ec84d6c2c02d6ae2` | `1233bdfd4a639c73f90a52b055b5222c3214817a` | armv8 | - | - | - | True |
| `clock-bound` | 3.0.0-rc.0 | `200ec905ebb43e71ec84d6c2c02d6ae2` | `c6693cd7cc29737791d002dccbe7f40e5e6d41b8` | x86_64 | - | - | - | False |
| `clock-bound` | 3.0.0-rc.0 | `200ec905ebb43e71ec84d6c2c02d6ae2` | `cea2b46bc599083ec9f69af1869a0524737f0f0e` | armv8 | - | - | - | False |
| `clock-bound` | 3.0.0-rc.0 | `200ec905ebb43e71ec84d6c2c02d6ae2` | `eaedb74c02200679b1a7aef716e5917fb41380a9` | x86_64 | - | - | - | True |
| `clock-bound` | 3.0.0-rc.0 | `dd112b6a7512c819079068c683d32a99` | `c6693cd7cc29737791d002dccbe7f40e5e6d41b8` | x86_64 | - | - | - | False |
| `clock-bound` | 3.0.0-rc.0 | `dd112b6a7512c819079068c683d32a99` | `eaedb74c02200679b1a7aef716e5917fb41380a9` | x86_64 | - | - | - | True |
| `cmake` | 3.31.12 | `71c3a0c80cc89cde62956db9e69550e0` | `63fead0844576fc02943e16909f08fcdddd6f44b` | x86_64 | - | - | - | - |
| `cmake` | 4.5.1 | `60efa24751433668330c83a45b149047` | `63fead0844576fc02943e16909f08fcdddd6f44b` | x86_64 | - | - | - | - |
| `ctre` | 3.11.0 | `76a2e6416234562faeb526f925a5c1a8` | `da39a3ee5e6b4b0d3255bfef95601890afd80709` | any | - | - | - | - |
| `flex` | 2.6.4 | `efa781fc5088b47c895bd4eef6911f2e` | `c81087b06d1a5beef0ad711fc32d45f7a425a8f3` | x86_64 | gcc 13 | - | Release | False |
| `gnu-config` | cci.20210814 | `03bc9eb827f655b3e96fc1afc6c5541d` | (recipe only) | - | - | - | - | - |
| `gperf` | 3.1 | `a7afdf8f7cccdc2dcd4d962370c33d4f` | `3593751651824fb813502c69c971267624ced41a` | x86_64 | - | - | Release | - |
| `libbacktrace` | cci.20210118 | `a7691bfccd8caaf66309df196790a5a1` | `9f23c9d691b708d0b517044bd7c0ac853fdcabf1` | armv8 | gcc 16 | - | Release | False |
| `libbacktrace` | cci.20210118 | `a7691bfccd8caaf66309df196790a5a1` | `c81087b06d1a5beef0ad711fc32d45f7a425a8f3` | x86_64 | gcc 13 | - | Release | False |
| `libcap` | 2.78 | `49ad5ecc797164ef0f16a3eeee856401` | `26f3de0e92cfc5c6e93b074138fd41a392967844` | armv8 | gcc 16 | - | Release | False |
| `libcap` | 2.78 | `49ad5ecc797164ef0f16a3eeee856401` | `b5e16bfc1c90834c7a2a9a40bf19330cdaf7a61f` | x86_64 | gcc 13 | - | Release | False |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `11aed57645a0e85de601c160b7eac93b1e820c7b` | x86_64 | clang 20 | - | Release | True |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `284c51d32011ada929b1459d97f1a1c74024ebad` | x86_64 | gcc 16 | - | Release | False |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `317b2d722a7f4cc15d3ad064453e21248e8efa43` | x86_64 | clang 22 | - | Debug | True |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `343b2d84f80bcd80e7b3fc70386ccb4e0d91e80d` | x86_64 | gcc 16 | - | Release | True |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `3884943399d188bfe8d83996426ab8fe3ffe4a6a` | armv8 | clang 22 | - | Release | True |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `7969fcc17d210e6a0e70a6e1d3ac594957cea85b` | x86_64 | clang 22 | - | Release | True |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `9f23c9d691b708d0b517044bd7c0ac853fdcabf1` | armv8 | gcc 16 | - | Release | False |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `c2967c3b3741cf86e4b508aa7a170d4f479b05e7` | x86_64 | clang 20 | - | Debug | True |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `c6ba75a49d01b24213beec98d8903a1714c062a0` | x86_64 | clang 20 | - | Release | False |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `cc5f148341cf7ff48335bfffb66e721c2f93e8b5` | armv8 | gcc 16 | - | Release | True |
| `libdeflate` | 1.25 | `49fcd3fe6c130c2ec5a01cabb0481ded` | `f481974a91260f46503c9e41eb301f719e733cba` | x86_64 | clang 20 | - | Debug | False |
| `libdeflate` | 1.26 | `be09e67f6ce826e8187f2049a8ab624d` | `284c51d32011ada929b1459d97f1a1c74024ebad` | x86_64 | gcc 16 | - | Release | False |
| `libdeflate` | 1.26 | `be09e67f6ce826e8187f2049a8ab624d` | `9f23c9d691b708d0b517044bd7c0ac853fdcabf1` | armv8 | gcc 16 | - | Release | False |
| `libevent` | 2.1.12 | `7a7a21762e2b4ed13d29aee3e10c19e7` | `2914e2f13c549dc63f377cc63540fe65eaaaed43` | armv8 | gcc 16 | - | Release | False |
| `libevent` | 2.1.12 | `7a7a21762e2b4ed13d29aee3e10c19e7` | `e0777ab3f35496f9608ac8815b93d29c21136e53` | x86_64 | gcc 16 | - | Release | False |
| `libevent` | 2.1.12 | `7a7a21762e2b4ed13d29aee3e10c19e7` | `ff751cc6599f2d7539dd81280003eb1b23bef102` | x86_64 | gcc 13 | - | Release | False |
| `libmount` | 2.39.2 | `18ecce5b2bb71fa551db2b911953c6fb` | `9f23c9d691b708d0b517044bd7c0ac853fdcabf1` | armv8 | gcc 16 | - | Release | False |
| `libmount` | 2.39.2 | `18ecce5b2bb71fa551db2b911953c6fb` | `c81087b06d1a5beef0ad711fc32d45f7a425a8f3` | x86_64 | gcc 13 | - | Release | False |
| `libselinux` | 3.6 | `5a78ff6ae5034eeaac8da723361a8ce4` | `f0d87880581d3353109f77fec6b7e9a38feaca49` | armv8 | gcc 16 | - | Release | False |
| `libselinux` | 3.6 | `5a78ff6ae5034eeaac8da723361a8ce4` | `f41a7bcb66468bf069449696f1bfba1593009495` | x86_64 | gcc 13 | - | Release | False |
| `libsystemd` | 262.2 | `e410c56896425fe919237e2c7407dac9` | `0a95f86c31233b2fcad901cd6aec1974a131a964` | x86_64 | gcc 16 | - | Release | True |
| `libsystemd` | 262.2 | `e410c56896425fe919237e2c7407dac9` | `2de3471fe0a390621f3963113b134586a658fbbd` | x86_64 | gcc 16 | - | Release | True |
| `libsystemd` | 262.2 | `e410c56896425fe919237e2c7407dac9` | `ee1b6a30f5474441958055126de5cea8965281b5` | armv8 | gcc 16 | - | Release | True |
| `libtool` | 2.4.7 | `e7ba69655fa510cbd215ff62a48e35ed` | (recipe only) | - | - | - | - | - |
| `libxcrypt` | 4.4.36 | `4b4e8f20794f1997dd59eeed0b7cdcfb` | `9f23c9d691b708d0b517044bd7c0ac853fdcabf1` | armv8 | gcc 16 | - | Release | False |
| `libxcrypt` | 4.4.36 | `4b4e8f20794f1997dd59eeed0b7cdcfb` | `c81087b06d1a5beef0ad711fc32d45f7a425a8f3` | x86_64 | gcc 13 | - | Release | False |
| `lz4` | 1.9.4 | `a2f02ad3908618757c68d3618256a196` | `9f23c9d691b708d0b517044bd7c0ac853fdcabf1` | armv8 | gcc 16 | - | Release | False |
| `lz4` | 1.9.4 | `a2f02ad3908618757c68d3618256a196` | `c81087b06d1a5beef0ad711fc32d45f7a425a8f3` | x86_64 | gcc 13 | - | Release | False |
| `m4` | 1.4.19 | `1727f439cf74e83826ec96d0b4904eee` | `3593751651824fb813502c69c971267624ced41a` | x86_64 | - | - | Release | - |
| `meson` | 1.12.1 | `0a8fe72c169de9b47d039c6c2e475ee5` | `da39a3ee5e6b4b0d3255bfef95601890afd80709` | any | - | - | - | - |
| `mimalloc` | 2.2.4 | `fb7967404a8df22c8df969e47b7900f2` | `4c848203b3c0d88c63954c9dda2b55fd3c309b1d` | armv8 | gcc 16 | gnu20 | Release | False |
| `mimalloc` | 2.2.4 | `fb7967404a8df22c8df969e47b7900f2` | `85394fe62756ba09f4486723d3f5ce8c77002177` | x86_64 | gcc 13 | gnu17 | Release | False |
| `ninja` | 1.13.2 | `c8c5dc2a52ed6e4e42a66d75b4717ceb` | `3593751651824fb813502c69c971267624ced41a` | x86_64 | - | - | Release | - |
| `openjdk` | 21.0.2 | `275461a6408068c79212a73d65ad984f` | (recipe only) | - | - | - | - | - |
| `openssl` | 3.6.5 | `3c1311f37543e7140f33fe5989f315c2` | `2b3974c4b301ca0ec05d3d544dc3c61cefbf1fca` | x86_64 | gcc 13 | - | Release | False |
| `openssl` | 3.6.5 | `3c1311f37543e7140f33fe5989f315c2` | `f18ee344b5bb271f8eafec78469ce37253babf5b` | armv8 | gcc 16 | - | Release | False |
| `pcre2` | 10.42 | `400023ebf65f1dfcb63bb5ac5c06342c` | `13c7d0420a04a0f56aed6123ff4e08c922f0ad95` | armv8 | gcc 16 | - | Release | False |
| `pcre2` | 10.42 | `400023ebf65f1dfcb63bb5ac5c06342c` | `8e5f10347d65800c84ce7b9b6bacf7859a5a4e2c` | x86_64 | gcc 13 | - | Release | False |
| `pkgconf` | 2.2.0 | `4ac315b50ef734072b00ff3aacbf52bf` | `c0b621fd4b3199fe05075171573398833dba85f4` | x86_64 | - | - | Release | - |
| `rapidjson` | cci.20250205 | `dc3e0ac7034c35032b107673d9f9bae3` | `da39a3ee5e6b4b0d3255bfef95601890afd80709` | any | - | - | - | - |
| `re2` | 20251105 | `8579cfd0bda4daf0683f9e3898f964b4` | `30178d6edb8dc2417e67355330e563690b0f7389` | x86_64 | gcc 16 | 23 | Release | False |
| `re2` | 20251105 | `8579cfd0bda4daf0683f9e3898f964b4` | `86e3143eddf862a61ca895e96d177df22cb3be69` | x86_64 | gcc 13 | gnu17 | Release | False |
| `re2` | 20251105 | `8579cfd0bda4daf0683f9e3898f964b4` | `c7669163c6014d2552a1c930986329c96eb88e84` | armv8 | gcc 16 | gnu20 | Release | False |
| `sccache` | 0.20.0 | `2561d6017645d8e2d94b0b43ca22685b` | `63fead0844576fc02943e16909f08fcdddd6f44b` | x86_64 | - | - | - | - |
| `sccache` | 0.20.0 | `2561d6017645d8e2d94b0b43ca22685b` | `c93719558cf197f1df5a7f1d071093e26f0e44a0` | armv8 | - | - | - | - |
| `scylla-c-ares` | 1.34.8 | `28a25d5fb6d2f561a786f7c2d2cd2bf1` | `e425c0b913cf26103c8a592ba57939e6b442536c` | x86_64 | gcc 16 | - | Release | False |
| `scylla-c-ares` | 1.34.9 | `834a140e10717e4281f2b71c49d2f983` | `062926e71bcb7d6178d77e8ed32db35cb4931221` | armv8 | gcc 16 | - | Release | False |
| `scylla-c-ares` | 1.34.9 | `834a140e10717e4281f2b71c49d2f983` | `e425c0b913cf26103c8a592ba57939e6b442536c` | x86_64 | gcc 16 | - | Release | False |
| `scylla-c-ares` | 1.34.9 | `834a140e10717e4281f2b71c49d2f983` | `f6af3e6818ae4fcbcd27fb3b82ec5888af2f69a3` | x86_64 | gcc 16 | - | Release | True |
| `scylla-c-ares` | 1.34.9 | `834a140e10717e4281f2b71c49d2f983` | `fe655871676f08e8b726ea6fb00a31f2c518de16` | armv8 | gcc 16 | - | Release | True |
| `simdjson` | 4.6.4 | `00493333c58d3e0766bcbd015274a9e2` | `0865f559a7cf60f9f6e5cd78224a18053229459d` | armv8 | gcc 16 | gnu20 | Release | False |
| `simdjson` | 4.6.4 | `00493333c58d3e0766bcbd015274a9e2` | `6d18f0ba7ce7f714e0032f81a3ff62333f5c1d3c` | x86_64 | gcc 13 | gnu17 | Release | False |
| `snappy` | 1.1.9 | `23f887efb447e3e14ada195edd032e7e` | `03147766f6524f1a3d88ca829f04650324372c48` | armv8 | gcc 16 | gnu20 | Release | False |
| `snappy` | 1.1.9 | `23f887efb447e3e14ada195edd032e7e` | `264f1c65040e4e97f26e0fb49f5d22a8a16b700f` | x86_64 | gcc 13 | gnu17 | Release | False |
| `thrift` | 0.21.0 | `5bc570802955a912ae4398fae81b3115` | `a1d3f7e5ada1be6dd00172e412e2cc072ae6d0a7` | x86_64 | gcc 16 | gnu20 | Release | False |
| `thrift` | 0.21.0 | `5bc570802955a912ae4398fae81b3115` | `fb4da2567a803e44a6a90dec020d388151e4076d` | armv8 | gcc 16 | gnu20 | Release | False |
| `thrift` | 0.25.0 | `6180548d35018a765e4d1f383e015e7c` | `135de91edaae0bce46e20022f2f9ee9e81556f98` | x86_64 | gcc 16 | gnu20 | Release | False |
| `thrift` | 0.25.0 | `6180548d35018a765e4d1f383e015e7c` | `1d400dc4be3c3d1e2b2a98ffd7d590507033bf5b` | x86_64 | gcc 16 | gnu20 | Release | False |
| `thrift` | 0.25.0 | `6180548d35018a765e4d1f383e015e7c` | `69b8393d3dc43e8a58d056545dc2c9227a1bf625` | armv8 | gcc 16 | gnu20 | Release | False |
| `thrift` | 0.25.0 | `6180548d35018a765e4d1f383e015e7c` | `6ea33a8aca8fcad3e1953be1b1f4cfdf2497fde2` | armv8 | gcc 16 | gnu20 | Release | False |
| `thrift` | 0.25.0 | `6180548d35018a765e4d1f383e015e7c` | `80d1c4235b842d73099ed49f1b754d4c7bcbfd8f` | x86_64 | gcc 13 | gnu17 | Release | False |
| `uriparser` | 0.9.8 | `c4b2a191b62c15c4f0f7ffc2d9a30a32` | `be8b3b87e99d4ec3851a3f0d9cc4661c35b5dfa3` | armv8 | gcc 16 | - | Release | False |
| `uriparser` | 0.9.8 | `c4b2a191b62c15c4f0f7ffc2d9a30a32` | `fc41828f53c636ed27b2e9107ffab45d83956124` | x86_64 | gcc 13 | - | Release | False |
| `xsimd` | 14.0.0 | `0925747d035b2fd3385bf7940c77c5dd` | `da39a3ee5e6b4b0d3255bfef95601890afd80709` | any | - | - | - | - |
| `xsimd` | 14.2.0 | `8b2dba6fb790ec8b2f6ab819cf8e97f1` | `da39a3ee5e6b4b0d3255bfef95601890afd80709` | any | - | - | - | - |
| `xxhash` | 0.8.3 | `c37268da641a0cf1d38d1f0f01912ef3` | `0cd0c2fbbadf545ff22410d392f5ef48b01bb9f9` | x86_64 | clang 20 | - | Debug | False |
| `xxhash` | 0.8.3 | `c37268da641a0cf1d38d1f0f01912ef3` | `4f70ef23d7a736cf1fdf0ac55f653e44841fbb5a` | x86_64 | clang 20 | - | Release | False |
| `xxhash` | 0.8.4 | `1145a3671b8dc9ab9101a8df0a5982de` | `367bfa5b7d2e5b475a5b34b6a5376af574b65b94` | armv8 | gcc 16 | - | Release | False |
| `xxhash` | 0.8.4 | `1145a3671b8dc9ab9101a8df0a5982de` | `5a8a954bf8afff652af5107606a661ddc9db6869` | x86_64 | gcc 16 | - | Release | False |
| `xxhash` | 0.8.4 | `1145a3671b8dc9ab9101a8df0a5982de` | `767b3e85da50cb16bfac0a552d62a5f6326cf599` | x86_64 | gcc 16 | - | Release | True |
| `xxhash` | 0.8.4 | `1145a3671b8dc9ab9101a8df0a5982de` | `80c314d3a0383a57b05045b00640e07538270c0c` | x86_64 | clang 20 | - | Debug | True |
| `xxhash` | 0.8.4 | `1145a3671b8dc9ab9101a8df0a5982de` | `ad72c65425215ccb07222ea58c6889612251ba23` | armv8 | clang 22 | - | Release | True |
| `xxhash` | 0.8.4 | `1145a3671b8dc9ab9101a8df0a5982de` | `b2ad52dc58930d494a4ece8c5247121b583cdb27` | x86_64 | clang 20 | - | Release | True |
| `xxhash` | 0.8.4 | `1145a3671b8dc9ab9101a8df0a5982de` | `e2601fc882853df419d2e9c2e741496712bbbf7e` | x86_64 | clang 22 | - | Debug | True |
| `xxhash` | 0.8.4 | `1145a3671b8dc9ab9101a8df0a5982de` | `eff08b4160aeae3008eabfb2eef33d1a3b6e4c85` | x86_64 | clang 22 | - | Release | True |
| `xxhash` | 0.8.4 | `1145a3671b8dc9ab9101a8df0a5982de` | `fffb7234ed4e1f155458546cde296a59ae60b036` | armv8 | gcc 16 | - | Release | True |
| `xz_utils` | 5.8.5 | `cdc393af3273bd16b7a0e80035a52fab` | `78c980ab7932a21bec49ac20129c07ae443f4f19` | x86_64 | gcc 13 | - | Release | False |
| `xz_utils` | 5.8.5 | `cdc393af3273bd16b7a0e80035a52fab` | `cbb9d1590c918ea996114d105300ba8d5fa10283` | armv8 | gcc 16 | - | Release | False |
| `zlib` | 1.3.1 | `cac0f6daea041b0ccf42934163defb20` | (recipe only) | - | - | - | - | - |
| `zlib` | 1.4 | `f51abf05ab684e2283b6d4c1243b624f` | `9f23c9d691b708d0b517044bd7c0ac853fdcabf1` | armv8 | gcc 16 | - | Release | False |
| `zlib` | 1.4 | `f51abf05ab684e2283b6d4c1243b624f` | `c81087b06d1a5beef0ad711fc32d45f7a425a8f3` | x86_64 | gcc 13 | - | Release | False |
| `zstd` | 1.5.7 | `b68ca8e3de04ba5957761751d1d661f4` | `37f60e96fabd90de19a29ec7e7968b118c0cedf4` | x86_64 | gcc 13 | - | Release | False |
| `zstd` | 1.5.7 | `b68ca8e3de04ba5957761751d1d661f4` | `fcb6cabb727e52f272e633f9d5f4cc4b388ca79f` | armv8 | gcc 16 | - | Release | False |
| `zstd` | 1.6.0 | `ad6c506403c552ffd7b5fb66b3fd41ae` | `37f60e96fabd90de19a29ec7e7968b118c0cedf4` | x86_64 | gcc 13 | - | Release | False |
| `zstd` | 1.6.0 | `ad6c506403c552ffd7b5fb66b3fd41ae` | `fcb6cabb727e52f272e633f9d5f4cc4b388ca79f` | armv8 | gcc 16 | - | Release | False |

To list the binaries of one recipe yourself:

```sh
conan list "<name>/<version>#*:*" -r scylladb-conan
```
