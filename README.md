# BÀI 5: Thiết kế quy trình và Prompt kiểm tra giao dịch đáng ngờ

## 1. Ý đồ thiết kế quy trình hai bước

Quy trình được chia thành hai lượt chat có mục tiêu khác nhau:

- **Bước 1 - Sinh mã nguồn:** Cung cấp đầy đủ quy tắc nghiệp vụ, mô hình dữ liệu, đầu vào, đầu ra và các trường hợp biên để AI tạo được phiên bản `FraudDetector` chạy đúng chức năng.
- **Bước 2 - Kiểm toán chéo:** Đưa toàn bộ mã của Bước 1 cho một vai trò AI khác để phân tích độ phức tạp, phát hiện điểm nghẽn và tối ưu bằng cách gom nhóm theo `cardId`, sắp xếp theo thời gian rồi chỉ so sánh các giao dịch lân cận.

Cách tách hai bước giúp việc đánh giá rõ ràng hơn. Bước đầu tập trung vào tính đúng của nghiệp vụ, còn bước sau tập trung vào khả năng mở rộng và đồng thời kiểm tra lại các lỗi logic mà lượt sinh mã đầu tiên có thể bỏ sót.

## 2. Bước 1: Prompt sinh mã nguồn và log chat thực tế

````text
Người dùng:
Bạn hãy đóng vai trò là một kỹ sư Java phụ trách xây dựng chức năng cảnh báo bảo mật cho ứng dụng FinTech SmartCheck.

Mục tiêu:
Tạo một lớp FraudDetector có phương thức:

List<Transaction> detectFraud(List<Transaction> transactions)

Quy tắc nghiệp vụ:
1. Giao dịch có amountVnd lớn hơn 100.000.000 VND phải được gắn cờ đáng ngờ ngay lập tức.
2. Nếu có hai giao dịch liên tiếp trên cùng một cardId, được thực hiện tại hai địa điểm khác nhau trong khoảng thời gian nhỏ hơn 10 phút, cả hai giao dịch phải được gắn cờ.

Mô hình Transaction cần có các trường:
- String transactionId
- String cardId
- long amountVnd
- String location
- LocalDateTime timestamp

Ràng buộc:
1. Sử dụng Java 8 và Java Date Time API với LocalDateTime, Duration.
2. Phương thức nhận List<Transaction> và trả về danh sách các đối tượng Transaction đáng ngờ.
3. Không trả về một giao dịch nhiều lần nếu giao dịch vi phạm nhiều quy tắc.
4. Giữ thứ tự của các giao dịch theo danh sách đầu vào trong kết quả.
5. Danh sách đầu vào null hoặc rỗng phải trả về danh sách rỗng.
6. Bỏ qua phần tử Transaction null.
7. Giao dịch thiếu cardId, timestamp hoặc location không được dùng cho quy tắc so sánh vị trí, nhưng vẫn phải được kiểm tra quy tắc số tiền lớn.
8. Hai địa điểm chỉ được xem là khác nhau sau khi loại bỏ khoảng trắng thừa và so sánh không phân biệt chữ hoa, chữ thường.
9. Cung cấp mã nguồn Java hoàn chỉnh, có thể biên dịch trong một file FraudDetector.java.
10. Giải thích ngắn cách hoạt động và độ phức tạp thời gian.

Định dạng đầu ra:
- Phần phân tích ngắn bằng tiếng Việt.
- Một khối mã Java hoàn chỉnh.
- Phần đánh giá độ phức tạp.

