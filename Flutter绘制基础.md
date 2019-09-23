# CustomPainter
Flutter 中实现绘制的主要是CustomPainter类、

我们一般继承这个类,来使用它；


***dart
class MyPainter extends CustomPainter{
  @override
  void paint(Canvas canvas, Size size) {
  }

  @override
  bool shouldRepaint(CustomPainter oldDelegate) {
    return null;
  }

}
***


