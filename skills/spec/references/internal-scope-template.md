# [FEATURE / TICKET KEY] – INTERNAL FEATURE SCOPE

- **Ticket:** `[<PROJECT>-XXXX]` *(link Backlog)*
- **Target Branch:** `feature/<ticket>-<slug>` *(base: `develop`)*
- **Affected Projects & Deploy Order:** `infra -> backend -> frontend`
- **Playwright Target:** `scratch/` | `<te-repo>` | `<app-e2e-path>`

## 1. Context & Objective
- **Mục tiêu:** [1–2 câu nêu rõ bài toán và kết quả mong đợi.]
- **Hiện trạng Codebase:** [Tóm tắt ngắn những gì đã có sẵn để tái sử dụng vs phần còn thiếu.]

## 2. Backlog / Spec Mismatches (Nếu có)
- [Chỉ ra chỗ draft spec trên Backlog lệch với code hiện tại, DB, hoặc tài liệu API/OpenAPI.]

## 3. Deliverables theo Repo
| Project | Thay đổi chính | Tái sử dụng / Lưu ý repo rule |
| :--- | :--- | :--- |
| **BE** | [Endpoints / Services / Queries / Migrations] | [Dùng lại service/formatter nào] |
| **FE** | [Views / Hooks / Modals / Types] | [Theo `.cursor/rules/*`, có cấm test mới không] |
| **Infra** | [Config / Env / Proxy nếu có] | [Không đụng nếu ngoài phạm vi] |

## 4. Out-of-Scope & Guardrails
- [Liệt kê rõ các hạng mục KHÔNG làm ở đợt này.]

## 5. Acceptance Criteria & Verification Plan
- **AC-01:** [...]
- **Verify Commands:** `[unit / typecheck / lint / build + verify_fallback nếu cần]`
- **Playwright E2E:** `[Real Stack | Mocked Preview — quay .webm mỗi lượt verify UI]`
