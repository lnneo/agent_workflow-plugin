---
name: backlog-writer
description: Standardizes Backlog MCP ticket intake and drafts comments/Q&A/estimates in natural Vietnamese anh/em style. Always inspect Backlog via MCP (Read-First) and present a draft for approval before posting (Draft-Before-Post). Use when reading Backlog tickets, drafting implementation plans/estimates, reporting Spike research results, or asking Q&A on Backlog.
---

# Backlog Writer & Intake Discipline

Fetch Backlog context cleanly via MCP and produce natural, ready-to-post drafts matching a collegial Dev/Lead-to-PM Vietnamese communication style before calling any write tool.

## Rules

1. **Read-First Intake Order:**
   - When given an issue key or URL (`<PROJECT>-*`), query Backlog MCP in this order:
     1. `get_issue`
     2. `get_issue_comments` (`order: "asc"`, `count: 50+`)
     3. `get_document` / `get_wiki` (always check if a newer Final Spec or Changelog exists after the initial draft)
     4. `get_related_issues` (or `get_issues` on parent/milestone to spot concurrent work by teammates)
   - Never ask the developer to paste ticket content or `BACKLOG_API_KEY` when Backlog MCP is reachable, and never print secrets.
2. **Draft-Before-Post (CRITICAL):**
   - **Never** call `add_issue_comment`, `update_issue`, `add_document`, or `update_document` without first displaying the draft in chat and receiving explicit developer approval.
3. **Natural Communication Style (Vietnamese Dev-to-PM):**
   - **Tone & Address:** Write in natural Vietnamese using **`anh` / `em`** (direct, collegial Dev/Lead-to-PM tone). Ban robotic AI phrasing (*"Mình có thể..."*, *"Để không phá cấu trúc..."*, *"Dưới đây là..."*, or repeating ticket title headers like *"Kết quả Research..."*).
   - **Audience-Aware Links:** Always link related Backlog tickets (`[<KEY>-123](https://<BACKLOG_DOMAIN>/view/<KEY>-123)`), doc sections (`[Tên mục](https://<BACKLOG_DOMAIN>/document/...#...)`), and official vendor docs. Avoid pointing to internal source file paths in PM-facing Research/Q&A prose (keep symbol/file names inside the concise `Dùng lại / Tạo mới` implementation summary for Dev check).
   - **User Tagging (`@mention`) & Push Notification:**
     - Lookup target user via `get_project_users` (`projectKey`).
     - In Markdown `content`, use `[@TênUser](https://<BACKLOG_DOMAIN>/user/<userId>)` when `userId` is known, or `@TênUser` if `userId` is absent.
     - When calling `add_issue_comment`, **always pass `notifiedUserId`** with the numeric `id` from `get_project_users`.
4. **GitHub PR Attachment Safety:**
   - Never embed `*.backlog.com/downloadAttachment/...` URLs in GitHub PR descriptions (GitHub's Camo proxy fails with `Non-Image content-type returned`).

## Templates

Load `references/comment-templates.md` when drafting any Backlog comment and pick the matching format:
- **Template 1 — Plan & Estimate:** Standard opening → Scope & reuse summary (**Dùng lại** / **Tạo mới**, omit `"Tạo mới: Không"`) → BR summary table → 3-row Estimate table (`Code` | `Test (Unit + Playwright)` | `Verify`).
- **Template 2 — Spike / Research Result:** Direct opening (`[@<TênPM>](...) anh gửi kết quả research`) → Direct answers (`Có.` / `Không.` / `Có một phần.`) + real DB/analytics metrics → `#### Q&A` (*Bối cảnh* + *Nhờ chốt: (a) / (b)*) → `#### Tài liệu tham khảo`.
- **Template 3 — Quick Q&A / In-Flight Bug:** Concise 1-paragraph context with exact doc anchor link and teammate confirmation if applicable.
