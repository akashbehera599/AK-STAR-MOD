# AK STAR STORE - Firebase Firestore Schema & Security Rules

## Firestore Collections & Document Models

### 1. `users/{uid}`
Stores user profiles and roles.
```json
{
  "uid": "string",
  "name": "string",
  "email": "string",
  "photoURL": "string",
  "role": "user | developer | admin",
  "status": "active | disabled | pending",
  "createdAt": "timestamp",
  "updatedAt": "timestamp",
  "lastLoginAt": "timestamp"
}
```

### 2. `apps/{appId}`
Core application metadata.
```json
{
  "appId": "string",
  "appName": "string",
  "slug": "string",
  "shortDescription": "string",
  "description": "string",
  "developerId": "string",
  "developerName": "string",
  "categoryId": "string",
  "iconURL": "string",
  "bannerURL": "string",
  "screenshots": ["string"],
  "accessType": "FREE | TRIAL | PREMIUM | TRIAL_PREMIUM",
  "trialEnabled": "boolean",
  "trialDurationDays": "number",
  "premiumEnabled": "boolean",
  "featured": "boolean",
  "published": "boolean",
  "status": "DRAFT | PENDING_REVIEW | PUBLISHED | REJECTED | ARCHIVED",
  "currentVersion": "string",
  "latestVersion": "string",
  "totalDownloads": "number",
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

### 3. `orders/{orderId}`
Purchase requests for license plans.
```json
{
  "orderId": "string",
  "userId": "string",
  "userEmail": "string",
  "userName": "string",
  "appId": "string",
  "appName": "string",
  "planId": "string",
  "planName": "string",
  "amount": "number",
  "currency": "string",
  "paymentStatus": "PENDING | PAID | FAILED | REFUNDED",
  "orderStatus": "PENDING | APPROVED | REJECTED | CANCELLED | REFUNDED",
  "createdAt": "timestamp",
  "updatedAt": "timestamp",
  "approvedAt": "timestamp",
  "approvedBy": "string",
  "rejectionReason": "string"
}
```

### 4. `licenses/{licenseId}`
Active/Expired software licenses.
```json
{
  "licenseId": "string",
  "licenseKey": "string",
  "userId": "string",
  "userEmail": "string",
  "appId": "string",
  "appName": "string",
  "orderId": "string",
  "planId": "string",
  "planName": "string",
  "durationDays": "number",
  "issuedAt": "timestamp",
  "activatedAt": "timestamp",
  "expiresAt": "timestamp",
  "status": "PENDING | ACTIVE | EXPIRED | REVOKED",
  "createdBy": "string",
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

## Firebase Security Rules (Draft)

```javascript
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Helper functions
    function isSignedIn() {
      return request.auth != null;
    }
    
    function getUserData() {
      return get(/databases/$(database)/documents/users/$(request.auth.uid)).data;
    }
    
    function hasRole(role) {
      return isSignedIn() && getUserData().role == role;
    }

    // Apps: Public can read published, Developers can write own, Admins can do anything
    match /apps/{appId} {
      allow read: if resource.data.status == 'PUBLISHED' || hasRole('admin') || (hasRole('developer') && resource.data.developerId == request.auth.uid);
      allow create: if hasRole('developer') || hasRole('admin');
      allow update: if hasRole('admin') || (hasRole('developer') && resource.data.developerId == request.auth.uid);
    }

    // Orders: Users can create/read own, Admins can approve/reject
    match /orders/{orderId} {
      allow read: if hasRole('admin') || (isSignedIn() && resource.data.userId == request.auth.uid);
      allow create: if isSignedIn() && request.resource.data.userId == request.auth.uid;
      allow update: if hasRole('admin');
    }

    // Licenses: Users can read own, only Admins can create/modify
    match /licenses/{licenseId} {
      allow read: if hasRole('admin') || (isSignedIn() && resource.data.userId == request.auth.uid);
      allow write: if hasRole('admin');
    }

    // Trial Usage: User can create once per app, only Admin/System can update status
    match /trialUsage/{trialId} {
      allow read: if isSignedIn() && (resource.data.userId == request.auth.uid || hasRole('admin'));
      allow create: if isSignedIn() && request.resource.data.userId == request.auth.uid; 
      allow update: if hasRole('admin');
    }
  }
}
```
