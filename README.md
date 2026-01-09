# custom_canvas
针对PyQT调用canvas时（如Labelimg），canvas传递了float，而PyQT只能接收int/Qpoint等类型而报错的问题，修改了canvas.py；可替换.\Python/Lib\site-packages\libs\canvas.py
## 解决问题描述
用以解决类似以下问题：
```bash
(base) PS C:\Users\Administrator> labelimg "E:\Xixiang\tray_control\dataset\tray_rack" "E:\Xixiang\tray_control\dataset\Class_names.txt" Traceback (most recent call last): File "C:\ProgramData\miniconda3\Lib\site-packages\libs\canvas.py", line 530, in paintEvent p.drawLine(self.prev_point.x(), 0, self.prev_point.x(), self.pixmap.height()) ~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ TypeError: arguments did not match any overloaded call: drawLine(self, l: QLineF): argument 1 has unexpected type 'float' drawLine(self, line: QLine): argument 1 has unexpected type 'float' drawLine(self, x1: int, y1: int, x2: int, y2: int): argument 1 has unexpected type 'float' drawLine(self, p1: QPoint, p2: QPoint): argument 1 has unexpected type 'float' drawLine(self, p1: Union[QPointF, QPoint], p2: Union[QPointF, QPoint]): argument 1 has unexpected type 'float'
```
不影响其他功能
