# Setup

使用 L 时，至少需要 saf-log-core 模块。

如果需要使用 L 的 json() 方法，则需要一个 converter 模块。L 自带了 fastjson、gson 相关的 converter 模块。开发者也可以自己实现 Converter。

```groovy
implementation 'com.safframework.log:saf-log-core:<latest-version>'
implementation 'com.safframework.log:saf-log-converter-fastjson:<latest-version>'
```

# Configuration