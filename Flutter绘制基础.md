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


## 填充颜色 - drawColor(Color color, BlendMode blendMode) 

> 这个方法一般用于画板底色填充及蒙版（使用蒙版时要注意图片混合模式设为BlendMode.srcOver）

```dart
canvas.drawColor(Color.fromARGB(80, 255, 0, 0), BlendMode.srcOver);
```
![](https://user-gold-cdn.xitu.io/2019/2/16/168f535a69be184a?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

## 画圆 - drawCircle(Offset c, double radius, Paint paint)

> 第一个参数 c 是圆心点的坐标，直接new一个Offset出来填入x,y坐标就完事了，第二个参 radius 是圆的半径，paint不必多说；

```dart
canvas.drawCircle(new Offset(200, 200), 100, _paint);
```

![](https://user-gold-cdn.xitu.io/2019/2/16/168f54d6f0b50ba2?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

> 坐标系是以控件左上角开始的，跟初中学的坐标系可不一样；


## 画矩形 - drawRect(Rect rect, Paint paint)

```dart
canvas.drawRect(new Rect.fromLTWH(10, 50, 50, 50),_paint);
_paint.style = PaintingStyle.stroke; // 中途将画笔风格设为环形
canvas.drawRect(new Rect.fromLTWH(120, 50, 50, 50),_paint);
```

![](https://user-gold-cdn.xitu.io/2019/2/16/168f5574d0cb2399?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)


## 画点 - drawPoints(PointMode pointMode, List points, Paint paint) 


> 第一个参数是点的模式，分三种

* PointMode.points 
* PointMode.lines 
* PointMode.polygon 

> 第二个参数是一个点的集合，第三个参数...emmm,好了话不多说，上图

### PointMode.points - 点模式

```dart
List<Offset> points = new List();
points.add(new Offset(100, 100));
points.add(new Offset(125, 200));
points.add(new Offset(50, 150));
points.add(new Offset(150, 150));
points.add(new Offset(75, 200));
canvas.drawPoints(PointMode.points, points, _paint);
```

![](https://user-gold-cdn.xitu.io/2019/2/16/168f5845fb880ab7?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

### PointMode.lines - 情侣模式

```dart
canvas.drawPoints(PointMode.points, points, _paint);
```

![](https://user-gold-cdn.xitu.io/2019/2/16/168f58576e4d7d0e?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)


### PointMode.polygon - 连线模式

```dart
canvas.drawPoints(PointMode.polygon, points, _paint);
```

![](https://user-gold-cdn.xitu.io/2019/2/16/168f588bc37a4cc5?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

## 画椭圆 - drawOval(Rect rect, Paint paint) 


> 这个方法和drawRect()是一毛一样的，只不过一个画的是矩形，一个是椭圆



```dart
canvas.drawOval(Rect.fromLTWH(50, 50, 100, 50), _paint);
_paint.style = PaintingStyle.stroke;
canvas.drawOval(Rect.fromLTWH(170, 50, 100, 50), _paint);
```

![](https://user-gold-cdn.xitu.io/2019/2/16/168f59883925e2ba?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)




## 画一条直线 - drawLine(Offset p1, Offset p2, Paint paint) 


> p1线的起点，p2线的终点



```dart
canvas.drawLine(Offset(100, 100), Offset(200, 200), _paint);
```

![](https://user-gold-cdn.xitu.io/2019/2/16/168f59f57275a3d3?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

> Flutter并没有提供画多条线的方法，只能多写几次 drawLine() 或者使用 drawPoints() 的情侣模式

## 画圆角矩形 - drawRRect(RRect rrect, Paint paint)


```dart
canvas.drawRRect(RRect.fromLTRBR(50, 50, 200, 100, Radius.circular(10.0)), _paint);
canvas.drawRRect(RRect.fromLTRBR(50, 150, 200, 250, Radius.elliptical(10.0, 30.0)), _paint);
```

![](https://user-gold-cdn.xitu.io/2019/2/16/168f5bfacdd688d8?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

> 下面这个矩形看似纵向拉伸过了，其实没有，只是圆角模式是 elliptical （椭圆）


## 画矩形环 - drawDRRect(RRect outer, RRect inner, Paint paint)  


> 第一个参数的区域必须包括第二个参数的区域,否则无法显示；



```dart
canvas.drawDRRect(RRect.fromLTRBR(50, 50, 200, 100, Radius.circular(10.0)),
    RRect.fromLTRBR(60, 60, 190, 90, Radius.circular(10.0)), _paint);
```

![](https://user-gold-cdn.xitu.io/2019/2/17/168fa8ac59a88b3f?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

## 画圆弧或扇形 - `drawArc(Rect rect, double startAngle, double sweepAngle, bool useCenter, Paint paint)`


> 第一个参数仍然是一块矩形区域，第二个参数 `startAngle` 与第三个参数 `sweepAngle` 需要注意是弧度制，要转化一下  乘以个 ` (pi / 180.0) `就行了度（下图中红线是 0 度的位置；顺时针为正角度，逆时针为负角度），第四个参数 `useCenter` 代表是否与圆心连接，


```dart
canvas.drawArc(new Rect.fromLTWH(50, 50, 100, 50), 0.0 * (pi / 180.0), 90 * (pi / 180.0), false, _paint);
canvas.drawArc(new Rect.fromLTWH(50, 50, 100, 50), 200.0* (pi / 180.0), 90 * (pi / 180.0), true, _paint);
_paint.style = PaintingStyle.stroke; // 画线模式
canvas.drawArc(new Rect.fromLTWH(50, 50, 100, 50), 100.0* (pi / 180.0), 90 * (pi / 180.0), false, _paint);
```

![](https://user-gold-cdn.xitu.io/2019/2/17/168fab18957d2b59?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

> 以上就是 Canvas 所有的简单图形的绘制。除了简单图形的绘制， Canvas 还可以使用`drawPath(Path path, Paint paint)`来绘制自定义图形。



## 

> 

```dart

```

![]()



## 

> 

```dart

```

![]()



## 

> 

```dart

```

![]()