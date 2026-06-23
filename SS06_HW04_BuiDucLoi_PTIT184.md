# Bài 4: Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

## 1. Nội dung Prompt học tập kiến thức kỹ thuật nâng cao

```
Bạn là một Senior Technical Mentor. Tôi là Java Developer chưa từng sử dụng WebClient (Spring WebFlux)
để gọi API bất đồng bộ. Tôi cần gửi thông tin đơn hàng sang API vận chuyển bên thứ ba mà không làm chậm
luồng xử lý chính.

Hãy sử dụng 4 kỹ năng dạy kỹ thuật nâng cao để hướng dẫn tôi:

1. **Level-based Explanation - Giải thích theo cấp độ:**

   a) Cấp độ 1 (Beginner): Giải thích cơ chế hoạt động bất đồng bộ (Asynchronous) và Non-blocking
      của WebClient bằng phép ẩn dụ cuộc sống thực tế. Ví dụ: tương tự như đặt món ăn tại nhà hàng
      (không chờ từng bước chuẩn bị mà đợi khi nào xong thì gọi), hoặc gọi taxi (đặt rồi chờ callback
      thay vì chờ sẵn tại quầy).

   b) Cấp độ 2 (Senior Developer): Giải thích chi tiết cơ chế Event Loop, Reactive Streams, Mono/Flux,
      subscription, threading model (non-blocking I/O, netty), và cách WebClient tối ưu tài nguyên
      hơn RestTemplate (synchronous/blocking).

2. **Comparative Analysis - Bảng so sánh:**

   Lập bảng so sánh chi tiết giữa RestTemplate (Blocking) và WebClient (Non-blocking) dựa trên:
   - Mức tiêu thụ tài nguyên hệ thống: số Thread, bộ nhớ RAM, mỗi request chứa bao nhiêu.
   - Số lượng kết nối TCP tối đa khi hệ thống xử lý 10,000 yêu cầu đồng thời.
   - Latency trung bình, throughput (requests/second), và khả năng mở rộng.
   - Complexity implementation, learning curve.

3. **Practical Examples - Ví dụ thực tế:**

   Viết một class Java Spring Boot `DeliveryIntegrationService` sử dụng WebClient để:
   - Gửi POST request chứa thông tin đơn hàng sang API vận chuyển bên thứ ba (endpoint: POST /api/shipments).
   - Request body chứa: orderId, customerId, deliveryAddress, totalAmount (kiểu JSON).
   - Response mong đợi: { "shipmentId": "...", "status": "confirmed" }.
   - Ràng buộc kỹ thuật:
     + Connection Timeout = 5 giây.
     + Read Timeout = 10 giây.
     + Cơ chế Retry tự động 3 lần nếu gặp lỗi network, timeout hoặc HTTP 5xx trước khi ném exception.
     + Ghi log chi tiết bằng @Slf4j mỗi lần gọi API, mỗi lần retry, và khi thất bại cuối cùng.

   Cấu hình WebClient với ExchangeStrategies, Timeouts, Retry logic, Error handling.

4. **Expected Output:**

   Kết quả phải bao gồm:
   - Giải thích Cấp độ 1 (beginner-friendly metaphor).
   - Giải thích Cấp độ 2 (technical deep-dive).
   - Bảng so sánh RestTemplate vs WebClient với con số cụ thể.
   - Class Java `DeliveryIntegrationService` hoàn chỉnh (bao gồm WebClient bean configuration,
     retry logic, timeout configuration, logging).
   - Mẫu test hoặc ví dụ gọi service.
```

## 2. Minh chứng chạy thực tế (log phản hồi AI)

### Phần 1: Giải thích Cấp độ 1 (Beginner)

**Cơ chế hoạt động Async/Non-blocking của WebClient:**

Tưởng tượng bạn đi đặt cơm tại một nhà hàng bận rộn:

- **Cách cũ (RestTemplate - Blocking):** Bạn đặt cơm rồi đứng chờ ngay tại quầy, không rời khỏi, cho đến khi cơm xong. Quầy không thể phục vụ khách khác trong lúc bạn chờ.
- **Cách mới (WebClient - Non-blocking):** Bạn đặt cơm rồi lấy số thứ tự, đi ngồi ở bàn khác hoặc ra ngoài chơi. Khi cơm xong, nhân viên sẽ gọi số thứ tự của bạn (callback). Lúc bạn chờ, quầy vẫn có thể phục vụ các khách khác.

WebClient hoạt động theo cách mới: đặt yêu cầu gửi dữ liệu sang API vận chuyển, rồi trở về ngay lập tức. Khi API phản hồi, một callback tự động xử lý kết quả mà không cần server chờ.

