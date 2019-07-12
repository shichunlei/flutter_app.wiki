# Flutter i18n 实现国际化

## step 1

> 安装Android Studio 插件 Flutter_i18n （当前版本是0.2）

## step 2

> 安装完成之后，重启 Android Studio，flutter项目下面会出现res/values文件夹

## step 3

> 点击同步按钮，会自动生成lib/generated/i18n.dart

## step4

```dart
return  MaterialApp(
    title: "Flutter Demo",
    ...
    /// localizationsDelegates 列表中的元素时生成本地化集合的工厂
    localizationsDelegates: [
        // 为Material Components库提供本地化的字符串和其他值
        GlobalMaterialLocalizations.delegate,
        // 定义widget默认的文本方向，从左往右或从右往左
        GlobalWidgetsLocalizations.delegate,
        S.delegate
    ],
    supportedLocales: S.delegate.supportedLocales,
    locale: mapLocales[SupportLocale.values[model.local]],
    localeResolutionCallback: S.delegate.resolution(fallback: const Locale('zh', 'CN')),
);
```

Flutter 入口程序一般都是这个样子,针对涉及国际化的每个字段,简单的说明一下:

|字段|含义|
|----|----|



localizationsDelegates
国际化代理类,这个只需知道是国际化字符串资源类的集合即可,一般我们会将自定义的国际化字符串对象在这里声明;具体功能可以查看[LocalizationsDelegate]类


supportedLocales
系统支持的语言环境,比如中文简体,中文繁体等等,注意的是,locale要同时赋值语言和国家,以英文为例:Locale("en", "")


localeResolutionCallback
如果当前手机设置的语言环境或者说宿主app设置的语言环境不在 supportedLocales 中,那么需要默认一个locale值,不默认也可以,系统会默认取支持列表supportedLocales中第一个值


locale
自己设定一个当前语言locale,如果不设置或者设置为null,就取宿主app当前的语言环境(等价于设置语言环境为:"跟随系统")





