# LocalWP — Master Task Plan

> Nguồn thứ tự duy nhất. Từ 2026-12-23, backlog gộp theo khối tính năng: **một khối = một branch = một PR**, task Txxxx bên trong khối chỉ là checklist. Chi tiết và exit criteria: `docs/BLUEPRINT.md`.

## Khối hiện tại

`LWP-05` — CI workflows (phần còn lại T0030–T0036)

## Tổng quan

- Tổng: **67 khối** (gộp từ 1220 task E00–E16, map đủ không sót/trùng), 9 phase.
- Đã xong: 29/1220 task = LWP-01–LWP-04 xong, LWP-05 dở 1/8.
- Chọn khối số nhỏ nhất chưa hoàn thành và có dependency đã merge. Issue GitHub tạo cho từng khối khi bắt đầu khối đó.


## Phase 0

| Khối | Nội dung | Task checklist | Trạng thái |
|---|---|---|---|
| LWP-01 | Solution + 7 project + project references + clean build | T0001–T0010 (10) | done |
| LWP-02 | Build props/packages tập trung, global.json, nullable/usings/warnings-as-errors | T0011–T0016 (6) | done |
| LWP-03 | Analyzers + StyleCop + EditorConfig + verify rules | T0017–T0020 (4) | done |
| LWP-04 | Cài package nền (Avalonia, MVVM, Serilog, FluentValidation, Polly, Docker.DotNet, test) + verify restore | T0021–T0028 (8) | done |
| LWP-05 | CI workflows: build, test, CodeQL, Gitleaks, Dependabot, release, Docker validation, verify pipeline | T0029–T0036 (8) | in-progress |
| LWP-06 | Tài liệu repo: README, metadata, contributing, branch rules, coding standards, kiến trúc, ADR, agent rules, verify docs | T0037–T0045 (9) | backlog |
| LWP-07 | Docker base structure + compose template + image catalog PHP/MySQL/Nginx + verify compose | T0046–T0051 (6) | backlog |
| LWP-08 | Cấu trúc thư mục repo (assets/scripts/docs/planning/epics/tasks) + verify | T0052–T0058 (7) | backlog |
| LWP-09 | Templates issue/bug/feature/PR + CODEOWNERS + labels + milestones + branch-protection checklist | T0059–T0066 (8) | backlog |
| LWP-10 | Verify release build + test suite + toàn bộ CI + mở Avalonia MainWindow | T0067–T0070 (4) | backlog |

## Phase 1

| Khối | Nội dung | Task checklist | Trạng thái |
|---|---|---|---|
| LWP-11 | Domain: site identity + slug + domain | T0071–T0100 (30) | backlog |
| LWP-12 | Domain: runtime state + environment config | T0101–T0120 (20) | backlog |
| LWP-13 | Domain: WordPress config + database config | T0121–T0140 (20) | backlog |
| LWP-14 | Domain: backup metadata + operation result | T0141–T0160 (20) | backlog |
| LWP-15 | Persistence: site repository + settings repository | T0161–T0180 (20) | backlog |
| LWP-16 | Persistence: atomic JSON write + schema version + migration pipeline | T0181–T0210 (30) | backlog |
| LWP-17 | Persistence: index recovery + path provider | T0211–T0230 (20) | backlog |
| LWP-18 | Persistence: secret storage + configuration validation | T0231–T0250 (20) | backlog |

## Phase 2

| Khối | Nội dung | Task checklist | Trạng thái |
|---|---|---|---|
| LWP-19 | Shell: main window + sidebar | T0251–T0270 (20) | backlog |
| LWP-20 | Shell: site list + site search | T0271–T0290 (20) | backlog |
| LWP-21 | Shell: navigation service + dialog service | T0291–T0310 (20) | backlog |
| LWP-22 | Shell: toast + progress overlay + theme resources | T0311–T0340 (30) | backlog |

## Phase 3

| Khối | Nội dung | Task checklist | Trạng thái |
|---|---|---|---|
| LWP-23 | Process runner: process request + argument escaping | T0341–T0360 (20) | backlog |
| LWP-24 | Process runner: stdout + stderr streaming | T0361–T0380 (20) | backlog |
| LWP-25 | Process runner: cancellation + timeout | T0381–T0400 (20) | backlog |
| LWP-26 | Process runner: secret redaction | T0401–T0410 (10) | backlog |
| LWP-27 | Docker diagnostics: CLI detection + daemon detection | T0411–T0430 (20) | backlog |
| LWP-28 | Compose: compose model + image catalog | T0431–T0450 (20) | backlog |
| LWP-29 | Compose: service/network/volume naming (namespace theo site) | T0451–T0480 (30) | backlog |
| LWP-30 | Config generation: Nginx + PHP config | T0481–T0500 (20) | backlog |
| LWP-31 | Config generation: database config + health checks | T0501–T0520 (20) | backlog |
| LWP-32 | Config snapshots | T0521–T0530 (10) | backlog |

