# BÁO CÁO BÀI TẬP 2: ĐỌC HIỂU & DÒ LỖI — ENDPOINT STREAM "GIẢ SSE"

---

## PHẦN 1: TIÊU ĐỀ BÀI TẬP VÀ YÊU CẦU ĐỀ BÀI

### 1. Bối cảnh đề bài
Học viên triển khai một chatbot tra cứu quy trình thông quan cho công ty vận tải R-Logistics. Do câu trả lời của LLM thường khá dài và mất từ 15–20 giây để hoàn thành, học viên muốn sử dụng Stream API kết hợp Server-Sent Events (SSE) để trả chữ về dần cho client. Tuy nhiên, sau khi viết đoạn code REST Controller dưới đây, client phản hồi rằng chữ không xuất hiện dần dần mà họ vẫn phải chờ 20 giây để nhận toàn bộ câu trả lời cùng một lúc (blocking).

### 2. Đoạn mã nguồn bị lỗi ban đầu
```java
@GetMapping("/api/v1/ai/stream")
public Flux<String> getStreamResponse(@RequestParam String message) {
    return chatModel.stream(new Prompt(message))
            .map(response -> response.getResult().getOutput().getText());
}
```

### 3. Yêu cầu thực hiện
- Chỉ ra lỗi logic/cấu hình khiến endpoint này hoạt động như một REST API chặn đồng bộ (blocking) thông thường thay vì một SSE stream thực thụ.
- Giải thích chi tiết cơ chế truyền dữ liệu stream Server-Sent Events (SSE) của Spring WebFlux và lý do vì sao client bị chặn (blocking) ở mã nguồn trên.
- Tự tay viết lại và tối ưu hóa mã nguồn Java Controller hoàn chỉnh để truyền tải dữ liệu stream SSE đúng chuẩn.

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VỚI AI

### 1. Prompt của Người dùng gửi cho AI để giải quyết bài tập

```text
Chào AI, mình đang gặp một vấn đề nghiêm trọng với endpoint stream cho chatbot tra cứu quy trình thông quan tại công ty R-Logistics.

Dưới đây là đoạn code Spring Boot (Sử dụng Spring WebFlux và Spring AI) mà mình đã viết:

@GetMapping("/api/v1/ai/stream")
public Flux<String> getStreamResponse(@RequestParam String message) {
    return chatModel.stream(new Prompt(message))
            .map(response -> response.getResult().getOutput().getText());
}

Hiện tượng xảy ra: Khi gọi endpoint này, trình duyệt hoặc client không nhận được chữ xuất hiện từ từ (streaming). Thay vào đó, client vẫn phải chờ khoảng 20 giây (bị block hoàn toàn) và sau đó nhận một mảng JSON chứa đầy đủ toàn bộ câu trả lời cùng một lúc.

Hãy giúp mình thực hiện các nhiệm vụ sau:
1. Phân tích nguyên nhân cốt lõi khiến endpoint này bị chặn đồng bộ (blocking) và hoạt động như một REST API thông thường.
2. Giải thích chi tiết cơ chế hoạt động của Server-Sent Events (SSE) trong Spring WebFlux để mình hiểu rõ bản chất xử lý stream.
3. Viết lại mã nguồn Java Controller hoàn chỉnh, tối ưu hóa (đặc biệt là xử lý lỗi, kiểm tra null/empty an toàn cho từng chunk từ LLM) và cấu hình chuẩn SSE. Giải thích rõ từng thay đổi trong code mới.
```

---

### 2. Phản hồi chi tiết từ AI

Chào bạn, đây là phân tích chi tiết và giải pháp khắc phục triệt để lỗi "giả SSE" (blocking stream) cho hệ thống chatbot R-Logistics của bạn.

### I. PHÂN TÍCH NGUYÊN NHÂN LỖI CỐT LÕI (ROOT CAUSE)

Trong đoạn code hiện tại của bạn, có hai lỗi lớn khiến stream bị chặn đồng bộ:

