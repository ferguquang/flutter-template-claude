# Skill: API Patterns (Dio)

## Dio Client Setup
```dart
@Riverpod(keepAlive: true)
Dio dio(Ref ref) {
  final dio = Dio(BaseOptions(
    baseUrl: const String.fromEnvironment('API_BASE_URL',
        defaultValue: 'https://api.example.com/v1'),
    connectTimeout: const Duration(seconds: 10),
    receiveTimeout: const Duration(seconds: 15),
    headers: {'Content-Type': 'application/json'},
  ));
  dio.interceptors.add(LogInterceptor(requestBody: true, responseBody: true));
  return dio;
}
```

## Remote DataSource Pattern
```dart
class UserRemoteDataSource {
  final Dio _dio;
  const UserRemoteDataSource(this._dio);

  Future<List<UserDto>> getAll() async {
    try {
      final response = await _dio.get('/users');
      return (response.data as List).map((j) => UserDto.fromJson(j)).toList();
    } on DioException catch (e) {
      throw e.toAppException();
    }
  }

  Future<UserDto> getById(String id) async {
    try {
      final response = await _dio.get('/users/$id');
      return UserDto.fromJson(response.data);
    } on DioException catch (e) {
      throw e.toAppException();
    }
  }

  Future<UserDto> create(UserDto dto) async {
    try {
      final response = await _dio.post('/users', data: dto.toJson());
      return UserDto.fromJson(response.data);
    } on DioException catch (e) {
      throw e.toAppException();
    }
  }
}
```

## DioException → AppException Mapping
```dart
extension DioExceptionX on DioException {
  AppException toAppException() => switch (type) {
    DioExceptionType.connectionTimeout ||
    DioExceptionType.sendTimeout ||
    DioExceptionType.receiveTimeout => const AppException.timeout(),
    DioExceptionType.connectionError => const AppException.network(),
    DioExceptionType.badResponse => AppException.server(
        statusCode: response?.statusCode ?? 0,
        message: response?.data?['message']?.toString() ?? 'Server error',
      ),
    _ => const AppException.unknown(),
  };
}
```

## DTO Template
```dart
@JsonSerializable()
class UserDto {
  final String id;
  final String name;
  @JsonKey(name: 'created_at') final DateTime createdAt;

  const UserDto({required this.id, required this.name, required this.createdAt});

  factory UserDto.fromJson(Map<String, dynamic> json) => _$UserDtoFromJson(json);
  Map<String, dynamic> toJson() => _$UserDtoToJson(this);

  UserEntity toEntity() => UserEntity(id: id, name: name);
}
```

## Rules
- Always wrap Dio calls in try-catch → throw AppException
- DTOs in `data/models/`, Entities in `domain/entities/`
- Never expose DTOs to presentation layer — always map to Entity
- Use `CancelToken` for requests that should cancel on widget dispose