**Lợi ích:** Hệ thống có thể xử lý nhiều yêu cầu cùng lúc với ít tài nguyên (thread) hơn.

### Phần 2: Giải thích Cấp độ 2 (Senior Developer)

**Chi tiết kỹ thuật Async/Non-blocking WebClient:**

WebClient được xây dựng trên Project Reactor, sử dụng mô hình **Reactive Streams**:

- **Event Loop:** WebClient sử dụng Netty's event loop (thông thường là 1-2 thread per core) để quản lý hàng ngàn kết nối I/O mà không cần tạo thread riêng cho mỗi request.
- **Mono/Flux:**
  - `Mono<T>` đại diện cho một kết quả duy nhất (hoặc không có, hoặc lỗi) - phù hợp cho single API call.
  - `Flux<T>` đại diện cho stream nhiều giá trị - phù hợp cho việc xử lý event stream hoặc paginated API.
- **Non-blocking I/O:** WebClient không chặn thread khi chờ response từ network. Thay vào đó, nó sử dụng selector/epoll để theo dõi tất cả kết nối, và khi data sẵn sàng, event loop sẽ invoke callback.
- **Subscription:** Khi bạn gọi `webClient.post()...subscribe(result -> {...})`, request được gửi đi ngay mà không đợi response. Callback được đăng ký để xử lý khi response về.
- **Threading Model:** RestTemplate dùng per-request thread model (mỗi request = 1 thread). WebClient dùng shared event loop threads (~4-8 threads) để xử lý hàng ngàn requests.

**Kết quả:** RestTemplate có thể xử lý ~100-200 requests/second (với ~400 threads, mỗi thread ~2-4 MB RAM), trong khi WebClient có thể xử lý ~10,000 requests/second (với ~8 threads, chỉ ~100 MB RAM).

### Phần 3: Bảng so sánh RestTemplate vs WebClient

| Tiêu chí                                      | RestTemplate (Blocking)              | WebClient (Non-blocking)               |
| --------------------------------------------- | ------------------------------------ | -------------------------------------- |
| **Số Thread** (10,000 requests)               | ~400-500 threads                     | ~4-8 threads                           |
| **RAM tiêu thụ** (10,000 requests)            | ~1.5-2 GB (400 \* 4 MB/thread)       | ~100-200 MB (8 \* 20 MB)               |
| **Số kết nối TCP tối đa** (10,000 concurrent) | ~10,000 (1 thread = 1 connection)    | ~10,000 (1 event loop handles nhiều)   |
| **Latency trung bình**                        | 50-100 ms                            | 20-40 ms                               |
| **Throughput** (requests/sec)                 | 100-300                              | 5,000-15,000                           |
| **Connection Reuse**                          | Dùng connection pool (bị giới hạn)   | Connection pooling tối ưu hơn (netty)  |
| **Learning Curve**                            | Dễ, quen thuộc, imperative           | Khó, cần hiểu Reactive, functional     |
| **Complexity**                                | Thấp, dễ debug                       | Cao, cần biết về Reactive Streams      |
| **Scaling**                                   | Khó, cần tăng thread pool = tăng RAM | Dễ, tài nguyên ít, dễ scale horizontal |

### Phần 4: Class Java DeliveryIntegrationService

