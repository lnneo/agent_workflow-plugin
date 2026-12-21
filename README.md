# Agent Workflow Plugin (v2.1.0)

Plugin hỗ trợ làm việc với AI Agent theo quy trình gọn **4 lệnh (`/init`, `/spec`, `/build`, `/handoff-sync`)** kèm các **sub-mode** chuyên biệt, **10 skills tinh gọn**, cơ chế **Confirm Gợi Ý Command** khi chat tự nhiên, **Unified HTTP MCP Server** (`pg`, `redis`, `handoff`, `backlog`) và trang **Task Cockpit (`/viewer`)**.

---

## 1. Quy trình làm việc chính (4 Commands + Sub-Modes)

| Lệnh | Sub-Modes | Mục đích & Cách hoạt động |
| :--- | :--- | :--- |
| `/init` | — | Thiết lập lần đầu `.ai/workspace.md` (khai báo `FE`/`BE`/`Infra`, `deploy_order`, `verify_commands`, `verify_fallback`, `e2e_prereqs`, `playwright_target`) và sync Git ban đầu. |
| `/spec` | • **Spike / Research**<br>• **Lock Spec** *(read-only)* | • **Spike:** Khảo sát, ước lượng (est), đối chiếu Backlog vs Code/Docs, soạn Q&A (chỉ đọc, chưa khóa Spec).<br>• **Lock Spec:** Thống nhất phạm vi (Internal Feature Scope + Tech Spec), confirm nơi đặt source Playwright và khóa **Executable Spec** vào `handoff` MCP. *(Template B2B Proposal giữ ở `references/b2b-proposal-template.md`, chỉ nạp thủ công khi cần.)* |
| `/build` | • **Full Build**<br>• **Polish** | • **Full Build:** Thực thi từ Spec đã khóa trên working branch theo `deploy_order` → Verify & Playwright E2E (`.webm` mọi lượt verify UI) → 2-stage Review → Commit → `handoff_save_handoff_snapshot`.<br>• **Polish:** Xử lý vòng sửa nhỏ sau review/audit, tự verify lại + quay `.webm` và refresh Handoff snapshot. |
| `/handoff-sync` | • **Sync**<br>• **Release Check** | • **Sync:** Quét branches/commits/Git trailers (`Feature:`, `Tests:`) trên máy, gửi một lần lên `handoff` MCP và phát hiện snapshot cũ.<br>• **Release Check:** Đối chiếu lệch `local` vs `origin/*` và diff/revert giữa `develop -> staging -> main` đa repo. |

> **Confirm Gợi Ý Command:** Nếu bạn nhắn tự nhiên không kèm `/command` (ngoài hỏi đáp thuần hoặc sửa vặt 1–2 dòng), AI sẽ đọc nhanh `.ai/workspace.md`, branch hiện tại và `handoff_get_task` rồi hỏi xác nhận command + mode phù hợp kèm các lựa chọn hợp lệ với trạng thái hiện tại.

### Các thành phần đi kèm
- **Hook `SessionStart`** ([`hooks/session-start.sh`](hooks/session-start.sh)): Tự chạy khi mở phiên mới trên Antigravity và Claude Code để nhắc `/init`, cảnh báo protected branch (`main`, `master`, `staging`, `develop`), và nhắc lưu Handoff.
- **Rules & 10 Skills tinh gọn**:
  - [`rules/AGENTS.md`](rules/AGENTS.md): Repo Policy Precedence, Handoff MCP Single Source of Truth, Handoff Freshness, Backlog & Playwright discipline.
  - `skills/`: `init`, `spec`, `build`, `handoff-sync`, `verify-and-e2e`, `backlog-writer`, `code-review-and-hardening`, `api-and-docs-design`, `frontend-ui-engineering`, `git-workflow-and-versioning`.
  - `references/`: Các checklist lazy-load (`security-checklist.md`, `performance-checklist.md`, `accessibility-checklist.md`, `testing-patterns.md`, `observability-checklist.md`, `orchestration-patterns.md`, `definition-of-done.md`, `ci-cd-and-release-checklist.md`, `b2b-proposal-template.md`).
