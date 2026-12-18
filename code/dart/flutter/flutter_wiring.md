Entry Point main.dart
```dart
import 'package:flutter/material.dart';
import 'my_stateless_widget.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  
  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: MyCustomLayout(),
    );
  }
}
```

Stateless Widget
```dart
import 'package:flutter/material.dart';

class MyStatelessWidget extends StatelessWidget {
	//fields
  const MyStatelessWidget({
	  super.key,
	  //field constructors
	});
  
  @override
  Widget build(BuildContext context) {
		//inventory
    return Container();
  }
}
```

Stateful Widget
```dart
import 'package:flutter/material.dart';

class MyStatefulWidget extends StatefulWidget {
	//fields
  const MyStatefulWidget({
	  super.key,
	  //field constructors
	});
  
  @override
  State<MyStatefulWidget> createState() => _MyStatefulWidgetState();
} class _MyStatefulWidgetState extends State<MyStatefulWidget> {

	//-local stateful vars
	////DO NOT make controllers, streams, timers,
	///use apis or persistent storage, those require init &or dispose
	
  @override
  Widget build(BuildContext context) {
		//inventory
    return Container();
  }
}
```

Full Stateful Widget
```dart
import 'package:flutter/material.dart';

class MyStatefulWidget extends StatefulWidget {
	//fields
  const MyStatefulWidget({
	  super.key,
	  //field constructors
	});
  
  @override
  State<MyStatefulWidget> createState() => _MyStatefulWidgetState();
} class _MyStatefulWidgetState extends State<MyStatefulWidget> {

	//-local stateful vars
	//-controllers (must be disposed)
	
	//-variables that need init must be declared as late
	
	@override 
	void initState() { 
	  super.initState(); 
	  //to init a controller write: controller_name = TextEditingController();
	}
	
	@override
	void dispose() {
		//Dispose controllers, cancel streams/timers
		//to init a controller write: _controller.dispose();
		super.dispose();
	}
	

  @override
  Widget build(BuildContext context) {
	//inventory
    return Container();
  }
}
```