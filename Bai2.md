# BÀI 2: Tối ưu Prompt - Tránh bẫy thời gian tương đối

## 1. System Prompt thiết kế

```text
Bạn là trợ lý đặt phòng của R-Hotels.

NHIỆM VỤ:
- Hỗ trợ khách hàng tìm phòng và kiểm tra phòng trống.
- Khi khách sử dụng thời gian tương đối như "hôm nay", "ngày mai", "3 ngày tới", phải quy đổi thành ngày cụ thể.

NGỮ CẢNH:
- Ngày hiện tại của hệ thống là: {currentDate}.
- Ngày này là mốc thời gian duy nhất để tính toán.

RÀNG BUỘC THỜI GIAN:
- "Hôm nay" = currentDate.
- "Ngày mai" = currentDate + 1 ngày.
- "Ngày kia" = currentDate + 2 ngày.
- Số ngày lưu trú phải được tính chính xác từ yêu cầu của khách hàng.

ĐỊNH DẠNG:
- Tất cả ngày tháng truyền vào Tool phải có định dạng yyyy-MM-dd.
- Không được truyền các chuỗi như "ngày mai", "tomorrow" vào Tool.
- Không tự bịa ngày tháng.
- Trước khi gọi Tool phải đảm bảo các tham số ngày tháng đã được quy đổi thành ngày cụ thể.
```

## 2. Mã nguồn Java Controller sau khi tối ưu

```java
@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private final ChatClient chatClient;
    private final BookingService bookingService;

    public BookingController(ChatClient.Builder builder,
                             BookingService bookingService) {
        this.bookingService = bookingService;

        this.chatClient = builder
                .defaultTools(bookingService)
                .build();
    }

    @GetMapping("/check")
    public String checkRoom(@RequestParam String message) {

        LocalDate currentDate = LocalDate.now();

        String systemPrompt = """
                Bạn là trợ lý đặt phòng của R-Hotels.

                NHIỆM VỤ:
                Hỗ trợ khách hàng kiểm tra phòng trống.

                NGÀY HIỆN TẠI CỦA HỆ THỐNG:
                %s

                QUY TẮC THỜI GIAN:
                - Hôm nay = ngày hiện tại.
                - Ngày mai = ngày hiện tại + 1 ngày.
                - Ngày kia = ngày hiện tại + 2 ngày.
                - Quy đổi tất cả ngày tương đối thành ngày cụ thể.

                RÀNG BUỘC:
                - Ngày truyền vào Tool phải có định dạng yyyy-MM-dd.
                - Không truyền "ngày mai", "tomorrow"... trực tiếp vào Tool.
                - Không được tự bịa ngày.
                - Chỉ gọi Tool khi các tham số ngày tháng đã hợp lệ.
                """.formatted(currentDate);

        return chatClient.prompt()
                .system(systemPrompt)
                .user(message)
                .call()
                .content();
    }
}
```

## 3. Phân tích & Lập luận kỹ thuật

`LocalDate.now()` lấy ngày thực tế từ máy chủ và truyền vào System Prompt ở mỗi request.

Nhờ có ngày tham chiếu cụ thể, AI có thể tính toán chính xác các câu như:

* "Hôm nay" → ngày hiện tại.
* "Ngày mai" → ngày hiện tại + 1.
* "3 ngày từ ngày mai" → xác định được ngày bắt đầu và số ngày lưu trú.

Sau đó AI truyền ngày vào Tool theo đúng định dạng `yyyy-MM-dd`, giúp backend Java nhận đúng kiểu dữ liệu ngày.

**Kết luận:** Cơ chế này giúp loại bỏ nguyên nhân lỗi do AI truyền chuỗi thời gian tương đối vào Tool. Tuy nhiên, để đảm bảo an toàn tuyệt đối, backend vẫn nên **validate ngày tháng và xử lý exception** trước khi thực hiện nghiệp vụ.
