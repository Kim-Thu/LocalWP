# T0027 — Install test packages

## UID bất biến
`BOOT-027`

## Trạng thái
`review`

## Epic
`E00 — Repository Bootstrap and Engineering Foundation`

## Dependency bắt buộc
- `T0026` phải hoàn thành và merge.

## Branch bắt buộc
`feat/install-test-packages-yyyyMMdd-HHmm`

## Mục tiêu
Cài bộ test package xUnit cho UnitTests và IntegrationTests để `dotnet test` chạy thật.

## Phạm vi
- Pin `Microsoft.NET.Test.Sdk` 18.13.0, `xunit` 2.9.3, `xunit.runner.visualstudio` 4.0.2, `coverlet.collector` 10.1.1 trong `Directory.Packages.props`.
- Cả hai test project tham chiếu, runner/collector `PrivateAssets=all`, bật `IsTestProject`.

## Ngoài phạm vi
- Chưa viết test case nào; test theo từng tính năng ở epic sau.
- Không cài FluentAssertions (license thương mại từ v8) hay mocking framework khi chưa cần.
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
- [x] Test packages pin tập trung, hai test project nhận diện là test project.
- [x] Không có test giả.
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
- `T0028`
