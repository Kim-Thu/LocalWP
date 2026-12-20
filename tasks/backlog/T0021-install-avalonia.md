# T0021 — Install avalonia

## UID bất biến
`BOOT-021`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0020` phải hoàn thành và merge.

## Branch bắt buộc
`feat/install-avalonia-yyyyMMdd-HHmm`

## Mục tiêu
Cài Avalonia cho project Desktop, pin version tập trung, chưa dựng giao diện.

## Phạm vi
- Pin `Avalonia`, `Avalonia.Desktop`, `Avalonia.Themes.Fluent`, `Avalonia.Fonts.Inter` bản ổn định 11.3.24 (hỗ trợ net8.0; Avalonia 12.x cần compiler Roslyn 4.14 của .NET 10 SDK, CI hiện dùng .NET 8 SDK nên CS9057) trong `Directory.Packages.props`.
- Tham chiếu package chỉ trong `LocalWP.Desktop`; Domain/Application/Infrastructure không phụ thuộc Avalonia.
- Desktop chuyển `OutputType` sang `WinExe`, bật compiled bindings mặc định.

## Ngoài phạm vi
- Không tạo App/MainWindow/giao diện; phần đó thuộc T0070 và E03.
- Không cài CommunityToolkit.Mvvm (T0022) hay package khác.
- Không đổi kiến trúc hoặc project references.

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
- [x] Avalonia 11.3.24 được pin tập trung và chỉ Desktop tham chiếu.
- [x] Không tạo giao diện giả, không lẫn task kế tiếp.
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
- `T0022`