#### 1. Thiếu cấu hình Header Response: `produces = MediaType.TEXT_EVENT_STREAM_VALUE`
- **Hành vi mặc định:** Khi bạn khai báo `@GetMapping("/api/v1/ai/stream")` mà không định nghĩa thuộc tính `produces`, Spring Boot mặc định hiểu định dạng trả về là JSON (`application/json`).
- **Tại sao lại bị Blocking?** Để trả về một mảng JSON hợp lệ, Spring WebFlux buộc phải đợi tất cả các phần tử của luồng `Flux<String>` phát ra hoàn toàn (complete). Sau đó, nó gom tất cả các chuỗi này lại, đóng gói chúng thành một mảng JSON chuẩn (ví dụ: `["Xin", " chào", ", tôi", " là"]`) rồi mới gửi một lượt về client. Điều này làm mất hoàn toàn tính năng "stream" và biến endpoint thành một REST API đồng bộ chặn (blocking) thông thường.

#### 2. Vấn đề an toàn dữ liệu (Null/Empty chunks)
- Trong quá trình phát trực tiếp (streaming) từ LLM (như OpenAI, Ollama, v.v.), có những chunk trung gian chỉ chứa metadata, hoặc trường `response.getResult()` hoặc `getOutput()` trả về giá trị `null` trước khi kết thúc stream.
- Đoạn code `.map(response -> response.getResult().getOutput().getText())` không kiểm tra an toàn (null-safe). Khi có một chunk rỗng hoặc lỗi kết nối, chương trình sẽ ném ra ngoại lệ `NullPointerException` làm đứt gãy toàn bộ stream giữa chừng.

---

### II. GIẢI TRÌNH KỸ THUẬT: CƠ CHẾ STREAM SSE CỦA SPRING WEBFLUX

Để hiểu tại sao cấu hình đúng lại sửa được lỗi, chúng ta cần so sánh hai cơ chế truyền tải dữ liệu:

#### 1. Cơ chế truyền thống (Blocking JSON Response)
```
Client              WebFlux (Controller)            LLM Engine
  |                       |                             |
  |--- GET /ai/stream --->|                             |
  |                       |--- stream() --------------->| (Bắt đầu sinh từ)
  |                       |                             |--- "Xin" ---> (WebFlux lưu buffer)
  |                       |                             |--- " chào" -> (WebFlux lưu buffer)
  |                       |                             |--- " bạn" --> (WebFlux lưu buffer)
  |                       |<-- [Stream Completed] ------| (Kết thúc sau 20s)
  |                       | (Đóng gói thành mảng JSON)
  |<-- ["Xin", "chào",...]|
```

#### 2. Cơ chế Server-Sent Events (SSE) đúng chuẩn
Khi ta thiết lập `produces = MediaType.TEXT_EVENT_STREAM_VALUE`:
- **Khởi tạo kết nối HTTP kéo dài:** Client gửi yêu cầu HTTP với header `Accept: text/event-stream`. Server phản hồi lập tức với header `Content-Type: text/event-stream` và giữ kết nối luôn mở (`Connection: keep-alive`).
- **Truyền tải từng phân mảnh (Chunk-by-chunk):** Mỗi khi LLM sinh ra một từ mới và đưa vào `Flux`, WebFlux sẽ đóng gói từ đó theo định dạng chuẩn SSE:
  ```text
  data: Xin\n\n
  data: chào\n\n
  ```
- **Nhận diện dữ liệu tức thời:** Trình duyệt phía Client (như đối tượng `EventSource` hoặc hàm `fetch` xử lý stream) khi thấy dòng kết thúc bằng ký tự xuống dòng kép `\n\n` sẽ lập tức bóc tách dữ liệu và hiển thị lên màn hình mà không cần đợi toàn bộ stream kết thúc.

---

### III. MÃ NGUỒN JAVA CONTROLLER HOÀN CHỈNH (ĐÃ TỐI ƯU HÓA)

Dưới đây là mã nguồn đã được cấu trúc lại hoàn chỉnh, xử lý lỗi an toàn và tối ưu hóa việc truyền dữ liệu SSE bằng cách bọc dữ liệu trong class `ServerSentEvent` của Spring:

