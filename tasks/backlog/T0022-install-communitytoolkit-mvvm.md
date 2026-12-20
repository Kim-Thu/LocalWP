# T0022 — Install communitytoolkit.mvvm

## UID bất biến
`BOOT-022`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0021` phải hoàn thành và merge.

## Branch bắt buộc
`feat/install-communitytoolkit-mvvm-yyyyMMdd-HHmm`

## Mục tiêu
Cài CommunityToolkit.Mvvm cho Desktop để dùng ObservableObject/RelayCommand/source generator ở các epic UI sau.

## Phạm vi
- Pin `CommunityToolkit.Mvvm` 8.4.2 trong `Directory.Packages.props`.
- Chỉ `LocalWP.Desktop` tham chiếu; Domain/Application/Infrastructure không phụ thuộc MVVM framework.

## Ngoài phạm vi
- Không tạo ViewModel/View nào; giao diện thuộc E03.
- Không cài package khác (Serilog là T0023).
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
- [x] CommunityToolkit.Mvvm 8.4.2 được pin tập trung, chỉ Desktop tham chiếu.
- [x] Không tạo giao diện/ViewModel giả.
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
- `T0023`
