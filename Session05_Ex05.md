ROLE

Bạn là Principal Software Architect có 15 năm kinh nghiệm xây dựng API Gateway cho hệ thống tài chính và ngân hàng.

CONTEXT

Tôi đang xây dựng API Gateway cho ứng dụng tài chính SafePay.

Yêu cầu nghiệp vụ:

Mỗi API Key chỉ được gửi tối đa 100 requests/phút.
Nếu vượt quá giới hạn phải trả về HTTP 429 (Too Many Requests).
Hệ thống hiện tại chạy trên 1 server Java Spring Boot.
TASK

Hãy đề xuất ít nhất 2 thuật toán Rate Limiting phổ biến sau:

Fixed Window Counter
Token Bucket

Ngoài ra có thể đề cập thêm Sliding Window hoặc Leaky Bucket nếu phù hợp.

OUTPUT REQUIREMENTS
Giải thích nguyên lý hoạt động từng thuật toán.
Minh họa bằng sơ đồ ASCII.
So sánh:
Độ chính xác
Hiệu năng
Độ phức tạp triển khai
Khả năng mở rộng
Phân tích ưu điểm và nhược điểm.
Đề xuất thuật toán phù hợp nhất cho SafePay và giải thích lý do.
Trả lời dưới góc nhìn Java Spring Boot Production System.

Hãy trình bày theo bảng so sánh rõ ràng.

Thiết kế Rate Limiting cho API Gateway SafePay
Bối cảnh

Yêu cầu nghiệp vụ:

Mỗi API Key tối đa 100 requests/phút
Vượt giới hạn → trả về HTTP 429 Too Many Requests
Hệ thống hiện tại chạy trên 1 instance Spring Boot
Môi trường: Production Financial System
1. Fixed Window Counter
Nguyên lý hoạt động

Chia thời gian thành các cửa sổ cố định (Fixed Window).

Ví dụ:

10:00:00 → 10:00:59
10:01:00 → 10:01:59

Mỗi API Key có một bộ đếm (Counter).

Khi request đến:

Kiểm tra counter hiện tại
Nếu < 100 → cho phép
Nếu ≥ 100 → trả về 429
Sang phút mới → reset counter
Minh họa
Window 10:00

+-------------------------+
| Requests Count = 100    |
+-------------------------+

Request #101
      |
      v
HTTP 429

--------------------------------

Window 10:01

Counter Reset

+-------------------------+
| Requests Count = 0      |
+-------------------------+
Pseudo Flow
Request
   |
   v
Get Counter(API_KEY)
   |
   +-- Counter < 100 ?
          |
      YES | NO
          |
          v
   Increment     HTTP 429
          |
          v
      Allow
Ưu điểm
Rất đơn giản

Dễ triển khai.

Hiệu năng cao
O(1)
Chỉ cần một biến đếm
Ít bộ nhớ
Map<ApiKey, Counter>
Nhược điểm
Boundary Problem

Ví dụ:

10:00:59  -> 100 requests
10:01:00  -> 100 requests

Trong 2 giây:

200 requests

Mặc dù quy định là:

100 requests/minute

=> Không chính xác tuyệt đối.

2. Token Bucket

Đây là thuật toán được dùng rất phổ biến trong API Gateway thực tế.

Nguyên lý

Mỗi API Key có một "bucket" chứa token.

Ví dụ:

Capacity = 100 tokens
Refill Rate = 100 token/phút

Mỗi request tiêu thụ:

1 token

Nếu bucket còn token:

Allow

Nếu bucket hết token:

HTTP 429
Minh họa
Khởi tạo
Bucket

[100 Tokens]
Request tới
Request #1

Bucket

[99 Tokens]
Sau 60 giây
Refill

[100 Tokens]
ASCII Diagram
            Refill
       +---------------+
       | 100 token/min |
       +---------------+
               |
               v

        +-------------+
        | TokenBucket |
        | Capacity100 |
        +-------------+
               |
      +--------+--------+
      |                 |
Token Available?     No Token
      |                 |
      v                 v
 Allow Request      HTTP 429
Ví dụ

Người dùng gửi:

80 requests

→ Cho phép

Bucket còn:

