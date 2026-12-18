run the following command within your project root to add all dependencies:

```dart
dart pub add drift drift_flutter path_provider dev:drift_dev dev:build_runner
```

Notice the following file structure, you will need to create your 'table'.dart files and database.dart file,
then you will need to download and place the sqlite3.wasm & drift_worker.js files in the top of the web/ folder

sqlite3.wasm: https://github.com/simolus3/sqlite3.dart/releases
Get drift_worker.js: https://github.com/simolus3/drift/releases

```toml
lib/
├── data/
│   ├── tables/
│   │   └── todo_table.dart
│   └── database.dart
└── main.dart

web/
├── sqlite3.wasm    (add this file)
└── drift_worker.js    (add this file)

```

fill data/tables/todo_table.dart with the following content:

```dart
import 'package:drift/drift.dart';

class TodoItems extends Table {

IntColumn get id => integer().autoIncrement()();
TextColumn get title => text().withLength(min: 6, max: 32)();
TextColumn get content => text().named('body')();
DateTimeColumn get createdAt => dateTime().nullable()();

}
```

fill data/database.dart with the following content:

```dart
import 'package:drift/drift.dart';
import 'package:drift_flutter/drift_flutter.dart';
///import all your tables
import 'tables/todo_table.dart';

part 'database.g.dart';

@DriftDatabase(tables: [
	//add all tables
	TodoItems
])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_connectWithDriftFlutter());

  @override
  int get schemaVersion => 1;

  static QueryExecutor _connectWithDriftFlutter() {
    return driftDatabase(
      name: 'my_app_db',
      web: DriftWebOptions(
        sqlite3Wasm: Uri.parse('sqlite3.wasm'),
        driftWorker: Uri.parse('drift_worker.js'),
      ),
    );
  }
}

```

Build Database:

````dart
dart run build_runner build --delete-conflicting-outputs
```****
````
