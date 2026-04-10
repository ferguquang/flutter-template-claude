# Skill: Widget Patterns

## Screen Template
```dart
class FeatureScreen extends ConsumerWidget {
  const FeatureScreen({super.key});
  static const routePath = '/feature';

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(featureProvider);
    final theme = Theme.of(context);

    return Scaffold(
      appBar: AppBar(title: const Text('Feature')),
      body: state.when(
        loading: () => const AppLoadingIndicator(),
        error: (err, _) => AppErrorWidget(
          message: err.toString(),
          onRetry: () => ref.invalidate(featureProvider),
        ),
        data: (data) => _Body(data: data),
      ),
    );
  }
}
```

## Form Screen Pattern
```dart
class CreateUserScreen extends ConsumerStatefulWidget {
  const CreateUserScreen({super.key});

  @override
  ConsumerState<CreateUserScreen> createState() => _CreateUserScreenState();
}

class _CreateUserScreenState extends ConsumerState<CreateUserScreen> {
  final _formKey = GlobalKey<FormState>();
  final _nameController = TextEditingController();

  @override
  void dispose() {
    _nameController.dispose();
    super.dispose();
  }

  Future<void> _submit() async {
    if (!_formKey.currentState!.validate()) return;
    await ref.read(userNotifierProvider.notifier).create(
      name: _nameController.text.trim(),
    );
  }

  @override
  Widget build(BuildContext context) {
    ref.listen(userNotifierProvider, (prev, next) {
      next.whenOrNull(
        data: (_) => context.pop(),
        error: (err, _) => context.showSnackBar(err.toString(), isError: true),
      );
    });

    return Scaffold(
      appBar: AppBar(title: const Text('Create User')),
      body: Form(
        key: _formKey,
        child: ListView(
          padding: const EdgeInsets.all(AppSizes.md),
          children: [
            TextFormField(
              controller: _nameController,
              decoration: const InputDecoration(labelText: 'Name'),
              validator: (v) => Validators.required(v, fieldName: 'Name'),
            ),
            const SizedBox(height: AppSizes.lg),
            ElevatedButton(
              onPressed: _submit,
              child: const Text('Create'),
            ),
          ],
        ),
      ),
    );
  }
}
```

## List with Pull-to-Refresh
```dart
RefreshIndicator(
  onRefresh: () => ref.refresh(itemListProvider.future),
  child: ListView.builder(
    itemCount: items.length,
    itemBuilder: (_, i) => ItemCard(item: items[i]),
  ),
)
```

## Responsive Layout
```dart
LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth >= 1024) return _DesktopLayout(data: data);
    if (constraints.maxWidth >= 600) return _TabletLayout(data: data);
    return _MobileLayout(data: data);
  },
)
```

## Rules
- Max 60 lines in `build()` → extract sub-widgets
- Always `const` constructors
- Theme values only — no hardcoded colors/sizes
- Dispose all controllers in `dispose()`
- `ref.listen()` for side effects (navigate, snackbar) — never in `build()` return