AI:
Giải pháp duyệt danh sách để kiểm tra quy tắc giá trị lớn, sau đó so sánh từng cặp giao dịch để tìm các giao dịch cùng thẻ, khác vị trí và cách nhau dưới 10 phút. LinkedHashSet được dùng để tránh kết quả trùng lặp và giữ thứ tự thêm vào. Cuối cùng, phương thức duyệt lại đầu vào để bảo đảm danh sách trả về có đúng thứ tự ban đầu.

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class FraudDetector {
    private static final long LARGE_AMOUNT_THRESHOLD = 100_000_000L;
    private static final long MAX_LOCATION_GAP_MINUTES = 10L;

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        Set<Integer> suspiciousIndexes = new LinkedHashSet<>();

        for (int i = 0; i < transactions.size(); i++) {
            Transaction transaction = transactions.get(i);
            if (transaction != null
                    && transaction.getAmountVnd() > LARGE_AMOUNT_THRESHOLD) {
                suspiciousIndexes.add(i);
            }
        }

        for (int i = 0; i < transactions.size(); i++) {
            Transaction first = transactions.get(i);
            if (!hasComparisonData(first)) {
                continue;
            }

            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction second = transactions.get(j);
                if (!hasComparisonData(second)) {
                    continue;
                }

                if (!first.getCardId().equals(second.getCardId())) {
                    continue;
                }

                long minutes = Math.abs(Duration.between(
                        first.getTimestamp(),
                        second.getTimestamp()).toMinutes());

                boolean differentLocations = !normalize(first.getLocation())
                        .equals(normalize(second.getLocation()));

                if (minutes < MAX_LOCATION_GAP_MINUTES && differentLocations) {
                    suspiciousIndexes.add(i);
                    suspiciousIndexes.add(j);
                }
            }
        }

        List<Transaction> result = new ArrayList<>();
        for (int i = 0; i < transactions.size(); i++) {
            if (suspiciousIndexes.contains(i) && transactions.get(i) != null) {
                result.add(transactions.get(i));
            }
        }

        return result;
    }

    private boolean hasComparisonData(Transaction transaction) {
        return transaction != null
                && hasText(transaction.getCardId())
                && hasText(transaction.getLocation())
                && transaction.getTimestamp() != null;
    }

    private boolean hasText(String value) {
        return value != null && !value.trim().isEmpty();
    }

    private String normalize(String value) {
        return value.trim().toLowerCase();
    }

    public static class Transaction {
        private final String transactionId;
        private final String cardId;
        private final long amountVnd;
        private final String location;
        private final LocalDateTime timestamp;

        public Transaction(
                String transactionId,
                String cardId,
                long amountVnd,
                String location,
                LocalDateTime timestamp) {
            this.transactionId = transactionId;
            this.cardId = cardId;
            this.amountVnd = amountVnd;
            this.location = location;
            this.timestamp = timestamp;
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

        public LocalDateTime getTimestamp() {
            return timestamp;
        }
    }
}
```

Vòng lặp kiểm tra số tiền có độ phức tạp O(N). Phần so sánh từng cặp có hai vòng lặp lồng nhau nên có độ phức tạp O(N^2). Bộ nhớ phụ dùng để lưu các chỉ số đáng ngờ có thể tăng đến O(N).
````

## 3. Nhận xét kết quả Bước 1

Mã ở lượt đầu đã xử lý các trường hợp `null`, dữ liệu địa điểm bị thiếu, loại bỏ kết quả trùng và giữ thứ tự đầu vào. Tuy nhiên, hai vòng lặp so sánh từng cặp làm thời gian tăng theo O(N^2). Với 10.000 giao dịch, số cặp tối đa có thể xấp xỉ 50 triệu.

Ngoài vấn đề hiệu năng, việc so sánh mọi cặp cùng thẻ còn rộng hơn quy tắc "hai giao dịch liên tiếp". Nếu một thẻ có ba giao dịch gần nhau, mã có thể so sánh cả giao dịch thứ nhất với giao dịch thứ ba dù giữa chúng còn một giao dịch khác. Đây là điểm cần được kiểm toán lại ở lượt thứ hai.

## 4. Bước 2: Prompt kiểm chứng chéo hiệu năng và log chat thực tế

````text
Người dùng:
Bạn hãy đóng vai trò là chuyên gia tối ưu thuật toán và kiểm toán hiệu năng Java.

Tôi có mã FraudDetector được AI sinh ở lượt trước. Khi số lượng giao dịch đạt 10.000 phần tử, phần so sánh hai vòng lặp O(N^2) có thể trở thành điểm nghẽn:

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class FraudDetector {
    private static final long LARGE_AMOUNT_THRESHOLD = 100_000_000L;
    private static final long MAX_LOCATION_GAP_MINUTES = 10L;

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        Set<Integer> suspiciousIndexes = new LinkedHashSet<>();

        for (int i = 0; i < transactions.size(); i++) {
            Transaction transaction = transactions.get(i);
            if (transaction != null
                    && transaction.getAmountVnd() > LARGE_AMOUNT_THRESHOLD) {
                suspiciousIndexes.add(i);
            }
        }

        for (int i = 0; i < transactions.size(); i++) {
            Transaction first = transactions.get(i);
            if (!hasComparisonData(first)) {
                continue;
            }

            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction second = transactions.get(j);
                if (!hasComparisonData(second)) {
                    continue;
                }

                if (!first.getCardId().equals(second.getCardId())) {
                    continue;
                }

                long minutes = Math.abs(Duration.between(
                        first.getTimestamp(),
                        second.getTimestamp()).toMinutes());

                boolean differentLocations = !normalize(first.getLocation())
                        .equals(normalize(second.getLocation()));

                if (minutes < MAX_LOCATION_GAP_MINUTES && differentLocations) {
                    suspiciousIndexes.add(i);
                    suspiciousIndexes.add(j);
                }
            }
        }

        List<Transaction> result = new ArrayList<>();
        for (int i = 0; i < transactions.size(); i++) {
            if (suspiciousIndexes.contains(i) && transactions.get(i) != null) {
                result.add(transactions.get(i));
            }
        }

        return result;
    }

    private boolean hasComparisonData(Transaction transaction) {
        return transaction != null
                && hasText(transaction.getCardId())
                && hasText(transaction.getLocation())
                && transaction.getTimestamp() != null;
    }

    private boolean hasText(String value) {
        return value != null && !value.trim().isEmpty();
    }

    private String normalize(String value) {
        return value.trim().toLowerCase();
    }

    public static class Transaction {
        private final String transactionId;
        private final String cardId;
        private final long amountVnd;
        private final String location;
        private final LocalDateTime timestamp;

        public Transaction(
                String transactionId,
                String cardId,
                long amountVnd,
                String location,
                LocalDateTime timestamp) {
            this.transactionId = transactionId;
            this.cardId = cardId;
            this.amountVnd = amountVnd;
            this.location = location;
            this.timestamp = timestamp;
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

        public LocalDateTime getTimestamp() {
            return timestamp;
        }
    }
}
```

