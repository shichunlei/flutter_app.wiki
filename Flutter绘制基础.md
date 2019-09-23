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
  canvas.drawCircle(new Offset(200, 200), 100, _paint);
}

```