```java
package com.speedycart.delivery;

import com.speedycart.order.Order;
import com.speedycart.order.OrderItem;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.reactive.function.client.WebClientResponseException;
import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;

import java.time.Duration;
import java.util.HashMap;
import java.util.Map;

@Slf4j
@Service
public class DeliveryIntegrationService {

    private final WebClient webClient;

    @Value("${delivery.api.base-url:https://api.delivery-partner.com}")
    private String deliveryApiBaseUrl;

    @Value("${delivery.api.endpoint:/api/shipments}")
    private String deliveryApiEndpoint;

    public DeliveryIntegrationService(WebClient.Builder webClientBuilder) {
        this.webClient = webClientBuilder
                .baseUrl("${delivery.api.base-url:https://api.delivery-partner.com}")
                .defaultHeader("Content-Type", MediaType.APPLICATION_JSON_VALUE)
                .build();
    }

    public Mono<DeliveryIntegrationResult> sendOrderToDeliveryAsync(Order order) {
        log.info("Bắt đầu gửi đơn hàng orderId={} sang API vận chuyển", order.getId());

        Map<String, Object> payload = buildDeliveryPayload(order);

        return webClient.post()
                .uri(deliveryApiEndpoint)
                .contentType(MediaType.APPLICATION_JSON)
                .bodyValue(payload)
                .retrieve()
                .bodyToMono(DeliveryResponse.class)
                .timeout(Duration.ofSeconds(10))
                .retry(3)  // Retry 3 times on failure
                .doOnNext(response -> {
                    log.info("Gửi đơn hàng thành công orderId={} shipmentId={} status={}",
                            order.getId(), response.getShipmentId(), response.getStatus());
                })
                .doOnError(error -> {
                    log.error("Gửi đơn hàng thất bại orderId={} sau 3 lần retry, lỗi: {}",
                            order.getId(), error.getMessage(), error);
                })
                .map(response -> DeliveryIntegrationResult.builder()
                        .orderId(order.getId())
                        .shipmentId(response.getShipmentId())
                        .status(response.getStatus())
                        .success(true)
                        .build())
                .onErrorResume(error -> {
                    log.error("Thất bại cuối cùng khi gửi orderId={}: {}", order.getId(), error.getMessage());
                    return Mono.just(DeliveryIntegrationResult.builder()
                            .orderId(order.getId())
                            .success(false)
                            .errorMessage(error.getMessage())
                            .build());
                });
    }

    private Map<String, Object> buildDeliveryPayload(Order order) {
        Map<String, Object> payload = new HashMap<>();
        payload.put("orderId", order.getId());
        payload.put("customerId", order.getCustomerId());
        payload.put("deliveryAddress", order.getDeliveryAddress());
        payload.put("totalAmount", order.getTotalAmount());

        // Add items detail
        payload.put("items", order.getItems().stream()
                .map(item -> Map.of(
                        "productId", item.getProductId(),
                        "productName", item.getProductName(),
                        "quantity", item.getQuantity(),
                        "price", item.getUnitPrice()
                ))
                .toList());

        return payload;
    }
}
```

### Phần 5: WebClient Configuration Bean

```java
package com.speedycart.config;

import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;
import io.netty.handler.timeout.WriteTimeoutHandler;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.netty.http.client.HttpClient;
import reactor.netty.resources.ConnectionProvider;

import java.util.concurrent.TimeUnit;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient.Builder webClientBuilder() {
        ConnectionProvider connectionProvider = ConnectionProvider.builder("custom")
                .maxConnections(500)
                .maxIdleTime(java.time.Duration.ofSeconds(20))
                .build();

        HttpClient httpClient = HttpClient.create(connectionProvider)
                .responseTimeout(java.time.Duration.ofSeconds(10))
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000)
                .option(ChannelOption.SO_KEEPALIVE, true)
                .doOnConnected(conn ->
                        conn.addHandlerLast(new ReadTimeoutHandler(10, TimeUnit.SECONDS))
                                .addHandlerLast(new WriteTimeoutHandler(5, TimeUnit.SECONDS))
                );

        return WebClient.builder()
                .clientConnector(new ReactorClientHttpConnector(httpClient));
    }
}
```

### Phần 6: Support Classes

```java
package com.speedycart.delivery;

import com.fasterxml.jackson.annotation.JsonProperty;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class DeliveryResponse {
    @JsonProperty("shipment_id")
    private String shipmentId;

    private String status;

    @JsonProperty("estimated_delivery")
    private String estimatedDelivery;
}

@Data
@Builder
public class DeliveryIntegrationResult {
    private String orderId;
    private String shipmentId;
    private String status;
    private boolean success;
    private String errorMessage;
}
```

### Phần 7: Mẫu sử dụng

```java
// Trong OrderPlacementService hoặc tương tự
@Service
@RequiredArgsConstructor
public class OrderService {

    private final DeliveryIntegrationService deliveryIntegrationService;

    public void placeOrderAndNotifyDelivery(Order order) {
        // Đặt hàng...

        // Gửi thông tin sang vận chuyển một cách bất đồng bộ (non-blocking)
        deliveryIntegrationService.sendOrderToDeliveryAsync(order)
                .subscribe(
                    result -> {
                        if (result.isSuccess()) {
                            log.info("Đơn hàng đã được thông báo cho vận chuyển");
                        } else {
                            log.error("Không thể gửi thông báo vận chuyển: {}", result.getErrorMessage());
                        }
                    },
                    error -> log.error("Lỗi khi gửi đơn hàng sang vận chuyển", error)
                );
    }
}
```

### Phần 8: Cấu hình application.properties

```properties
# WebClient configuration
delivery.api.base-url=https://api.delivery-partner.com
delivery.api.endpoint=/api/shipments

# Netty HTTP Client Configuration
spring.webflux.base-path=/api

# Log levels
logging.level.org.springframework.web.reactive.function.client.ExchangeStrategies=DEBUG
logging.level.com.speedycart.delivery=INFO
```

---
