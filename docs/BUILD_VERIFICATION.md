# Clean Build Verification

## Mục đích
Tài liệu này ghi lại lệnh chuẩn để xác minh toàn bộ solution LocalWP có thể restore, build, test và kiểm tra format từ trạng thái sạch.

## Phạm vi
- Solution: `LocalWP.sln`
- Cấu hình: `Release`
- Nền tảng CI hiện tại: Windows runner
- Không cài thêm package hoặc thay đổi mã runtime.

## Lệnh xác minh
```bash
dotnet restore LocalWP.sln
dotnet build LocalWP.sln --configuration Release --no-restore
dotnet test LocalWP.sln --configuration Release --no-build
dotnet format LocalWP.sln --verify-no-changes --no-restore
```

## Kết quả yêu cầu
- Restore kết thúc thành công.
- Build kết thúc thành công và không phát sinh warning mới.
- Test command kết thúc thành công; các test project chưa bật test SDK cho tới task package management.
- Format check không phát hiện thay đổi cần áp dụng.
- CI và Security workflow phải xanh trên PR của task.

## Xác minh analyzer (T0020)

Cấu hình đang áp dụng cho toàn solution qua `Directory.Build.props`, `stylecop.json` và `.editorconfig`:

- .NET analyzers: `EnableNETAnalyzers`, `AnalysisLevel` latest-recommended, `AnalysisMode` Recommended.
- StyleCop Analyzers 1.1.118 qua Central Package Management, `PrivateAssets=all`; `companyName` là `LocalWP` trong `stylecop.json` được đăng ký làm `AdditionalFiles`.
- `GenerateDocumentationFile` bật để StyleCop kiểm tra XML comment (tránh SA0001).
- Warnings là errors; không dùng suppression để né cảnh báo.

Rule đã được kiểm chứng bằng CI/CodeQL thật trên PR #21 và PR #27 (build CodeQL báo error, build CI thường có thể xanh):

- SA1633/SA1636: mọi file `.cs` có copyright header đúng format và đúng `companyName`.
- SA0001: XML comment analysis không bị tắt bởi cấu hình project.
- SA1600: mọi element, kể cả internal, có XML summary.
- SA1106: không có empty statement; marker class viết dạng ngoặc, không viết `class X;`.

Kết quả: PR #21 và PR #27 xanh đủ 6 required check (`branch-name`, `repository`, `dotnet`, `docker-config`, `codeql`, `secrets`) trước khi merge.

## Khi xác minh thất bại
- Không bỏ qua lỗi hoặc warning.
- Sửa đúng nguyên nhân trên branch hiện tại.
- Không mở task mới khi PR hiện tại chưa xanh.
- Không thêm dependency ngoài task chỉ để làm CI xanh.

## Rollback
Xóa tài liệu này bằng cách revert PR; không có dữ liệu runtime bị thay đổi.
