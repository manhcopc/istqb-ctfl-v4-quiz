# ISTQB CTFL v4.0 — Cheat Sheet Ôn Thi Nhanh (Anh – Việt + 5 Dạng Bài Tập K3)

> **Cách dùng:** Đọc kỹ tài liệu này trong ~30 phút trước khi cày đề tiếng Anh trên Wayground. Mọi câu hỏi trong cả 16 đề đều xoay quanh đúng 6 chương + 5 dạng bài tập dưới đây.

---

## PHẦN 1: 7 NGUYÊN LÝ KIỂM THỬ (7 Testing Principles — Chương 1)
*Rất hay ra thi ở dạng tình huống, chỉ cần nhớ tên tiếng Anh + từ khóa nhận diện:*

1. **Testing shows the presence, not the absence of defects** *(Kiểm thử chỉ chứng minh có lỗi, không thể chứng minh hết lỗi)* → Bẫy: đáp án nào nói *"proves no defects / guarantees 100% defect-free"* là **SAI**.
2. **Exhaustive testing is impossible** *(Không thể kiểm thử vét cạn mọi tổ hợp)* → Ngoại trừ trường hợp siêu đơn giản; phải dùng **risk analysis, test techniques, priorities**.
3. **Early testing saves time and money** *(Kiểm thử càng sớm càng tiết kiệm)* → Nền tảng của **Shift-left** và **Static testing**.
4. **Defects cluster together** *(Lỗi thường tập trung thành cụm — nguyên lý Pareto 80/20)* → Một số ít module chứa đa số lỗi → ưu tiên test kỹ khu vực hay lỗi.
5. **Tests wear out** *(v3.1 gọi là Pesticide Paradox — Test lặp đi lặp lại sẽ "cùn", không tìm ra lỗi mới)* → Cần cập nhật, bổ sung test case & test data mới.
6. **Testing is context dependent** *(Kiểm thử phụ thuộc ngữ cảnh)* → App ngân hàng/y tế test khác hoàn toàn game/website tin tức.
7. **Absence-of-defects fallacy** *(Ngụy biện "không có lỗi là thành công")* → Phần mềm không có bug nhưng **không đáp ứng nhu cầu người dùng / nghiệp vụ** thì vẫn thất bại.

---

## PHẦN 2: BẢNG TỪ ĐIỂN THUẬT NGỮ ANH – VIỆT HAY BỊ BẪY NHẤT

### Chương 1 — Fundamentals of Testing
| Thuật ngữ tiếng Anh | Nghĩa ngắn gọn & Cách phân biệt khi thi |
| :--- | :--- |
| **Error (Mistake)** → **Defect (Bug/Fault)** → **Failure** | Con người gây ra **Error** → tạo ra **Defect** trong code/tài liệu → khi chạy gây ra **Failure**. *(Nhớ đúng thứ tự chuỗi nhân quả!)* |
| **Root cause** | Nguyên nhân gốc rễ (vd: thiếu đào tạo, yêu cầu mơ hồ). **Root cause analysis** giúp phòng ngừa lỗi lặp lại. |
| **Testing vs Debugging** | **Testing** (Tester): phát hiện failure (dynamic) hoặc tìm defect trực tiếp (static). **Debugging** (Developer): tái lập, phân tích nguyên nhân và **sửa (fix)** defect. |
| **Verification vs Validation** | **Verification**: *"Build the product right?"* (đúng đặc tả/spec). **Validation**: *"Build the right product?"* (đúng nhu cầu người dùng). |
| **QA vs QC (Testing)** | **QA (Quality Assurance)**: hướng **quy trình** (process-oriented, phòng ngừa lỗi). **QC (Quality Control)**: hướng **sản phẩm** (product-oriented, phát hiện lỗi — Testing là một phần của QC). |
| **Test Process (7 hoạt động)** | 1. **Planning** (mục tiêu, phạm vi, kế hoạch) → 2. **Monitoring & Control** (theo dõi tiến độ & điều chỉnh) → 3. **Analysis** (*"Test CÁI GÌ?"* → tạo **Test Conditions**) → 4. **Design** (*"Test NHƯ THẾ NÀO?"* → tạo **Test Cases**) → 5. **Implementation** (tạo **Testware**: test data, test scripts, test suites) → 6. **Execution** (chạy test, log defect) → 7. **Completion** (báo cáo tổng kết, lưu trữ testware, lessons learned). |
| **Test Basis** | Tài liệu đầu vào để làm test (requirements, user stories, architecture, code...). |
| **Testware** | Sản phẩm đầu ra của hoạt động test (test plan, test cases, test data, test scripts, defect reports...). |
| **Traceability** | Truy xuất nguồn gốc giữa Test Basis ↔ Test Cases ↔ Kết quả ↔ Defect. Giúp đánh giá **coverage** và **impact analysis** khi có thay đổi. |
| **Whole-team approach** | Cả nhóm (Dev, Tester, PO...) cùng chịu trách nhiệm chất lượng, phối hợp chéo kỹ năng. *(Không phù hợp cho hệ thống đòi hỏi tính độc lập cực cao như safety-critical).* |
| **Independence of testing** | Kiểm thử độc lập giúp tránh thiên kiến nhận thức (cognitive bias), phát hiện loại lỗi khác với dev; nhược điểm: dễ bị cô lập, dev ỷ lại chất lượng cho tester. |

