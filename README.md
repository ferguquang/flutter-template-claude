# Flutter + Claude Code Template

Bộ template cấu hình Claude Code cho dự án Flutter, giúp AI sinh code đúng architecture, đúng convention, và có thể dùng slash commands để tạo feature/screen/widget nhanh.

## Cấu trúc

```
├── CLAUDE.md                          # 🧠 File chính — Claude Code đọc tự động
├── .claude/
│   ├── settings.json                  # ⚙️  Permissions cho bash commands
│   ├── commands/                      # ⌨️  Slash commands (dùng /command trong CLI)
│   │   ├── new-feature.md             #     /new-feature auth
│   │   ├── new-screen.md              #     /new-screen login
│   │   ├── new-widget.md              #     /new-widget user_avatar
│   │   ├── new-model.md               #     /new-model product
│   │   ├── add-api.md                 #     /add-api user GET /users/:id
│   │   ├── write-tests.md             #     /write-tests lib/features/auth/
│   │   ├── fix.md                     #     /fix
│   │   └── refactor.md                #     /refactor lib/features/auth/
│   └── skills/                        # 📚 Reference patterns Claude Code tra cứu
│       ├── riverpod-patterns.md
│       ├── api-patterns.md
│       ├── widget-patterns.md
│       └── testing-patterns.md
└── docs/                              # 📖 Project documentation
    ├── ARCHITECTURE.md
    └── DEPENDENCIES.md
```

## Cách dùng

### 1. Copy vào dự án Flutter
```bash
# Từ thư mục gốc dự án Flutter
cp -r <path-to-template>/CLAUDE.md .
cp -r <path-to-template>/.claude .
cp -r <path-to-template>/docs .
```

### 2. Tuỳ chỉnh CLAUDE.md
Mở `CLAUDE.md` và thay:
- `{{PROJECT_NAME}}` → tên dự án thực tế
- Cập nhật package versions nếu khác
- Thêm/bớt conventions theo team

### 3. Dùng trong Claude Code CLI
```bash
# Claude Code tự đọc CLAUDE.md khi mở project
claude

# Dùng slash commands
> /new-feature auth
> /new-screen login
> /new-model product
> /write-tests lib/features/auth/
> /fix
```

### 4. Hỏi tự do
Claude Code sẽ tham khảo CLAUDE.md + skills khi trả lời:
```
> Tạo trang đăng nhập với email + password
> Thêm API lấy danh sách sản phẩm
> Viết test cho UserRepository
> Refactor HomeScreen cho gọn hơn
```

## Tuỳ chỉnh

### Thêm slash command mới
Tạo file `.claude/commands/<tên>.md` với format:
```markdown
Mô tả task "$ARGUMENTS".

## Steps
1. Step 1...
2. Step 2...
```

### Thêm skill mới
Tạo file `.claude/skills/<tên>.md` với code patterns và rules.

### Đổi state management
Nếu dùng Bloc/Cubit thay Riverpod:
1. Cập nhật CLAUDE.md (section State Management + Code Rules)
2. Thay `.claude/skills/riverpod-patterns.md` → `bloc-patterns.md`
3. Cập nhật commands để gen đúng pattern

## Lưu ý
- `CLAUDE.md` là file quan trọng nhất — Claude Code đọc nó đầu tiên
- Skills là tham khảo — Claude Code dùng khi cần pattern cụ thể
- Commands là shortcut — tiết kiệm thời gian cho task lặp đi lặp lại
- Docs là context — giúp Claude Code hiểu big picture
