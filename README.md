# BatchLite — bản phát hành

Repo này **chỉ chứa bản phát hành** (GitHub Releases) để phần mềm BatchLite ở các trạm trộn tự cập nhật bằng Autoupdater.NET. Mã nguồn ở repo riêng.

Mỗi Release `v<phiên bản>` gồm:

- `BatchLite_<phiên bản>.zip` — bản publish `CapNhat` (self-contained win-x64), **không** chứa file riêng của trạm (`data.db`, `appsettings.json`, `OPCFile\`, `Design\Options.ini`, `Design\lic\`).
- `update.xml` — phiên bản, link zip, SHA-256.

App đọc bản mới nhất tại:

```
https://github.com/TrongViet94/batchlite-releases/releases/latest/download/update.xml
```

Phát hành (từ repo mã nguồn, đã commit hết):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools\make-update.ps1
```

Phiên bản `MAJOR.MINOR.PATCH`: MAJOR.MINOR đặt tay trong `<Version>` của `src\BatchLite\BatchLite.csproj`, PATCH script tự tăng theo git tag. Bản đổi **MAJOR** cần làm thêm ở trạm (nạp PLC / sửa tag KepServer / CSDL) — xem ghi chú của Release.

Phần mềm chỉ chạy khi có file bản quyền (`.lic`) của trạm.