### Chương 2 — Testing Throughout the SDLC
| Thuật ngữ tiếng Anh | Nghĩa ngắn gọn & Cách phân biệt khi thi |
| :--- | :--- |
| **Shift-left** | Đẩy hoạt động kiểm thử lên **sớm hơn** trong SDLC (review yêu cầu sớm, viết test trước khi code, CI + static analysis mỗi commit, test phi chức năng sớm). *Lưu ý:* Không có nghĩa là bỏ test giai đoạn cuối! |
| **Test-First Approaches** | **TDD** (viết unit test trước code), **ATDD** (viết acceptance test từ acceptance criteria trước code), **BDD** (mô tả hành vi bằng kịch bản `Given / When / Then`). |
| **DevOps** | Tự động hóa CI/CD, feedback nhanh, giảm lỗi thủ công, tăng chất lượng; nhưng vẫn cần kiểm thử thủ công/khám phá và đòi hỏi đầu tư hạ tầng/đào tạo ban đầu. |
| **Retrospective** | Họp rút kinh nghiệm cuối mỗi iteration để cải tiến quy trình (cả dev và test). |
| **5 Test Levels (CTFL v4.0)** | 1. **Component (Unit)** → 2. **Component Integration** → 3. **System** → 4. **System Integration** → 5. **Acceptance** (UAT, OAT, Contractual/Regulatory, Alpha/Beta). *(v4.0 tách rõ Integration thành 2 mức!)* |
| **4 Test Types** | **Functional** (*hệ thống làm GÌ*), **Non-functional** (*làm TỐT NHƯ THẾ NÀO*: hiệu năng, bảo mật, usability...), **Black-box**, **White-box**. |
| **Confirmation Testing vs Regression Testing** | **Confirmation testing (Re-testing)**: chạy lại test để xác nhận **bug đã được sửa đúng chưa**. **Regression testing**: chạy lại để đảm bảo bản sửa/thay đổi **không làm hỏng tính năng cũ không liên quan**. |
| **Maintenance Testing** | Kiểm thử trên hệ thống **đang chạy thực tế (production)** khi có: Modification (sửa đổi/nâng cấp), Migration (chuyển nền tảng), Retirement (ngừng vận hành). Luôn đi kèm **Impact Analysis**. |

### Chương 3 — Static Testing
| Thuật ngữ tiếng Anh | Nghĩa ngắn gọn & Cách phân biệt khi thi |
| :--- | :--- |
| **Static Testing** | Kiểm thử **không chạy code** gồm: **Reviews** (con người đọc kiểm tra mọi work product) và **Static Analysis** (công cụ phân tích code/tài liệu có cấu trúc). Tìm **defect trực tiếp** (không cần gây ra failure). |
| **Review Roles (v4.0)** | **Manager** (quyết định review gì, cấp nguồn lực), **Author** (tác giả tài liệu, sửa lỗi), **Moderator / Facilitator** (điều phối buổi họp, giữ không khí xây dựng), **Scribe / Recorder** (ghi chép lỗi/kết quả), **Reviewer** (tìm lỗi), **Review Leader** (chịu trách nhiệm chung toàn bộ quy trình review). |
| **4 Review Types (tăng dần độ trang trọng)** | 1. **Informal review** (không theo quy trình chuẩn) → 2. **Walkthrough** (do **Author** dẫn dắt) → 3. **Technical review** (chuyên gia kỹ thuật đánh giá, đạt đồng thuận) → 4. **Inspection** (trang trọng nhất, có **Moderator** khác Author, dùng checklist, thu thập metrics, entry/exit criteria). |

