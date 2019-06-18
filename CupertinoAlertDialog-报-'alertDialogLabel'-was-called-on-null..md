# Editing Flutter使用CupertinoAlertDialog 报 'alertDialogLabel' was called on null.


我在主界面监听返回键, 然后希望弹出 CupertinoAlertDialog 让用户确认是否退出, 一开始都好好的, 在我经过打包成apk之后, 这个 CupertinoAlertDialog 就开始一直报错
![](https://user-gold-cdn.xitu.io/2019/1/18/1685fd5932cb5d43?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)
一顿操作, 还是无果...只能求助谷歌, 果然翻到一个答案:
![](https://user-gold-cdn.xitu.io/2019/1/18/1685fd73003334b1?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)
也就是在 main.dart 的 MaterialApp 加入这个属性:
```dart
localizationsDelegates: [
  GlobalMaterialLocalizations.delegate,
  GlobalWidgetsLocalizations.delegate,
  YabandLocalizationsDelegate.delegate,
  const FallbackCupertinoLocalisationsDelegate(), //加入这个, 上面三个是我用来国际化的
],
```
然后创建对应的 class :
```dart
class FallbackCupertinoLocalisationsDelegate
    extends LocalizationsDelegate<CupertinoLocalizations> {
  const FallbackCupertinoLocalisationsDelegate();

  @override
  bool isSupported(Locale locale) => true;

  @override
  Future<CupertinoLocalizations> load(Locale locale) =>
      DefaultCupertinoLocalizations.load(locale);

  @override
  bool shouldReload(FallbackCupertinoLocalisationsDelegate old) => false;
}
```
这样就 ok 咯~~~

再次运行, 完美弹出 CupertinoAlertDialog ~