20 token

Sau đó nghỉ 30 giây.

Refill:

50 token

Bucket:

70 token

=> Hoạt động mềm mại hơn Fixed Window.

Ưu điểm
Chống Burst tốt

Cho phép burst ngắn hạn nhưng vẫn giới hạn tổng lưu lượng.

Công bằng hơn

Không gặp vấn đề reset cửa sổ.

Chính xác hơn

Rate limit gần với thực tế.

Được dùng rộng rãi

Nginx

Nginx

Envoy

Envoy

Kong

Kong

Amazon API Gateway

Amazon API Gateway

Nhược điểm
Triển khai phức tạp hơn

Phải tính:

lastRefillTime
currentTokens
capacity
refillRate
Khó debug hơn

So với việc chỉ nhìn một counter.

3. Sliding Window (Bonus)
Nguyên lý

Lưu timestamp của từng request.

Khi request mới tới:

Loại bỏ timestamp > 60 giây
Đếm số request còn lại
Minh họa
Current Time = 10:01:00

Stored Requests

09:59:58
10:00:10
10:00:30
10:00:50

Remove:
09:59:58

Remain:
10:00:10
10:00:30
10:00:50
Ưu điểm

Rất chính xác.

Nhược điểm

Tốn RAM hơn.

Tốn CPU hơn.

Không tối ưu khi traffic rất lớn.

4. Leaky Bucket (Bonus)
Nguyên lý

Request được đưa vào hàng đợi.

Hệ thống xử lý với tốc độ cố định.

ASCII
Incoming Requests
        |
        v

   +----------+
   |  Bucket  |
   +----------+
        |
        v

  Constant Rate
   10 req/sec
        |
        v

    Backend
Ưu điểm

Làm phẳng traffic cực tốt.

Nhược điểm

Tăng độ trễ.

Không phù hợp với các API yêu cầu phản hồi tức thời.

So sánh tổng quan
Tiêu chí	Fixed Window	Token Bucket	Sliding Window	Leaky Bucket
Độ chính xác	Trung bình	Cao	Rất cao	Cao
Hiệu năng	Rất cao	Cao	Trung bình	Cao
RAM	Thấp	Thấp	Cao	Trung bình
CPU	Thấp	Thấp	Cao	Trung bình
Triển khai	Dễ	Trung bình	Khó	Trung bình
Chống Burst	Kém	Rất tốt	Tốt	Rất tốt
Scale nhiều node	Dễ	Dễ	Khó hơn	Trung bình
Production Gateway	Có thể	Rất phù hợp	Có thể	Tùy trường hợp
Góc nhìn Spring Boot Production
Fixed Window

Có thể triển khai nhanh:

ConcurrentHashMap<String, AtomicInteger>

Phù hợp:

MVP
Prototype
Internal Tool

Không lý tưởng cho hệ thống tài chính.

Token Bucket

Có thể triển khai bằng:

Bucket4j

hoặc

Resilience4j

Ví dụ cấu hình:

Bandwidth limit = Bandwidth.classic(
        100,
        Refill.greedy(100, Duration.ofMinutes(1))
);

Ưu điểm:

Production-ready
Hiệu năng cao
Chính xác
Dễ mở rộng sang Redis sau này
Khuyến nghị cho SafePay
Lựa chọn đề xuất: Token Bucket
Lý do
1. Chính xác hơn Fixed Window

Không gặp hiện tượng:

100 request cuối phút
+
100 request đầu phút
=
200 request trong vài giây
2. Trải nghiệm người dùng tốt hơn

Cho phép burst hợp lý:

100 requests/min

nhưng không khóa cứng theo từng phút.

3. Dễ mở rộng

Hiện tại:

Spring Boot
1 Server

Có thể dùng:

Bucket4j + InMemory

Sau này scale:

Spring Boot Cluster
+
Redis
+
Bucket4j Redis Extension

mà gần như không thay đổi nghiệp vụ.

4. Phù hợp hệ thống tài chính

Các API:

Transfer Money
Check Balance
Payment
Transaction History

cần:

Fairness
Predictability
Anti-Abuse
High Throughput

Token Bucket đáp ứng tốt nhất các tiêu chí này.

