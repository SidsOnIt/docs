```dart
flutter pub add hive_ce hive_ce_flutter flutter_riverpod riverpod_annotation dev:hive_ce_generator dev:build_runner dev:riverpod_generator: dev:riverpod_lint
```

```dart
import 'package:flutter/material.dart'
import 'package:youtube/home_page.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:hive_ce/hive.dart';
import 'package:youtube/hive/hive_registrar.g.dart';
  
void main() async {
  
  Hive
    ..init('.')
    ..registerAdapters();

  await Hive.openBox('transactions');

  runApp(
    ProviderScope(
      child: MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: HomePage()
    );
  }
}
```