# T0024 — Install fluentvalidation

## UID bất biến
`BOOT-024`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0023` phải hoàn thành và merge.

## Branch bắt buộc
`feat/install-fluentvalidation-yyyyMMdd-HHmm`

## Mục tiêu
Cài FluentValidation ở tầng Application để validate input tại boundary của use case.

## Phạm vi
- Pin `FluentValidation` 12.2.0 (net8.0) trong `Directory.Packages.props`.
- Chỉ `LocalWP.Application` tham chiếu; Domain không phụ thuộc validation framework.

## Ngoài phạm vi
- Chưa viết validator nào; validator theo từng use case ở epic sau.
- Không cài FluentValidation.DependencyInjectionExtensions khi chưa có DI container.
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
- [x] FluentValidation 12.2.0 pin tập trung, chỉ Application tham chiếu.
- [x] Chưa viết validator giả.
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
- `T0025`