Kiến trúc đề xuất cho SafePay
Client
   |
   v
API Gateway
   |
   v
Rate Limiter (Token Bucket)
   |
   +--> Token Available ?
          |
      YES | NO
          |
          v
 Forward    HTTP 429
 Request
          |
          v
   Spring Services

Kết luận: Đối với SafePay chạy trên một server Spring Boot hiện tại và có khả năng mở rộng trong tương lai, Token Bucket (Bucket4j) là lựa chọn phù hợp nhất vì cân bằng tốt giữa độ chính xác, hiệu năng, khả năng chống burst traffic và khả năng scale production.

ROLE

Bạn là Distributed Systems Architect.

CONTEXT

Ở bước trước chúng ta đã chọn thuật toán Rate Limiting phù hợp.

Hiện tại hệ thống SafePay được mở rộng thành cụm gồm 3 Application Servers chạy sau Load Balancer.

Ví dụ:

| | |
App1 App2 App3

Mỗi server đang lưu bộ đếm Rate Limit trong RAM cục bộ.

WHAT-IF SCENARIO

Giả sử cùng một API Key gửi:

40 requests đến App1
40 requests đến App2
40 requests đến App3

Giới hạn thực tế phải là 100 requests/phút.

TASK
Phân tích tại sao giải pháp Local Memory bị sai.
Mô tả các lỗi có thể xảy ra:
Inconsistent Counter
Race Condition
Node Restart
Đề xuất Redis làm kho lưu trữ tập trung.
Thiết kế kiến trúc Rate Limiting sử dụng:
Spring Boot
Redis
API Gateway
Mô tả luồng xử lý request từng bước.
Giải thích cách Redis bảo đảm tính nhất quán.
Trình bày sơ đồ kiến trúc ASCII.
Đề xuất cấu trúc Redis Key phù hợp.

Ví dụ:

ratelimit:{apiKey}

Giải thích nên dùng:
INCR
EXPIRE
Lua Script

trong trường hợp nào.

Trả lời ở mức Production Design Review.

Production Design Review: Distributed Rate Limiting với Spring Boot + Redis
1. Tại sao Local Memory bị sai khi chạy nhiều Application Servers?
Kiến trúc hiện tại
                +----------------+
                | Load Balancer  |
                +--------+-------+
                         |
         +---------------+---------------+
         |               |               |
         v               v               v
      +------+       +------+       +------+
      |App1  |       |App2  |       |App3  |
      +------+       +------+       +------+
         |              |              |
     Counter=40     Counter=40     Counter=40

Giả sử:

Limit = 100 requests/minute

API Key:

API_KEY_123

Gửi:

40 requests -> App1
40 requests -> App2
40 requests -> App3

Mỗi node chỉ nhìn thấy traffic của riêng nó:

App1 = 40
App2 = 40
App3 = 40

Mỗi node đều nghĩ:

40 < 100
=> Allow

Tổng thực tế:

40 + 40 + 40 = 120 requests

Nhưng hệ thống vẫn cho phép.

Kết luận

Local Memory chỉ đảm bảo:

Rate Limit per Node

Trong khi nghiệp vụ yêu cầu:

Rate Limit per API Key
Across Entire Cluster

Đây là lỗi thiết kế phổ biến khi scale từ:

1 Node

sang

N Nodes
2. Các lỗi có thể xảy ra
2.1 Inconsistent Counter
Ví dụ
App1 Counter = 70
App2 Counter = 20
App3 Counter = 10

Tổng:

100 requests

Nhưng App2 vẫn nghĩ:

20 < 100

và tiếp tục cho phép request.

Hậu quả

Rate Limit bị bypass.

Người dùng có thể vượt giới hạn bằng cách:

Phân tán request qua nhiều node
2.2 Race Condition

Giả sử App1 và App2 cùng xử lý request.

Current Counter = 99
Limit = 100

Hai request đến cùng lúc.

Thread A đọc = 99
Thread B đọc = 99

Cả hai đều:

99 < 100

=> Cho phép.

Kết quả:

Counter = 101

Limit bị vượt.

Nếu dùng Redis không đúng cách

Ví dụ:

