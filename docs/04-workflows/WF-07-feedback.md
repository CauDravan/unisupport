# WF-07 — Feedback

## 1. Purpose

Mô tả quy trình **Student** gửi Feedback về kết quả hỗ trợ sau khi Request đã được giải quyết và đóng.

## 2. Actors

* **Primary Actor:** Student
* **System:** UniSupport

## 3. Trigger

Student muốn đánh giá hoặc gửi nhận xét về kết quả xử lý của một Request đã được đóng.

## 4. Preconditions

* Request đã được xử lý.
* Request đang ở trạng thái **Đã đóng (Closed)**.
* Student là người đã gửi Request.
* Student có quyền xem Request và gửi Feedback.

## 5. Input

Student cung cấp:

* Request ID
* Rating / Mức đánh giá
* Comment / Nhận xét (nếu có)

## 6. Main Flow

### Step 1 — Open Closed Request

Student mở Request đã được đóng và xem kết quả xử lý.

### Step 2 — Open Feedback

Student chọn chức năng **Feedback** cho Request.

### Step 3 — Provide Feedback

Student cung cấp:

* Rating về kết quả hỗ trợ.
* Comment nếu muốn cung cấp thêm nhận xét.

### Step 4 — Submit Feedback

Student kiểm tra thông tin và gửi Feedback.

System kiểm tra thông tin Feedback trước khi lưu.

### Step 5 — Validate Feedback

Nếu Feedback hợp lệ, System tiếp tục lưu Feedback.

Nếu thông tin không hợp lệ, System thông báo cho Student để chỉnh sửa.

### Step 6 — Save Feedback

System lưu Feedback và liên kết Feedback với Request tương ứng.

### Step 7 — Confirm Feedback

System thông báo cho Student rằng Feedback đã được gửi thành công.

### Step 8 — Record Feedback

System ghi nhận Feedback để có thể sử dụng cho việc theo dõi và báo cáo.

## 7. Alternative Flows

### A1 — Invalid Feedback

Nếu Feedback không đáp ứng yêu cầu của System:

1. System không lưu Feedback.
2. System thông báo cho Student biết thông tin cần chỉnh sửa.
3. Student cập nhật Feedback.
4. Student gửi lại Feedback.

### A2 — Student Does Not Provide Comment

Nếu Student không muốn viết nhận xét:

1. Student chỉ cung cấp Rating.
2. System lưu Feedback với Rating đã cung cấp.
3. Feedback được ghi nhận thành công.

### A3 — Student Does Not Submit Feedback

Nếu Student không gửi Feedback:

1. Request vẫn giữ trạng thái **Closed**.
2. Không có Feedback mới được lưu.
3. Request không bị ảnh hưởng bởi việc Student không gửi Feedback.

## 8. Postconditions

### Successful

* Feedback được tạo thành công.
* Feedback được liên kết với Request tương ứng.
* Rating và Comment được lưu nếu Student cung cấp.
* Feedback có thể được sử dụng cho Management & Reporting.

### Not Completed

* Không có Feedback mới được lưu.
* Request vẫn giữ trạng thái **Closed**.

## 9. Business Rules

* Feedback phải được liên kết với Request tương ứng.
* Chỉ Student có quyền phù hợp mới được gửi Feedback cho Request của mình.
* Feedback chỉ được gửi sau khi Request đã được xử lý và đóng.
* Rating phải đáp ứng các giá trị mà System cho phép.
* Comment là thông tin bổ sung và có thể không bắt buộc.
* Feedback phải được lưu để phục vụ việc theo dõi và báo cáo.

## 10. Expected Outcome

Student gửi Feedback về kết quả hỗ trợ. System lưu Feedback cùng với Request tương ứng, giúp **Management** có thêm thông tin để theo dõi chất lượng hỗ trợ và phục vụ báo cáo.

## 11. Related Requirements

* [FR-STU-03 – Additional Information and Feedback](../05-requirements/functional-requirements.md#fr-stu-03--additional-information-and-Feedback)
* [FR-MGT-02 – Performance and Management Reporting](../05-requirements/functional-requirements.md#fr-mgt-02--performance-and-management-reporting)

* [AC-14 — Student gửi Feedback sau khi Request được xử lý](../06-acceptance/acceptance-criteria.md#ac-14)
* [AC-10 — Student kiểm tra Request](../06-acceptance/acceptance-criteria.md#ac-10)

## 12. Next Workflow

**End of Request Workflow**
