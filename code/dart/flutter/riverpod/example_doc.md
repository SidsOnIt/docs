# Riverpod 3.0 Generator Examples: Complete Enterprise-Ready Provider Patterns

## Setup Requirements

```dart
flutter pub add hive_ce hive_ce_flutter flutter_riverpod riverpod_annotation dev:hive_ce_generator dev:build_runner dev:riverpod_generator: dev:riverpod_lint
```

Provider imports:

```dart
// At the top of your provider files
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'filename.g.dart'; // Required for generation
```

## Functional Providers (Immutable State)

---

## 1. Basic Provider (Synchronous)

Dart

```dart
@riverpod
String appName(Ref ref) => 'My Enterprise App';

@riverpod
DatabaseConfig databaseConfig(Ref ref) {
  return DatabaseConfig(
    host: 'localhost',
    port: 5432,
    database: 'production',
  );
}
```

## 2. FutureProvider (Asynchronous)

Dart

```dart
@riverpod
Future<User> currentUser(Ref ref) async {
  final authService = ref.watch(authServiceProvider);
  return authService.getCurrentUser();
}

// With parameters (family replacement)
@riverpod
Future<UserProfile> userProfile(Ref ref, String userId) async {
  final api = ref.watch(apiServiceProvider);
  return api.fetchUserProfile(userId);
}

// Multiple parameters with named/optional parameters
@riverpod
Future<List<Product>> searchProducts(
  Ref ref,
  String query, {
  int page = 1,
  int limit = 20,
  String? category,
}) async {
  final api = ref.watch(apiServiceProvider);
  return api.searchProducts(
    query: query,
    page: page,
    limit: limit,
    category: category,
  );
}
```

## 3. StreamProvider

Dart

```dart
@riverpod
Stream<List<Message>> chatMessages(Ref ref, String channelId) {
  final websocket = ref.watch(websocketServiceProvider);
  return websocket.messagesStream(channelId);
}

@riverpod
Stream<ConnectionStatus> connectionStatus(Ref ref) async* {
  final networkService = ref.watch(networkServiceProvider);
  yield* networkService.connectionStream();
}
```

## 4. KeepAlive Providers (Prevent Auto-Disposal)

Dart

```dart
// Method 1: Annotation parameter
@Riverpod(keepAlive: true)
AuthToken authToken(Ref ref) {
  return AuthToken.fromStorage();
}

// Method 2: ref.keepAlive() in function
@riverpod
AppSettings appSettings(Ref ref) {
  ref.keepAlive(); // Prevents auto-disposal
  return AppSettings.fromPreferences();
}
```

---

## Class-Based Providers (Stateful/Mutable)

---

## 5. Notifier (Synchronous Stateful)

Dart

```dart
@riverpod
class Counter extends _$Counter {
  @override
  int build() => 0; // Initial state

  void increment() => state++;

  void decrement() => state--;

  void reset() => state = 0;

  void setTo(int value) => state = value;
}

// With parameters
@riverpod
class UserSettings extends _$UserSettings {
  @override
  Map<String, dynamic> build(String userId) {
    // Initial state with user-specific defaults
    return {
      'theme': 'dark',
      'notifications': true,
      'userId': userId,
    };
  }

  void updateSetting(String key, dynamic value) {
    state = {...state, key: value};
  }

  void toggleNotifications() {
    updateSetting('notifications', !state['notifications']);
  }
}
```

## 6. AsyncNotifier (Asynchronous Stateful)

Dart

