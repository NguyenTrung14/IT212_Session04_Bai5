# BÀI 5: Thiết kế Fraud Transaction Detector

## 1. Ý đồ thiết kế quy trình hai bước

Quy trình tách hai vai trò AI để giảm nguy cơ một mô hình vừa sinh code vừa tự mặc định rằng lời giải của mình đã tối ưu:

1. **Bước 1 - Code Generation:** AI đóng vai Java Developer, ưu tiên chuyển đúng quy tắc nghiệp vụ thành mã nguồn, xử lý dữ liệu lỗi biên và tạo một phiên bản chạy được.
2. **Bước 2 - Performance Audit:** AI đổi vai thành chuyên gia tối ưu thuật toán độc lập, không mặc nhiên chấp nhận lời giải trước. AI phân tích độ phức tạp, tìm điểm nghẽn khi có 10.000 giao dịch, kiểm tra lại các biên nghiệp vụ và viết phiên bản tối ưu hơn.

Ở phiên bản cuối, giao dịch được gom theo `cardId`, từng nhóm được sắp xếp theo thời gian và chỉ các phần tử liền kề trong cùng nhóm được so sánh. Cách này vừa phản ánh đúng khái niệm "hai giao dịch liên tiếp trên cùng một thẻ", vừa giảm thời gian từ `O(N²)` xuống `O(N log N)`.

## 2. Prompt sinh mã nguồn - Bước 1

```text
[VAI TRÒ]
Bạn là Java Senior Developer đang xây dựng mô-đun cảnh báo gian lận cho ứng
dụng FinTech SmartCheck.

[MỤC TIÊU]
Hãy tạo lớp FraudDetector có phương thức:
public List<Transaction> detectFraud(List<Transaction> transactions)

Phương thức trả về các giao dịch bị đánh dấu đáng ngờ theo đúng quy tắc
nghiệp vụ dưới đây.

[NGỮ CẢNH VÀ QUY TẮC NGHIỆP VỤ]
1. Giao dịch có amountVnd > 100_000_000 phải được gắn cờ ngay lập tức.
   Giá trị đúng bằng 100_000_000 không thỏa mãn quy tắc này.
2. Sau khi xét thứ tự thời gian tăng dần cho từng cardId, nếu hai giao dịch
   liên tiếp của cùng thẻ có địa điểm khác nhau và chênh lệch thời gian nhỏ
   hơn 10 phút thì phải gắn cờ cả hai giao dịch.
3. "Liên tiếp" nghĩa là hai phần tử đứng cạnh nhau trong lịch sử của cùng
   cardId sau khi sắp xếp theo thời gian.

[MÔ HÌNH DỮ LIỆU]
Transaction gồm các trường:
- String transactionId
- String cardId
- long amountVnd
- String location
- LocalDateTime occurredAt

[RÀNG BUỘC]
1. Sử dụng Java 8 và Java Date Time API với LocalDateTime, Duration.
2. Nếu danh sách null hoặc rỗng, trả về danh sách rỗng.
3. Nếu một phần tử Transaction là null, bỏ qua phần tử đó.
4. Nếu cardId hoặc occurredAt bị thiếu, giao dịch đó không được tham gia
   quy tắc so sánh theo thẻ và thời gian, nhưng vẫn phải được xét quy tắc
   số tiền lớn.
5. Nếu location của một trong hai giao dịch bị null, rỗng hoặc chỉ có
   khoảng trắng, bỏ qua quy tắc khác vị trí cho cặp đó; không được phát sinh
   NullPointerException.
6. So sánh location sau khi trim và không phân biệt chữ hoa/chữ thường.
7. Mỗi giao dịch chỉ xuất hiện tối đa một lần trong kết quả, kể cả khi thỏa
   mãn nhiều quy tắc.
8. Không thay đổi thứ tự hoặc nội dung danh sách đầu vào. Kết quả phải theo
   thứ tự của danh sách đầu vào.
9. Nếu hai giao dịch cách nhau đúng 10 phút thì không gắn cờ theo quy tắc
   vị trí; chỉ chênh lệch nhỏ hơn 10 phút mới hợp lệ.
10. Giả định mọi LocalDateTime đã được chuẩn hóa về cùng múi giờ nghiệp vụ.

[ĐỊNH DẠNG ĐẦU RA]
1. Nêu ngắn gọn cách tiếp cận.
2. Cung cấp đầy đủ Transaction.java và FraudDetector.java trong khối code.
3. Phân tích độ phức tạp thời gian và bộ nhớ.
4. Không dùng thư viện bên ngoài Java Standard Library.
```

