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