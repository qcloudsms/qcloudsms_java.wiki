Name
====

qcloudsms_java sdk wiki

目录
=================

* [常见问题](#issues)
    * [Android Studio使用sdk配置示例](#Android Studio使用sdk配置示例)
    * [maven解决org.json冲突示例](#maven解决org.json冲突示例)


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

maven解决org.json冲突示例
---------

qcloudsms_java依赖 `org.json:json` 这个包，当用在一些项目可能会与 `com.vaadin.external.google:android-json` 产生冲突，一种解决办法是exclude掉 `com.vaadin.external.google:android-json` (`注意`: 一些项目可能不太适合)。 下面以 `org.springframework.boot` group下面的 `spring-boot-starter-test` 和 `spring-boot-configuration-processor`为示例：

```
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-test</artifactId>
  <scope>test</scope>
  <exclusions>
    <exclusion>
      <groupId>com.vaadin.external.google</groupId>
      <artifactId>android-json</artifactId>
    </exclusion>
  </exclusions>
</dependency>

<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-configuration-processor</artifactId>
  <optional>true</optional>
  <exclusions>
    <exclusion>
      <groupId>com.vaadin.external.google</groupId>
      <artifactId>android-json</artifactId>
    </exclusion>
  </exclusions>
</dependency>
```



