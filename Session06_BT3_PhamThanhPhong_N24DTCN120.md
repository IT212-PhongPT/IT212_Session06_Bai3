# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu

Đoạn mã nguồn thô ban đầu có 5 lỗ hổng chí mạng có thể gây thiệt hại tài chính và hỏng dữ liệu hệ thống:

1. **Thiếu quản trị Giao dịch (No Transaction Management):**
   - Đây là lỗi nặng nhất. Tiến trình thực hiện trừ kho trước, sau đó mới gọi Cổng thanh toán (`paymentGateway.charge()`), cuối cùng mới lưu đơn hàng. Nếu bước thanh toán thất bại (ví dụ: khách hàng hết tiền, cổng thanh toán lỗi mạng), số lượng tồn kho đã bị trừ từ trước vẫn được lưu vào database. Khách hàng không mua được hàng nhưng cửa hàng bị mất hàng trong dữ liệu tồn kho. Hệ thống thiếu cơ chế tự động **Rollback** khi gặp sự cố giữa chừng.
2. **Lỗi NullPointerException tiềm ẩn:**
   - Sử dụng `orElse(null)` để gán đối tượng `Product`. Nếu ID sản phẩm không tồn tại trong kho, biến `product` sẽ là `null`. Việc gọi `product.getStock()` ngay sau đó sẽ ném ra ngoại lệ `NullPointerException` làm sập chương trình.
3. **Cho phép mua quá số lượng tồn kho (Over-selling):**
   - Chương trình trừ kho thẳng tay: `product.setStock(product.getStock() - item.getQuantity());` mà không hề kiểm tra xem số lượng tồn kho hiện tại có đủ bán hay không. Điều này khiến số lượng tồn kho bị âm, gây sai lệch nghiêm trọng số liệu quản lý kho.
4. **Thiếu xử lý lỗi thanh toán từ Gateway:**
   - Phương thức `paymentGateway.charge()` là lời gọi đến bên thứ ba rất dễ phát sinh lỗi. Code thô gọi trực tiếp mà không có cơ chế kiểm tra kết quả trả về hay bắt exception để xử lý rollback/thông báo lỗi.
5. **Không có nhật ký giao dịch (No Logging):**
   - Thiếu hoàn toàn các dòng ghi log. Khi xảy ra lỗi hoặc tranh chấp thanh toán, quản trị viên không có bất kỳ thông tin vết nào để đối soát xem lỗi xuất hiện ở khâu trừ kho, khâu kết nối ngân hàng hay khâu ghi đè DB.

---

## 2. Chi tiết nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến

### Vòng 1: Cải thiện tính mạnh mẽ (Robustness)
> **Nội dung Prompt:**
> *"Hãy đóng vai trò là một Java Senior Developer. Hãy refactor lớp `OrderPlacementService` dưới đây để gia tăng tính mạnh mẽ (Robustness):
> 1. Kiểm tra điều kiện đầu vào của `order` và `order.getItems()` (không được null hoặc rỗng). Nếu không hợp lệ, ném ra ngoại lệ `IllegalArgumentException`.
> 2. Khi trừ kho, kiểm tra xem sản phẩm có tồn tại hay không. Nếu không, ném ra `ProductNotFoundException`.
> 3. Kiểm tra số lượng tồn kho của sản phẩm. Nếu số lượng mua (`item.getQuantity()`) lớn hơn số lượng tồn kho hiện tại, ném ra ngoại lệ `OutOfStockException` kèm thông tin chi tiết.
> 4. Bắt các lỗi xảy ra từ cổng thanh toán `paymentGateway.charge()`. Nếu thanh toán thất bại (phương thức trả về false hoặc ném exception), hãy ném ra ngoại lệ `PaymentFailedException` để báo lỗi cho tầng trên.
> 
> Mã nguồn ban đầu:
> [Dán mã nguồn ban đầu]"*

