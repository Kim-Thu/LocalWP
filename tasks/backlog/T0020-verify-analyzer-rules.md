# T0020 — Verify analyzer rules

## UID bất biến
`BOOT-020`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0019` phải hoàn thành và merge.

## Branch bắt buộc
`feat/verify-analyzer-rules-yyyyMMdd-HHmm`

## Mục tiêu
Kiểm chứng bộ analyzer (.NET + StyleCop) đang thực sự bắt lỗi trên toàn solution và ghi lại bằng chứng.

## Phạm vi
- Ghi cấu hình analyzer hiện hành và rule đã kiểm chứng vào `docs/BUILD_VERIFICATION.md`.
- Bằng chứng lấy từ CI/CodeQL thật của PR #21 và PR #27.
- Chỉ sửa cơ học nếu còn vi phạm; không đổi logic runtime.

## Ngoài phạm vi
- Không thêm analyzer/package mới.
- Không thêm suppression hoặc tắt rule để né cảnh báo.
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
- [x] Cấu hình analyzer và rule đã kiểm chứng được ghi trong `docs/BUILD_VERIFICATION.md`.
- [x] SA1633/SA1636, SA0001, SA1600, SA1106 đã được chứng minh bằng log CI/CodeQL thật.
- [x] Không mở rộng ngoài phạm vi, không suppression.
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
- `T0021`
