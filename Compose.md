`compose :: [Functions] -> Function(Data)`

```dart
var a = (x) {
  x.add(3);

  return x;
};
var b = (x) => x.last;
var c = compose([a, b]);

print('${c([1, 2])}'); // 3
```