### Vòng 2: Cấu trúc và tính dễ bảo trì (Maintainability & Clean Code)
> **Nội dung Prompt:**
> *"Dựa trên mã nguồn đã sửa ở vòng 1, hãy tiếp tục tối ưu hóa cấu trúc và tính dễ bảo trì (Maintainability & Clean Code) cho ứng dụng Spring Boot lớn:
> 1. Thêm annotation `@Transactional` (Spring Framework) cho phương thức `placeOrder` để đảm bảo tính nguyên tử (Atomicity). Nếu thanh toán thất bại hoặc có bất kỳ ngoại lệ nào xảy ra, việc trừ kho trước đó phải được tự động rollback.
> 2. Sử dụng annotation `@RequiredArgsConstructor` của thư viện Lombok để tự động tạo constructor thực hiện Dependency Injection cho các Repositories và Gateway.
> 3. Tích hợp ghi log bằng `@Slf4j` của Lombok. Log thông tin ở cấp độ INFO khi bắt đầu đặt đơn, khi trừ kho thành công, khi thanh toán thành công và khi hoàn tất đơn hàng. Log cấp độ ERROR kèm chi tiết lỗi nếu gặp các ngoại lệ `OutOfStockException`, `PaymentFailedException` hoặc `ProductNotFoundException`."*

### Vòng 3: Tinh chỉnh đặc thù và viết Test Case (Context-specific Tuning)
> **Nội dung Prompt:**
> *"Từ mã nguồn ở vòng 2, hãy thực hiện tinh chỉnh đầu ra cuối cùng:
> 1. Yêu cầu phương thức `placeOrder` trả về đối tượng `OrderPlacementResult` chứa các trường: `orderId` (Long), `status` (String - SUCCESS/FAILED), `transactionId` (String), `timestamp` (LocalDateTime) và `message` (String). Hãy định nghĩa lớp `OrderPlacementResult` này bằng Lombok.
> 2. Viết một JUnit 5 Test Class sử dụng thư viện Mockito để viết test case kiểm thử kịch bản thanh toán thất bại. Test case cần mock các repository/gateway, đảm bảo ngoại lệ `PaymentFailedException` được ném ra và các thao tác lưu trữ đơn hàng không được thực thi (để xác nhận tính đúng đắn của Transaction rollback)."*

---

## 3. Minh chứng chạy thực tế - Phản hồi từ lượt chat cuối cùng

### Phản hồi từ AI:

> Dưới đây là mã nguồn Java của dịch vụ `OrderPlacementService`, thực thể kết quả `OrderPlacementResult` và lớp kiểm thử JUnit 5 đã được gọt giũa hoàn chỉnh, đáp ứng tất cả các tiêu chuẩn bảo mật và hiệu năng Production:

### 1. Lớp kết quả giao dịch (`OrderPlacementResult.java`)
```java
package com.example.speedycart.dto;

import lombok.Builder;
import lombok.Getter;
import lombok.ToString;
import java.time.LocalDateTime;

@Getter
@Builder
@ToString
public class OrderPlacementResult {
    private final Long orderId;
    private final String status;
    private final String transactionId;
    private final LocalDateTime timestamp;
    private final String message;
}
```

