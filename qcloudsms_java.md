Name
====

qcloudsms_java sdk wiki

目录
=================

* [常见问题](#issues)
    * [Android Studio使用sdk配置示例](Android Studio使用sdk配置示例)
    * [maven解决org.json冲突示例](maven解决org.json冲突示例)


常见问题
===========

Android Studio使用sdk配置示例
---------

`注意`: qcloudsms_java 主要提供给java后端开发使用，本质上不支持Android Studio项目开发，也没有在Android Studio项目中充分测试过，请慎重考虑

```
android {
    packagingOptions {
        exclude 'META-INF/DEPENDENCIES'
    }
}
dependencies {
    compile (group: 'com.github.qcloudsms', name: 'qcloudsms', version: '1.0.2') {
        force = true
    }
}
configurations {
    compileClasspath {
        resolutionStrategy.force 'commons-codec:commons-codec:1.11'
        resolutionStrategy.force 'org.apache.httpcomponents:httpclient:4.5.3'
        resolutionStrategy.force 'org.json:json:20170516'
    }
}
```