```dart
@riverpod
class TodoList extends _$TodoList {
  @override
  Future<List<Todo>> build() async {
    // Initial async state loading
    final api = ref.watch(apiServiceProvider);
    return api.fetchTodos();
  }

  Future<void> addTodo(String title) async {
    state = const AsyncLoading(); // Show loading

    state = await AsyncValue.guard(() async {
      final api = ref.watch(apiServiceProvider);
      await api.createTodo(title);
      return api.fetchTodos(); // Refresh from server
    });
  }

  Future<void> toggleTodo(String id) async {
    state = await AsyncValue.guard(() async {
      final currentTodos = state.value ?? [];
      final updatedTodos = currentTodos.map((todo) =>
          todo.id == id ? todo.copyWith(completed: !todo.completed) : todo
      ).toList();

      final api = ref.watch(apiServiceProvider);
      await api.updateTodo(id, updatedTodos.firstWhere((t) => t.id == id));
      return updatedTodos;
    });
  }

  Future<void> refresh() async {
    ref.invalidateSelf();
    await future; // Wait for rebuild to complete
  }
}

// With parameters for user-specific todos
@riverpod
class UserTodos extends _$UserTodos {
  @override
  Future<List<Todo>> build(String userId) async {
    final api = ref.watch(apiServiceProvider);
    return api.fetchUserTodos(userId);
  }

  Future<void> addTodo(String title) async {
    final userId = /* get from build parameter */ ;
    state = const AsyncLoading();

    state = await AsyncValue.guard(() async {
      final api = ref.watch(apiServiceProvider);
      await api.createUserTodo(userId, title);
      return api.fetchUserTodos(userId);
    });
  }
}
```

## 7. StreamNotifier (Stream-Based Stateful)

Dart

```dart
@riverpod
class LiveChat extends _$LiveChat {
  @override
  Stream<List<ChatMessage>> build(String channelId) {
    final websocket = ref.watch(websocketServiceProvider);
    return websocket.messagesStream(channelId);
  }

  Future<void> sendMessage(String content) async {
    final websocket = ref.watch(websocketServiceProvider);
    final message = ChatMessage(
      id: generateId(),
      content: content,
      timestamp: DateTime.now(),
      channelId: /* access via this.channelId or build parameter */,
    );

    await websocket.sendMessage(message);
  }

  void markAsRead(String messageId) {
    final websocket = ref.watch(websocketServiceProvider);
    websocket.markMessageAsRead(messageId);
  }
}

// Complex StreamNotifier with state manipulation
@riverpod
class RealtimeData extends _$RealtimeData {
  @override
  Stream<DataPoint> build() async* {
    final service = ref.watch(realtimeServiceProvider);

    // Initial data
    yield DataPoint.initial();

    // Stream of updates
    await for (final update in service.dataStream()) {
      yield update;
    }
  }

  void pauseUpdates() {
    // Custom logic to pause stream
    final service = ref.watch(realtimeServiceProvider);
    service.pauseUpdates();
  }

  void resumeUpdates() {
    final service = ref.watch(realtimeServiceProvider);
    service.resumeUpdates();
  }
}
```

---

## Advanced Patterns

---

## 8. Dependent Providers

Dart

```dart
@riverpod
class UserProfile extends _$UserProfile {
  @override
  Future<Profile> build(String userId) async {
    // Watch other providers
    final authUser = ref.watch(currentUserProvider).value;
    final permissions = ref.watch(userPermissionsProvider(userId)).value;

    final api = ref.watch(apiServiceProvider);
    final profile = await api.fetchProfile(userId);

    // Enhance profile with permissions if current user
    if (authUser?.id == userId) {
      return profile.copyWith(permissions: permissions);
    }

    return profile;
  }

  Future<void> updateProfile(Profile updates) async {
    state = const AsyncLoading();

    state = await AsyncValue.guard(() async {
      final api = ref.watch(apiServiceProvider);
      await api.updateProfile(/* this.userId */, updates);

      // Invalidate dependent providers
      ref.invalidate(currentUserProvider);

      return api.fetchProfile(/* this.userId */);
    });
  }
}
```

## 9. Error Handling & Retry Logic

Dart