GET counter
if(counter < 100){
   counter++;
   SET counter
}

vẫn có race condition.

2.3 Node Restart

Giả sử:

App1 Counter = 90

Server restart:

Counter = 0

Người dùng đột nhiên được:

100 request mới

mặc dù thực tế đã dùng gần hết quota.

Hậu quả

Rate Limit bị reset ngoài ý muốn.

Không phù hợp Production.

3. Redis làm kho lưu trữ tập trung
Ý tưởng

Tất cả node sử dụng chung một bộ đếm.

                +----------------+
                | Load Balancer  |
                +--------+-------+
                         |
         +---------------+---------------+
         |               |               |
         v               v               v
      +------+       +------+       +------+
      |App1  |       |App2  |       |App3  |
      +------+       +------+       +------+
            \           |           /
             \          |          /
              \         |         /
               +----------------+
               |     Redis      |
               +----------------+
Lợi ích

Redis trở thành:

Single Source Of Truth

Tất cả node đều đọc/ghi cùng một counter.

4. Kiến trúc đề xuất
                Client
                   |
                   v
          +------------------+
          |   API Gateway    |
          +--------+---------+
                   |
                   v
       +--------------------------+
       | Rate Limiter Filter      |
       +------------+-------------+
                    |
                    v
              +-----------+
              |  Redis    |
              +-----------+
                    |
         Counter < Limit ?
              /        \
            YES        NO
             |          |
             v          v
     Forward Request  HTTP 429
5. Luồng xử lý Request
Bước 1

Client gọi:

GET /api/payment
X-API-KEY: abc123
Bước 2

Gateway lấy API Key:

abc123
Bước 3

Sinh Redis Key

ratelimit:abc123
Bước 4

Tăng Counter

INCR ratelimit:abc123

Redis trả:

51
Bước 5

Kiểm tra:

51 <= 100

=> Allow.

Bước 6

Nếu Redis trả:

101

=> Trả:

429 Too Many Requests
6. Redis bảo đảm tính nhất quán như thế nào?

Redis chạy theo mô hình:

Single Thread Event Loop

Mọi lệnh được thực thi tuần tự.

Ví dụ:

App1 -> INCR
App2 -> INCR
App3 -> INCR

Redis xử lý:

INCR #1
INCR #2
INCR #3

Không có:

Lost Update
Atomic Operation

Lệnh:

INCR key

là atomic.

Ví dụ:

Counter = 99

Hai request tới cùng lúc.

Redis đảm bảo:

Request A => 100
Request B => 101

Không thể xảy ra:

A => 100
B => 100
7. Sơ đồ kiến trúc ASCII
                           +----------------+
                           |    Clients     |
                           +--------+-------+
                                    |
                                    v
                        +----------------------+
                        |    Load Balancer     |
                        +----------+-----------+
                                   |
             +---------------------+---------------------+
             |                     |                     |
             v                     v                     v
      +-------------+      +-------------+      +-------------+
      | Spring App1 |      | Spring App2 |      | Spring App3 |
      | RateFilter  |      | RateFilter  |      | RateFilter  |
      +------+------+      +------+------+      +------+------+
             \                    |                    /
              \                   |                   /
               \                  |                  /
                \                 |                 /
                 +--------------------------------+
                 |            Redis               |
                 | Shared Rate Limit Store        |
                 +--------------------------------+
8. Thiết kế Redis Key
Cơ bản
ratelimit:{apiKey}

Ví dụ:

ratelimit:abc123
Fixed Window
ratelimit:{apiKey}:{minute}

Ví dụ:

ratelimit:abc123:202607231530
Token Bucket

Có thể lưu dạng Hash:

ratelimit:abc123
{
  "tokens": 75,
  "lastRefillTime": 1785400000
}
Theo môi trường
prod:ratelimit:abc123

hoặc

safepay:ratelimit:abc123

giúp tránh xung đột namespace.

9. Khi nào dùng INCR, EXPIRE và Lua Script?
Trường hợp 1: Fixed Window Counter
INCR
INCR ratelimit:abc123

Tăng bộ đếm.

EXPIRE
EXPIRE ratelimit:abc123 60

Tự động xóa key sau 60 giây.

