# Documentation

1. [Building **accelerando**](#building-accelerando)
2. [Tests](#tests)
3. [Benchmarks](#benchmarks)

## Building **accelerando**

Requirements:

* C++17 compliant compiler and standard library implementation
* [Meson](http://mesonbuild.com) build system

**accelerando** is not intended to be built once and installed on your system like many other libraries. Instead, it is intended that you build it as a part of your project. This allows **accelerando** to always be built with the same compiler flags as the rest of your project, ensuring compatibility.

One simple way to include **accelerando** in your project is to add it as a **git** submodule, as shown below.

```
> git submodule add git@github.com:KyleMayes/accelerando.git subprojects/accelerando
```

Once **accelerando** is available to your project, the Meson build system makes it easy to build it as a part of your project. The line below can be added to your `meson.build` file to add **accelerando** as a subproject.

```meson
accel = subproject('accelerando')
```

**accelerando** does not require exceptions or RTTI and supports disabling them. Both exceptions and RTTI are enabled by default, but they can be disabled by altering the `default_options` as shown below.

```meson
accel = subproject('accelerando', default_options : ['disable_exceptions=true', 'disable_rtti=true'])
```

Adding **accelerando** as a subproject is enough to build **accelerando** itself, but to be able to compile benchmarks and tests that use **accelerando** you need to be able to include the **accelerando** headers and link to the **accelerando** static library. Both of these can be acquired by querying the `accelerando` subproject as shown below.

```meson
accel_headers = accel.get_variable('headers')
accel_library = accel.get_variable('accel')
```

## Tests

[Examples](https://github.com/KyleMayes/accelerando/blob/master/examples/tests.cpp)

## Benchmarks

[Examples](https://github.com/KyleMayes/accelerando/blob/master/examples/benchmarks.cpp)