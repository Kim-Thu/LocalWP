# LocalWP — Implementation Blueprint (gộp 1.220 task thành khối tính năng)

> Repo: `Kim-Thu/LocalWP` (master `5a2a303`, PR #37) · Lập 2026-12-23 từ danh sách task thật trong repo (`planning/epics/E00–E16/README.md`, `planning/EPIC_CATALOG.json`, 1.220 file `tasks/backlog/`), đối chiếu `MASTER_TASK_PLAN.md`, `docs/BRD.md`, `docs/SRS.md`, `docs/IMPLEMENTATION_SLICES.md` và issue #38/#39/#40.
> Trạng thái: **29/1.220 task đã xong** (E00 29/70). **Chủ dự án đã duyệt 2026-12-23.** Backlog chuyển sang 67 khối theo tài liệu này; issue GitHub tạo cho từng khối khi bắt đầu khối đó.
> Không vẽ thêm tính năng: chỉ gộp đúng phạm vi 1.220 task hiện có. Chỗ phạm vi hiện có thiếu/lệch so với BRD/SRS được liệt kê riêng ở mục 6 để chủ dự án chốt, không tự bổ sung vào bản đồ.

## 0. Nguyên tắc gộp

- **Một khối = một issue = một branch = một PR.** Task nhỏ Txxxx bên trong khối chỉ còn là checklist của issue đó, không còn mỗi task một PR.
- Cách chia cũ: từ E01 trở đi mỗi tính năng bị nhân thành 10 task theo động từ (Define/Validate/Model/Implement/Test/Document/Integrate/Harden/Observe/Review). Blueprint gộp 2–3 tính năng liên quan thành một khối 20–30 task checklist — cùng cỡ một issue của WinCareKit (162 issue) / PrintDock (23 issue).
- Khối phá hủy dữ liệu hoặc bảo mật nhạy cảm (site delete, database reset, secret redaction, elevated helper/IPC) giữ riêng, không gộp chung để PR review kỹ được.
- **Phase tách rõ**, không làm lẫn việc phase sau; ý tưởng mở rộng tạo issue phase sau. Không UI giả. Bảo mật/SOLID/hiệu năng giữ nguyên như `AGENTS.md` + SRS: argument list không ghép shell, không log secret, atomic JSON, streaming file lớn, cancellation/timeout, elevation theo từng thao tác.
- Ruleset Protect master giữ nguyên: require PR, required checks branch-name/repository/dotnet/docker-config/codeql/secrets, chặn force push/xóa branch. Chỉ đổi đơn vị PR từ task sang khối.
- Definition of Done của khối: toàn bộ checklist Txxxx trong khối đạt, build/test/format/CI xanh, không warning mới, không secret trong code/log, rollback cho thay đổi dữ liệu nguy hiểm, docs cập nhật khi hành vi đổi.

## 1. Tổng quan: 1.220 task → 67 khối, 9 phase

| Phase | Epic cũ | Task | Khối | Đã xong |
|---|---|---|---|---|
| Phase 0 — Engineering Foundation | E00 | 70 | 10 | 29/70 task (4 khối xong + 1 khối dở 1/8) |
| Phase 1 — Domain & Persistence | E01–E02 | 180 | 8 | 0 |
| Phase 2 — Avalonia Shell & MVVM | E03 | 90 | 4 | 0 |
| Phase 3 — Process Runner, Docker Diagnostics & Compose Generation | E04–E05 | 190 | 10 | 0 |
| Phase 4 — Site Provisioning, Domain/SSL & Lifecycle (MVP dùng được) | E06–E08 | 250 | 12 | 0 |
| Phase 5 — Database & WordPress Tools | E09–E10 | 160 | 10 | 0 |
| Phase 6 — Backup, Clone & Blueprints | E11–E13 | 190 | 9 | 0 |
| Phase 7 — Runtime Version Switching & Diagnostics | E14–E15 | 70 | 3 | 0 |
| Phase 8 — Packaging & Release | E16 | 20 | 1 | 0 |
| **Tổng** | E00–E16 | **1.220** | **67** | **29 task** |

Đối chiếu quyết định Phase 1/Phase 2 đang chờ ở issue #39: Phase 1 theo đề xuất đó (E00–E08) = Phase 0–4 của blueprint này (44 khối, 780 task); Phase 2 (E09–E15) = Phase 5–7 (22 khối, 420 task); E16 = Phase 8 (1 khối, 20 task) vẫn chờ chốt có cần bản cài Windows cho Phase 1 hay không. Blueprint không tự chốt thay #39.

## 2. Dependency

```text
P0 Foundation ─► P1 Domain/Persistence ─► P2 Shell ──────────────┐
                      │                                            ▼
                      └─► P3 Process/Docker/Compose ─► P4 Provision+SSL+Lifecycle (MVP)
                                                              │
                              P5 DB/WP Tools ─► P6 Backup/Clone/Blueprint
                                                              │
                              P7 Version/Diagnostics ─► P8 Release
```

- P2 shell cần P1 để bind dữ liệu thật; P3 chỉ cần P0+P1 nên chạy song song được với P2 nếu muốn, nhưng thứ tự mặc định vẫn tuần tự theo số khối.
- P4 cần cả P1 (config), P2 (wizard/dialog/progress), P3 (process runner + compose generation). Provision localhost (khối E06) xong trước domain/SSL (E07), lifecycle (E08) sau cùng trong phase.
- Mọi khối thao tác phá hủy (delete/reset/search-replace/clone ghi đè) cần khối backup tương ứng hoặc xác nhận + rollback đã có; riêng search-replace ở P5 đi trước backup P6 nên phải có snapshot database trước khi chạy — ghi rõ trong issue của khối đó khi tạo.
- P8 không bắt đầu trước khi #39 chốt vị trí E16.

## Phase 0 — Engineering Foundation (E00 — 10 khối, 70 task)

| Khối | Nội dung | Task checklist | Tính năng bên trong | Ghi chú |
|---|---|---|---|---|
| LWP-01 | Solution + 7 project + project references + clean build | T0001–T0010 (10) | 10 task E00 | ĐÃ XONG |
| LWP-02 | Build props/packages tập trung, global.json, nullable/usings/warnings-as-errors | T0011–T0016 (6) | 6 task E00 | ĐÃ XONG |
| LWP-03 | Analyzers + StyleCop + EditorConfig + verify rules | T0017–T0020 (4) | 4 task E00 | ĐÃ XONG |
| LWP-04 | Cài package nền (Avalonia, MVVM, Serilog, FluentValidation, Polly, Docker.DotNet, test) + verify restore | T0021–T0028 (8) | 8 task E00 | ĐÃ XONG |
| LWP-05 | CI workflows: build, test, CodeQL, Gitleaks, Dependabot, release, Docker validation, verify pipeline | T0029–T0036 (8) | 8 task E00 | ĐANG DỞ 1/8 — T0029 xong, còn T0030–T0036; khối làm ngay |
| LWP-06 | Tài liệu repo: README, metadata, contributing, branch rules, coding standards, kiến trúc, ADR, agent rules, verify docs | T0037–T0045 (9) | 9 task E00 |  |
| LWP-07 | Docker base structure + compose template + image catalog PHP/MySQL/Nginx + verify compose | T0046–T0051 (6) | 6 task E00 |  |
| LWP-08 | Cấu trúc thư mục repo (assets/scripts/docs/planning/epics/tasks) + verify | T0052–T0058 (7) | 7 task E00 |  |
| LWP-09 | Templates issue/bug/feature/PR + CODEOWNERS + labels + milestones + branch-protection checklist | T0059–T0066 (8) | 8 task E00 |  |
| LWP-10 | Verify release build + test suite + toàn bộ CI + mở Avalonia MainWindow | T0067–T0070 (4) | 4 task E00 | T0070 chồng E03 main window — xem mục lệch |

**Exit criteria:**
- Clone sạch restore/build/test/format xanh trên Windows CI; đủ required checks của ruleset Protect master (branch-name/repository/dotnet/docker-config/codeql/secrets).
- Avalonia giữ 11.3.24 trên .NET 8 SDK; không warning mới.
- Chưa có tính năng site nào; MainWindow ở T0070 chỉ là cửa sổ mở được, không UI giả.

## Phase 1 — Domain & Persistence (E01–E02 — 8 khối, 180 task)

| Khối | Nội dung | Task checklist | Tính năng bên trong | Ghi chú |
|---|---|---|---|---|
| LWP-11 | Domain: site identity + slug + domain | T0071–T0100 (30) | site identity, site slug, site domain |  |
| LWP-12 | Domain: runtime state + environment config | T0101–T0120 (20) | runtime state, environment config |  |
| LWP-13 | Domain: WordPress config + database config | T0121–T0140 (20) | wordpress config, database config |  |
| LWP-14 | Domain: backup metadata + operation result | T0141–T0160 (20) | backup metadata, operation result |  |
| LWP-15 | Persistence: site repository + settings repository | T0161–T0180 (20) | site repository, settings repository |  |
| LWP-16 | Persistence: atomic JSON write + schema version + migration pipeline | T0181–T0210 (30) | atomic json write, schema version, migration pipeline |  |
| LWP-17 | Persistence: index recovery + path provider | T0211–T0230 (20) | index recovery, path provider |  |
| LWP-18 | Persistence: secret storage + configuration validation | T0231–T0250 (20) | secret storage, configuration validation |  |

**Exit criteria:**
- Domain không phụ thuộc Docker/UI; validation chặn slug/domain/config sai ở biên.
- Đọc/ghi site index + settings bằng atomic JSON, có schema version + migration + index recovery; secret không nằm trong JSON thường/log.
- Unit test validator/repository/migration xanh, không cần Docker.

## Phase 2 — Avalonia Shell & MVVM (E03 — 4 khối, 90 task)

| Khối | Nội dung | Task checklist | Tính năng bên trong | Ghi chú |
|---|---|---|---|---|
| LWP-19 | Shell: main window + sidebar | T0251–T0270 (20) | main window, sidebar |  |
| LWP-20 | Shell: site list + site search | T0271–T0290 (20) | site list, site search |  |
| LWP-21 | Shell: navigation service + dialog service | T0291–T0310 (20) | navigation service, dialog service |  |
| LWP-22 | Shell: toast + progress overlay + theme resources | T0311–T0340 (30) | toast service, progress overlay, theme resources |  |

**Exit criteria:**
- App mở ổn định, sidebar/site list bind dữ liệu thật từ repository Phase 1 (rỗng thì empty state thật), không số liệu giả.
- Navigation/dialog/toast/progress dùng chung được cho workflow dài; UI không gọi Infrastructure trực tiếp.

## Phase 3 — Process Runner, Docker Diagnostics & Compose Generation (E04–E05 — 10 khối, 190 task)

| Khối | Nội dung | Task checklist | Tính năng bên trong | Ghi chú |
|---|---|---|---|---|
| LWP-23 | Process runner: process request + argument escaping | T0341–T0360 (20) | process request, argument escaping | Không ghép shell từ input thô |
| LWP-24 | Process runner: stdout + stderr streaming | T0361–T0380 (20) | stdout streaming, stderr streaming |  |
| LWP-25 | Process runner: cancellation + timeout | T0381–T0400 (20) | cancellation, timeout |  |
| LWP-26 | Process runner: secret redaction | T0401–T0410 (10) | secret redaction | Khối riêng vì bảo mật |
| LWP-27 | Docker diagnostics: CLI detection + daemon detection | T0411–T0430 (20) | docker cli detection, docker daemon detection |  |
| LWP-28 | Compose: compose model + image catalog | T0431–T0450 (20) | compose model, image catalog |  |
| LWP-29 | Compose: service/network/volume naming (namespace theo site) | T0451–T0480 (30) | service naming, network naming, volume naming |  |
| LWP-30 | Config generation: Nginx + PHP config | T0481–T0500 (20) | nginx config, php config |  |
| LWP-31 | Config generation: database config + health checks | T0501–T0520 (20) | database config, health checks |  |
| LWP-32 | Config snapshots | T0521–T0530 (10) | config snapshots |  |

**Exit criteria:**
- Phát hiện đúng Docker CLI thiếu / daemon tắt; process runner dùng argument list, streaming stdout/stderr, cancellation + timeout, redaction secret trong log.
- Sinh được Compose/Nginx/PHP/database config từ domain config; snapshot test + `docker compose config` xanh.
- Chưa tạo site thật ở phase này.

## Phase 4 — Site Provisioning, Domain/SSL & Lifecycle (MVP dùng được) (E06–E08 — 12 khối, 250 task)

| Khối | Nội dung | Task checklist | Tính năng bên trong | Ghi chú |
|---|---|---|---|---|
| LWP-33 | Provisioning: create-site request + wizard validation | T0531–T0550 (20) | create-site request, wizard validation |  |
| LWP-34 | Provisioning: site directory + config generation | T0551–T0570 (20) | site directory, config generation |  |
| LWP-35 | Provisioning: image pull + container startup | T0571–T0590 (20) | image pull, container startup |  |
| LWP-36 | Provisioning: database readiness + WP-CLI install | T0591–T0610 (20) | database readiness, wp-cli install |  |
| LWP-37 | Provisioning: HTTP verification + provision rollback | T0611–T0630 (20) | http verification, provision rollback |  |
| LWP-38 | Domain/SSL: hosts entry | T0631–T0640 (10) | hosts entry | Qua elevated helper, không sửa hosts trực tiếp từ UI |
| LWP-39 | Domain/SSL: elevated helper + IPC contract | T0641–T0660 (20) | elevated helper, ipc contract | Khối bảo mật riêng |
| LWP-40 | Domain/SSL: root CA + certificate trust | T0661–T0680 (20) | root ca, certificate trust |  |
| LWP-41 | Domain/SSL: domain certificate + Nginx TLS + trust status | T0681–T0710 (30) | domain certificate, nginx tls, trust status |  |
| LWP-42 | Lifecycle: site start + stop + restart | T0711–T0740 (30) | site start, site stop, site restart |  |
| LWP-43 | Lifecycle: site delete | T0741–T0750 (10) | site delete | Khối riêng: phá hủy dữ liệu, phải xác nhận rõ |
| LWP-44 | Lifecycle: container status + health status + last-started state | T0751–T0780 (30) | container status, health status, last-started state |  |

**Exit criteria:**
- Tạo được site WordPress qua wizard (localhost trước, rồi domain .local + HTTPS tin cậy), có HTTP verification và rollback khi provision lỗi.
- Start/stop/restart/delete chạy thật; delete xác nhận rõ; trạng thái container/health hiển thị đúng.
- Hosts/CA chỉ qua elevated helper theo từng thao tác, app không chạy Administrator mặc định. Đây là mốc MVP dùng được đầu tiên.

## Phase 5 — Database & WordPress Tools (E09–E10 — 10 khối, 160 task)

| Khối | Nội dung | Task checklist | Tính năng bên trong | Ghi chú |
|---|---|---|---|---|
| LWP-45 | Database: connection details + Adminer | T0781–T0800 (20) | connection details, adminer |  |
| LWP-46 | Database: SQL import + gzip import (streaming) | T0801–T0820 (20) | sql import, gzip import |  |
| LWP-47 | Database: SQL export + gzip export (streaming) | T0821–T0840 (20) | sql export, gzip export |  |
| LWP-48 | Database: database reset | T0841–T0850 (10) | database reset | Khối riêng: phá hủy dữ liệu |
| LWP-49 | Database: search-replace | T0851–T0860 (10) | search replace |  |
| LWP-50 | WordPress: WP-CLI wrapper + core status | T0861–T0880 (20) | wp-cli wrapper, core status |  |
| LWP-51 | WordPress: core update | T0881–T0890 (10) | core update |  |
| LWP-52 | WordPress: plugin list + plugin install | T0891–T0910 (20) | plugin list, plugin install |  |
| LWP-53 | WordPress: plugin activation + plugin update | T0911–T0930 (20) | plugin activation, plugin update |  |
| LWP-54 | WordPress: theme list | T0931–T0940 (10) | theme list | Theme update chưa có task — xem mục lệch |

**Exit criteria:**
- Import/export SQL và SQL.GZ theo streaming, không nạp toàn bộ file vào RAM; reset/search-replace có xác nhận + backup trước khi phá dữ liệu.
- WP-CLI wrapper không ghép shell; core/plugin/theme thao tác qua wrapper, lỗi có ngữ cảnh, không log secret.

## Phase 6 — Backup, Clone & Blueprints (E11–E13 — 9 khối, 190 task)

| Khối | Nội dung | Task checklist | Tính năng bên trong | Ghi chú |
|---|---|---|---|---|
| LWP-55 | Backup: backup request + database dump | T0941–T0960 (20) | backup request, database dump |  |
| LWP-56 | Backup: source archive + backup metadata + integrity hash | T0961–T0990 (30) | source archive, backup metadata, integrity hash |  |
| LWP-57 | Backup: backup listing + backup deletion | T0991–T1010 (20) | backup listing, backup deletion | Restore chưa có task — xem mục lệch |
| LWP-58 | Clone: clone request + source copy | T1011–T1030 (20) | clone request, source copy |  |
| LWP-59 | Clone: database snapshot + new site identity | T1031–T1050 (20) | database snapshot, new site identity |  |
| LWP-60 | Clone: new domain + new environment | T1051–T1070 (20) | new domain, new environment |  |
| LWP-61 | Blueprints: blueprint schema + metadata | T1071–T1090 (20) | blueprint schema, blueprint metadata |  |
| LWP-62 | Blueprints: config blueprint + full blueprint | T1091–T1110 (20) | config blueprint, full blueprint |  |
| LWP-63 | Blueprints: plugin manifest + theme manifest | T1111–T1130 (20) | plugin manifest, theme manifest |  |

**Exit criteria:**
- Backup có database dump + source archive + metadata + integrity hash, list/xóa được.
- Clone tạo toàn bộ định danh mới (identity/domain/environment), không trùng domain/container/volume với site nguồn.
- Blueprint config và full áp dụng lại được để tạo site mới; manifest plugin/theme khớp site nguồn.

## Phase 7 — Runtime Version Switching & Diagnostics (E14–E15 — 3 khối, 70 task)

| Khối | Nội dung | Task checklist | Tính năng bên trong | Ghi chú |
|---|---|---|---|---|
| LWP-64 | Version switching: runtime catalog + compatibility matrix | T1131–T1150 (20) | runtime catalog, compatibility matrix |  |
| LWP-65 | Version switching: PHP preflight + switch + rollback | T1151–T1180 (30) | php preflight, php switch, php rollback | Đổi database version chưa có task — xem mục lệch |
| LWP-66 | Diagnostics: port conflict + container drift | T1181–T1200 (20) | port conflict, container drift |  |

**Exit criteria:**
- Đổi PHP version có preflight theo compatibility matrix + rollback khi lỗi; không đổi khi site đang chạy dở dang.
- Diagnostics phân biệt được port conflict và container drift, báo nguyên nhân + hướng xử lý, không tự sửa phá hủy.

## Phase 8 — Packaging & Release (E16 — 1 khối, 20 task)

| Khối | Nội dung | Task checklist | Tính năng bên trong | Ghi chú |
|---|---|---|---|---|
| LWP-67 | Release: Windows publish + self-contained build | T1201–T1220 (20) | windows publish, self-contained build | Installer chưa có trong 1220 — xem mục lệch |

**Exit criteria:**
- Publish Windows self-contained chạy được trên máy sạch (kèm Docker Desktop là điều kiện ngoài), versioning rõ.
- Release workflow chỉ chạy theo tag/điều kiện đã chốt, không phát hành tiện tay.

## 3. 29 task đã xong nằm ở đâu

- **LWP-01** (T0001–T0010): xong toàn bộ — solution + project + references + clean build.
- **LWP-02** (T0011–T0016): xong toàn bộ — build props/packages/global.json/nullable/usings/warnings.
- **LWP-03** (T0017–T0020): xong toàn bộ — analyzers/StyleCop/EditorConfig.
- **LWP-04** (T0021–T0028): xong toàn bộ — package nền + verify restore (Avalonia 11.3.24).
- **LWP-05** (T0029–T0036): dở 1/8 — T0029 build workflow đã merge PR #37 (`5a2a303`); còn T0030–T0036.
- Tổng: 10+6+4+8+1 = **29 task**, khớp issue #38. Không task đã xong nào bị mất khi gộp; tiến độ theo khối: 4/67 khối xong, 1 khối đang dở.

## 4. Khối làm ngay

**LWP-05 — CI workflows (phần còn lại T0030–T0036)**, đúng điểm tiếp tục cũ T0030 trong issue #38, chỉ đổi đơn vị PR:
- Một branch/PR cho cả 7 task còn lại: test workflow, CodeQL, Gitleaks, Dependabot, release workflow (hẹp), Docker validation, verify CI pipeline.
- Giữ nguyên ràng buộc issue #40: không tách step `dotnet format` khỏi step gộp restore/format/build/test cho tới khi có bằng chứng xanh trên PR thử; giữ nguyên tên 6 required check.
- Sau LWP-05: LWP-06 (tài liệu repo) → LWP-07 (Docker base/catalog) → LWP-08 → LWP-09 → LWP-10, hết Phase 0 thì sang LWP-11 (domain site identity/slug/domain).
- Việc chuyển đổi backlog thực hiện bằng PR docs cập nhật `MASTER_TASK_PLAN.md` + tài liệu này; 1.220 file task cũ giữ nguyên làm checklist chi tiết.

## 5. Kiểm chứng bản đồ

- Map đủ **1.220/1.220 task**, mỗi task đúng một khối, không sót, không trùng: các dải Txxxx của 67 khối nối liên tục T0001→T1220 (kiểm bằng script trên `planning/epics/E00–E16/README.md` ngày 2026-12-23).
- Phân bổ khối theo phase: P0=10, P1=8, P2=4, P3=10, P4=12, P5=10, P6=9, P7=3, P8=1 → 67. Task theo phase: 70+180+90+190+250+160+190+70+20 = 1.220.
- Nguồn chuẩn dùng để map: `planning/EPIC_CATALOG.json` + `planning/epics/E00–E16/README.md` (khớp nhau, đủ 1.220) và 1.220 file `tasks/backlog/`.

## 6. Lệch/thiếu trong phạm vi hiện có — cần chủ dự án chốt, blueprint không tự sửa

1. **Dải task cuối lệch nhau:** `MASTER_TASK_PLAN.md` ghi E15 = T1181–T1210, E16 = T1211–T1220; nhưng `EPIC_CATALOG.json` + epic README ghi E15 = T1181–T1200 (port conflict, container drift), E16 = T1201–T1220 (windows publish, self-contained build). Blueprint map theo catalog/epic README vì đủ 1.220 không trùng. Đã ghi trong issue #39, dự kiến sửa ở T0045 (nằm trong LWP-06).
2. **Thư mục `planning/epics/E17/` thừa:** chứa T1191–T1220 (windows publish, self-contained build, installer) trùng ID với E15/E16. Nếu tính cả E17 thì có 1.250 dòng task, 30 ID trùng. Blueprint loại E17 khỏi bản đồ; cần chốt xóa E17 hay lấy installer từ đó.
3. **Installer chưa có trong 1.220 task:** BRD/Slice 10 có Windows installer nhưng E16 chỉ có publish + self-contained build; installer chỉ xuất hiện trong E17 thừa ở trên. Muốn có installer phải thêm khối mới (ngoài 1.220) hoặc thay phạm vi LWP-67 — chờ #39.
4. **Restore chưa có task:** E11 tên Backup and Restore, BRD/SRS FR-011 có backup/restore, nhưng 70 task E11 chỉ có backup/listing/deletion, không có restore. P6 exit criteria ở trên vì vậy chưa gồm restore.
5. **Logs/diagnostic bundle chưa có task:** E08 tên Site Lifecycle and Logs, FR-014 có stream logs + diagnostic bundle, nhưng E08 không có tính năng log nào; E15 diagnostics chỉ có port conflict + container drift, chưa có repair/diagnostic bundle.
6. **Theme update + database version switching chưa có task:** FR-012 update core/plugin/theme nhưng E10 chỉ có theme list; FR-013 đổi PHP/database version nhưng E14 chỉ có PHP.
7. **T0070 mở MainWindow (E00) chồng E03 main window (T0251–T0260):** giữ cả hai theo phạm vi hiện có; khi làm LWP-10 chỉ mở cửa sổ tối thiểu, shell thật ở LWP-19.

Các mục 3–6 là thiếu sót của backlog gốc so với BRD/SRS, không phải do gộp. Nếu chủ dự án muốn bổ sung, mỗi mục thành một khối mới gắn phase tương ứng sau khi duyệt — blueprint này không tự thêm để giữ đúng 1.220.