Yêu cầu kiểm toán:
1. Phân tích điểm nghẽn hiệu năng và độ phức tạp của mã hiện tại.
2. Kiểm tra xem mã có thực sự chỉ so sánh hai giao dịch liên tiếp theo thời gian trên cùng một cardId hay không.
3. Tối ưu bằng cách duyệt một lần để kiểm tra số tiền và gom nhóm giao dịch hợp lệ theo cardId.
4. Sắp xếp từng nhóm theo timestamp, sau đó chỉ so sánh hai phần tử lân cận.
5. Đưa độ phức tạp tổng thể về O(N log N) và nêu rõ độ phức tạp không gian.
6. Giữ nguyên chữ ký detectFraud, mô hình Transaction, các quy tắc null, thiếu dữ liệu, chống trùng và thứ tự kết quả theo đầu vào.
7. Khoảng thời gian phải nhỏ hơn chính xác 10 phút, không phải nhỏ hơn hoặc bằng.
8. Mã phải tương thích Java 8 và có thể biên dịch trong một file FraudDetector.java.

Định dạng đầu ra:
- Phân tích điểm nghẽn và lỗi logic bằng tiếng Việt.
- Mô tả thuật toán tối ưu.
- Mã Java hoàn chỉnh.
- Kết luận độ phức tạp thời gian và không gian.

AI:
Phân tích điểm nghẽn:

Mã hiện tại kiểm tra mọi cặp giao dịch bằng hai vòng lặp lồng nhau. Trong trường hợp xấu nhất, số lần so sánh là N(N - 1) / 2 nên độ phức tạp thời gian là O(N^2). Với 10.000 phần tử, số phép so sánh có thể xấp xỉ 50 triệu.

Mã cũng chưa bám sát từ "liên tiếp" trong quy tắc nghiệp vụ. Nó so sánh mọi cặp có cùng cardId, nên có thể gắn cờ giao dịch thứ nhất và thứ ba dù giao dịch thứ hai nằm giữa chúng theo thời gian.

Thuật toán tối ưu:

