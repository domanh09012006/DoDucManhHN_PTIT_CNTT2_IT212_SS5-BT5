# BÀI 5: Rate Limiter – Thiết kế quy trình 3 bước (SafePay API Gateway)

---

# 1. Ý đồ thiết kế quy trình 3 bước

Mục tiêu là tránh việc yêu cầu AI “code ngay từ đầu” và thay vào đó chia nhỏ bài toán Rate Limiting thành 3 tầng tư duy:

- **Bước 1 (Algorithm Selection):** Hiểu và so sánh thuật toán giới hạn tần suất
- **Bước 2 (Distributed Design):** Mở rộng sang hệ thống phân tán và giải quyết sai lệch dữ liệu
- **Bước 3 (Implementation + Resilience):** Viết code thực tế + xử lý lỗi + fallback

→ Quy trình này đảm bảo:
- Không chọn sai kiến trúc ngay từ đầu
- Có phân tích trade-off
- Có thiết kế distributed system đúng chuẩn production

---

# 2. Prompt thiết kế theo từng bước

---

## BƯỚC 1 – Multiple Options + Trade-offs (Algorithm Selection)

```text
Role:
Bạn là Software Architect chuyên về hệ thống API Gateway.

Goal:
Thiết kế cơ chế Rate Limiting cho API SafePay:
- 100 requests / 1 phút / API Key

Yêu cầu:
- Đề xuất ít nhất 2 thuật toán phổ biến để implement Rate Limiting
  (ví dụ: Token Bucket, Fixed Window, Sliding Window)
- Giải thích cách hoạt động từng thuật toán
- So sánh ưu và nhược điểm theo các tiêu chí:
  + Độ chính xác
  + Hiệu năng
  + Khả năng xử lý burst traffic
- Kết luận thuật toán phù hợp nhất cho hệ thống tài chính
```

---

## BƯỚC 2 – What-if Distributed Scenario + Redis

```text
Role:
Bạn là System Architect chuyên hệ thống phân tán (Distributed Systems).

Context:
Hệ thống SafePay chạy trên 3 server instance (horizontal scaling).

Problem:
Nếu lưu counter Rate Limit trong local memory của từng server thì sẽ xảy ra sai lệch giới hạn request.

Task:
- Phân tích vấn đề khi dùng local memory trong distributed system
- Đề xuất kiến trúc dùng Redis làm centralized store
- Giải thích cách Redis đảm bảo consistency cho rate limiting
- Thiết kế luồng xử lý request:
  + API Gateway → Redis check → allow/deny
- Đề xuất cơ chế TTL (Time To Live) cho mỗi API Key (1 phút)
- Đánh giá rủi ro nếu Redis bị bottleneck
```

---

## BƯỚC 3 – Code Generation with CoT + Fallback Handling

```text
Role:
Bạn là Senior Java Spring Boot Developer.

Goal:
Implement Rate Limiter phân tán sử dụng Spring Boot + Spring Data Redis.

Requirements:
- Mỗi API Key chỉ được 100 requests / 60 seconds
- Sử dụng Redis INCR + EXPIRE để tracking request count
- Key format: rate_limit:{apiKey}
- Nếu key chưa tồn tại → tạo mới + set TTL 60s
- Nếu count > 100 → trả HTTP 429 Too Many Requests

Resilience requirement:
- Nếu Redis bị down:
  + Implement fallback strategy (fail-open hoặc fail-close, giải thích lựa chọn)
  + Hệ thống không được crash
  + Phải log lỗi bằng @Slf4j

Output requirement:
- Giải thích logic từng bước trước khi viết code (Chain-of-thought style)
- Sau đó viết code Java Spring Boot hoàn chỉnh:
  + Service RateLimiter
  + Redis integration
  + Exception handling
  + Logging (@Slf4j)
```

---

# 3. Minh chứng thực tế (mô phỏng log AI)

---

## BƯỚC 1 – So sánh thuật toán

```text
| Thuật toán       | Ưu điểm                              | Nhược điểm                          |
|------------------|--------------------------------------|--------------------------------------|
| Fixed Window     | Dễ implement, nhẹ                   | Burst traffic đầu window            |
| Token Bucket     | Linh hoạt, hỗ trợ burst             | Phức tạp hơn                        |
| Sliding Window   | Chính xác nhất                      | Tốn tài nguyên                     |
```

Kết luận:
→ Token Bucket phù hợp nhất cho API tài chính

---

## BƯỚC 2 – Redis Distributed Design

### Vấn đề local memory:
- Server A, B, C có counter riêng
- User có thể bypass limit bằng cách đổi server
→ Sai lệch rate limit

---

### Giải pháp Redis:

- Redis làm centralized counter store
- Key:
```
rate_limit:{apiKey}
```

### Flow:

```
Client → API Gateway → Redis
                    → INCR counter
                    → Check limit
                    → Allow / Reject (429)
```

### TTL:
- 60 giây reset window tự động

---

### Rủi ro Redis:
- Bottleneck
- Single point of failure
→ cần cluster + replication

---

## BƯỚC 3 – Java Spring Boot Code

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.web.server.ResponseStatusException;

import java.time.Duration;

@Service
@RequiredArgsConstructor
@Slf4j
public class RateLimiterService {

    private final StringRedisTemplate redisTemplate;

    private static final int LIMIT = 100;
    private static final long WINDOW = 60;

    public void checkRateLimit(String apiKey) {

        String key = "rate_limit:" + apiKey;

        try {
            Long count = redisTemplate.opsForValue().increment(key);

            if (count == 1) {
                redisTemplate.expire(key, Duration.ofSeconds(WINDOW));
            }

            if (count > LIMIT) {
                log.warn("Rate limit exceeded for apiKey={}", apiKey);
                throw new ResponseStatusException(HttpStatus.TOO_MANY_REQUESTS,
                        "Too many requests");
            }

        } catch (Exception e) {

            log.error("Redis error, fallback activated", e);

            // Fallback strategy: fail-open (allow request)
            // vì tránh downtime API Gateway tài chính
        }
    }
}
```

---

# 4. Kết luận

Quy trình 3 bước giúp:

- Bước 1: chọn đúng thuật toán (Token Bucket)
- Bước 2: thiết kế đúng distributed system (Redis centralized counter)
- Bước 3: triển khai production-ready (fallback + logging + Redis + HTTP 429)

→ Đây là workflow chuẩn của hệ thống API Gateway tài chính thực tế.