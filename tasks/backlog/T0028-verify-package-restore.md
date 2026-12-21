# T0028 — Verify package restore

## UID bất biến
`BOOT-028`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0027` phải hoàn thành và merge.

## Branch bắt buộc
`feat/verify-package-restore-yyyyMMdd-HHmm`

## Mục tiêu
Kiểm chứng toàn bộ package restore được, pin tập trung và đúng ranh giới project.

## Phạm vi
- Ghi inventory package/version/project vào `docs/BUILD_VERIFICATION.md`.
- Sửa indent lệch trong `Directory.Packages.props`.
- Bằng chứng lấy từ CI restore/build/test/format của PR T0021–T0027.

## Ngoài phạm vi
- Không thêm/nâng package nào.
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
- [x] Inventory package đầy đủ và khớp `Directory.Packages.props`.
- [x] Ghi rõ ràng buộc Avalonia 11.3.24 với .NET 8 SDK.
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
- `T0029`
