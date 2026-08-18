# BÁO CÁO BÀI TẬP: TỐI ƯU PROMPT — EMAIL ĐẶT PHÒNG MÂU THUẪN (EDGE CASE)

## PHẦN 1: TIÊU ĐỀ BÀI TẬP VÀ YÊU CẦU ĐỀ BÀI

### 1. Tên bài tập
**Bài 3: Tối ưu Prompt — Email đặt phòng mâu thuẫn (Edge Case)**

### 2. Yêu cầu đề bài
- **Bối cảnh**: Hệ thống R-Hotel sử dụng AI để tự động đọc email khách hàng gửi đến và bóc tách thông tin đặt phòng sang Java Record:
```java
public record BookingExtraction(
    String guestName,
    String checkInDate,
    int durationNights,
    String roomType
) {}
```
- **Tình huống**: Nhận được một email từ khách hàng tên Minh có nội dung thay đổi ý kiến liên tục:
> Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
> À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
> và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.

- **Nhiệm vụ**: Thiết kế một Prompt hoàn chỉnh kết hợp với `{formatInstructions}` của BeanOutputConverter giúp AI hiểu được ngữ cảnh phức tạp này. Prompt cần hướng dẫn mô hình phân tích toàn bộ email, nhận diện các thông tin mâu thuẫn, chỉ bóc tách quyết định cuối cùng của khách hàng và tính toán ngày cụ thể dựa trên mốc thời gian động (ví dụ: Hôm nay là ngày: 16/07/2026, từ đó suy ra "ngày mai" là 17/07, "lùi 1 ngày" là 18/07).

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VỚI AI

Dưới đây là chi tiết log cuộc trò chuyện thực tế giữa người dùng và AI trợ lý để giải quyết bài toán phức tạp này.

### 1. Câu lệnh Prompt gửi cho AI (User Prompt)

```text
Bạn là một trợ lý AI chuyên nghiệp phụ trách xử lý và bóc tách thông tin đặt phòng cho hệ thống R-Hotel.
Nhiệm vụ của bạn là phân tích email của khách hàng, giải quyết các thông tin mâu thuẫn (Edge Case) và xuất kết quả dưới định dạng JSON khớp hoàn toàn với cấu trúc Java Record được yêu cầu.

### THÔNG TIN NGÀY HÔM NAY:
- Hôm nay là ngày: 16/07/2026

### CẤU TRÚC ĐẦU RA YÊU CẦU (formatInstructions):
Bạn phải trả về một JSON object duy nhất, không đi kèm văn bản giải thích nào khác ngoài JSON. Cấu trúc JSON phải tương ứng với Java Record sau:
{
  "guestName": "String - Tên của khách hàng đặt phòng",
  "checkInDate": "String - Ngày check-in định dạng dd/MM/yyyy",
  "durationNights": "int - Số đêm lưu trú",
  "roomType": "String - Loại phòng khách đặt"
}

### NGUYÊN TẮC XỬ LÝ MÂU THUẪN VÀ TÍNH TOÁN THỜI GIAN:
1. Phân tích dòng thời gian của email từ trên xuống dưới (theo thứ tự viết của khách hàng).
2. Nếu khách hàng thay đổi ý định hoặc đưa ra các thông tin mâu thuẫn (ví dụ: đổi ngày, đổi loại phòng, đổi số đêm), hãy luôn ưu tiên quyết định cuối cùng của khách hàng (thông tin ở câu sau sẽ ghi đè và thay thế thông tin ở câu trước).
3. Tính toán ngày cụ thể (checkInDate) dựa trên mốc thời gian động "Hôm nay là ngày: 16/07/2026":
   - "Ngày mai" tương ứng với ngày 17/07/2026.
   - "Lùi lại 1 ngày" so với ngày mai nghĩa là check-in ngày: 17/07/2026 + 1 ngày = 18/07/2026.
4. Đảm bảo các trường dữ liệu khớp kiểu dữ liệu (durationNights là số nguyên, các trường khác là String).

### NỘI DUNG EMAIL KHÁCH HÀNG:
"""
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.
"""

Hãy phân tích và trả về kết quả JSON chính xác nhất.
```

---

### 2. Phản hồi chi tiết từ AI (AI Response)

```json
{
  "guestName": "Minh",
  "checkInDate": "18/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}
```

---

### 3. Phân tích và Giải thích quy trình xử lý của AI

- **Bước 1: Xác định Tên khách hàng và Loại phòng**:
  - Khách hàng tự giới thiệu "tôi tên là Minh" -> `guestName: "Minh"`.
  - Khách hàng chọn "phòng Suite" và không có thay đổi nào về loại phòng ở các câu sau -> `roomType: "Suite"`.

- **Bước 2: Xử lý mâu thuẫn Ngày Check-in**:
  - Ban đầu khách chọn "bắt đầu từ ngày mai" (Ngày mai = 17/07/2026).
  - Sau đó, khách thay đổi: "mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé".
  - Áp dụng nguyên tắc xử lý mâu thuẫn (quyết định sau ghi đè quyết định trước): Ngày check-in mới = Ngày mai + 1 ngày = 17/07/2026 + 1 ngày = 18/07/2026. Do đó, `checkInDate: "18/07/2026"`.

- **Bước 3: Xử lý mâu thuẫn Số đêm lưu trú (durationNights)**:
  - Ban đầu khách muốn đặt "cho 3 ngày".
  - Sau đó khách thay đổi: "rút ngắn chuyến đi xuống còn 2 ngày thôi".
  - Áp dụng nguyên tắc ghi đè: Số đêm lưu trú cuối cùng là 2. Do đó, `durationNights: 2`.

Kết quả JSON đầu ra hoàn toàn chính xác, đáp ứng đầy đủ yêu cầu khắt khe của hệ thống R-Hotel và khớp hoàn hảo với kiểu cấu trúc Java Record mong đợi.