## 3. Prompt kiểm chứng hiệu năng - Bước 2

```text
[VAI TRÒ]
Bạn là Performance Engineer và Security Code Auditor độc lập. Hãy phản biện
mã FraudDetector ở phản hồi trước, không mặc định rằng thuật toán hiện tại
đúng hoặc đã tối ưu.

[MỤC TIÊU]
Đánh giá khả năng xử lý 10.000 giao dịch, tìm mọi vòng lặp hoặc thao tác gây
độ phức tạp O(N^2), kiểm tra lại tính đúng đắn của các quy tắc gian lận và
viết phiên bản tối ưu có độ phức tạp thời gian O(N log N).

[YÊU CẦU KIỂM TOÁN]
1. Chỉ rõ dòng/khối logic gây điểm nghẽn và giải thích dữ liệu nào tạo ra
   trường hợp xấu nhất.
2. Kiểm tra các biên: danh sách null/rỗng, phần tử null, thiếu cardId,
   occurredAt/location, số tiền bằng hoặc lớn hơn ngưỡng, khoảng cách đúng
   10 phút, nhiều quy tắc cùng gắn cờ một giao dịch và hai giao dịch cùng
   thời điểm.
3. Xác nhận code chỉ so sánh hai giao dịch liền kề theo thời gian trong cùng
   một cardId, không so sánh mọi cặp của thẻ.
4. Tối ưu bằng cách gom nhóm theo cardId, sắp xếp từng nhóm theo occurredAt,
   rồi chỉ duyệt các cặp liền kề.
5. Dùng boolean theo chỉ số gốc hoặc cơ chế tương đương để loại trùng kết quả
   và giữ đúng thứ tự danh sách đầu vào.
6. Không thay đổi dữ liệu đầu vào và tiếp tục dùng Java 8 LocalDateTime,
   Duration cùng Java Standard Library.
7. Phân tích riêng chi phí gom nhóm, sắp xếp, quét cặp liền kề và bộ nhớ.
8. Nêu giới hạn của LocalDateTime về múi giờ, nhưng giữ giả định dữ liệu đã
   được chuẩn hóa về cùng múi giờ theo hợp đồng đầu vào.

[ĐỊNH DẠNG ĐẦU RA]
Trả lời theo thứ tự:
1. Kết luận kiểm toán.
2. Danh sách lỗi/rủi ro và đề xuất tối ưu.
3. Transaction.java và FraudDetector.java hoàn chỉnh sau tối ưu.
4. Chứng minh độ phức tạp O(N log N) và nêu độ phức tạp bộ nhớ.
```

## 4. Minh chứng thực tế: Text log hai lượt chat

> Log dưới đây ghi lại đầy đủ một lần chạy bằng LLM tương đương. Hai lượt được thực hiện trong cùng cuộc hội thoại để lượt kiểm toán có thể đọc trực tiếp mã nguồn của lượt sinh code.

````markdown
### LƯỢT CHAT 1 - SINH MÃ NGUỒN

**Người dùng:**

[VAI TRÒ]
Bạn là Java Senior Developer đang xây dựng mô-đun cảnh báo gian lận cho ứng dụng FinTech SmartCheck.

[MỤC TIÊU]
Hãy tạo lớp FraudDetector có phương thức `public List<Transaction> detectFraud(List<Transaction> transactions)`.

[QUY TẮC]
- Giao dịch có `amountVnd > 100_000_000` bị gắn cờ ngay.
- Sau khi xét theo thời gian tăng dần của từng `cardId`, nếu hai giao dịch liên tiếp có địa điểm khác nhau và cách nhau dưới 10 phút thì gắn cờ cả hai.
- Transaction gồm `transactionId`, `cardId`, `amountVnd`, `location`, `occurredAt` kiểu `LocalDateTime`.

[RÀNG BUỘC]
Sử dụng Java 8 `LocalDateTime` và `Duration`. Danh sách null/rỗng trả về danh sách rỗng. Bỏ qua phần tử null. Thiếu `cardId` hoặc `occurredAt` thì chỉ xét quy tắc số tiền. Thiếu `location` thì không xét quy tắc khác vị trí. So sánh địa điểm sau khi trim và không phân biệt hoa thường. Không lặp giao dịch trong kết quả, không sửa đầu vào và giữ thứ tự đầu vào. Đúng 10 phút không bị gắn cờ. Giả định thời gian cùng múi giờ nghiệp vụ.