### Chương 4 — Test Analysis and Design
| Thuật ngữ tiếng Anh | Nghĩa ngắn gọn & Cách phân biệt khi thi |
| :--- | :--- |
| **Black-box Techniques** | Dựa vào đặc tả (không xem code): **Equivalence Partitioning (EP)**, **Boundary Value Analysis (BVA)**, **Decision Table**, **State Transition**. |
| **White-box Techniques** | Dựa vào cấu trúc mã nguồn: **Statement Testing**, **Branch Testing**. |
| **Experience-based Techniques** | Dựa vào kinh nghiệm tester: **Error Guessing** (đoán lỗi hay gặp), **Exploratory Testing** (học + thiết kế + chạy test song song, thường theo **session-based** với **test charter**), **Checklist-based Testing**. |
| **Collaboration-based Approaches (v4.0 mới)** | **User Stories** (3C: Card, Conversation, Confirmation; tiêu chí **INVEST**), **Acceptance Criteria** (Scenario-oriented `Given/When/Then` hoặc Rule-oriented), **ATDD**. |

### Chương 5 & 6 — Managing Test Activities & Test Tools
| Thuật ngữ tiếng Anh | Nghĩa ngắn gọn & Cách phân biệt khi thi |
| :--- | :--- |
| **Entry vs Exit Criteria** | **Entry criteria** (*Definition of Ready* trong Agile): điều kiện để **bắt đầu** hoạt động test. **Exit criteria** (*Definition of Done* trong Agile): điều kiện để **kết thúc/hoàn thành**. |
| **Test Pyramid** | Mô hình trực quan hóa tỉ lệ test tự động: **Đáy rộng** = nhiều Unit/Component test (nhanh, rẻ, cô lập); **Giữa** = Integration/API test; **Đỉnh nhỏ** = ít UI/E2E test (chậm, dễ vỡ). *(Kim tự tháp ngược = anti-pattern!)* |
| **Testing Quadrants (4 góc phần tư)** | **Q1** (Tech-facing, support team): Unit/Component (auto). **Q2** (Business-facing, support team): Functional, BDD, Story tests. **Q3** (Business-facing, critique product): Exploratory, Usability, UAT (manual). **Q4** (Tech-facing, critique product): Performance, Security, Load (tools). |
| **Product Risk vs Project Risk** | **Product risk**: rủi ro về **chất lượng sản phẩm** (tính toán sai, sập app, lỗ hổng bảo mật, dữ liệu hỏng). **Project risk**: rủi ro về **tiến độ, ngân sách, nhân sự, môi trường, nhà cung cấp, quy trình**. |
| **Risk Level** | `Risk Level = Risk Likelihood (xác suất) × Risk Impact (mức độ ảnh hưởng)`. |
| **Risk Mitigation / Control** | Giảm thiểu product risk bằng testing: chọn kỹ thuật test phù hợp, test rủi ro cao trước, giao cho tester giàu kinh nghiệm, tăng độ phủ/review. |
| **4 Estimation Techniques (v4.0)** | **Metrics-based:** *Estimation based on ratios* (tỉ lệ lịch sử), *Extrapolation* (ngoại suy từ các sprint trước). **Expert-based:** *Wideband Delphi / Planning Poker*, *Three-point estimation*. |
| **Configuration Management (CM)** | Quản lý phiên bản test object và testware → giúp biết chính xác lỗi xảy ra ở phiên bản nào, tái lập kết quả test, khôi phục bản cũ. |
| **Test Automation Risks** | Kỳ vọng quá cao, tốn công bảo trì script khi UI thay đổi, phụ thuộc công cụ, bỏ quên kiểm thử thủ công/khám phá. *(Test automation KHÔNG thay thế hoàn toàn tester con người!)* |

---

## PHẦN 3: 5 DẠNG BÀI TẬP TÍNH TOÁN (K3) — CÔNG THỨC & CÁCH GIẢI NHANH

### Dạng 1: Equivalence Partitioning (EP — Phân vùng tương đương)
* **Nguyên tắc:** Chia miền đầu vào/đầu ra thành các phân vùng **hợp lệ (valid)** và **không hợp lệ (invalid)**.
* **100% EP coverage** = mỗi phân vùng có **ít nhất 1 giá trị đại diện**.
* **Mẹo với nhiều tham số (Each Choice coverage):** Số test case tối thiểu = **số phân vùng lớn nhất của 1 tham số đơn lẻ** (vì 1 test case có thể ghép nhiều phân vùng của các tham số khác nhau cùng lúc).
  * *Ví dụ:* Tham số A có 3 phân vùng, tham số B có 4 phân vùng → cần tối thiểu **4 test cases** (không phải `3 × 4 = 12`).

### Dạng 2: Boundary Value Analysis (BVA — Phân tích giá trị biên) ★ *Rất hay hỏi trong v4.0!*
Giả sử miền hợp lệ là `[10 .. 20]` (số nguyên, bước nhảy = 1):
* **2-value BVA (mỗi biên 2 giá trị):** Lấy **chính biên** + **1 giá trị sát ngoài biên**.
  * Biên dưới `10` → `{9, 10}`; Biên trên `20` → `{20, 21}`.
  * Tổng cộng **4 giá trị**: `{9, 10, 20, 21}`.
