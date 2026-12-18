Install Dependencies:

```dart
Boxes layout example:

db/
│
├── users/
│   └── users.table
│
├── custom_fields/
│   ├── custom_field_defs.table      # id, entity_type, key, type, validation, metadata
│   └── custom_field_values.table    # id, entity_id, field_id, value
│
├── logs/
│   └── audit_log.table
│
└── system/
    └── settings.table
```

Install Dependencies:

```dart
flutter pub add hive_ce hive_ce_flutter dev:hive_ce_generator dev:build_runner
```

Create dart.main

```dart
import 'package:flutter/material.dart';
import 'package:hive_ce_flutter/hive_flutter.dart';
import 'package:hive/home_page.dart';

void main() async {
  await Hive.initFlutter();
  await Hive.openBox("MY_BOX");
  runApp(const App());
}

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: HomePage(),
    );
  }
}
```

Home_Page Example:

```dart
import 'package:flutter/material.dart';
import 'package:hive_ce_flutter/hive_flutter.dart';

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
} class _HomePageState extends State<HomePage> {
	
	//assign box to var
  final _myBox = Hive.box("MY_BOX");
	
	//how to make text controller
  final _textController = TextEditingController();

  List todos = [];

  @override
  void initState() {
    todos = _myBox.get("TODO_LIST") ?? [];
    super.initState();
  }

  //open new todo dialog widget
  void openNewTodo() {
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text("Add task"),
        content: TextField(
          controller: _textController,
        ),
        actions: [
          //cancel
          TextButton(
            onPressed: () {
              Navigator.pop(context);
              _textController.clear();
            },
            child: const Text("Cancel"),
          ),
          //add
          TextButton(
            onPressed: () {
              Navigator.pop(context);
              addTodo();
            },
            child: const Text("Add"),
          ),
        ],
      )
    );
  }

  // add todo
  void addTodo(){
    String todo = _textController.text;
    setState((){
      todos.add(todo);
      _textController.clear();
    });
    saveToDataBase();
  }

  // delete todo
  void deleteToDo(int index) {
    setState(() {
      todos.removeAt(index);
    });
    saveToDataBase();
  }

  //save todos
  void saveToDataBase() {
    _myBox.put("TODO_LIST", todos);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      floatingActionButton: FloatingActionButton(
        onPressed: openNewTodo,
        child: const Icon(Icons.add),
        ),

        body: ListView.builder(
          itemCount: todos.length,
          itemBuilder: (context, index) {

            final todo = todos[index];

            return ListTile(
              title: Text(todo),
              trailing: IconButton(onPressed: () => deleteToDo(index), icon: const Icon(Icons.delete)),
         );
        },
      ),
    );
  }
}
```