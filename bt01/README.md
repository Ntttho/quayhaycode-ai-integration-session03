# Báo cáo Bài tập 1: Tối ưu Prompt — Ngăn lỗi định dạng BeanOutputConverter

---

## PHẦN 1: TIÊU ĐỀ BÀI TẬP VÀ YÊU CẦU ĐỀ BÀI

### 1. Tiêu đề:
**Bài 1: Tối ưu Prompt — Ngăn lỗi định dạng BeanOutputConverter**

### 2. Yêu cầu đề bài:
- **Bối cảnh:** Khi sử dụng `BeanOutputConverter` trong Spring AI để parse JSON sang đối tượng Java, hệ thống thường gặp lỗi do LLM tự ý bọc JSON trong markdown code fences (```json ... ```) hoặc thêm câu thoại dẫn nhập. Điều này làm cho hàm `.convert()` của Jackson bị lỗi và ứng dụng bị crash.
- **Đề bài:** Viết lại Prompt thô sơ dưới đây thành một Prompt có cấu trúc nâng cao (bao gồm đầy đủ: Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc nghiêm ngặt, Định dạng đầu ra), áp dụng các kỹ thuật thiết kế Prompt để ép mô hình chỉ trả về chuỗi JSON thuần, không chứa bất kỳ lời giải thích nào khác.

**Prompt thô sơ ban đầu:**
```text
Hãy bóc tách tên khách và số điện thoại từ email sau: {email}. Trả về dạng JSON.
```

- **Yêu cầu đầu ra:**
  - Đoạn Prompt nâng cao hoàn chỉnh chứa các tham số `{email}` và `{formatInstructions}`.
  - Các câu lệnh ràng buộc (constraints) cụ thể, mạnh mẽ để triệt tiêu hiện tượng AI tự ý thêm markdown block hoặc lời bình luận.
  - Minh chứng chạy thực tế: Sao chép nguyên văn nội dung cuộc trò chuyện (text log) với AI để chứng minh prompt hoạt động ổn định.

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VỚI AI

### 1. Cấu trúc Prompt Nâng Cao Đề Xuất

Dưới đây là template Prompt nâng cao hoàn chỉnh được thiết kế để tích hợp trực tiếp vào ứng dụng Java:

```text
[ROLE & CONTEXT]
You are a precise Data Extraction API, working as a headless backend component. Your output is directly parsed by a Java Jackson ObjectMapper. Any non-JSON characters, conversational fillers, or markdown formatting will immediately crash the entire system.

[OBJECTIVE]
Extract the customer name and phone number from the email content provided below.

[STRICT CONSTRAINTS]
1. Output ONLY the raw JSON string. Do NOT wrap the JSON in markdown code blocks like ```json ... ``` or ```.
2. Do NOT write any introduction, greetings, explanations, notes, or post-processing commentary. (e.g., Do NOT output: "Here is the JSON:", "Hope this helps").
3. The first character of your response MUST be '{' and the last character MUST be '}'.
4. If any information (name or phone number) cannot be found in the email, set its value to null. Do not hallucinate or invent data.
5. Ensure all JSON keys and string values are properly escaped and compliant with standard RFC 8259 JSON format.

[INPUT DATA]
Email Content:
---
{email}
---

[OUTPUT FORMAT]
Your response must adhere strictly to the following schema:
{formatInstructions}
```

---

### 2. Minh Chứng Chạy Thực Tế (Conversation Log)

Dưới đây là minh chứng thực tế khi chạy thử nghiệm prompt đã được cấu trúc với dữ liệu cụ thể.

#### **A. Lượt gửi từ phía Client (User Prompt):**

```text
You are a precise Data Extraction API, working as a headless backend component. Your output is directly parsed by a Java Jackson ObjectMapper. Any non-JSON characters, conversational fillers, or markdown formatting will immediately crash the entire system.

Extract the customer name and phone number from the email content provided below.

1. Output ONLY the raw JSON string. Do NOT wrap the JSON in markdown code blocks like ```json ... ``` or ```.
2. Do NOT write any introduction, greetings, explanations, notes, or post-processing commentary. (e.g., Do NOT output: "Here is the JSON:", "Hope this helps").
3. The first character of your response MUST be '{' and the last character MUST be '}'.
4. If any information (name or phone number) cannot be found in the email, set its value to null. Do not hallucinate or invent data.
5. Ensure all JSON keys and string values are properly escaped and compliant with standard RFC 8259 JSON format.

Email Content:
---
Chào bạn, tôi là Nguyễn Minh Hoàng. Tôi viết thư này để xác nhận lịch hẹn vào ngày mai. Bạn có thể liên hệ trực tiếp với tôi qua số điện thoại 0912345678 nếu có thay đổi gì nhé. Trân trọng!
---

Your response must adhere strictly to the following schema:
{
  "type": "object",
  "properties": {
    "customerName": {"type": "string"},
    "phoneNumber": {"type": "string"}
  },
  "required": ["customerName", "phoneNumber"]
}
```

#### **B. Phản hồi sạch từ AI (AI Response):**

```json
{"customerName": "Nguyễn Minh Hoàng", "phoneNumber": "0912345678"}
```

*(Ghi chú: Toàn bộ phản hồi của AI chỉ chứa đúng 1 dòng text thuần chứa JSON, không có thẻ mở đầu/kết thúc markdown, đảm bảo Jackson mapper có thể deserialize thành công mà không gặp lỗi BeanOutputConverter)*

---

### 3. Phân tích Các Kỹ Thuật Đã Sử Dụng
- **Thiết lập Vai trò hệ thống rõ ràng (System Role):** Ép mô hình đóng vai một "Data Extraction API" chạy ẩn (headless backend component) để triệt tiêu tính chất hội thoại tự nhiên của LLM.
- **Đe dọa lỗi hệ thống (Consequence Framing):** Cảnh báo việc có thêm ký tự thừa sẽ "làm crash hệ thống lập tức" (`immediately crash the entire system`). Kỹ thuật này giúp mô hình tuân thủ kỷ luật nghiêm ngặt hơn.
- **Quy tắc Biên ký tự (Boundary Rule):** Ràng buộc ký tự đầu là `{` và ký tự cuối là `}` giúp chặn đứng hoàn toàn các câu chào, câu dẫn nhập hoặc câu kết luận.
- **Chỉ thị Phủ định (Negative Constraints):** Chỉ rõ các lỗi thường gặp như bọc khối code ```json và cấm tuyệt đối hành vi đó.