Không cần job cleanup.

Luồng
Request
   |
INCR
   |
Counter == 1 ?
   |
  YES
   |
EXPIRE 60
Trường hợp 2: Token Bucket

Chỉ dùng:

INCR + EXPIRE

là không đủ.

Cần:

Đọc token
Tính refill
Trừ token
Ghi lại token mới

Toàn bộ phải atomic.

Lua Script

Redis hỗ trợ:

EVAL

để thực hiện nhiều thao tác như một transaction logic.

Ví dụ:

1. Read current tokens
2. Calculate refill
3. Update bucket
4. Consume token
5. Return result

Tất cả chạy trong:

ONE ATOMIC OPERATION
Vì sao Production nên dùng Lua Script?

Nếu làm:

GET token
CALCULATE
SET token

sẽ có:

Race Condition

giữa nhiều node.

Lua Script đảm bảo:

Atomic
Consistent
Distributed Safe
Khuyến nghị Production cho SafePay
Thành phần	Đề xuất
Thuật toán	Token Bucket
Shared Store	Redis
Gateway	Spring Cloud Gateway
Rate Limit Filter	Gateway Filter
Counter Update	Lua Script
Key Format	safepay:ratelimit:{apiKey}
Response khi vượt limit	HTTP 429
Scale nhiều node	Hỗ trợ tốt
Node Restart	Không mất trạng thái
Race Condition	Redis Atomic + Lua Script xử lý
Kết luận

Trong môi trường 3+ Spring Boot instances sau Load Balancer, lưu bộ đếm trong RAM là không khả thi vì gây Inconsistent Counter, Race Condition và mất dữ liệu khi restart. Thiết kế production chuẩn là:

Spring Cloud Gateway
        +
Redis (Single Source Of Truth)
        +
Token Bucket
        +
Lua Script Atomic Execution

Kiến trúc này đảm bảo giới hạn 100 requests/phút trên toàn cụm, bất kể request được phân phối tới App1, App2 hay App3.

ROLE

Bạn là Senior Java Developer và Spring Boot Expert.

CONTEXT

Hãy triển khai Distributed Rate Limiter cho hệ thống SafePay.

Yêu cầu:

Java 21
Spring Boot 3.x
Spring Data Redis
Lombok
SLF4J Logging

Rate Limit:

100 requests/phút cho mỗi API Key

Redis Key Format:

ratelimit:{apiKey}

IMPORTANT

Trước khi viết code hãy thực hiện Chain of Thought nội bộ:

Phân tích yêu cầu
Chọn cấu trúc dữ liệu Redis
Thiết kế luồng xử lý
Xác định các trường hợp lỗi
Sau đó mới sinh code

Chỉ xuất kết quả cuối cùng, không tiết lộ suy luận nội bộ chi tiết.

TASK

Viết đầy đủ:

Maven dependencies
application.yml
Redis Configuration
RateLimiterService
Redis Lua Script
Spring Filter hoặc HandlerInterceptor
Exception Classes
Global Exception Handler
HTTP 429 Response DTO
Logging bằng @Slf4j
Unit Test
FALLBACK REQUIREMENTS

Nếu Redis đột ngột bị sập:

Phân tích rủi ro.
Đề xuất chiến lược Fallback.
Triển khai một Local In-Memory Emergency Rate Limiter.
Hệ thống phải Fail-Safe thay vì mở hoàn toàn lưu lượng.
OUTPUT REQUIREMENTS
Giải thích kiến trúc.
Giải thích lý do thiết kế.
Sinh mã nguồn hoàn chỉnh.
Đảm bảo thread-safe.
Đảm bảo production-ready.
Tuân thủ Clean Code và SOLID.
Kiến trúc đề xuất
Client
   |
   v
Spring Boot Filter
   |
   +--> Redis Rate Limiter (Primary)
   |         |
   |         +--> Lua Script (Atomic)
   |
   +--> Local Emergency Rate Limiter (Fallback)
   |
   +--> Allow Request
         OR
         HTTP 429
