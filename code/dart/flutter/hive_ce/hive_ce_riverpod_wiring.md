```dart
flutter pub add hive_ce hive_ce_flutter flutter_riverpod riverpod_annotation dev:hive_ce_generator dev:build_runner dev:riverpod_generator: dev:riverpod_lint
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() async {
	await Hive.initFlutter();
	await Hive.openBox("MY_BOX");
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
			title: 'New Application',
			home: const HomePage(),
		);
	}
}
```