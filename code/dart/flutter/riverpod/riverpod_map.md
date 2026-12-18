```dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'editable_map.g.dart';

@riverpod
class EditableMap extends _$EditableMap {
  @override
  Map<String, dynamic> build() {
    return {};
  }

  void setKey(String key, dynamic value) {
    state = {...state, key: value};
  }

  void removeKey(String key) {
    state = Map.fromEntries(
      state.entries.where((entry) => entry.key != key),
    );
  }
}
```