[ĐẦU RA]
Cung cấp `Transaction.java`, `FraudDetector.java` hoàn chỉnh và phân tích độ phức tạp.

**AI:**

Cách tiếp cận ban đầu là đánh dấu giao dịch giá trị lớn trong một lượt duyệt. Sau đó, tôi tạo một bản sao có gắn chỉ số gốc, sắp xếp theo thời gian và với mỗi giao dịch sẽ tìm về phía sau để lấy giao dịch kế tiếp của cùng `cardId`. Mảng `boolean` giúp loại trùng và khôi phục thứ tự đầu vào.

```java
// Transaction.java
import java.time.LocalDateTime;

public class Transaction {
    private final String transactionId;
    private final String cardId;
    private final long amountVnd;
    private final String location;
    private final LocalDateTime occurredAt;

    public Transaction(String transactionId, String cardId, long amountVnd,
                       String location, LocalDateTime occurredAt) {
        this.transactionId = transactionId;
        this.cardId = cardId;
        this.amountVnd = amountVnd;
        this.location = location;
        this.occurredAt = occurredAt;
    }

    public String getTransactionId() {
        return transactionId;
    }

    public String getCardId() {
        return cardId;
    }

    public long getAmountVnd() {
        return amountVnd;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getOccurredAt() {
        return occurredAt;
    }
}
```

```java
// FraudDetector.java - phiên bản đầu tiên
import java.time.Duration;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import java.util.Locale;

public class FraudDetector {
    private static final long HIGH_VALUE_THRESHOLD = 100_000_000L;
    private static final Duration LOCATION_WINDOW = Duration.ofMinutes(10);

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        boolean[] flagged = new boolean[transactions.size()];
        List<IndexedTransaction> timeline = new ArrayList<>();

        for (int i = 0; i < transactions.size(); i++) {
            Transaction transaction = transactions.get(i);
            if (transaction == null) {
                continue;
            }

            if (transaction.getAmountVnd() > HIGH_VALUE_THRESHOLD) {
                flagged[i] = true;
            }

            if (hasText(transaction.getCardId())
                    && transaction.getOccurredAt() != null) {
                timeline.add(new IndexedTransaction(i, transaction));
            }
        }

        timeline.sort(Comparator
                .comparing((IndexedTransaction item) ->
                        item.transaction.getOccurredAt())
                .thenComparingInt(item -> item.originalIndex));

        for (int i = 0; i < timeline.size(); i++) {
            IndexedTransaction current = timeline.get(i);

            for (int j = i + 1; j < timeline.size(); j++) {
                IndexedTransaction candidate = timeline.get(j);

                if (sameCard(current.transaction, candidate.transaction)) {
                    if (isImpossibleTravelPair(
                            current.transaction, candidate.transaction)) {
                        flagged[current.originalIndex] = true;
                        flagged[candidate.originalIndex] = true;
                    }

                    break;
                }
            }
        }

        List<Transaction> result = new ArrayList<>();
        for (int i = 0; i < transactions.size(); i++) {
            if (flagged[i] && transactions.get(i) != null) {
                result.add(transactions.get(i));
            }
        }

        return result;
    }

    private boolean sameCard(Transaction first, Transaction second) {
        return normalize(first.getCardId())
                .equals(normalize(second.getCardId()));
    }

    private boolean isImpossibleTravelPair(
            Transaction first, Transaction second) {
        if (!hasText(first.getLocation()) || !hasText(second.getLocation())) {
            return false;
        }

        if (normalize(first.getLocation())
                .equals(normalize(second.getLocation()))) {
            return false;
        }

        Duration difference = Duration.between(
                first.getOccurredAt(), second.getOccurredAt());
        return !difference.isNegative()
                && difference.compareTo(LOCATION_WINDOW) < 0;
    }

    private boolean hasText(String value) {
        return value != null && !value.trim().isEmpty();
    }

    private String normalize(String value) {
        return value.trim().toLowerCase(Locale.ROOT);
    }

    private static class IndexedTransaction {
        private final int originalIndex;
        private final Transaction transaction;

        private IndexedTransaction(int originalIndex,
                                   Transaction transaction) {
            this.originalIndex = originalIndex;
            this.transaction = transaction;
        }
    }
}
```

