BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification) 
Prompt mới do em thiết kế:

Bạn là chuyên gia review code Java và kiểm thử phần mềm.
Hãy phân tích đoạn mã sau:

public class TaxCalculator {

    public static double calculateVAT(double amount) {

        return amount * 0.1;

    }

}

Yêu cầu:
1. Không chỉ kiểm tra lỗi cú pháp mà còn phải đánh giá lỗi logic nghiệp vụ và các trường hợp biên (edge cases).
2. Bối cảnh nghiệp vụ: VAT chỉ được tính cho hóa đơn có giá trị dương (> 0). Nếu `amount <= 0` (bằng 0 hoặc số âm) 
	thì đây là dữ liệu không hợp lệ và không được phép tính thuế.
3. Hãy xác định các rủi ro có thể xảy ra nếu hàm nhận giá trị âm hoặc bằng 0.
4. Sửa lại mã Java để ngăn chặn dữ liệu không hợp lệ. Khi `amount <= 0`, hàm phải phát sinh `IllegalArgumentException` với thông báo lỗi phù hợp.
5. Trả lời gồm:
   * Phân tích lỗi logic.
   * Mã Java đã được sửa hoàn chỉnh.

Đoạn code Java đã được AI sửa đổi:
public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Amount must be greater than 0."
            );
        }

        return amount * 0.1;
    }
}