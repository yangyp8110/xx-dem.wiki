## package-info 示例
![package-info](https://github.com/yangyp8110/markdown-images/blob/master/java-img/pkage-info.png)

## package-info.java
```java

@PkAnnotation(value = "this is a package desc annotation")
package com.pkage.demo.controller;

import com.pkage.demo.PkAnnotation;
import lombok.Data;

@Data
class PkClass {
    private String name;
    private Integer age;
}

class PkConst {
    static final String ROOT_PACKAGE_NAME = "com.pkage.demo.controller";
}
```

```java
    @RequestMapping("/d1")
    public void d1() {
        Package aPackage = Package.getPackage(PkConst.ROOT_PACKAGE_NAME);
        PkAnnotation annotation = aPackage.getAnnotation(PkAnnotation.class);
        if(annotation != null) {
            System.out.println(annotation.value());
        }

        PkClass pkClass = new PkClass();
        pkClass.setAge(24);
        pkClass.setName("张三");

        Class<?>[] interfaces = ITest.class.getInterfaces();
    }
```