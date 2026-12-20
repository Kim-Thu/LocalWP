# T0025 — Install polly

## UID bất biến
`BOOT-025`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0024` phải hoàn thành và merge.

## Branch bắt buộc
`feat/install-polly-yyyyMMdd-HHmm`

## Mục tiêu
Cài Polly ở Infrastructure cho retry/timeout/circuit-breaker khi gọi Docker/process/network.

## Phạm vi
- Pin `Polly` 8.9.1 trong `Directory.Packages.props`.
- Chỉ `LocalWP.Infrastructure` tham chiếu; Domain/Application không phụ thuộc resilience framework.

## Ngoài phạm vi
- Chưa định nghĩa resilience pipeline nào; pipeline theo từng adapter ở epic sau.
- Không cài Polly.Extensions khi chưa có DI container.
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
- [x] Polly 8.9.1 pin tập trung, chỉ Infrastructure tham chiếu.
- [x] Chưa tạo pipeline giả.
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
- `T0026`