### 2. Dịch vụ đặt hàng hoàn chỉnh (`OrderPlacementService.java`)
```java
package com.example.speedycart.service;

import com.example.speedycart.dto.OrderPlacementResult;
import com.example.speedycart.exception.*;
import com.example.speedycart.model.*;
import com.example.speedycart.repository.*;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.time.LocalDateTime;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    /**
     * Thực hiện quy trình đặt hàng, trừ kho, thanh toán và lưu thông tin đơn hàng.
     * Transactional bảo vệ dữ liệu, tự động rollback kho nếu thanh toán lỗi hoặc DB sập.
     */
    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        String txId = UUID.randomUUID().toString();
        log.info("[TxId: {}] Bắt đầu quy trình đặt đơn hàng cho khách hàng ID: {}", txId, order.getCustomerId());

        // 1. Kiểm tra tính hợp lệ của dữ liệu đầu vào
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("[TxId: {}] Đơn hàng đầu vào không hợp lệ hoặc giỏ hàng trống.", txId);
            throw new IllegalArgumentException("Dữ liệu đơn hàng không hợp lệ.");
        }

        // 2. Thực hiện trừ kho từng sản phẩm
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> {
                        log.error("[TxId: {}] Không tìm thấy sản phẩm ID: {} trong kho.", txId, item.getProductId());
                        return new ProductNotFoundException("Sản phẩm không tồn tại trong hệ thống: " + item.getProductId());
                    });

            // Kiểm tra số lượng tồn kho
            if (product.getStock() < item.getQuantity()) {
                log.error("[TxId: {}] Sản phẩm {} hết hàng hoặc không đủ tồn kho. Tồn: {}, Yêu cầu: {}", 
                          txId, product.getId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException("Sản phẩm ID " + product.getId() + " không đủ số lượng tồn kho.");
            }

            // Trừ số lượng tồn kho
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("[TxId: {}] Trừ kho thành công sản phẩm ID: {}, Số lượng còn lại: {}", txId, product.getId(), product.getStock());
        }

        // 3. Tiến hành gọi cổng thanh toán (Giao dịch tài chính)
        boolean paymentSuccess;
        try {
            paymentSuccess = paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception e) {
            log.error("[TxId: {}] Lỗi kết nối đến cổng thanh toán: {}", txId, e.getMessage());
            throw new PaymentFailedException("Cổng thanh toán không phản hồi. Giao dịch bị hủy.");
        }

        if (!paymentSuccess) {
            log.error("[TxId: {}] Thanh toán thất bại cho khách hàng ID: {}, Số tiền: {}", txId, order.getCustomerId(), order.getTotalAmount());
            throw new PaymentFailedException("Giao dịch thanh toán bị từ chối.");
        }
        log.info("[TxId: {}] Thanh toán thành công số tiền: {}", txId, order.getTotalAmount());

        // 4. Lưu thông tin đơn hàng
        Order savedOrder = orderRepository.save(order);
        log.info("[TxId: {}] Đặt đơn hàng thành công. Order ID: {}", txId, savedOrder.getId());

        // 5. Trả về kết quả giao dịch đặt hàng
        return OrderPlacementResult.builder()
                .orderId(savedOrder.getId())
                .status("SUCCESS")
                .transactionId(txId)
                .timestamp(LocalDateTime.now())
                .message("Đặt hàng và thanh toán thành công.")
                .build();
    }
}
```

### 3. Lớp kiểm thử JUnit 5 (`OrderPlacementServiceTest.java`)
```java
package com.example.speedycart.service;

import com.example.speedycart.exception.PaymentFailedException;
import com.example.speedycart.model.*;
import com.example.speedycart.repository.*;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Collections;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;
    @Mock
    private PaymentGateway paymentGateway;
    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    private Order sampleOrder;
    private Product sampleProduct;

    @BeforeEach
    void setUp() {
        OrderItem item = new OrderItem(101L, 2); // Mua 2 sản phẩm ID 101
        sampleOrder = new Order(1L, 99L, Collections.singletonList(item), 500000.0);
        sampleProduct = new Product(101L, 10);   // Kho đang còn tồn 10 sản phẩm
    }

    @Test
    void testPlaceOrder_PaymentFailed_RollbackInventory() {
        // Cấu hình Mock cho bước trừ kho thành công
        when(inventoryRepository.findById(101L)).thenReturn(Optional.of(sampleProduct));
        
        // Giả lập Cổng thanh toán trả về FALSE (Thanh toán thất bại)
        when(paymentGateway.charge(99L, 500000.0)).thenReturn(false);

        // Kiểm tra xem PaymentFailedException có được ném ra hay không
        assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(sampleOrder);
        });

        // Xác nhận: Kho được cập nhật lưu tạm thời (nhưng Spring sẽ tự động Rollback giao dịch sau khi ném exception)
        verify(inventoryRepository, times(1)).save(sampleProduct);

        // Đảm bảo quan trọng: Đơn hàng tuyệt đối KHÔNG được phép lưu vào Database
        verify(orderRepository, never()).save(any(Order.class));
    }
}
```