Sắp xếp tốn `O(N log N)`. Tuy nhiên, với mỗi phần tử, vòng lặp bên trong có thể quét phần lớn phần còn lại để tìm giao dịch tiếp theo cùng thẻ. Vì vậy, thời gian trường hợp xấu nhất là `O(N²)`. Mảng đánh dấu và bản sao timeline sử dụng `O(N)` bộ nhớ.

---

### LƯỢT CHAT 2 - KIỂM TOÁN VÀ TỐI ƯU

**Người dùng:**

Bạn là Performance Engineer và Security Code Auditor độc lập. Hãy kiểm toán mã `FraudDetector` ở phản hồi trước cho đầu vào 10.000 phần tử.

Hãy chỉ rõ điểm nghẽn `O(N²)` và dữ liệu tạo trường hợp xấu nhất; kiểm tra lại các biên null/rỗng, thiếu dữ liệu, ngưỡng đúng 100 triệu, đúng 10 phút, cùng thời điểm và loại trùng. Sau đó tối ưu bằng cách gom theo `cardId`, sắp xếp từng nhóm theo `occurredAt` và chỉ so sánh cặp liền kề. Giữ Java 8, `LocalDateTime`, `Duration`, không sửa đầu vào, giữ thứ tự đầu vào và phân tích chứng minh `O(N log N)`. Nêu cả giới hạn múi giờ của `LocalDateTime`.

**AI:**

#### Kết luận kiểm toán

Phiên bản đầu đúng các biên nghiệp vụ đã nêu, nhưng chưa đạt yêu cầu hiệu năng. Điểm nghẽn nằm ở hai vòng lặp trên `timeline`: với mỗi giao dịch tại vị trí `i`, code quét từ `i + 1` đến khi tìm thấy cùng `cardId`. Nếu có rất nhiều thẻ khác nhau hoặc lần xuất hiện tiếp theo của mỗi thẻ nằm xa trong timeline, tổng số phép so sánh tiến gần `N(N - 1) / 2`, tức `O(N²)`. Với 10.000 phần tử, số phép so sánh có thể lên tới hàng chục triệu.

#### Lỗi, rủi ro và đề xuất

1. Việc sắp xếp toàn bộ timeline theo thời gian là đúng nhưng không loại bỏ bước tìm tuyến tính giao dịch kế tiếp cùng thẻ.
2. Cần gom nhóm bằng `Map<String, List<IndexedTransaction>>`. Khi đó, hai giao dịch đứng cạnh nhau trong một nhóm đã chính là hai giao dịch liên tiếp của thẻ.
3. Giao dịch thiếu location vẫn phải nằm trong nhóm. Nó ngăn hai giao dịch ở hai phía bị coi nhầm là liên tiếp, nhưng cặp chứa nó sẽ không được xét khác vị trí.
4. Điều kiện số tiền phải là `> 100_000_000`, không phải `>=`. Điều kiện thời gian phải dùng `compareTo(Duration.ofMinutes(10)) < 0`, nên đúng 10 phút không bị gắn cờ.
5. `boolean[]` theo chỉ số gốc xử lý tốt trường hợp một giao dịch thỏa nhiều quy tắc và giữ nguyên thứ tự kết quả.
6. Với hai giao dịch cùng thời điểm, chỉ số đầu vào được dùng làm tiêu chí phụ để tạo thứ tự xác định; chênh lệch bằng 0 vẫn nhỏ hơn 10 phút.
7. `LocalDateTime` không chứa múi giờ hoặc độ lệch UTC. Nếu dữ liệu đến từ nhiều múi giờ mà chưa chuẩn hóa, phép trừ có thể sai. Theo hợp đồng hiện tại, mọi thời điểm phải được chuẩn hóa về cùng múi giờ nghiệp vụ. Hệ thống thực tế nên cân nhắc lưu `Instant` hoặc `OffsetDateTime`.

#### Mã nguồn sau tối ưu

`Transaction.java` không cần thay đổi:

```java
// Transaction.java
import java.time.LocalDateTime;

public class Transaction {
    private final String transactionId;
    private final String cardId;
    private final long amountVnd;
    private final String location;
    private final LocalDateTime occurredAt;

    public Transaction(String transactionId, String cardId, long amountVnd,
                       String location, LocalDateTime occurredAt) {
        this.transactionId = transactionId;
        this.cardId = cardId;
        this.amountVnd = amountVnd;
        this.location = location;
        this.occurredAt = occurredAt;
    }

    public String getTransactionId() {
        return transactionId;
    }

    public String getCardId() {
        return cardId;
    }

    public long getAmountVnd() {
        return amountVnd;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getOccurredAt() {
        return occurredAt;
    }
}
```