```java
package com.rlogistics.ai.controller;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.http.MediaType;
import org.springframework.http.codec.ServerSentEvent;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

import java.time.Duration;
import java.util.Objects;

@RestController
public class ChatStreamController {

    private final ChatModel chatModel;

    // Constructor Injection (Khuyên dùng thay cho @Autowired)
    public ChatStreamController(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    /**
     * Endpoint Stream chuẩn Server-Sent Events (SSE) hỗ trợ hiển thị từ từ cho Chatbot R-Logistics
     * 
     * @param message Câu hỏi/Prompt của người dùng gửi lên
     * @return Flux phát ra các ServerSentEvent chứa nội dung text từng phần
     */
    @GetMapping(value = "/api/v1/ai/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> getStreamResponse(@RequestParam String message) {
        if (message == null || message.trim().isEmpty()) {
            return Flux.just(ServerSentEvent.<String>builder()
                    .event("error")
                    .data("Lỗi: Message đầu vào không được để trống.")
                    .build());
        }

        return chatModel.stream(new Prompt(message))
                // 1. Kiểm tra an toàn null-safe cho từng chunk nhận được từ LLM
                .filter(response -> response != null 
                        && response.getResult() != null 
                        && response.getResult().getOutput() != null)
                // 2. Map lấy nội dung text, loại bỏ các chuỗi rỗng
                .map(response -> response.getResult().getOutput().getText())
                .filter(text -> text != null && !text.isEmpty())
                // 3. Đóng gói dữ liệu thành chuẩn ServerSentEvent
                .map(text -> ServerSentEvent.<String>builder()
                        .data(text)
                        .build())
                // 4. Xử lý lỗi trong quá trình stream mà không làm sập ứng dụng
                .onErrorResume(throwable -> {
                    // Log lỗi thực tế ở đây (ví dụ: Log.error("Lỗi stream LLM", throwable))
                    return Mono.just(ServerSentEvent.<String>builder()
                            .event("error")
                            .data("Đã xảy ra lỗi trong quá trình xử lý luồng dữ liệu.")
                            .build());
                });
    }
}
```

### IV. GIẢI THÍCH CÁC CẢI TIẾN TRONG CODE MỚI

1. **`produces = MediaType.TEXT_EVENT_STREAM_VALUE`:** 
   Đây là yếu tố quyết định! Nó cấu hình HTTP Response Header thành `Content-Type: text/event-stream`. Spring WebFlux sẽ ngay lập tức chuyển sang chế độ đẩy dữ liệu bất đồng bộ không chặn (Non-blocking Streaming) thay vì gom cụm mảng JSON.
2. **Sử dụng `ServerSentEvent<String>`:**
   Thay vì chỉ trả về một `Flux<String>` thuần túy, việc bọc dữ liệu vào `ServerSentEvent` cho phép bạn gửi thêm các siêu dữ liệu quan trọng như tên sự kiện (`event("error")`), ID của sự kiện, hoặc thiết lập thời gian reconnect cho client.
3. **Cơ chế Lọc và Null-Safe (`filter`):**
   `.filter(response -> response != null ...)` đảm bảo rằng nếu LLM trả về các frame rỗng hoặc metadata không có nội dung chữ, hệ thống sẽ bỏ qua mà không gây ra lỗi `NullPointerException` làm chết luồng stream.
4. **Xử lý lỗi chủ động (`onErrorResume`):**
   Nếu có sự cố gián đoạn mạng hoặc API Key của LLM bị hết hạn giữa chừng khi đang stream, phương thức `onErrorResume` sẽ bắt lỗi, phát ra sự kiện lỗi chuẩn SSE (`event("error")`) để client nhận diện và đưa ra thông báo thân thiện tới người dùng R-Logistics thay vì bị treo kết nối vô thời hạn.

Hy vọng giải pháp chi tiết này giúp hệ thống chatbot thông quan R-Logistics hoạt động mượt mà và tối ưu hóa trải nghiệm khách hàng!