# Product Brief — CareSlot (fictional example)

## 1. Goal
- Problem this solves: Small clinics take appointments by phone and paper diary, so slots get double-booked and patients wait without knowing.
- Who it is for: Clinic reception staff first, patients second.
- What success looks like in one sentence: A patient books a confirmed slot in under a minute, and reception sees the same day view update instantly.

## 2. Scope
### MVP (must work end to end)
- [x] Doctor list with specialty, fee, and next available slot
- [x] Date and time-slot picker that hides already-booked slots
- [x] Booking form with name and phone validation
- [x] Reception day view: confirm, cancel, mark visited

### Later (explicitly not now)
- Online payments
- SMS reminders
- Multiple clinic branches

## 3. User journeys
1. Primary journey: Patient opens clinic page → picks doctor and slot → enters name and phone → sees confirmation with token number.
2. Secondary journey: Reception opens day view → sees new booking highlighted → confirms it.
3. Failure journey: Patient picks a slot taken seconds earlier → clear message offers the next three free slots instead of an error page.

## 4. Data model sketch
| Entity | Key fields | Notes |
| --- | --- | --- |
| Doctor | name, specialty, fee, working days | Seeded sample data in v1 |
| Slot | doctor, date, time, status | Status: free / booked / blocked |
| Booking | patient name, phone, slot, token, status | Status drives reception counts |

- Where data lives in v1: browser local storage with seeded sample doctors.
- What must persist after reload: bookings and their statuses.

## 5. Screens / pages
| Screen | Purpose | Main action |
| --- | --- | --- |
| Clinic home | Choose a doctor | View slots |
| Booking | Pick slot, enter details | Confirm booking |
| Reception | Manage today | Confirm / cancel / visited |

## 6. Success criteria (testable)
- [x] A new user can complete the primary journey without instructions
- [x] Reception counts update when a booking is confirmed or cancelled
- [x] Empty day, loading, and slot-taken states exist
- [x] Works at 390px width with no sideways scroll
- [x] No console errors in the production build

## 7. Constraints & honest limits
- Technology constraints: front-end only in v1; no real SMS or payments.
- Things v1 deliberately does not do: multi-branch scheduling, patient accounts.
- Claims we must never invent: patient reviews, success rates, real doctor credentials — sample data is labelled as sample.
