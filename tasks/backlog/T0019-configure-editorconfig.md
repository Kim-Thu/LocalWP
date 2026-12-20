# T0019 — Configure editorconfig

## UID bất biến
`BOOT-019`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0018` phải hoàn thành và merge.

## Branch bắt buộc
`feat/configure-editorconfig-yyyyMMdd-HHmm`

## Mục tiêu
Cấu hình EditorConfig thống nhất ở cấp repository cho C# và các file cấu hình/tài liệu.

## Phạm vi
- Thêm `.editorconfig` ở root với `root = true`.
- Chuẩn hóa charset UTF-8, line ending LF, final newline và trailing whitespace.
- C# dùng indent 4 spaces, file-scoped namespace, file header khớp `stylecop.json`.
- JSON/YAML/MSBuild props dùng indent 2 spaces; Markdown giữ trailing whitespace.

## Ngoài phạm vi
- Không cấu hình severity chi tiết cho từng StyleCop rule; việc verify analyzer thuộc `T0020`.
- Không sửa logic runtime; chỉ sửa cơ học nếu format yêu cầu.
- Không thêm suppression để né cảnh báo.
- Không đổi kiến trúc, package hoặc project references.

## Yêu cầu triển khai
- Tuân thủ `AGENTS.md` và `docs/DEVELOPMENT_RULES.md`.
- UI không gọi trực tiếp Infrastructure.
- I/O và process phải async, có cancellation hoặc timeout khi phù hợp.
- Error phải có ngữ cảnh; log có cấu trúc và không chứa secret.
- Thay đổi dữ liệu rủi ro phải có backup hoặc rollback.

## Yêu cầu bảo mật
- Validate input tại boundary.
- Không ghép shell command từ input thô.
- Không ghi password, token, key hoặc connection secret vào log.
- Chặn path traversal và archive traversal khi xử lý file.
- Chỉ yêu cầu quyền nâng cao cho thao tác bắt buộc.

## Acceptance criteria
- [x] `.editorconfig` tồn tại ở root và áp dụng cho toàn repository.
- [x] Quy ước indent/line ending/file header rõ ràng và khớp code hiện có.
- [x] Không mở rộng ngoài phạm vi.
- [ ] Build không có warning mới.
- [ ] CI, security scan và format xanh.

## Kiểm tra bắt buộc
```bash
dotnet restore
dotnet build --configuration Release --no-restore
dotnet test --configuration Release --no-build
dotnet format --verify-no-changes
```

Task Docker phải chạy thêm:
```bash
docker compose -f docker/compose.dev.yml config
```

## Rollback
Revert PR. Thay đổi dữ liệu phải dùng rollback hoặc backup ghi trong PR.

## Task mở khóa tiếp theo
- `T0020`