* **3-value BVA (mỗi biên 3 giá trị):** Lấy **chính biên** + **2 giá trị liền kề hai bên**.
  * Biên dưới `10` → `{9, 10, 11}`; Biên trên `20` → `{19, 20, 21}`.
  * Tổng cộng **6 giá trị**: `{9, 10, 11, 19, 20, 21}`.
* **Bẫy kinh điển:** Đọc kỹ đề xem hỏi **2-value** hay **3-value**, và để ý đơn vị bước nhảy (số nguyên bước `1`, hay tiền/phần trăm bước `0.01` hoặc `0.1`).

### Dạng 3: Decision Table (Bảng quyết định)
* Với $n$ điều kiện nhị phân (True/False), bảng đầy đủ có $2^n$ cột (rules).
* Dấu `-` hoặc `N/A` nghĩa là **không quan trọng (don't care)** — 1 cột rút gọn có $k$ dấu `-` đại diện cho $2^k$ cột đầy đủ.
* **Cách làm nhanh câu trắc nghiệm:** Đừng vẽ lại cả bảng! Thay trực tiếp từng phương án `a/b/c/d` vào điều kiện đề bài → loại ngay phương án vi phạm 1 điều kiện.

### Dạng 4: State Transition Testing (Chuyển trạng thái)
* **3 mức độ phủ (tăng dần độ mạnh):**
  1. **All States coverage** *(yếu nhất)*: đi qua tất cả các **trạng thái (nút)**.
  2. **Valid Transitions coverage (0-switch)** *(hay hỏi nhất)*: đi qua tất cả các **mũi tên chuyển trạng thái hợp lệ** ít nhất 1 lần.
  3. **All Transitions coverage** *(mạnh nhất)*: đi qua cả **chuyển trạng thái hợp lệ + không hợp lệ (invalid)**.
* **Mẹo tính số test case tối thiểu:** Tìm 1 chuỗi đi nối tiếp được càng nhiều mũi tên càng tốt; chỉ tách thêm test case mới khi đi vào **trạng thái kết thúc (end state)** hoặc bị kẹt không quay lại được nhánh chưa đi.
* *Độ phủ (%)* = `(Số mũi tên hợp lệ đã đi qua / Tổng số mũi tên hợp lệ) × 100%`.

### Dạng 5: Statement vs Branch Coverage & Three-Point Estimation
1. **Statement vs Branch Coverage:**
   * **100% Branch Coverage LUÔN BAO HÀM 100% Statement Coverage** (nhưng chiều ngược lại **KHÔNG ĐÚNG**!).
   * Ví dụ lệnh `if (x > 0) { doA(); }` (không có `else`):
     * Chỉ cần **1 test** (`x = 1`) để đạt **100% Statement coverage**.
     * Cần **2 tests** (`x = 1` cho nhánh True và `x = 0` cho nhánh False) để đạt **100% Branch coverage**.
2. **Three-Point Estimation (Ước lượng 3 điểm — PERT):**
   * $a$ (Optimistic — lạc quan), $m$ (Most likely — khả dĩ nhất), $b$ (Pessimistic — bi quan).
   * **Ước lượng trung bình:** $E = \dfrac{a + 4m + b}{6}$
   * **Độ lệch chuẩn:** $SD = \dfrac{b - a}{6}$
   * *Bẫy:* Đừng quên nhân **4** với $m$ và chia cho **6**!

---

## PHẦN 4: 5 BẪY KINH ĐIỂN TRONG ĐỀ TIẾNG ANH ISTQB
1. **Từ tuyệt đối (`always`, `never`, `only`, `guarantees`, `proves no defects`, `replaces completely`)** → 95% là đáp án **SAI**.
2. **Đánh tráo vai trò:** *"Testers fix defects"* (Sai — Dev mới fix), *"Static testing replaces dynamic testing"* (Sai — bổ sung cho nhau), *"Automation replaces manual testing"* (Sai).
3. **Câu hỏi phủ định (`NOT`, `EXCEPT`, `LEAST`, `INCORRECT`)** → Đọc kỹ chữ in hoa trước khi chọn.
4. **Câu `Select TWO options` (dạng Checkbox 5 lựa chọn `a–e`)** → Phải chọn đúng **2 đáp án**, thiếu 1 là mất điểm cả câu.
5. **Test prioritization (ưu tiên test case có phụ thuộc `depends on`):** Nếu TC3 phụ thuộc TC1, bạn **bắt buộc phải chạy TC1 trước TC3** kể cả khi TC3 có rủi ro/độ ưu tiên cao hơn!
