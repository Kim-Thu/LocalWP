# T0023 — Install serilog

## UID bất biến
`BOOT-023`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0022` phải hoàn thành và merge.

## Branch bắt buộc
`feat/install-serilog-yyyyMMdd-HHmm`

## Mục tiêu
Cài Serilog làm logging framework, đúng ranh giới kiến trúc: composition root và Infrastructure dùng Serilog, Application chỉ giữ abstraction.

## Phạm vi
- Pin `Serilog` 4.4.2 và `Serilog.Sinks.File` 8.0.0 trong `Directory.Packages.props`.
- Desktop (composition root) tham chiếu Serilog + File sink; Infrastructure tham chiếu Serilog.
- Domain/Application không tham chiếu Serilog.

## Ngoài phạm vi
- Chưa cấu hình logger/sink/redaction; phần đó thuộc epic logging sau.
- Không cài package khác (FluentValidation là T0024).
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
- [x] Serilog 4.4.2 + File sink 8.0.0 pin tập trung, đúng ranh giới project.
- [x] Chưa cấu hình logger, không lẫn task kế tiếp.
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
- `T0024`