1. Duyệt danh sách một lần để đánh dấu giao dịch trên 100.000.000 VND.
2. Trong cùng lượt duyệt, gom các giao dịch có cardId và timestamp hợp lệ vào Map theo cardId.
3. Sắp xếp từng nhóm theo timestamp; nếu hai giao dịch có cùng timestamp thì dùng chỉ số ban đầu để tạo thứ tự ổn định.
4. Chỉ so sánh từng cặp lân cận trong mỗi nhóm. Đây chính là hai giao dịch liên tiếp của cùng một thẻ.
5. Dùng tập hợp chỉ số để tránh trùng và duyệt lại đầu vào để giữ thứ tự kết quả.

Mã Java hoàn chỉnh:

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.Set;

public class FraudDetector {
    private static final long LARGE_AMOUNT_THRESHOLD = 100_000_000L;
    private static final Duration MAX_LOCATION_GAP = Duration.ofMinutes(10);

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        List<Transaction> input = new ArrayList<>(transactions);
        Set<Integer> suspiciousIndexes = new HashSet<>();
        Map<String, List<IndexedTransaction>> transactionsByCard =
                new HashMap<>();

        for (int i = 0; i < input.size(); i++) {
            Transaction transaction = input.get(i);
            if (transaction == null) {
                continue;
            }

            if (transaction.getAmountVnd() > LARGE_AMOUNT_THRESHOLD) {
                suspiciousIndexes.add(i);
            }

            if (hasText(transaction.getCardId())
                    && transaction.getTimestamp() != null) {
                transactionsByCard
                        .computeIfAbsent(
                                transaction.getCardId(),
                                key -> new ArrayList<>())
                        .add(new IndexedTransaction(i, transaction));
            }
        }

        Comparator<IndexedTransaction> chronologicalOrder =
                Comparator.comparing(
                                (IndexedTransaction item) ->
                                        item.transaction.getTimestamp())
                        .thenComparingInt(item -> item.index);

        for (List<IndexedTransaction> cardTransactions
                : transactionsByCard.values()) {
            cardTransactions.sort(chronologicalOrder);

            for (int i = 1; i < cardTransactions.size(); i++) {
                IndexedTransaction previous = cardTransactions.get(i - 1);
                IndexedTransaction current = cardTransactions.get(i);

                if (!hasText(previous.transaction.getLocation())
                        || !hasText(current.transaction.getLocation())) {
                    continue;
                }

                Duration gap = Duration.between(
                        previous.transaction.getTimestamp(),
                        current.transaction.getTimestamp());

                boolean underTenMinutes =
                        gap.compareTo(MAX_LOCATION_GAP) < 0;
                boolean differentLocations =
                        !normalize(previous.transaction.getLocation())
                                .equals(normalize(
                                        current.transaction.getLocation()));

                if (underTenMinutes && differentLocations) {
                    suspiciousIndexes.add(previous.index);
                    suspiciousIndexes.add(current.index);
                }
            }
        }

        List<Transaction> result = new ArrayList<>();
        for (int i = 0; i < input.size(); i++) {
            Transaction transaction = input.get(i);
            if (transaction != null && suspiciousIndexes.contains(i)) {
                result.add(transaction);
            }
        }