```dart
@riverpod
class RobustDataFetcher extends _$RobustDataFetcher {
  @override
  Future<ApiData> build() async {
    return _fetchWithRetry();
  }

  Future<ApiData> _fetchWithRetry({int retryCount = 0}) async {
    try {
      final api = ref.watch(apiServiceProvider);
      return await api.fetchCriticalData();
    } catch (e) {
      if (retryCount < 3) {
        await Future.delayed(Duration(seconds: retryCount + 1));
        return _fetchWithRetry(retryCount: retryCount + 1);
      }
      rethrow;
    }
  }

  Future<void> forceRefresh() async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() => _fetchWithRetry());
  }
}
```

## 10. Complex State Management

Dart

```dart
@riverpod
class ShoppingCart extends _$ShoppingCart {
  @override
  CartState build() {
    return const CartState(
      items: [],
      totalAmount: 0.0,
      discountCode: null,
    );
  }

  void addItem(Product product, int quantity) {
    final existingIndex = state.items.indexWhere((item) => item.productId == product.id);

    List<CartItem> updatedItems;
    if (existingIndex >= 0) {
      updatedItems = [...state.items];
      updatedItems[existingIndex] = updatedItems[existingIndex].copyWith(
        quantity: updatedItems[existingIndex].quantity + quantity,
      );
    } else {
      updatedItems = [
        ...state.items,
        CartItem(
          productId: product.id,
          product: product,
          quantity: quantity,
        ),
      ];
    }
    state = state.copyWith(
      items: updatedItems,
      totalAmount: _calculateTotal(updatedItems),
    );
  }

  void removeItem(String productId) {
    final updatedItems = state.items.where((item) => item.productId != productId).toList();
    state = state.copyWith(
      items: updatedItems,
      totalAmount: _calculateTotal(updatedItems),
    );
  }

  void applyDiscount(String code) {
    state = state.copyWith(discountCode: code);
    // Recalculate with discount
    state = state.copyWith(totalAmount: _calculateTotal(state.items));
  }

  void clearCart() {
    state = const CartState(
      items: [],
      totalAmount: 0.0,
      discountCode: null,
    );
  }

  double _calculateTotal(List<CartItem> items) {
    final subtotal = items.fold<double>(
      0.0,
      (sum, item) => sum + (item.product.price * item.quantity),
    );

    // Apply discount if available
    if (state.discountCode != null) {
      return subtotal * 0.9; // 10% discount example
    }

    return subtotal;
  }
}
```

---

## Usage Examples

Dart

```dart
class ConsumerExample extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Functional providers
    final appName = ref.watch(appNameProvider);
    final userAsync = ref.watch(currentUserProvider);
    final searchResults = ref.watch(searchProductsProvider('flutter', page: 1));

    // Class-based providers
    final counter = ref.watch(counterProvider);
    final todos = ref.watch(todoListProvider);
    final cartState = ref.watch(shoppingCartProvider);

    return Scaffold(
      appBar: AppBar(title: Text(appName)),
      body: Column(
        children: [
          // Handle async states
          userAsync.when(
            data: (user) => Text('Welcome ${user.name}'),
            loading: () => CircularProgressIndicator(),
            error: (err, stack) => Text('Error: $err'),
          ),

          // Counter controls
          Row(
            children: [
              Text('Count: $counter'),
              IconButton(
                onPressed: () => ref.read(counterProvider.notifier).increment(),
                icon: Icon(Icons.add),
              ),
            ],
          ),

          // Add todo
          ElevatedButton(
            onPressed: () {
              ref.read(todoListProvider.notifier).addTodo('New task');
            },
            child: Text('Add Todo'),
          ),

          // Shopping cart
          Text('Cart Total: \$${cartState.totalAmount.toStringAsFixed(2)}'),
        ],
      ),
    );
  }
}
```

The generator automatically creates the appropriate provider types based on your return values and class extensions. All providers use `autoDispose` by default in Riverpod 3.0, ensuring memory efficiency. Use `@Riverpod(keepAlive: true)` or `ref.keepAlive()` for providers that should persist.
