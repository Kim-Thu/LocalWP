# T0026 — Install docker.dotnet

## UID bất biến
`BOOT-026`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0025` phải hoàn thành và merge.

## Branch bắt buộc
`feat/install-docker-dotnet-yyyyMMdd-HHmm`

## Mục tiêu
Cài Docker.DotNet ở Infrastructure để giao tiếp Docker Engine API qua adapter, không gọi Docker từ UI/Application.

## Phạm vi
- Pin `Docker.DotNet` 3.125.15 trong `Directory.Packages.props`.
- Chỉ `LocalWP.Infrastructure` tham chiếu.

## Ngoài phạm vi
- Chưa viết Docker adapter/client nào; adapter thuộc epic Docker sau.
- Không kết nối Docker daemon trong task này.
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
- [x] Docker.DotNet 3.125.15 pin tập trung, chỉ Infrastructure tham chiếu.
- [x] Không có code gọi Docker giả.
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
- `T0027`