Nguyên tắc thiết kế
Redis là Single Source of Truth
Lua Script đảm bảo Atomic Operation
Filter chặn request từ Gateway Layer
Redis lỗi → chuyển sang Emergency Local Limiter
Fail-Safe:
Không mở hoàn toàn traffic
Vẫn giới hạn lưu lượng bằng Local Cache
Thread-safe
Horizontal Scaling Ready
Production Ready
1. Maven Dependencies
<dependencies>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>

    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>

    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <scope>test</scope>
    </dependency>

</dependencies>
2. application.yml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 2000ms

rate-limit:
  requests-per-minute: 100
  key-prefix: ratelimit
3. Redis Configuration
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory connectionFactory) {

        RedisTemplate<String, Object> template =
                new RedisTemplate<>();

        template.setConnectionFactory(connectionFactory);

        template.setKeySerializer(
                new StringRedisSerializer());

        template.setValueSerializer(
                new GenericJackson2JsonRedisSerializer());

        return template;
    }

    @Bean
    public DefaultRedisScript<Long> rateLimitScript() {

        DefaultRedisScript<Long> script =
                new DefaultRedisScript<>();

        script.setScriptText("""
            local current = redis.call('INCR', KEYS[1])

            if current == 1 then
                redis.call('EXPIRE', KEYS[1], ARGV[1])
            end

            return current
        """);

        script.setResultType(Long.class);

        return script;
    }
}
4. Response DTO
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ErrorResponse {

    private String code;

    private String message;

    private Instant timestamp;
}
5. Exception
public class RateLimitExceededException
        extends RuntimeException {

    public RateLimitExceededException(String message) {
        super(message);
    }
}
6. RateLimiterService
public interface RateLimiterService {

    void validateRequest(String apiKey);
}
7. RedisRateLimiterService
@Service
@RequiredArgsConstructor
@Slf4j
public class RedisRateLimiterService
        implements RateLimiterService {

    private static final int WINDOW_SECONDS = 60;

    private final RedisTemplate<String, Object> redisTemplate;

    private final DefaultRedisScript<Long> rateLimitScript;

    @Value("${rate-limit.requests-per-minute}")
    private long limit;

    @Override
    public void validateRequest(String apiKey) {

        String key = "ratelimit:" + apiKey;

        try {

            Long count =
                    redisTemplate.execute(
                            rateLimitScript,
                            Collections.singletonList(key),
                            WINDOW_SECONDS
                    );

            if (count == null) {
                throw new IllegalStateException(
                        "Redis returned null");
            }

            log.debug(
                    "API_KEY={} COUNT={}",
                    apiKey,
                    count
            );

            if (count > limit) {

                throw new RateLimitExceededException(
                        "Rate limit exceeded"
                );
            }

        } catch (RedisConnectionFailureException ex) {

            log.error(
                    "Redis unavailable. Switching to fallback.",
                    ex
            );

            throw ex;
        }
    }
}
8. Emergency Local Rate Limiter
Dùng khi Redis chết
@Service
@Slf4j
public class LocalEmergencyRateLimiter {

    private static final long LIMIT = 100;

    private final ConcurrentHashMap<String,
            AtomicInteger> counters =
            new ConcurrentHashMap<>();

    private final ConcurrentHashMap<String,
            Long> windows =
            new ConcurrentHashMap<>();

