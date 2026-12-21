# T0029 — Configure build workflow

## UID bất biến
`BOOT-029`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0028` phải hoàn thành và merge.

## Branch bắt buộc
`feat/configure-build-workflow-yyyyMMdd-HHmm`

## Mục tiêu
Cấu hình build workflow CI: giữ nguyên tên required check, thêm timeout/cache và tách step rõ ràng.

## Phạm vi
- Giữ nguyên 4 job/check `branch-name`, `repository`, `dotnet`, `docker-config` và permissions `contents: read`, concurrency cancel-in-progress.
- Thêm `timeout-minutes` cho từng job; giữ step dotnet gộp restore/format/build/test như master vì tách step làm `dotnet format` lỗi "Unable to locate dotnet CLI" trên windows runner (PR #37, đã thử 3 vòng).
- Giữ `actions/setup-dotnet@v4` không cache: v5 + cache làm step format lỗi "Unable to locate dotnet CLI" trên PR #37, đã revert và ghi lại.

## Ngoài phạm vi
- Không đổi tên job/check, không sửa ruleset.
- Không tách test workflow (T0030), không đụng Security workflow (T0031/T0032).
- Không nới permissions.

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
- [x] Required check names không đổi, workflow có timeout.
- [x] Workflow chỉ thêm timeout, hành vi build không đổi so với master đã xanh.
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
- `T0030`
