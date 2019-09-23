# CustomPainter

> Flutter 中实现绘制的主要是CustomPainter类、

> 我们一般继承这个类,来使用它；

```dart
class MyPainter extends CustomPainter{
  @override
  void paint(Canvas canvas, Size size) {
  }

  @override
  bool shouldRepaint(CustomPainter oldDelegate) {
    return null;
  }
}
```

> 然后放在父控件的child里用CustomPaint包裹

```dart
child:  CustomPaint(
    size: Size(200,200),
    painter: MyPainter())
```
# 开始：Paint()

> 自定义绘制非常简单，创建好 Paint 对象，重写 paint()，绘制代码放在paint()里面，大概就是这样：

```dart
Paint _paint = Paint()
  ..color = Colors.amber //画笔颜色
  ..strokeCap = StrokeCap.round //画笔笔触类型
  ..isAntiAlias = true //是否启动抗锯齿
  ..strokeWidth = 15.0; //画笔的宽度

@override
void paint(Canvas canvas, Size size) {
  // 画个实心圆
  canvas.drawCircle(Offset(200, 200), 100, _paint);
}

```

![](https://user-gold-cdn.xitu.io/2019/2/16/168f52d675e9a5ce?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

# Canvas和Paint基础

> Canvas.drawXXX() 系列方法和 Paint 的基础掌握了，就能够进行简单的绘制需求。

1. Canvas 类下的所有 draw- 开头的方法，例如 drawCircle() drawArc()
2. Paint 的初始化

```dart
Paint _paint = Paint()
  ..color = Colors.deepOrange//画笔颜色
  ..strokeCap = StrokeCap.round //画笔笔头类型
  ..isAntiAlias = true //是否开启抗锯齿
  ..blendMode = BlendMode.src//颜色混合模式
  ..style = PaintingStyle.fill //画笔样式，默认为填充
  ..colorFilter = ColorFilter.mode(Colors.blueAccent,
      BlendMode.src) //颜色渲染模式
  ..maskFilter = MaskFilter.blur(BlurStyle.inner, 3.0) //模糊遮罩效果
  ..filterQuality = FilterQuality.high //颜色渲染模式的质量
  ..strokeWidth = 5.0; //画笔的宽度复制代码
```


> 好了，基础介绍完了，大家可以直接点击下方，打开Flutter官方文档查看原汁原味的资料哦

1.[Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html)
2.[Paint](https://api.flutter.dev/flutter/dart-ui/Paint-class.html)




