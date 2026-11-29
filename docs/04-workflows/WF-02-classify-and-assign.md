# WF-02 — Classify and Assign Request

## 1. Purpose

Quy trình này mô tả cách **Staff** phân loại Request đã được tiếp nhận, xác định **Department** phù hợp và **assign Request** cho Staff chịu trách nhiệm xử lý.

## 2. Actors

**Primary Actor:** Staff
**System:** UniSupport

## 3. Trigger

Quy trình bắt đầu khi một Request mới đã được hệ thống tiếp nhận và sẵn sàng để Staff xử lý.

## 4. Preconditions

* Request đã được tạo thành công.
* Request có **Request ID**.
* Staff có quyền truy cập và xử lý Request.
* Request chưa hoàn thành classification và assignment trong WF-02.

## 5. Input

* Request ID
* Request Type
* Subject
* Description
* Attachment (nếu có)
* Thông tin Student
* Thông tin Department và Staff có liên quan

## 6. Main Flow

### Step 1 — Review Request

Staff mở Request và kiểm tra các thông tin do Student cung cấp.

### Step 2 — Classify Request

Staff xác định loại Request dựa trên nội dung và thông tin của Request.

### Step 3 — Identify Department

Staff xác định Department phù hợp để xử lý Request.

### Step 4 — Assign Request

Staff assign Request cho Staff phù hợp thuộc Department đã xác định.

### Step 5 — Record Assignment

System lưu thông tin assignment, bao gồm Department và Staff được assign.

### Step 6 — Update Request Status

System updates the Request Status to In Progress when the Request has been assigned to Staff for processing.

If no suitable Staff is available, the Request remains in the appropriate Department queue until assignment is completed.

### Step 7 — Record Request History

System ghi nhận thông tin classification và assignment vào lịch sử của Request.

## 7. Alternative Flows

### A1 — Request Information Is Insufficient

Nếu thông tin trong Request chưa đủ để xác định cách xử lý:

1. Staff kiểm tra phần thông tin còn thiếu.
2. Staff có thể chuyển sang Workflow **WF-04 — Request Additional Information**.
3. Request được chuyển sang trạng thái **Awaiting Information**.

### A2 — Request Assigned to Wrong Department

Nếu Staff xác định Request không thuộc Department hiện tại:

1. Staff xác định Department phù hợp.
2. Request được chuyển sang Department phù hợp.
3. Assignment mới được ghi nhận trong lịch sử Request.

### A3 — No Suitable Staff Available

Nếu chưa có Staff phù hợp để xử lý:

1. Request được giữ trong Department phù hợp để chờ assignment.
2. Request chưa được xem là hoàn tất assignment cho đến khi Staff chịu trách nhiệm được xác định.
3. Việc assignment được thực hiện khi Staff phù hợp được xác định.
4. Request tiếp tục được theo dõi trong quá trình chờ assignment.

## 8. Postconditions

* Request đã được phân loại.
* Request đã được xác định Department xử lý.
* Request được assign cho Staff phù hợp, nếu Staff đã được xác định.
* Thông tin classification và assignment được lưu vào Request History.
* Request sẵn sàng chuyển sang bước **Request Processing**.

## 9. Business Rules

* Mỗi Request phải được xác định Department phù hợp trước khi được xử lý.
* Assignment phải được ghi nhận để xác định Staff chịu trách nhiệm xử lý Request.
* Các thay đổi liên quan đến assignment phải được lưu trong Request History.
* Việc chuyển Request sang Department khác phải giữ lại lịch sử xử lý trước đó.
* Staff chỉ được thực hiện classification và assignment đối với Request mà họ có quyền xử lý.

## 10. Expected Outcome

Sau khi hoàn thành Workflow, Request được **phân loại và assign đúng nơi xử lý**, đồng thời hệ thống lưu lại thông tin assignment để Staff tiếp tục xử lý và Management có thể theo dõi.

## 11. Related Requirements

* [FR-STA-01 – Request Classification and Assignment](../05-requirements/functional-requirements.md#fr-sta-01--Request-classification-and-assignment)
* [FR-STA-02 – Queue Management](../05-requirements/functional-requirements.md#fr-sta-02--queue-management)

* [AC-03 — Staff nhận Request mới](../06-acceptance/acceptance-criteria.md#ac-03)
* [AC-04 — Staff phân công Request](../06-acceptance/acceptance-criteria.md#ac-04)
* [AC-08 — Staff chuyển giao Request](../06-acceptance/acceptance-criteria.md#ac-08)

## 12. Next Workflow

* [WF-03 – Process Request](../04-workflows/WF-03-process-request.md)
