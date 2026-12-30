# Scapix Java API

🇺🇦 If you like this project, please consider donating to one of the funds helping victims of russian aggression against Ukraine: [ukraine.ua](https://war.ukraine.ua/donate/)

Generated C++ headers for various Java platforms, used with [Scapix JNI](https://github.com/scapix-com/scapix-jni) C++ library:
- public classes, methods, fields and constants of JDK and Android Java APIs
- Java generics are C++ templates, with type-checked arguments and wildcards: `Map<String, List<Integer>>`
- generate headers for any Java code, including your own

```cpp
#include <scapix/java_api/java/lang/Integer.h>
#include <scapix/java_api/java/lang/System.h>
#include <scapix/java_api/java/util/ArrayList.h>

using namespace scapix::java_api;

void test()
{
    // getenv() returns java::util::Map<java::lang::String, java::lang::String>

    std::map<std::string, std::string> env = java::lang::System::getenv();

    auto list = java::util::ArrayList<java::lang::Integer>::new_object();
    list->add(1);
    int i = list->get(0)->intValue();
}
```

Generate headers for a Java library, when your project is built:

```cmake
find_package(ScapixJavaAPI REQUIRED)
scapix_java_headers(TARGET mylib_headers CLASSES mylib.jar)
target_link_libraries(example PRIVATE mylib_headers)
```

Or use `scapix_java` command line tool, attached to [releases](https://github.com/scapix-com/scapix-java-api/releases): see [Java API](https://www.scapix.com/jni/java_api/).

## Platforms

- android-21
- android-22
- android-23
- android-24
- android-25
- android-26
- android-27
- android-28
- android-29
- android-30
- android-31
- android-32
- android-33
- android-34
- android-35
- android-36
- android-37
- jdk-8
- jdk-11
- jdk-17
- jdk-21
- jdk-25

[Documentation](https://www.scapix.com/jni)\
[Example](https://github.com/scapix-com/scapix-jni-example2)

## License

Please carefully read [license agreement](LICENSE.txt).

**In short:**
If you comply with [license agreement](LICENSE.txt), you may use [Scapix JNI](https://www.scapix.com/jni) free of charge to build commercial and/or open source applications.
You may NOT modify and/or redistribute the [Scapix JNI](https://www.scapix.com/jni) product itself.
