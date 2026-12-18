```dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

part 'name_repo.g.dart';

//return static items
@riverpod
String appName(Ref ref) => 'My Enterprise App';


//return stateful items
@riverpod
class Counter extends _$Counter {
	@override
	int build() => 0; // Create the initial state, if no parameters are passed, each widget who uses this provider will share **the** same state, however if named parameter(s) are passed, this will now function as a family provider, and each consuming widget will have their own independent instance of state.
	
	void increment() => state++;
	void decrement() => state--;
	void reset() => state = 0;
	void setTo(int value) => state = value;
	
	}
```   