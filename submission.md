# Day 17 Submission
**Student:** Vu Quang Phuc

**Date:** 2026-04-25

**Product idea:** Một trợ lý AI cung cấp insight thị trường việc làm nhanh chóng, chính xác và được trích nguồn từ các JDs, giúp cố vấn nghề nghiệp tiết kiệm thời gian phân tích thủ công để tập trung tư vấn.

---

## 1. MVP Boundary Sheet
**Riskiest Assumption:**
> Nếu AI assistant đưa ra số liệu sai thì sao? Liệu cố vấn nghề nghiệp có coi việc cập nhật insight từ thị trường up to date là thực sự quan trọng, tin tưởng và sử dụng con số mà mình đưa ra hay không?

**In-Scope** (tối đa 3):
- [x] Tính năng cung cấp insight thị trường tự động — test giả định: Họ có sẵn sàng sử dụng số liệu về thị trường mà không tự tay mình phân tích không?
- [x] Onboarding/Walkthrough cho flow của product — test giả định: Cố vấn có hiểu giá trị của việc cập nhật insight up to date không?
- [x] Giao diện chat để truy xuất insight market — test giả định: Cố vấn có sẵn sàng trả tiền để có được insights từ market thông qua chat không?

**Out-of-Scope:**
- Những tính năng tốt nhưng không cần thiết cho việc chứng minh giả thuyết cốt lõi của MVP (sẽ đưa vào Future Scope).

**Non-Goals:**
- Sản phẩm sẽ không làm tính năng Chat AI chung chung (kiểu Terabox) vì nó out of domain và không mang lại giá trị cốt lõi cho nhóm người dùng mục tiêu.

---

## 2. PRD Skeleton
### Problem Statement
> Cố vấn nghề nghiệp quá mệt mỏi khi phải tự tay thu thập, phân tích số liệu từ JDs để có được insight từ thị trường việc làm.

### Target User
> Career Advisor tại các trường đại học (Ví dụ: VinUni).

### User Stories
**Story 1:**
> As a career advisor, I want có được insight từ market up-to-date nhất có thể, so that tôi có thể có được insight của market từ trong khoảng 1-5 phút (thay vì tự tay phân tích).
**Story 2:**
> As a career advisor, I want có được những số liệu niche cụ thể cho từng trường hợp ngách, so that tôi có thể cung cấp tư vấn sâu sắc mà bình thường tôi phải tự mình thu thập mất rất nhiều thời gian.
**Story 3:**
> As a career advisor, I want mọi số liệu, mọi dẫn chứng đều có trích nguồn rõ ràng không nói bừa, so that tôi có thể tin tưởng và sử dụng các số liệu (cite source rõ ràng).

### AI-Specific
**Model Selection:**
- Model: LLM có khả năng trích xuất và tổng hợp dữ liệu văn bản tốt.
- Lý do chọn: Cần khả năng xử lý lượng lớn JD text và đưa ra insight.
- Trade-offs chấp nhận: AI có thể đưa ra số liệu sai (chấp nhận sự không hoàn hảo bằng cách quản lý bằng hệ thống).
- Trade-offs không chấp nhận: AI tự động đưa ra quyết định thay thế con người.

**Data Requirements:**
- Nguồn: Dữ liệu từ tất cả những JD được public trên các nền tảng (cố cover hết).
- Owner: Nền tảng tự thu thập.
- Update frequency: Liên tục / Up-to-date.

**Fallback UX:**
- Chiến lược: Expectation Management / Human-in-the-loop (như Notion AI).
- Trigger: Ngay từ khi AI bắt đầu trả lời/đưa ra số liệu.
- Hành động: Quản trị kỳ vọng, báo trước AI có thể sai ngay từ giây đầu. Vẫn show, talk, cite source ra nhưng luôn có disclaimer cảnh báo người dùng kiểm tra lại.
- User options: Người dùng có quyền chỉnh sửa, phút cuối luôn delegate quyết định lại cho user để tránh rủi ro pháp lý.

### Success Metrics
- Primary metric: Tỉ lệ chuyển đổi (Conversion rate: từ tải/sử dụng sang trả phí).
- Ngưỡng thành công: Retention liên tục trong 3-5 ngày đầu tiên, user ở lại với sản phẩm 2 tiếng/tuần.
- Timeframe đo lường: Hàng tuần.

### Dependencies & Constraints
- Phụ thuộc vào khả năng cào và làm sạch dữ liệu JD từ các nguồn public.

---

## 3. Hypothesis Table
### Hypothesis 1 (cho tính năng In-Scope #1)
> "Chúng tôi tin rằng việc cung cấp insight thị trường nhanh chóng và chính xác sẽ giúp career advisor đạt được sự tin tưởng cũng như sự chuyên nghiệp, đồng thời cung cấp cho học viên góc nhìn sâu sắc về thị trường.
> Chúng tôi sẽ biết mình đúng khi thấy khách hàng dành thời gian ở lại với sản phẩm mỗi tuần (tầm 2 tiếng) và tương tác nhiều với các biểu đồ, con số."
Riskiest assumption: Cố vấn không tin vào số liệu do AI phân tích.
Cách test cheapest: Đưa ra một dashboard số liệu mẫu/MVP và theo dõi xem họ có tương tác (đặt câu hỏi thêm, sử dụng số liệu vào tư vấn) hay không.

---

## 4. PMF Scorecard
**Aha Moment:**
> Khi user nhìn thấy dashboard/số liệu phân tích thị trường tuyển dụng hiện ra ngay trước mặt với trích nguồn rõ ràng, tương tác trực tiếp với các biểu đồ và chat.

**Actionable Metric:**
> Tỉ lệ chuyển đổi sang trả phí & Thời gian giữ chân (Time spent) mỗi tuần.

**PMF Method:**
> Sean Ellis Test (hỏi nhóm user: "Bạn có thất vọng không khi không còn dùng được sản phẩm nữa?"), Retention Curve (theo dõi giữ chân sau 5 ngày), và Aha metrics.
> Ngưỡng thành công: User ở lại ít nhất 2 tiếng mỗi tuần.

**Vanity Metrics tôi sẽ không dùng:**
- Lượt Download app.
- Số lượng Login user.

---

## 5. AI Critique Log
**Điểm AI chỉ ra:**
1. [Cần xác định rõ ngưỡng PMF] — Action: Accept — Lý do: PMF không thể là cảm giác, nó cần con số (VD: 2 tiếng/tuần).
2. [Quản lý rủi ro khi AI sai] — Action: Accept — Lý do: Thiết kế hệ thống hoàn hảo cho AI không hoàn hảo, luôn có disclaimer.
3. [Tách biệt rõ Non-Goals] — Action: Accept — Lý do: Giúp scope hẹp lại, tránh làm các tính năng AI chat chung chung vô bổ.

**Thay đổi lớn nhất giữa Version A và Version B:**
> Chuyển từ việc tin tưởng AI tuyệt đối sang thiết kế một hệ thống Human-in-the-loop, quản trị kỳ vọng rõ ràng và chuyển giao trách nhiệm cuối cùng (delegate back) cho người dùng để tránh rủi ro.

---

## 6. Self-assessment
Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> PMF: Việc định lượng và tìm ra cách đo lường cụ thể, chính xác cho PMF (như xác định ngưỡng time spent, retention) là một việc khá nhức đầu và đầy thách thức.

Open questions bạn muốn giải đáp tiếp:
1. Làm thế nào để setup công cụ đo lường Aha moment và retention chính xác nhất?
2. Thiết kế Unit Economic Model như thế nào là phù hợp với vòng đời tư vấn của Target User?