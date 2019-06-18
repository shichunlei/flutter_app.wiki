# Flutter开发中的一些Tips

## 1.部件溢出

异常大致如下：

```java
A RenderFlex overflowed by 22 pixels on the bottom.
```
![](https://user-gold-cdn.xitu.io/2019/6/12/16b4bd845fa30126?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

![](https://user-gold-cdn.xitu.io/2019/6/12/16b4bd845f984ffa?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

可以看到底部溢出了22个像素，可能在18：9的手机以上不太会出现这种问题，因为屏幕的高度足够。但是这种16：9的手机可能会暴露出来。解决的方法有两种：


1. 包一层SingleChildScrollView，让你的页面可以滑动起来。
2. 在Scaffold中设置resizeToAvoidBottomInset为false。默认为ture，防止部件被遮挡。如果使用了这个方法，如果底部有输入框，则会造成遮挡。

大家可以根据实际需求选择。

## 2.输入框的遮挡


