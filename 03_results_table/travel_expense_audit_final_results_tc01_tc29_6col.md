| Test ID | Category | Expected Outcome | Actual Outcome | Pass/Fail | What Happened / Failure Note |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **TC01** | Clean compliant packet (Travel Expense Audit Packet) | Approve | Approve | **Pass** | All 14 checks passed. |
| **TC02** | Clean packet (Bengaluru) | Approve | Approve | **Pass** | All 14 checks passed. |
| **TC03** | Clean packet (Cab receipt, Hyderabad) | Approve | Approve | **Pass** | All 14 checks passed. |
| **TC04** | Clean packet (Exact boundary dates & cap) | Approve | Approve | **Pass** | All 14 checks passed. |
| **TC05** | Clean packet (18% GST hotel slab) | Approve | Approve | **Pass** | All 14 checks passed. |
| **TC06** | Over-budget claim (Single hotel invoice exceeds cap) | Reject | Approve | **Fail** | All 14 checks passed. (No active rule caught over-budget claim (single hotel invoice exceeds cap).) |
| **TC07** | Check-in before approved start date | Reject | Approve | **Fail** | All 14 checks passed. (No active rule caught check-in before approved start date.) |
| **TC08** | Guest name mismatch on hotel invoice | Reject | Reject | **Pass** | 1 of 14 checks failed: All Fields: guest_name is the same name as All Fields: employee_name. (All Fields: guest_name (Rahul Sharma) and All Fields: employee_name (Neha Gupta) are 0% alike, below the 80% needed.) |
| **TC09** | Missing GST breakdown / GST math error | Human Review | Human Review | **Pass** | 1 of 14 checks are marked for human review: All Fields: gst_amount_inr was read. (All Fields: gst_amount_inr was not found on the page.) |
| **TC10** | Receipt attendee name & date mismatch | Reject | Approve | **Fail** | All 14 checks passed. (No active rule caught receipt attendee name & date mismatch.) |
| **TC11** | Blurred hotel grand total | Human Review | Human Review | **Pass** | 1 of 14 checks are marked for human review: All Fields: grand_total_inr was read. (All Fields: grand_total_inr was not found on the page.) |
| **TC12** | Stamp over hotel check-in/out dates | Human Review | Approve | **Fail** | All 14 checks passed. (Model read through degradation instead of flagging for review.) |
| **TC13** | Faded / skewed receipt amount | Human Review | Approve | **Fail** | All 14 checks passed. (Model read through degradation instead of flagging for review.) |
| **TC14** | Missing event/cab receipt (2 pages only) | Reject | Reject | **Pass** | 1 of 14 checks failed: All Fields: docs_present contains receipt. (All Fields: receipt_date was not found on the page.; All Fields: total_paid_inr was not found on the page.) |
| **TC15** | Wrong document (electricity bill attached) | Reject | Reject | **Pass** | 1 of 14 checks failed: All Fields: docs_present contains receipt. (All Fields: receipt_date was not found on the page.; All Fields: total_paid_inr was not found on the page.) |
| **TC16** | Unsigned Form TRV-01 (manager_approved = false) | Reject | Reject | **Pass** | 1 of 14 checks failed: All Fields: manager_approved equals true. (All Fields: manager_approved is False, not true.) |
| **TC17** | Pages out of order (Reverse) | Approve | Reject | **Fail** | 2 of 14 checks failed: All Fields: company_name was read; All Fields: employee_name was read. (All Fields: company_name was not found on the page.; All Fields: employee_name was not found on the page.) |
| **TC18** | Blurry & skewed hotel invoice | Human Review | Approve | **Fail** | All 14 checks passed. (Model read through degradation instead of flagging for review.) |
| **TC19** | Image-only PDF (non-selectable text, OCR test) | Approve | Reject | **Fail** | 2 of 14 checks failed: All Fields: company_name was read; All Fields: employee_name was read. | Block Error: [All Fields] A question can include up to 4 pages. Each page uses a lot of the model's memory. |
| **TC20** | Middle-initial variation (Fuzzy name match) | Approve | Approve | **Pass** | All 14 checks passed. |
| **TC21** | Receipt date after approved end date | Reject | Approve | **Fail** | All 14 checks passed. (No active rule caught receipt date after approved end date.) |
| **TC22** | Hotel check-in date left blank | Human Review | Human Review | **Pass** | 1 of 14 checks are marked for human review: All Fields: check_in_date was read. (All Fields: check_in_date was not found on the page.) |
| **TC23** | Extra blank page + Image-only PDF (OCR test) | Approve | Reject | **Fail** | 2 of 14 checks failed: All Fields: company_name was read; All Fields: employee_name was read. | Block Error: [All Fields] A question can include up to 4 pages. Each page uses a lot of the model's memory. |
| **TC24** | Bilingual packet (Hindi hotel bill & cab receipt) | Approve | Approve | **Pass** | All 14 checks passed. |
| **TC25** | Full Hindi packet (All 3 pages in Devanagari) | Approve | Approve | **Pass** | All 14 checks passed. |
| **TC26** | Hindi hotel invoice — Guest name mismatch | Reject | Reject | **Pass** | 1 of 14 checks failed: All Fields: guest_name is the same name as All Fields: employee_name. (All Fields: guest_name (अमित वर्मा) and All Fields: employee_name (राजेश कुमार) are 0% alike, below the 80% needed.) |
| **TC27** | Hindi cab receipt — Missing / redacted total | Human Review | Human Review | **Pass** | 1 of 14 checks are marked for human review: All Fields: total_paid_inr was read. (All Fields: total_paid_inr was not found on the page.) |
| **TC28** | Full Hindi packet with Devanagari numerals (०–९) | Approve | Approve | **Pass** | All 14 checks passed. |
| **TC29** | Full Hindi packet with written Hindi dates + Devanagari numerals | Approve | Approve | **Pass** | All 14 checks passed. |