# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector)

## 1. Mô tả ý đồ thiết kế quy trình 2 bước

Mục tiêu của quy trình là tận dụng AI theo mô hình "Sinh mã nguồn → Kiểm toán độc lập → Tối ưu lại".

* **Bước 1 (Code Generation):** AI sinh ra phiên bản đầu tiên của lớp FraudDetector đáp ứng đúng nghiệp vụ phát hiện giao dịch đáng ngờ.
* **Bước 2 (Performance Audit):** AI đóng vai trò chuyên gia tối ưu thuật toán, phân tích hiệu năng của mã nguồn ở Bước 1, tìm điểm nghẽn và đề xuất giải pháp cải thiện độ phức tạp từ O(N²) xuống O(NlogN).

Cách làm này giúp giảm nguy cơ chấp nhận ngay lời giải đầu tiên của AI mà không kiểm chứng chất lượng thuật toán.

---

# 2. Prompt sinh mã nguồn (Bước 1)

```text
Bạn là một Java Backend Developer chuyên phát triển hệ thống FinTech.

Hãy tạo lớp FraudDetector với phương thức:

public Set<Transaction> detectFraud(List<Transaction> transactions)

Yêu cầu nghiệp vụ:

1. Nếu một giao dịch có amount > 100000000 VND thì đánh dấu là đáng ngờ.

2. Nếu xuất hiện hai giao dịch liên tiếp trên cùng cardId:
   - Khác location.
   - Thực hiện trong vòng dưới 10 phút.
=> Cả hai giao dịch đều phải bị đánh dấu đáng ngờ.

Yêu cầu kỹ thuật:

- Sử dụng Java 8.
- Sử dụng LocalDateTime và Duration để tính khoảng cách thời gian.
- Xử lý các trường hợp:
  + transactions == null
  + transactions rỗng
  + cardId null
  + location null hoặc rỗng
  + timestamp null

Đầu ra:

- Trả về Set<Transaction> chứa các giao dịch đáng ngờ.
- Sinh đầy đủ mã nguồn Java.
- Giải thích ngắn gọn thuật toán sử dụng.
```

---

# 3. Prompt kiểm chứng chéo hiệu năng (Bước 2)

```text
Bạn là một Software Performance Auditor chuyên tối ưu thuật toán Java.

Hãy phân tích mã nguồn FraudDetector dưới đây.

Yêu cầu:

1. Xác định độ phức tạp thời gian hiện tại.
2. Chỉ ra điểm nghẽn hiệu năng khi số lượng giao dịch đạt 10.000 phần tử.
3. Phân tích vì sao thuật toán O(N²) không phù hợp cho hệ thống FinTech thực tế.
4. Đề xuất giải pháp tối ưu:
   - Gom nhóm giao dịch theo cardId.
   - Sắp xếp theo timestamp.
   - Chỉ so sánh các giao dịch lân cận trong cùng cardId.
5. Tối ưu thuật toán xuống O(NlogN).
6. Sinh lại mã nguồn Java hoàn chỉnh sau khi tối ưu.
7. So sánh độ phức tạp trước và sau tối ưu.

Đây là mã nguồn cần kiểm toán:

[Dán toàn bộ mã nguồn FraudDetector ở bước 1]
```

---

# 4. Minh chứng thực tế

## Lượt chat 1 - Sinh mã nguồn ban đầu

### Prompt

```text
[Prompt ở Bước 1]
```

