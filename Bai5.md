# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector)

## 1. Ý đồ thiết kế quy trình

Quy trình gồm 2 bước:

* **Bước 1:** Yêu cầu AI sinh mã nguồn Java cho chức năng phát hiện giao dịch đáng ngờ theo đúng nghiệp vụ.
* **Bước 2:** Yêu cầu AI kiểm tra hiệu năng, tìm điểm nghẽn và tối ưu thuật toán khi dữ liệu lớn (10.000 giao dịch).

---

## 2. Prompt sinh mã nguồn (Bước 1)

```text
Hãy đóng vai trò là Java Backend Developer.

Tạo lớp FraudDetector với phương thức:

detectFraud(List<Transaction> transactions)

Yêu cầu:

- Giao dịch trên 100.000.000 VND phải được đánh dấu đáng ngờ.
- Nếu hai giao dịch liên tiếp cùng cardId xảy ra ở hai địa điểm khác nhau trong vòng dưới 10 phút thì đánh dấu cả hai là đáng ngờ.
- Sử dụng Java 8 Date Time API (LocalDateTime).
- Xử lý trường hợp danh sách null, rỗng hoặc thiếu dữ liệu location.
- Trả về danh sách giao dịch đáng ngờ.
- Viết mã nguồn Java hoàn chỉnh và giải thích ngắn gọn.
```

---

## 3. Prompt kiểm chứng hiệu năng (Bước 2)

```text
Hãy đóng vai trò là chuyên gia tối ưu thuật toán Java.

Phân tích hiệu năng của mã FraudDetector dưới đây khi xử lý 10.000 giao dịch.

Xác định điểm nghẽn nếu sử dụng hai vòng lặp lồng nhau O(N²).

Đề xuất cách tối ưu bằng cách:
- Gom nhóm theo cardId.
- Sắp xếp theo thời gian.
- Chỉ so sánh các giao dịch lân cận.

Mục tiêu đưa độ phức tạp thời gian về O(NlogN).

Giải thích chi tiết và cung cấp mã nguồn Java tối ưu hoàn chỉnh.
```

---

# 4. Minh chứng thực tế

## Lượt chat 1

### Prompt

```text
Hãy đóng vai trò là Java Backend Developer.

Tạo lớp FraudDetector với phương thức detectFraud(List<Transaction> transactions)...

(đầy đủ nội dung Prompt ở Bước 1)
```

### AI Response

```java
public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        List<Transaction> result = new ArrayList<>();

        if (transactions == null || transactions.isEmpty()) {
            return result;
        }

        for (Transaction t : transactions) {
            if (t.getAmount() > 100000000) {
                result.add(t);
            }
        }

        for (int i = 0; i < transactions.size(); i++) {
            for (int j = i + 1; j < transactions.size(); j++) {

                Transaction t1 = transactions.get(i);
                Transaction t2 = transactions.get(j);

                if (t1.getCardId().equals(t2.getCardId())
                        && !t1.getLocation().equals(t2.getLocation())) {

                    long minutes =
                            Duration.between(
                                    t1.getTime(),
                                    t2.getTime())
                                    .toMinutes();

                    if (Math.abs(minutes) < 10) {
                        result.add(t1);
                        result.add(t2);
                    }
                }
            }
        }

        return result;
    }
}
```

Nhận xét: thuật toán sử dụng hai vòng lặp lồng nhau nên có độ phức tạp **O(N²)**.

---

## Lượt chat 2

### Prompt

```text
Hãy đóng vai trò là chuyên gia tối ưu thuật toán Java.

Phân tích hiệu năng của mã FraudDetector dưới đây khi xử lý 10.000 giao dịch...

(đầy đủ nội dung Prompt ở Bước 2)
```

### AI Response

```text
Điểm nghẽn hiệu năng nằm ở hai vòng lặp lồng nhau.

Với N = 10.000:

Số lần so sánh gần bằng 100.000.000.

Độ phức tạp O(N²) có thể làm chậm hệ thống.

Giải pháp:

1. Gom nhóm giao dịch theo cardId.
2. Sắp xếp từng nhóm theo thời gian.
3. Chỉ so sánh các giao dịch liền kề.

Độ phức tạp sau tối ưu:

O(NlogN)
```

### Mã nguồn tối ưu

```java
public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        List<Transaction> result = new ArrayList<>();

        if (transactions == null || transactions.isEmpty()) {
            return result;
        }

        Map<String, List<Transaction>> groups =
                transactions.stream()
                        .collect(Collectors.groupingBy(
                                Transaction::getCardId));

        for (Transaction t : transactions) {
            if (t.getAmount() > 100000000) {
                result.add(t);
            }
        }

        for (List<Transaction> group : groups.values()) {

            group.sort(
                    Comparator.comparing(
                            Transaction::getTime));

            for (int i = 1; i < group.size(); i++) {

                Transaction prev = group.get(i - 1);
                Transaction curr = group.get(i);

                long minutes =
                        Duration.between(
                                prev.getTime(),
                                curr.getTime())
                                .toMinutes();

                if (Math.abs(minutes) < 10
                        && !prev.getLocation()
                                .equals(curr.getLocation())) {

                    result.add(prev);
                    result.add(curr);
                }
            }
        }

        return result;
    }
}
```

Kết quả: Thuật toán được cải thiện từ **O(N²)** xuống **O(NlogN)** nhờ gom nhóm theo cardId và sắp xếp theo thời gian trước khi so sánh.