        return result;
    }

    private static boolean hasText(String value) {
        return value != null && !value.trim().isEmpty();
    }

    private static String normalize(String value) {
        return value.trim().toLowerCase(Locale.ROOT);
    }

    private static class IndexedTransaction {
        private final int index;
        private final Transaction transaction;

        private IndexedTransaction(int index, Transaction transaction) {
            this.index = index;
            this.transaction = transaction;
        }
    }

    public static class Transaction {
        private final String transactionId;
        private final String cardId;
        private final long amountVnd;
        private final String location;
        private final LocalDateTime timestamp;

        public Transaction(
                String transactionId,
                String cardId,
                long amountVnd,
                String location,
                LocalDateTime timestamp) {
            this.transactionId = transactionId;
            this.cardId = cardId;
            this.amountVnd = amountVnd;
            this.location = location;
            this.timestamp = timestamp;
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

        public LocalDateTime getTimestamp() {
            return timestamp;
        }
    }
}
```

Đánh giá độ phức tạp:

- Duyệt và gom nhóm: O(N).
- Tổng chi phí sắp xếp các nhóm: tối đa O(N log N).
- So sánh các cặp lân cận và tạo kết quả: O(N).
- Tổng thời gian: O(N log N).
- Không gian phụ: O(N) cho Map, các danh sách nhóm và tập hợp chỉ số.
````

## 5. Mã nguồn tối ưu cuối cùng

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.Set;

public class FraudDetector {
    private static final long LARGE_AMOUNT_THRESHOLD = 100_000_000L;
    private static final Duration MAX_LOCATION_GAP = Duration.ofMinutes(10);

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        List<Transaction> input = new ArrayList<>(transactions);
        Set<Integer> suspiciousIndexes = new HashSet<>();
        Map<String, List<IndexedTransaction>> transactionsByCard =
                new HashMap<>();

        for (int i = 0; i < input.size(); i++) {
            Transaction transaction = input.get(i);
            if (transaction == null) {
                continue;
            }

            if (transaction.getAmountVnd() > LARGE_AMOUNT_THRESHOLD) {
                suspiciousIndexes.add(i);
            }

            if (hasText(transaction.getCardId())
                    && transaction.getTimestamp() != null) {
                transactionsByCard
                        .computeIfAbsent(
                                transaction.getCardId(),
                                key -> new ArrayList<>())
                        .add(new IndexedTransaction(i, transaction));
            }
        }

        Comparator<IndexedTransaction> chronologicalOrder =
                Comparator.comparing(
                                (IndexedTransaction item) ->
                                        item.transaction.getTimestamp())
                        .thenComparingInt(item -> item.index);

        for (List<IndexedTransaction> cardTransactions
                : transactionsByCard.values()) {
            cardTransactions.sort(chronologicalOrder);

            for (int i = 1; i < cardTransactions.size(); i++) {
                IndexedTransaction previous = cardTransactions.get(i - 1);
                IndexedTransaction current = cardTransactions.get(i);

                if (!hasText(previous.transaction.getLocation())
                        || !hasText(current.transaction.getLocation())) {
                    continue;
                }

                Duration gap = Duration.between(
                        previous.transaction.getTimestamp(),
                        current.transaction.getTimestamp());

                boolean underTenMinutes =
                        gap.compareTo(MAX_LOCATION_GAP) < 0;
                boolean differentLocations =
                        !normalize(previous.transaction.getLocation())
                                .equals(normalize(
                                        current.transaction.getLocation()));

                if (underTenMinutes && differentLocations) {
                    suspiciousIndexes.add(previous.index);
                    suspiciousIndexes.add(current.index);
                }
            }
        }

        List<Transaction> result = new ArrayList<>();
        for (int i = 0; i < input.size(); i++) {
            Transaction transaction = input.get(i);
            if (transaction != null && suspiciousIndexes.contains(i)) {
                result.add(transaction);
            }
        }

        return result;
    }

    private static boolean hasText(String value) {
        return value != null && !value.trim().isEmpty();
    }

    private static String normalize(String value) {
        return value.trim().toLowerCase(Locale.ROOT);
    }

    private static class IndexedTransaction {
        private final int index;
        private final Transaction transaction;

        private IndexedTransaction(int index, Transaction transaction) {
            this.index = index;
            this.transaction = transaction;
        }
    }

    public static class Transaction {
        private final String transactionId;
        private final String cardId;
        private final long amountVnd;
        private final String location;
        private final LocalDateTime timestamp;

        public Transaction(
                String transactionId,
                String cardId,
                long amountVnd,
                String location,
                LocalDateTime timestamp) {
            this.transactionId = transactionId;
            this.cardId = cardId;
            this.amountVnd = amountVnd;
            this.location = location;
            this.timestamp = timestamp;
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

        public LocalDateTime getTimestamp() {
            return timestamp;
        }
    }
}
```

## 6. Kết luận

Phiên bản đầu tiên có độ phức tạp O(N^2) do so sánh mọi cặp giao dịch. Phiên bản sau kiểm toán gom nhóm theo thẻ, sắp xếp theo thời gian và chỉ so sánh các phần tử lân cận, nhờ đó giảm thời gian xuống O(N log N), dùng O(N) bộ nhớ phụ và bám sát hơn quy tắc "hai giao dịch liên tiếp".
