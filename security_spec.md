# Security Specification for Teacher KPI Tracker

This document defines the security specification, data invariants, and access control policies for the Teacher KPI Tracker application.

## 1. Data Invariants
1. **Admins Only**: Only verified administrators can modify the global KPI weights, metrics schema, and departments list.
2. **Group Leaders / Deputy Leaders**: Can only edit KPI metrics and trigger AI evaluations for teachers belonging to their specific department (Tổ Chuyên Môn).
3. **Teachers**: General teachers (members) can submit files to the Movements collection but cannot edit other teachers' KPIs or change system configurations.
4. **No Identity Spoofing**: Users cannot update or create entries claiming to be someone else.
5. **No Key Tampering**: Updates to teacher profiles must not allow modification of unauthorized fields (e.g., changing another teacher's role or password without auth).

## 2. The "Dirty Dozen" Malicious Payloads

### Payload 1: Unauthorized KPI Weight Modification (Privilege Escalation)
Attempt by a non-admin to change the teaching weight to 100%.
```json
{
  "teaching": 100,
  "professionalism": 0,
  "activities": 0
}
```
*Expected Result*: `PERMISSION_DENIED`

### Payload 2: Admin Password Bypass
Attempt to write a new admin password to the admin configuration without admin credentials.
```json
{
  "password": "hacked_password"
}
```
*Expected Result*: `PERMISSION_DENIED`

### Payload 3: Department Injection
Non-admin attempting to create a mock department to bypass restrictions.
```json
{
  "name": "Tổ Hủy Diệt"
}
```
*Expected Result*: `PERMISSION_DENIED`

### Payload 4: Teacher Sabotage
A leader from "Tổ Khối 1" trying to modify the KPI scores of a teacher in "Tổ Khối 2".
```json
{
  "id": "t4",
  "name": "Phạm Thu Thảo",
  "department": "Tổ Khối 2",
  "kpis": [{ "id": "teaching", "metrics": [{ "id": "attendance", "actual": 0 }] }]
}
```
*Expected Result*: `PERMISSION_DENIED`

### Payload 5: Rating Spoofing (Value Poisoning)
Setting a KPI metric actual score to 1,000,000 to skew statistics.
```json
{
  "id": "attendance",
  "actual": 1000000
}
```
*Expected Result*: `PERMISSION_DENIED` (actual must be <= 100)

### Payload 6: Impersonating Teacher in Movement Submission
A user submitting a movement entry claiming to be another teacher.
```json
{
  "teacherId": "t1",
  "teacherName": "Nguyễn Minh Anh",
  "title": "Sáng kiến ma",
  "link": "https://hack.com"
}
```
*Expected Result*: `PERMISSION_DENIED`

### Payload 7: Self-Promotion to Admin
A teacher attempting to set their own `role` or `groupRole` to Admin or "Tổ trưởng".
```json
{
  "id": "t5",
  "groupRole": "Tổ trưởng"
}
```
*Expected Result*: `PERMISSION_DENIED`

### Payload 8: Direct Database Poisoning with Long ID
Creating a document with a 1MB string ID to perform a denial of wallet.
```json
{
  "id": "very_long_string_..."
}
```
*Expected Result*: `PERMISSION_DENIED`

### Payload 9: Mutating Immutable Timestamps
Updating the `createdAt` or `submittedAt` timestamps of a submission after it is created.
```json
{
  "submittedAt": "2020-01-01T00:00:00Z"
}
```
*Expected Result*: `PERMISSION_DENIED`

### Payload 10: State Shortcutting in Movement Submission
Marking a movement submission as "Đạt giải Nhất" directly from a client SDK without admin evaluation.
```json
{
  "status": "Đạt giải Nhất"
}
```
*Expected Result*: `PERMISSION_DENIED`

### Payload 11: PII Leakage Attack
An unauthenticated or unauthorized user attempting to read the private password details of all teachers.
```json
GET /teachers
```
*Expected Result*: `PERMISSION_DENIED`

### Payload 12: Orphaned Write Attack
Adding a movement submission to a movement ID that does not exist.
```json
{
  "movementId": "non_existent_movement"
}
```
*Expected Result*: `PERMISSION_DENIED`

---

## 3. Test Runner Definition (Mocked verification suite)

A test suite verifying these invariants against firestore security rules.
