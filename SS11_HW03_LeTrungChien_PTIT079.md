# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích vì sao Prompt cũ thất bại

Prompt cũ:

> "Tìm lỗi và sửa code giúp tôi."

### Lý do thất bại

- Không cung cấp **Business Rule (luật nghiệp vụ)** nên AI không có cơ sở để xác định đâu là đúng, đâu là sai.
- AI chỉ phân tích theo cú pháp và cấu trúc mã nguồn, không hiểu yêu cầu nghiệp vụ của hệ thống.
- Điều kiện:

```java
order.getTotalAmount() > 500000
```

không phải lỗi cú pháp mà là **lỗi logic nghiệp vụ**.

- Vì không biết quy định "đơn hàng từ **500.000 VNĐ trở lên (>=)** được miễn phí vận chuyển", AI có thể cho rằng toán tử `>` hoàn toàn hợp lệ.
- AI thường ưu tiên tối ưu hình thức (ví dụ thay `if-else` bằng toán tử ba ngôi) thay vì phát hiện sai sót về quy tắc nghiệp vụ.

---

# 2. Prompt nâng cao

```text
Đóng vai Senior Java Developer và Software Reviewer có kinh nghiệm kiểm thử nghiệp vụ trong các hệ thống E-commerce.

## Mục tiêu

Đọc đoạn mã Java dưới đây, đối chiếu với Business Rule của hệ thống để tìm lỗi logic, sau đó Refactor mã nguồn theo chuẩn Clean Code.

## Ngữ cảnh

Đây là chức năng kiểm tra điều kiện miễn phí vận chuyển (Freeship) trong hệ thống TechShop.

Business Rule:

- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.
- Đơn hàng dưới 500.000 VNĐ sẽ phải trả phí vận chuyển.

## Ràng buộc

- Kiểm tra xem mã nguồn có vi phạm Business Rule hay không.
- Nếu phát hiện lỗi logic phải giải thích nguyên nhân.
- Chỉ sửa khi thật sự cần thiết.
- Refactor loại bỏ các khối if-else dư thừa.
- Không thay đổi hành vi của chương trình ngoài việc sửa lỗi nghiệp vụ.
- Tuân thủ chuẩn Clean Code.
- Giữ nguyên tên phương thức nếu không cần thiết.

## Định dạng đầu ra

1. Mô tả lỗi logic phát hiện được.
2. Giải thích nguyên nhân.
3. Đoạn mã Java sau khi Refactor.
4. Không bổ sung nội dung ngoài các mục trên.

Đoạn code:

```java
public boolean isFreeShip(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```
```

---

# 3. Kết quả Refactor của AI

```java
public boolean isFreeShip(Order order) {
    // Theo Business Rule:
    // Đơn hàng từ 500.000 VNĐ trở lên được miễn phí vận chuyển.
    return order.getTotalAmount() >= 500000;
}
```

---