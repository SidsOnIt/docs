1. Create DataClass(s)
2. Create lib/hive/hive_adapters.dart
```dart
import 'package:hive_ce/hive.dart';
import '../models/transactions/transaction.dart';
//^ remember to import all classes & enums you want integrated, classes can use enums but they cannot import them for you

@GenerateAdapters([
  AdapterSpec<Transaction>(), //all 
  ])

part 'hive_adapters.g.dart';
```

```bash
dart run build_runner build -d
```