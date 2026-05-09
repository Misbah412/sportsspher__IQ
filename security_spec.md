# Security Specification - SportSphere IQ

## Data Invariants
1.  **User Profiles**: Every user must have a profile. A user can only modify their own profile.
2.  **Order Access**: Only users with the `admin` role can read or write documents in the `orders` collection.
3.  **Role Integrity**: Users cannot promote themselves to `admin`. Roles must be immutable from the client side or validated against a bootstrap list.

## The "Dirty Dozen" Payloads

1.  **Identity Spoofing**: Attempt to create a user profile with a UID different from the authenticated user.
2.  **Privilege Escalation**: Attempt to update own role to `admin`.
3.  **Unauthorized Order Read**: Non-admin user attempting to list `orders`.
4.  **Shadow Write (User)**: Adding extra fields like `isVerified: true` to a user profile.
5.  **Shadow Write (Order)**: Attempting to create an order as a non-admin.
6.  **ID Poisoning**: Using a 1MB string as a document ID.
7.  **Resource Exhaustion**: Writing a field with 1MB of junk data.
8.  **Relationship Breach**: Creating an order for a user ID that doesn't exist.
9.  **Timestamp Fraud**: Providing a fake `createdAt` timestamp from the client.
10. **Admin Impersonation**: Attempting to read `/users` as another user by guessing the ID.
11. **Malicious ID injection**: Using reserved characters or path segments in IDs.
12. **Null Auth Leak**: Attempting to read any collection without being signed in.

## Test Runner (Logic Overview)
The `firestore.rules.test.ts` (not physically runnable here but planned) would implement these checks using the Firebase Rules Unit Testing library.

---

# Firestore Analysis & Mapping

## Collections
-   `/users/{userId}`: User profile data.
-   `/orders/{orderId}`: Order logistics data.

## Identity Mapping
-   `request.auth.uid`: Master identity.
-   `get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role`: Role check.