## Phase 4

| Khối | Nội dung | Task checklist | Trạng thái |
|---|---|---|---|
| LWP-33 | Provisioning: create-site request + wizard validation | T0531–T0550 (20) | backlog |
| LWP-34 | Provisioning: site directory + config generation | T0551–T0570 (20) | backlog |
| LWP-35 | Provisioning: image pull + container startup | T0571–T0590 (20) | backlog |
| LWP-36 | Provisioning: database readiness + WP-CLI install | T0591–T0610 (20) | backlog |
| LWP-37 | Provisioning: HTTP verification + provision rollback | T0611–T0630 (20) | backlog |
| LWP-38 | Domain/SSL: hosts entry | T0631–T0640 (10) | backlog |
| LWP-39 | Domain/SSL: elevated helper + IPC contract | T0641–T0660 (20) | backlog |
| LWP-40 | Domain/SSL: root CA + certificate trust | T0661–T0680 (20) | backlog |
| LWP-41 | Domain/SSL: domain certificate + Nginx TLS + trust status | T0681–T0710 (30) | backlog |
| LWP-42 | Lifecycle: site start + stop + restart | T0711–T0740 (30) | backlog |
| LWP-43 | Lifecycle: site delete | T0741–T0750 (10) | backlog |
| LWP-44 | Lifecycle: container status + health status + last-started state | T0751–T0780 (30) | backlog |

## Phase 5

| Khối | Nội dung | Task checklist | Trạng thái |
|---|---|---|---|
| LWP-45 | Database: connection details + Adminer | T0781–T0800 (20) | backlog |
| LWP-46 | Database: SQL import + gzip import (streaming) | T0801–T0820 (20) | backlog |
| LWP-47 | Database: SQL export + gzip export (streaming) | T0821–T0840 (20) | backlog |
| LWP-48 | Database: database reset | T0841–T0850 (10) | backlog |
| LWP-49 | Database: search-replace | T0851–T0860 (10) | backlog |
| LWP-50 | WordPress: WP-CLI wrapper + core status | T0861–T0880 (20) | backlog |
| LWP-51 | WordPress: core update | T0881–T0890 (10) | backlog |
| LWP-52 | WordPress: plugin list + plugin install | T0891–T0910 (20) | backlog |
| LWP-53 | WordPress: plugin activation + plugin update | T0911–T0930 (20) | backlog |
| LWP-54 | WordPress: theme list | T0931–T0940 (10) | backlog |

## Phase 6

| Khối | Nội dung | Task checklist | Trạng thái |
|---|---|---|---|
| LWP-55 | Backup: backup request + database dump | T0941–T0960 (20) | backlog |
| LWP-56 | Backup: source archive + backup metadata + integrity hash | T0961–T0990 (30) | backlog |
| LWP-57 | Backup: backup listing + backup deletion | T0991–T1010 (20) | backlog |
| LWP-58 | Clone: clone request + source copy | T1011–T1030 (20) | backlog |
| LWP-59 | Clone: database snapshot + new site identity | T1031–T1050 (20) | backlog |
| LWP-60 | Clone: new domain + new environment | T1051–T1070 (20) | backlog |
| LWP-61 | Blueprints: blueprint schema + metadata | T1071–T1090 (20) | backlog |
| LWP-62 | Blueprints: config blueprint + full blueprint | T1091–T1110 (20) | backlog |
| LWP-63 | Blueprints: plugin manifest + theme manifest | T1111–T1130 (20) | backlog |

## Phase 7

| Khối | Nội dung | Task checklist | Trạng thái |
|---|---|---|---|
| LWP-64 | Version switching: runtime catalog + compatibility matrix | T1131–T1150 (20) | backlog |
| LWP-65 | Version switching: PHP preflight + switch + rollback | T1151–T1180 (30) | backlog |
| LWP-66 | Diagnostics: port conflict + container drift | T1181–T1200 (20) | backlog |

## Phase 8

| Khối | Nội dung | Task checklist | Trạng thái |
|---|---|---|---|
| LWP-67 | Release: Windows publish + self-contained build | T1201–T1220 (20) | backlog |

## Quy tắc

- Một khối = một branch = một PR; không push thẳng `master`; branch `<prefix>/<slug>-yyyyMMdd-HHmm`.
- Checklist Txxxx trong issue của khối là phạm vi duy nhất; không vẽ thêm tính năng ngoài blueprint.
- Lệch/thiếu của backlog gốc (E17 thừa, installer, restore, logs, theme update, database version) ghi ở `docs/BLUEPRINT.md` mục 6, chờ chủ dự án chốt, không tự bổ sung.
