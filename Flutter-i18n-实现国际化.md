# Flutter i18n 实现国际化

## step 1

> 安装Android Studio 插件 Flutter_i18n （当前版本是0.2）

## step 2

> 安装完成之后，重启 Android Studio，flutter项目下面会出现res/values文件夹

## step 3

> 点击同步按钮，会自动生成lib/generated/i18n.dart

## step4

```dart
MaterialApp(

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

          ///
          supportedLocales: S.delegate.supportedLocales,

          ///
          locale: mapLocales[SupportLocale.values[model.local]],

          /// 不存对应locale时，默认取值Locale('zh', 'CN')
          localeResolutionCallback:
              S.delegate.resolution(fallback: const Locale('zh', 'CN')),
);
```





