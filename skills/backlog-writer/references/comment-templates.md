# Backlog Comment Templates (Vietnamese Dev-to-PM Style)

> Always check `get_project_users` for `userId` (for `[@Name](https://<BACKLOG_DOMAIN>/user/<userId>)`) and numeric `id` (for `notifiedUserId`).

---

## Template 1: Plan & Estimate

```markdown
[@<TênPM>](https://<BACKLOG_DOMAIN>/user/<userId>) Anh gửi kế hoạch triển khai, nhờ em check xem có cần bổ sung gì không nha.

**1. Về phạm vi & đối chiếu kỹ thuật với source code:**
- **Phạm vi tác động:** [Nêu ngắn BE / FE / Infra.]
- **Tối ưu tái sử dụng:** [Nêu rõ giữ nguyên DB/bảng/khung có sẵn nào; không thêm migration nếu không cần.]
- **Các điểm triển khai:**
  - **[Điểm 1]:** [Giải thích ngắn gọn logic/hướng xử lý rõ ràng.]

**Tóm tắt hạng mục triển khai:**

| Nhóm nghiệp vụ | Mã BR | Phạm vi | Nội dung xử lý chính |
|---|---|:---:|---|
| **[Nhóm]** | BR-1 | BE / FE | [Mô tả ngắn.]<br>**Dùng lại:** `SymbolA()`, `SymbolB()` *(chỉ thêm `— **Tạo mới:** ...` nếu thực sự tạo mới)* |

**2. Kế hoạch công việc & Estimate (Tổng: [X.X]h):**

| STT | Nhóm công việc | Chi tiết xử lý | Thời gian |
|:---:|---|---|:---:|
| 1 | **Code** *(BE + FE)* | [Chi tiết code theo repo.] | **[X.XX]h** |
| 2 | **Test** *(Unit + Playwright)* | [Unit/integration test + kịch bản Playwright E2E + evidence.] | **[X.XX]h** |
| 3 | **Verify** *(Dev + Staging)* | [Nghiệm thu evidence, rà diff, tạo/merge PR theo thứ tự, smoke test Staging.] | **[X.XX]h** |
| **Tổng** | | | **[X.XX]h** |
```

---

## Template 2: Spike / Research Result

```markdown
[@<TênPM>](https://<BACKLOG_DOMAIN>/user/<userId>) anh gửi kết quả research

#### [Nhóm R1 / Nhóm A] — [Tên chủ đề]
- **[1.1] — [Câu hỏi ngắn]:** **Có. / Không. / Có một phần.** [Giải thích trực tiếp, dẫn chứng số liệu thực tế hoặc link doc chính thức (`[Tên Doc](https://...)`) và ticket liên quan (`[<KEY>-XXXX](https://<BACKLOG_DOMAIN>/view/<KEY>-XXXX)`).]

#### Q&A
- **Q1 — [Câu hỏi cần chốt]?**
  - *Bối cảnh:* [Tóm tắt ngắn hiện trạng hệ thống / tài liệu.]
  - *Nhờ chốt:* **(a)** [Phương án A và tác động]; hay **(b)** [Phương án B và tác động]?

#### Tài liệu tham khảo *(nếu có nhiều doc ngoài)*
- [Tên tài liệu chính thức](https://...)
```

---

## Template 3: Quick Q&A / In-Flight Issue Discovery

```markdown
[@<TênPM>](https://<BACKLOG_DOMAIN>/user/<userId>) a có Q&A nhờ em confirm giúp a.

Tại mục [[Tên mục tài liệu]](https://<BACKLOG_DOMAIN>/document/<PROJECT>/<DOC_ID>#<ANCHOR>), hiện đang ghi `[trích dẫn ngắn]`, tuy nhiên thực tế hệ thống/tài liệu khác đang là `[hiện trạng]`. Nhờ em confirm giúp a hướng xử lý đúng với nha.
```