```java
// FraudDetector.java - phiên bản tối ưu
import java.time.Duration;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Locale;
import java.util.Map;

public class FraudDetector {
    private static final long HIGH_VALUE_THRESHOLD = 100_000_000L;
    private static final Duration LOCATION_WINDOW = Duration.ofMinutes(10);

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        boolean[] flagged = new boolean[transactions.size()];
        Map<String, List<IndexedTransaction>> transactionsByCard =
                new HashMap<>();

        for (int i = 0; i < transactions.size(); i++) {
            Transaction transaction = transactions.get(i);
            if (transaction == null) {
                continue;
            }

            if (transaction.getAmountVnd() > HIGH_VALUE_THRESHOLD) {
                flagged[i] = true;
            }

            if (hasText(transaction.getCardId())
                    && transaction.getOccurredAt() != null) {
                String cardKey = normalize(transaction.getCardId());
                transactionsByCard
                        .computeIfAbsent(cardKey, key -> new ArrayList<>())
                        .add(new IndexedTransaction(i, transaction));
            }
        }

        Comparator<IndexedTransaction> chronologicalOrder = Comparator
                .comparing((IndexedTransaction item) ->
                        item.transaction.getOccurredAt())
                .thenComparingInt(item -> item.originalIndex);

        for (List<IndexedTransaction> cardTransactions
                : transactionsByCard.values()) {
            cardTransactions.sort(chronologicalOrder);

            for (int i = 1; i < cardTransactions.size(); i++) {
                IndexedTransaction previous = cardTransactions.get(i - 1);
                IndexedTransaction current = cardTransactions.get(i);

                if (isImpossibleTravelPair(
                        previous.transaction, current.transaction)) {
                    flagged[previous.originalIndex] = true;
                    flagged[current.originalIndex] = true;
                }
            }
        }

        List<Transaction> result = new ArrayList<>();
        for (int i = 0; i < transactions.size(); i++) {
            if (flagged[i] && transactions.get(i) != null) {
                result.add(transactions.get(i));
            }
        }

        return result;
    }

    private boolean isImpossibleTravelPair(
            Transaction first, Transaction second) {
        if (!hasText(first.getLocation()) || !hasText(second.getLocation())) {
            return false;
        }

        if (normalize(first.getLocation())
                .equals(normalize(second.getLocation()))) {
            return false;
        }

        Duration difference = Duration.between(
                first.getOccurredAt(), second.getOccurredAt());
        return !difference.isNegative()
                && difference.compareTo(LOCATION_WINDOW) < 0;
    }

    private boolean hasText(String value) {
        return value != null && !value.trim().isEmpty();
    }

    private String normalize(String value) {
        return value.trim().toLowerCase(Locale.ROOT);
    }

    private static class IndexedTransaction {
        private final int originalIndex;
        private final Transaction transaction;

        private IndexedTransaction(int originalIndex,
                                   Transaction transaction) {
            this.originalIndex = originalIndex;
            this.transaction = transaction;
        }
    }
}
```

#### Chứng minh độ phức tạp

- Duyệt đầu vào, đánh dấu số tiền lớn và gom nhóm: `O(N)` thời gian.
- Với nhóm thẻ có `k` giao dịch, sắp xếp tốn `O(k log k)`. Tổng trên mọi nhóm không vượt quá `O(N log N)`.
- Quét các cặp liền kề trong mọi nhóm: tổng cộng `O(N)`.
- Tạo kết quả theo thứ tự đầu vào: `O(N)`.

Do đó, độ phức tạp thời gian tổng thể là `O(N log N)`. Map, các danh sách nhóm, mảng đánh dấu và kết quả sử dụng `O(N)` bộ nhớ phụ. Thuật toán không sửa danh sách hoặc đối tượng đầu vào.
````

## 5. Kết luận

Quy trình hai bước tạo ra sự phân tách rõ giữa **đúng nghiệp vụ** và **đủ hiệu năng**. Lượt đầu cung cấp một baseline có thể kiểm tra nhưng còn điểm nghẽn `O(N²)`. Lượt kiểm toán tìm đúng nguyên nhân, giữ nguyên các biên bảo mật và thay bước tìm giao dịch kế tiếp bằng gom nhóm, sắp xếp, quét lân cận. Phiên bản cuối đạt `O(N log N)` thời gian và `O(N)` bộ nhớ, phù hợp hơn với danh sách 10.000 giao dịch.
