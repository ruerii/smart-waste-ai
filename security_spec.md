# Security Specifications: Smart Waste AI

## 1. Data Invariants
- **Users**:
  - Each profile document lives under `/users/{userId}` where `{userId}` is the exact authenticated user's ID.
  - A profile must have a valid `name`, an `email` string matching the authenticated user's email, and a dynamic `role` ("User" or "Admin").
  - Users are forbidden from changing their own `role` or creating themselves as "Admin" in a self-assigned privileged manner unless bootstrapped by default or authorized (admin role can't be modified by standard users).
- **Detections**:
  - Each log document lives under `/detections/{detectionId}`.
  - Every detection must carry the `userId` field matching the `request.auth.uid` who created it to secure relational synchronization.
  - Immutable fields such as `userId`, `createdAt`, `imageUrl` must be protected from downstream updates by standard researchers.
  - Custom bounding boxes, heatmap points, and features arrays must be constrained to safe length limits to counteract payload swelling (Denial of Wallet attacks).

## 2. The "Dirty Dozen" Threat Payloads
These payloads attempt to breach the identity, integrity, and safety parameters of the application, representing malicious test vectors:
1. **Unauthenticated Profile Creation**: Attempting to write a profile to `/users/user_1` without a valid session token.
2. **Identity Spoofing Profile Creation**: Authed user `user_1` attempting to write a profile document to `/users/user_2`.
3. **Privilege Escalation during Registration**: Authed user `user_1` creating `/users/user_1` with `role: "Admin"` trying to self-assign superuser status.
4. **Adversarial Field Injection ("Ghost Fields")**: Writing a profile containing extra undocumented fields like `isSysAdmin: true` or `unauthorizedCredit: 9999`.
5. **No-Authentication Detection Submission**: Attempting to insert a detection entry into `/detections` without a valid session token.
6. **Relational Owner Hijacking**: Auth user `user_1` writes a detection with `userId: "user_2"` to spoof scans for another researcher.
7. **Malicious ID Poisoning / Path Corruption**: Creating a detection document using raw unsafe character paths like `/detections/malicious_.._path-inject` to break system indexing.
8. **Resource Exhaustion (Denial of Wallet)**: Injecting an items list containing 5,000 mock bounding-box objects or large dummy fields.
9. **Temporal Tampering / Spoofed Timestamps**: Attempting to create a detection with a client-side falsified `createdAt` string representing a past date instead of using `request.time`.
10. **Post-Process State Tampering**: Standard user attempting to modify another user's detection results or overwrite key analysis summaries.
11. **Malicious Category Injection**: Attempting to submit a detection with `category: "NuclearWaste"` which falls outside our approved Enum ("Plastic", "Paper", "Organic", "Unknown").
12. **Blanket Query Scrape**: Accessing `/detections` as read-all without restricting the query filters to prevent horizontal scanning.

## 3. Threat Mitigation Audit Verification
The firestore rules will be systematically generated to reject each and every one of these malicious payloads, forcing a strict `PERMISSION_DENIED` feedback loop on unauthorized transactions.
