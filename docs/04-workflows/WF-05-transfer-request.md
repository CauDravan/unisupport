# WF-05 — Transfer Request

## 1. Purpose

Mô tả quy trình **Staff** chuyển một Request sang **Department hoặc Staff khác** khi Request không phù hợp hoặc không thể tiếp tục được xử lý bởi người đang phụ trách.

## 2. Actors

* **Primary Actor:** Staff
* **System:** UniSupport

## 3. Trigger

Staff đang xử lý Request và xác định Request cần được chuyển sang Department hoặc Staff khác.

## 4. Preconditions

* Request đã được tạo và tiếp nhận.
* Request đã được assign cho Staff.
* Staff hiện tại có quyền chuyển Request.
* Department hoặc Staff phù hợp để tiếp nhận Request có thể được xác định.

## 5. Input

Staff cung cấp hoặc xác định:

* Request ID
* Department mới
* Staff mới (nếu đã xác định)
* Lý do transfer
* Thông tin liên quan đến việc chuyển Request

## 6. Main Flow

### Step 1 — Review Request

Staff kiểm tra Request và xác định rằng Request cần được chuyển sang nơi xử lý khác.

### Step 2 — Identify Transfer Destination

Staff xác định **Department** hoặc **Staff** phù hợp để tiếp nhận Request.

### Step 3 — Provide Transfer Reason

Staff ghi nhận lý do cần transfer Request.

Lý do giúp Staff tiếp nhận hiểu được tại sao Request được chuyển.

### Step 4 — Transfer Request

Staff thực hiện transfer Request đến Department hoặc Staff đã xác định.

### Step 5 — Update Assignment

System cập nhật thông tin assignment của Request.

Thông tin Department và Staff mới được ghi nhận trên Request.

### Step 6 — Preserve Request History

System giữ lại toàn bộ lịch sử xử lý trước đó của Request.

Lịch sử transfer mới được thêm vào Request History.

### Step 7 — Notify Relevant Staff

System cập nhật Request để Staff mới có thể tiếp nhận và tiếp tục xử lý.

### Step 8 — Continue Processing

Staff mới tiếp nhận Request và tiếp tục xử lý theo:

**WF-03 — Process Request**

## 7. Alternative Flows

### A1 — No Suitable Destination

Nếu chưa xác định được Department hoặc Staff phù hợp:

1. Staff chưa thực hiện transfer.
2. Request tiếp tục được giữ tại nơi đang xử lý.
3. Staff tiếp tục xác định nơi xử lý phù hợp.

### A2 — Transfer to Another Department

Nếu Request cần được chuyển sang Department khác:

1. Staff xác định Department mới.
2. System cập nhật Department của Request.
3. Assignment mới được ghi nhận.
4. Request tiếp tục được xử lý bởi Department mới.

### A3 — Transfer to Another Staff

Nếu Request vẫn thuộc cùng Department nhưng cần Staff khác xử lý:

1. Staff xác định Staff mới.
2. System cập nhật Assigned Staff.
3. Assignment mới được ghi nhận.
4. Staff mới tiếp tục xử lý Request.

## 8. Postconditions

### Successful

* Request đã được chuyển đến Department hoặc Staff mới.
* Assignment mới được ghi nhận.
* Lý do transfer được lưu lại.
* Lịch sử xử lý trước đó vẫn được giữ nguyên.
* Request sẵn sàng được Staff mới tiếp tục xử lý.

### Not Completed

* Request vẫn thuộc Staff hoặc Department hiện tại.
* Không có assignment mới được tạo.

## 9. Business Rules

* Request chỉ được transfer bởi Staff có quyền phù hợp.
* Transfer phải xác định được Department hoặc Staff tiếp nhận.
* Lý do transfer phải được ghi nhận.
* Assignment mới phải được lưu vào Request.
* Lịch sử xử lý trước khi transfer không được mất.
* Mọi thay đổi liên quan đến transfer phải được lưu vào Request History.

## 10. Expected Outcome

Request được chuyển đến **Department hoặc Staff phù hợp**, đồng thời toàn bộ lịch sử xử lý trước đó được giữ lại. Staff mới có thể tiếp tục xử lý Request mà không làm mất thông tin của quá trình xử lý trước.

## 11. Related Requirements

* [FR-STA-01 – Request Classification and Assignment](../05-requirements/functional-requirements.md#fr-sta-01--Request-classification-and-assignment)
* [FR-STA-03 – Request Processing, Transfer and Resolution](../05-requirements/functional-requirements.md#fr-sta-03--Request-processing-transfer-and-resolution)

* [AC-04 — Staff phân công Request](../06-acceptance/acceptance-criteria.md#ac-04)
* [AC-08 — Staff chuyển giao Request](../06-acceptance/acceptance-criteria.md#ac-08)

## 12. Next Workflow

Sau khi transfer thành công, Request sẽ được tiếp tục xử lý theo:

* [WF-03 – Process Request](../04-workflows/WF-03-process-request.md)