    public boolean allow(String apiKey) {

        long currentMinute =
                System.currentTimeMillis() / 60000;

        windows.compute(apiKey, (k, old) -> {

            if (old == null || old != currentMinute) {

                counters.put(k,
                        new AtomicInteger(0));

                return currentMinute;
            }

            return old;
        });

        int count =
                counters.get(apiKey)
                        .incrementAndGet();

        return count <= LIMIT;
    }
}
9. Composite Rate Limiter
@Service
@RequiredArgsConstructor
@Slf4j
public class CompositeRateLimiterService
        implements RateLimiterService {

    private final RedisRateLimiterService redisLimiter;

    private final LocalEmergencyRateLimiter fallback;

    @Override
    public void validateRequest(String apiKey) {

        try {

            redisLimiter.validateRequest(apiKey);

        } catch (RedisConnectionFailureException ex) {

            boolean allowed =
                    fallback.allow(apiKey);

            if (!allowed) {

                throw new RateLimitExceededException(
                        "Emergency rate limit exceeded"
                );
            }

            log.warn(
                    "Fallback limiter used for {}",
                    apiKey
            );
        }
    }
}
10. Request Filter
@Component
@RequiredArgsConstructor
@Slf4j
public class ApiKeyRateLimitFilter
        extends OncePerRequestFilter {

    private final RateLimiterService rateLimiter;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain chain)
            throws ServletException, IOException {

        String apiKey =
                request.getHeader("X-API-KEY");

        if (apiKey == null ||
                apiKey.isBlank()) {

            response.sendError(
                    HttpServletResponse.SC_UNAUTHORIZED,
                    "Missing API Key"
            );

            return;
        }

        rateLimiter.validateRequest(apiKey);

        chain.doFilter(request, response);
    }
}
11. Global Exception Handler
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(
            RateLimitExceededException.class)
    public ResponseEntity<ErrorResponse>
    handleRateLimit(
            RateLimitExceededException ex) {

        log.warn(
                "Rate limit exceeded: {}",
                ex.getMessage()
        );

        ErrorResponse response =
                ErrorResponse.builder()
                        .code("RATE_LIMIT_EXCEEDED")
                        .message(ex.getMessage())
                        .timestamp(Instant.now())
                        .build();

        return ResponseEntity
                .status(429)
                .body(response);
    }
}
12. HTTP 429 Response
{
  "code": "RATE_LIMIT_EXCEEDED",
  "message": "Rate limit exceeded",
  "timestamp": "2026-06-23T10:15:22Z"
}
13. Lua Script (Tách File)

src/main/resources/scripts/rate-limit.lua

local current = redis.call('INCR', KEYS[1])

if current == 1 then
    redis.call('EXPIRE', KEYS[1], ARGV[1])
end

return current
14. Unit Test
@ExtendWith(MockitoExtension.class)
class RedisRateLimiterServiceTest {

    @Mock
    private RedisTemplate<String, Object> redisTemplate;

    @Mock
    private DefaultRedisScript<Long> script;

    @InjectMocks
    private RedisRateLimiterService service;

    @Test
    void shouldAllowWhenBelowLimit() {

        ReflectionTestUtils.setField(
                service,
                "limit",
                100L);

        when(redisTemplate.execute(
                any(),
                anyList(),
                any()))
                .thenReturn(50L);

        assertDoesNotThrow(() ->
                service.validateRequest("abc"));
    }

    @Test
    void shouldThrowWhenLimitExceeded() {

        ReflectionTestUtils.setField(
                service,
                "limit",
                100L);

        when(redisTemplate.execute(
                any(),
                anyList(),
                any()))
                .thenReturn(101L);

        assertThrows(
                RateLimitExceededException.class,
                () -> service.validateRequest("abc")
        );
    }
}
Rủi ro khi Redis bị sập
Rủi ro	Tác động
Không đọc được counter	Không kiểm soát traffic
Mở toàn bộ traffic	DDoS, Abuse
Hết quota vẫn gọi được	Vi phạm SLA
Backend quá tải	Service degradation
Chiến lược Fallback Production
Không nên
Redis Down
   |
Allow All Requests

Vì:

Fail Open

rất nguy hiểm với hệ thống tài chính.

Nên dùng
Redis Down
   |
Local Emergency Limiter
   |
Still Enforce Limit

Đây là:

Fail Safe
Hướng nâng cấp Production
Redis Cluster
Redis Cluster
+
Sentinel
Bucket4j + Redis

Thay vì tự viết logic.

Micrometer Metrics
rate_limit_allowed_total

rate_limit_blocked_total

fallback_usage_total
Grafana Dashboard

Theo dõi:

429 Count
Redis Latency
Fallback Usage
Blocked Requests
Kết luận

Thiết kế trên đáp ứng:

Java 21
Spring Boot 3.x
Redis Distributed Counter
Atomic bằng Lua Script
Thread-safe
Horizontal Scaling
HTTP 429 chuẩn
Logging đầy đủ với Lombok @Slf4j
Fallback Local Limiter khi Redis lỗi
Fail-Safe thay vì Fail-Open
Phù hợp triển khai Production cho SafePay API Gateway.