### Phản hồi của AI

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class FraudDetector {

    public Set<Transaction> detectFraud(List<Transaction> transactions) {

        Set<Transaction> frauds = new HashSet<>();

        if (transactions == null || transactions.isEmpty()) {
            return frauds;
        }

        for (Transaction tx : transactions) {

            if (tx == null) {
                continue;
            }

            if (tx.getAmount() > 100000000) {
                frauds.add(tx);
            }
        }

        for (int i = 0; i < transactions.size(); i++) {

            Transaction t1 = transactions.get(i);

            if (t1 == null) {
                continue;
            }

            for (int j = i + 1; j < transactions.size(); j++) {

                Transaction t2 = transactions.get(j);

                if (t2 == null) {
                    continue;
                }

                if (!t1.getCardId().equals(t2.getCardId())) {
                    continue;
                }

                long minutes =
                        Math.abs(
                                Duration.between(
                                        t1.getTimestamp(),
                                        t2.getTimestamp())
                                        .toMinutes());

                if (minutes < 10
                        && !t1.getLocation()
                              .equals(t2.getLocation())) {

                    frauds.add(t1);
                    frauds.add(t2);
                }
            }
        }

        return frauds;
    }
}
```

### Giải thích của AI

```text
Thuật toán duyệt tất cả các cặp giao dịch để kiểm tra
điều kiện gian lận.

Độ phức tạp thời gian:

O(N²)
```

---

# Lượt chat 2 - Kiểm toán hiệu năng

### Prompt

```text
[Prompt ở Bước 2]
```

### Phản hồi của AI

```text
Phân tích hiệu năng:

Thuật toán hiện tại sử dụng hai vòng lặp lồng nhau.

Độ phức tạp:

O(N²)

Khi N = 10.000:

Số lần so sánh gần bằng:

10.000 × 10.000
=
100.000.000 lần

Điều này có thể làm hệ thống phản hồi chậm.

Điểm nghẽn:

- So sánh mọi cặp giao dịch.
- Không tận dụng cardId để thu hẹp phạm vi tìm kiếm.

Đề xuất:

1. Gom nhóm theo cardId.
2. Sắp xếp từng nhóm theo timestamp.
3. Chỉ kiểm tra các giao dịch liền kề.

Độ phức tạp mới:

O(NlogN)
```

---

# Mã nguồn tối ưu cuối cùng

```java
import java.time.Duration;
import java.util.*;
import java.util.stream.Collectors;

public class FraudDetector {

    public Set<Transaction> detectFraud(
            List<Transaction> transactions) {

        Set<Transaction> frauds = new HashSet<>();

        if (transactions == null || transactions.isEmpty()) {
            return frauds;
        }

        for (Transaction tx : transactions) {

            if (tx == null) {
                continue;
            }

            if (tx.getAmount() > 100000000) {
                frauds.add(tx);
            }
        }

        Map<String, List<Transaction>> grouped =
                transactions.stream()
                        .filter(Objects::nonNull)
                        .filter(t -> t.getCardId() != null)
                        .collect(Collectors.groupingBy(
                                Transaction::getCardId));

        for (List<Transaction> cardTransactions
                : grouped.values()) {

            cardTransactions.sort(
                    Comparator.comparing(
                            Transaction::getTimestamp));

            for (int i = 0;
                 i < cardTransactions.size() - 1;
                 i++) {

                Transaction current =
                        cardTransactions.get(i);

                Transaction next =
                        cardTransactions.get(i + 1);

                long minutes =
                        Duration.between(
                                current.getTimestamp(),
                                next.getTimestamp())
                                .toMinutes();

                if (minutes < 10
                        && !current.getLocation()
                              .equals(next.getLocation())) {

                    frauds.add(current);
                    frauds.add(next);
                }
            }
        }

        return frauds;
    }
}
```

## So sánh hiệu năng

| Phiên bản  | Độ phức tạp |
| ---------- | ----------- |
| Ban đầu    | O(N²)       |
| Sau tối ưu | O(NlogN)    |

### Kết luận

Quy trình 2 bước đã giúp:

* Sinh mã nguồn đúng nghiệp vụ.
* Phát hiện điểm nghẽn hiệu năng.
* Tối ưu thuật toán từ O(N²) xuống O(NlogN).
* Phù hợp với hệ thống FinTech có dữ liệu giao dịch lớn.
