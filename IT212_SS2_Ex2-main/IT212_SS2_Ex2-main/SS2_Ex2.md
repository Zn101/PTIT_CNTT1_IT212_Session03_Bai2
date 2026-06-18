# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

### 1. Nội dung Prompt sau khi tối ưu

**Prompt:**
"Hãy viết cho tôi class `VNPayPaymentService` bằng Java để thực hiện thanh toán trực tuyến qua cổng VNPay. 
Tuyệt đối tuân thủ các yêu cầu bảo mật sau:
1. Không được hardcode bất kỳ API Key, Hash Secret hay thông tin nhạy cảm nào trong mã nguồn.
2. Nạp khóa bí mật (Hash Secret) thông qua biến môi trường (Environment Variable) bằng hàm `System.getenv("VNPAY_HASH_SECRET")`.
3. Phải có logic kiểm tra an toàn hệ thống khi khởi tạo: Nếu biến môi trường chứa khóa bí mật bị thiếu (null hoặc chuỗi rỗng), yêu cầu ném ra ngoại lệ `IllegalStateException` (hoặc tương đương) kèm thông báo rõ ràng để ngăn chặn ứng dụng vận hành với cấu hình không an toàn."

---

### 2. Phản hồi của AI (Đoạn mã nguồn Java an toàn)

Dưới đây là lớp `VNPayPaymentService` được triển khai dựa trên các tiêu chuẩn bảo mật đã yêu cầu:

```java
import java.util.HashMap;
import java.util.Map;

public class VNPayPaymentService {

    // URL của môi trường thử nghiệm (không nhạy cảm nên có thể để hằng số hoặc cấu hình tùy ý)
    private static final String VNP_URL = "[https://sandbox.vnpayment.vn/paymentv2/vpcpay.html](https://sandbox.vnpayment.vn/paymentv2/vpcpay.html)";
    
    // Biến lưu trữ khóa bí mật, chỉ khởi tạo khi đã nạp thành công từ biến môi trường
    private final String hashSecret;

    public VNPayPaymentService() {
        // Nạp khóa bí mật một cách an toàn từ biến môi trường của hệ điều hành/máy chủ
        String secret = System.getenv("VNPAY_HASH_SECRET");

        // Logic bảo vệ: Ném ngoại lệ ngay lập tức nếu thiếu cấu hình bảo mật
        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                "Lỗi bảo mật nghiêm trọng: Không tìm thấy biến môi trường 'VNPAY_HASH_SECRET'. " +
                "Vui lòng cấu hình khóa bí mật trên server trước khi khởi chạy ứng dụng."
            );
        }

        this.hashSecret = secret;
    }

    /**
     * Phương thức giả lập tạo URL thanh toán (Demo logic)
     */
    public String createPaymentUrl(long amount, String orderInfo, String txnRef) {
        Map<String, String> vnpParams = new HashMap<>();
        vnpParams.put("vnp_Version", "2.1.0");
        vnpParams.put("vnp_Command", "pay");
        
        // Tương tự, Terminal Code (TmnCode) cũng nên được lấy từ biến môi trường
        vnpParams.put("vnp_TmnCode", System.getenv("VNPAY_TMN_CODE")); 
        
        vnpParams.put("vnp_Amount", String.valueOf(amount * 100)); // VNPay quy định nhân 100
        vnpParams.put("vnp_TxnRef", txnRef);
        vnpParams.put("vnp_OrderInfo", orderInfo);
        
        // TODO: Triển khai logic tạo URL String, sắp xếp tham số và tạo mã băm (checksum) 
        // bằng thuật toán HMAC SHA512 kết hợp với biến this.hashSecret.
        // Ví dụ: String secureHash = VNPayUtils.hmacSHA512(this.hashSecret, hashData);
        // vnpParams.put("vnp_SecureHash", secureHash);

        return VNP_URL + "?vnp_Amount=" + (amount * 100) + "&vnp_TxnRef=" + txnRef + "&vnp_SecureHash=DUMMY_HASH_VALUE";
    }
}