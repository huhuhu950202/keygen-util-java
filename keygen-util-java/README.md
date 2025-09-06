# OKX 加密签名 Spring Boot SDK

一个专为 OKX API 设计的 Spring Boot SDK，用于生成符合 OKX 要求的请求签名，简化对接 OKX API 的加密流程。

## 功能特点

- 自动配置，开箱即用
- 支持 HMAC-SHA256 和 HMAC-SHA512 加密算法
- 灵活的时间戳处理，支持 ISO8601 和毫秒级时间格式
- 支持通过配置文件设置默认参数，也支持在方法中动态指定
- 提供完整的参数验证和异常处理
- 兼容 Spring Boot 3.x 和 Java 17+

## 环境要求

- Java 17 或更高版本
- Spring Boot 3.0.x 或更高版本
- Maven 3.6+ 或 Gradle 7.5+

## 安装方式

### Maven

在 `pom.xml` 中添加以下依赖：
<dependency>
    <groupId>com.tasko.live</groupId>
    <artifactId>okx-crypto-spring-boot-sdk</artifactId>
    <version>1.0.0</version>
</dependency>
### Gradle

在 `build.gradle` 中添加：
implementation 'com.tasko.live:okx-crypto-spring-boot-sdk:1.0.0'
## 配置方法

在 `application.yml` 或 `application.properties` 中添加以下配置：
okx:
  crypto:
    # OKX API 秘钥（必填）
    secret-key: your-okx-secret-key
    
    # 默认加密算法（可选，默认 HMAC_SHA256）
    default-algorithm: HMAC_SHA256
    
    # 默认时间戳格式（可选，默认 ISO8601 格式）
    default-timestamp-format: yyyy-MM-dd'T'HH:mm:ss.SSS'Z'
    
    # 签名超时时间（秒，可选，默认 30 秒）
    signature-expire-seconds: 30
## 使用示例

### 1. 基础使用方法

注入 `OkxCryptoService` 并使用默认配置生成签名：
import com.tasko.live.config.OkxCryptoService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import javax.annotation.Resource;

@RestController
public class OkxApiController {

    @Resource
    private OkxCryptoService okxCryptoService;

    @GetMapping("/okx/balance")
    public String getAccountBalance() {
        // 1. 准备请求参数
        String method = "GET";
        String requestPath = "/api/v1/user/info?user_id=60001";
        String body = ""; // GET 请求体为空
        
        // 2. 生成签名（使用指定的秘钥和默认算法）
        String signature = okxCryptoService.generateSignature(method, requestPath, body, secretKey);
        
        // 3. 获取当前时间戳
        String timestamp = okxCryptoService.generateValidTimestamp();
        
        // 4. 在这里使用 signature 和 timestamp 调用 OKX API
        return String.format("Signature: %s, Timestamp: %s", signature, timestamp);
    }
}
### 2. 动态指定秘钥

在方法中动态指定秘钥，适用于多账户场景：
@PostMapping("/okx/order")
public String createOrder(@RequestParam String secretKey) {
    // 1. 准备请求参数
    String method = "POST";
    String requestPath = "/api/v1/user/game/entry";
    String body = "{\"user_id\":\"60001\",\"game_id\":\"85869\",\"entry_time\":1756888940}";
    
    // 2. 生成签名（使用指定的秘钥和默认算法）
    String signature = okxCryptoService.generateSignature(method, requestPath, body, secretKey);
    
    // 3. 获取当前时间戳
    String timestamp = okxCryptoService.generateValidTimestamp();
    
    // 4. 调用 OKX API...
    return String.format("Signature: %s, Timestamp: %s", signature, timestamp);
}

## 核心 API 说明

### OkxCryptoService 主要方法

| 方法 | 描述 |
|------|------|
| `generateSignature(String method, String requestPath, String body)` | 使用默认配置生成签名 |
| `generateSignature(String method, String requestPath, String body, String secretKey)` | 使用指定秘钥生成签名 |
| `generateSignature(String method, String requestPath, String body, Algorithm algorithm)` | 使用指定算法生成签名 |
| `generateSignature(String method, String requestPath, String body, String secretKey, Algorithm algorithm)` | 使用指定秘钥和算法生成签名 |
| `generateSignatureWithTimestamp(String timestamp, String method, String requestPath, String body)` | 使用指定时间戳生成签名 |
| `generateValidTimestamp()` | 生成当前有效的时间戳 |
| `isTimestampValid(String timestamp)` | 验证时间戳是否在有效范围内 |

### OkxCryptoSdk 静态工具方法

| 方法 | 描述 |
|------|------|
| `generateSignature(String method, String requestPath, String body, String secretKey)` | 静态方法生成签名，使用默认算法 |
| `generateSignature(String method, String requestPath, String body, String secretKey, Algorithm algorithm)` | 静态方法生成签名，使用指定算法 |
| `generateSignatureWithTimestamp(...)` | 静态方法生成签名，使用指定时间戳 |
| `getCurrentTimestamp()` | 获取当前UTC时间戳（ISO8601格式） |
| `getCurrentTimestamp(String format)` | 获取指定格式的当前UTC时间戳 |
| `isValidTimestamp(String timestamp, String format)` | 验证时间戳格式是否有效 |

## 异常处理

SDK 会抛出以下异常：

- `IllegalArgumentException`：参数无效时抛出（如空的秘钥、不支持的HTTP方法等）
- `SecurityException`：签名生成失败时抛出（如加密算法初始化失败）

建议在使用时捕获这些异常并进行适当处理：
try {
    String signature = okxCryptoService.generateSignature(method, requestPath, body);
    // 使用签名调用API
} catch (IllegalArgumentException e) {
    log.error("无效的参数: {}", e.getMessage());
    // 处理参数错误
} catch (SecurityException e) {
    log.error("生成签名失败: {}", e.getMessage());
    // 处理签名生成失败
}
## 注意事项

1. **安全存储秘钥**：避免在代码中硬编码秘钥，建议使用配置中心或环境变量
2. **时间同步**：确保服务器时间准确，避免因时间差异导致签名验证失败
3. **请求路径格式**：请求路径必须以 `/` 开头
4. **请求体处理**：GET 请求的 body 应为空字符串
5. **签名时效性**：生成的签名有时间限制（默认30秒），应尽快使用

## 许可证

本项目采用 MIT 许可证，详情参见 LICENSE 文件。
