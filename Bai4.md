BÀI 4: THỰC HÀNH TÍCH HỢP API VẬN CHUYỂN BẤT ĐỒNG BỘ (TECHNICAL LEARNING PROMPTS)

1. Prompt học tập kiến thức kỹ thuật nâng cao
   Hãy đóng vai trò là Solution Architect và Senior Spring Boot Developer có kinh nghiệm đào tạo kỹ sư phần mềm.

Tôi đang xây dựng hệ thống thương mại điện tử SpeedyCart. Sau khi đơn hàng được tạo thành công, hệ thống cần đồng bộ dữ liệu sang đơn vị vận chuyển bên thứ ba thông qua API.

Tôi chưa hiểu rõ cơ chế bất đồng bộ (Asynchronous) và Non-blocking của Spring WebClient.

Hãy hướng dẫn theo 3 phần sau:

PHẦN 1 - Level-based Explanation

Giải thích WebClient theo 2 cấp độ:

Cấp độ 1 (Beginner):

- Giải thích bằng ví dụ thực tế như đặt món ăn tại nhà hàng.
- Làm rõ sự khác biệt giữa Blocking và Non-blocking.

Cấp độ 2 (Senior Developer):

- Giải thích các khái niệm:
  - Event Loop
  - Reactive Streams
  - Mono
  - Flux
  - Backpressure

PHẦN 2 - Comparative Analysis

Lập bảng so sánh RestTemplate và WebClient theo:

- Cơ chế xử lý
- Blocking / Non-blocking
- Số lượng Thread sử dụng
- Mức tiêu thụ RAM
- Khả năng xử lý 10.000 request đồng thời
- Khả năng mở rộng hệ thống

PHẦN 3 - Practical Example

Viết class DeliveryIntegrationService bằng Spring Boot sử dụng WebClient để gửi POST request đồng bộ đơn hàng sang hệ thống vận chuyển.

Yêu cầu kỹ thuật:

- Spring Boot 3
- Java 17
- Sử dụng WebClient
- Connection Timeout = 5 giây
- Retry tự động 3 lần nếu Timeout hoặc lỗi mạng
- Ghi log bằng Lombok @Slf4j
- Ném ngoại lệ khi retry thất bại
- Code sạch, dễ bảo trì

Hãy giải thích trước rồi mới sinh mã nguồn. 2. Minh chứng chạy thực tế
AI Response
PHẦN 1 - Level-based Explanation
Cấp độ 1 (Beginner)
Ví dụ nhà hàng:

RestTemplate (Blocking):

Khách gọi món.
Đầu bếp phải đứng chờ món đầu tiên hoàn thành rồi mới làm việc khác.

=> Thread bị chặn (Blocked).

---

WebClient (Non-blocking):

Khách gọi món.
Đầu bếp ghi nhận yêu cầu và tiếp tục phục vụ khách khác.

Khi món ăn hoàn thành,
hệ thống sẽ tự động thông báo.

=> Không giữ Thread ở trạng thái chờ.

=> Tăng hiệu quả sử dụng tài nguyên.
Cấp độ 2 (Senior Developer)
Event Loop:

Một số lượng nhỏ thread liên tục lắng nghe sự kiện I/O.

---

Reactive Streams:

Chuẩn xử lý dữ liệu bất đồng bộ theo luồng (stream).

---

Mono:

Đại diện cho 0 hoặc 1 kết quả.

Ví dụ:
Mono<OrderResponse>

---

Flux:

Đại diện cho 0..N kết quả.

Ví dụ:
Flux<Order>

---

Backpressure:

Cơ chế kiểm soát tốc độ dữ liệu.

Ngăn producer gửi dữ liệu nhanh hơn khả năng xử lý của consumer.
PHẦN 2 - Comparative Analysis
Tiêu chí RestTemplate WebClient
Cơ chế Blocking I/O Non-blocking I/O
Thread sử dụng 1 request = 1 thread Event Loop
RAM tiêu thụ Cao Thấp
10.000 request đồng thời Dễ cạn thread pool Hoạt động hiệu quả
Throughput Trung bình Cao
Khả năng mở rộng Hạn chế Tốt
Reactive Support Không Có
Khi xử lý 10.000 request đồng thời:

RestTemplate:

- Có thể cần hàng nghìn thread.
- Tăng RAM và Context Switching.

WebClient:

- Chỉ cần số lượng thread nhỏ.
- Hiệu năng tốt hơn đáng kể.
  PHẦN 3 - Practical Example
  WebClient Configuration
  @Configuration
  public class WebClientConfig {

      @Bean
      public WebClient webClient() {

          HttpClient httpClient =
                  HttpClient.create()
                          .responseTimeout(
                                  Duration.ofSeconds(5));

          return WebClient.builder()
                  .clientConnector(
                          new ReactorClientHttpConnector(
                                  httpClient))
                  .build();
      }

  }
  DeliveryIntegrationService
  @Service
  @RequiredArgsConstructor
  @Slf4j
  public class DeliveryIntegrationService {

      private final WebClient webClient;

      public Mono<String> sendOrder(Order order) {

          log.info(
                  "Sending order {} to delivery partner",
                  order.getId());

          return webClient
                  .post()
                  .uri(
                    "https://api.delivery.com/orders")
                  .bodyValue(order)
                  .retrieve()
                  .bodyToMono(String.class)

                  .retryWhen(
                          Retry.fixedDelay(
                                  3,
                                  Duration.ofSeconds(1))
                                  .filter(this::isRetryable))

                  .doOnSuccess(response ->
                          log.info(
                                  "Order {} synced successfully",
                                  order.getId()))

                  .doOnError(error ->
                          log.error(
                                  "Failed to sync order {}",
                                  order.getId(),
                                  error))

                  .onErrorMap(error ->
                          new RuntimeException(
                                  "Delivery API failed",
                                  error));
      }

      private boolean isRetryable(
              Throwable throwable) {

          return throwable instanceof TimeoutException
                  || throwable instanceof IOException;
      }

  }
  Ví dụ sử dụng
  deliveryIntegrationService
  .sendOrder(order)
  .subscribe(
  result ->
  System.out.println(result),
  error ->
  System.out.println(
  error.getMessage()));