- **Unified HTTP MCP Server** (`tools/mcp`): Chạy bằng Docker, cung cấp sẵn 4 endpoint (`pg`, `redis`, `handoff`, `backlog`), lưu dữ liệu bằng SQLite và có dashboard `/viewer`.

---

## 2. Quản lý Version & Switch Release

Mọi bản phát hành đều được gắn **Git tag SemVer** (`v2.0.0`, `v2.1.0`, ...) đồng bộ với `plugin.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `tools/mcp/package.json` và ghi nhận chi tiết trong [`CHANGELOG.md`](CHANGELOG.md).

Vì dữ liệu runtime (`tools/mcp/.env`, `tools/mcp/data/*.sqlite*`) đã nằm trong `.gitignore`, bạn có thể switch qua lại giữa các version plugin bất kỳ lúc nào mà không mất dữ liệu Handoff:

```bash
git -C ~/.gemini/config/plugins/agent-workflow-plugin fetch --tags
git -C ~/.gemini/config/plugins/agent-workflow-plugin checkout v2.1.0   # hoặc v2.0.0 để quay về bản cũ
```

---

## 3. Hướng dẫn Setup

### Bước 1: Chạy HTTP MCP Server (Docker)

Chuyển vào thư mục `tools/mcp` và tạo file cấu hình `.env`:

```bash
cd tools/mcp
cp -n .env.example .env
```

Mở file `tools/mcp/.env` và điền `PORT` (mặc định `3030` hoặc `48048` theo `mcp_config.json`), `PG_URL`, `REDIS_URL`, `MCP_*_ENABLED`, và `BACKLOG_DOMAIN` / `BACKLOG_API_KEY` (nếu bật Backlog MCP). Sau đó dựng container:

```bash
docker compose up -d --build
```

Các endpoint mặc định:
- `GET  /health` — Kiểm tra trạng thái các module (`pg`, `redis`, `handoff`, `backlog`)
- `GET  /viewer` — **Handoff MCP Cockpit**
- `HTTP /pg`, `/redis`, `/handoff`, `/backlog`

### Bước 2: Cài đặt Plugin vào IDE / CLI

#### Với Antigravity
```bash
git clone -b develop https://github.com/lnneo/agent_workflow-plugin.git ~/.gemini/config/plugins/agent-workflow-plugin
```

Cập nhật hoặc switch sang tag release cụ thể:
```bash
git -C ~/.gemini/config/plugins/agent-workflow-plugin fetch origin --tags
git -C ~/.gemini/config/plugins/agent-workflow-plugin checkout v2.1.0
```

#### Với Claude Code / Claude CLI
```text
/plugin install agent-workflow-plugin --marketplace lnneo/agent-workflow-plugin
```

Hoặc qua terminal:
```bash
claude plugin marketplace add lnneo/agent-workflow-plugin
claude plugin install agent-workflow-plugin
```

---

## 4. Cấu trúc thư mục chính

```text
agent-workflow-plugin/
├── plugin.json                  # Khai báo plugin cho Antigravity (v2.1.0)
├── mcp_config.json              # Cấu hình HTTP MCP cho Antigravity
├── .mcp.json                    # Cấu hình HTTP MCP cho Claude Code
├── .claude-plugin/              # Marketplace & manifest cho Claude CLI
├── hooks.json & hooks/          # Hook SessionStart dùng chung cho Antigravity & Claude
├── rules/AGENTS.md              # Bộ quy tắc kỹ thuật & Confirm Gợi Ý Command
├── CHANGELOG.md                 # Lịch sử thay đổi theo từng release tag
├── commands/                    # 4 commands: /init, /spec, /build, /handoff-sync
├── skills/                      # 10 skills tinh gọn theo từng giai đoạn
├── references/                  # Checklist chuẩn & template nạp theo nhu cầu
└── tools/mcp/                   # Mã nguồn Unified HTTP MCP Server & /viewer Cockpit
```
