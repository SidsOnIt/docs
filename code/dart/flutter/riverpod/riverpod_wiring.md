```bash
flutter pub add flutter_riverpod riverpod_annotation dev:build_runner dev:riverpod_generator: dev:riverpod_lint
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  runApp(
    const ProviderScope(
      child: App(),
    ),
  );
}

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
	  title: "MyNewApp",
      home: TodoListScreen(),
    );
  }
}
```
