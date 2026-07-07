# Quicklime — Community Routine Management System

Quicklime is a deeply integrated, cross-platform routine management system designed for university classes and organized communities. It provides a centralized "source of truth" for class schedules, upcoming events, and shared academic resources. By leveraging a role-based architecture, it empowers Class Representatives (CRs) to manage the class environment while providing students with a seamless, real-time experience.

The project is built with **Swiss editorial minimalism** at its core — prioritizing content clarity through whitespace, precision typography, and purposeful motion.

---

## 🚀 Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
   npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **src/app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

---

## 🛠 Project Structure & Sub-projects

The repository is organized as a unified workspace containing two primary sub-projects:

### 1. Frontend Mobile Application (`/src`)
A high-performance universal app built with **Expo (SDK 56)** and **React Native**. It handles the entire user interface, real-time data synchronization, and local notifications.

- **Tech Stack:** TypeScript, Expo Router (v3), React Native Reanimated, Firebase Client SDK.
- **Key Responsibilities:**
  - File-based navigation and deep linking.
  - Real-time Firestore listeners for instant UI updates.
  - Direct integration with Firebase Storage for file uploads/downloads.
  - Push notification registration via Expo Notifications.

### 2. Backend Cloud Functions (`/functions`)
A serverless backend running on **Node.js 20**. It performs administrative tasks that require elevated privileges or background processing.

- **Tech Stack:** TypeScript, Firebase Admin SDK, Firebase Functions (v2).
- **Key Responsibilities:**
  - **RBAC Management:** Setting custom JWT claims (`role`, `workspaceId`) on user tokens.
  - **Automated Triggers:** Sending push notifications when events or routines are updated.
  - **Data Integrity:** Validating routine slot overlaps and unique invite codes.
  - **Cleanup Jobs:** Scheduled functions to refresh signed download URLs and manage storage.

---

## ✨ Exhaustive Feature List

### Authentication & Identity
- **Multi-Provider Auth:** Support for Google Sign-In and Email/Password via Firebase Auth.
- **Identity Sync:** Automatic creation of a `users/{uid}` profile document on first sign-up.
- **Custom JWT Claims:** Secure, server-side role assignment (`cr` or `student`) that persists in the user's token for low-latency security rule checks.

### Workspace Management
- **Workspace Creation:** CRs can create a dedicated workspace with a single click.
- **Invite System:** 6-character unique alphanumeric invite codes for joining.
- **Dynamic Membership:** Real-time member lists and atomic member-count tracking.
- **Role Elevation:** Automatically assigns "Class Representative" status to the workspace creator.

### Routine & Schedule
- **Day-by-Day View:** Organized view of classes for each day of the week (Mon-Sun).
- **Course-First Editing:** CRs can add a course once and apply it to multiple days with different times in a single batch operation.
- **Conflict Validation:** Server-side and client-side logic to prevent overlapping class slots.
- **Current Class Highlight:** Visual indicator for classes currently in progress.

### Event Tracking
- **Categorization:** Events are tagged as `Test`, `Extra Class`, `Assignment`, or `Notice`.
- **Rich Metadata:** Support for titles, descriptions, dates, times, and linked courses.
- **Chronological Grouping:** Events are grouped by date (Today, Tomorrow, etc.) for easy scanning.

### Resource Management (Attachments)
- **Direct-to-Cloud Upload:** Files up to 25MB uploaded directly to Firebase Storage.
- **Secure Access:** Storage rules restricted by `workspaceId`.
- **Signed URLs:** Automated generation of temporary download URLs for enhanced security.
- **Supported Formats:** Images, PDFs, Word/Excel documents, and plain text.

### Notifications & Communication
- **Instant Alerts:** Push notifications delivered within seconds of event creation/modification.
- **Routine Change Alerts:** Automated notifications when the weekly schedule is updated.
- **Deep Linking:** Tapping a notification opens the app directly to the relevant event or routine screen.

---

## 🏗 Technical Architecture

### Database Schema (Firestore)
- `users/{uid}`: Global user profiles.
- `workspaces/{workspaceId}`: Workspace settings and invite codes.
- `workspaces/{workspaceId}/members/{uid}`: Sub-collection for member details.
- `workspaces/{workspaceId}/routines/{dayIndex}`: Documents for each day of the week containing an array of `Slot` objects.
- `workspaces/{workspaceId}/events/{eventId}`: Individual event documents with nested `Attachment` arrays.

### Security Model
Quicklime uses a "Zero-Trust" approach where every database and storage access is verified via **Firestore/Storage Security Rules**. Rules check the `request.auth.token` for `role == 'cr'` and matching `workspaceId`, ensuring data isolation between different classes.

### Under-the-Hood Optimizations
- **Atomic Operations:** Uses `FieldValue.increment` for member counts to prevent race conditions.
- **Context-Aware State:** Uses custom hooks (`useAuth`, `useWorkspace`, `useRoutine`) and React Context to share real-time Firebase listeners across the app, preventing redundant database reads.
- **Persistence:** Custom `getReactNativePersistence` with `AsyncStorage` ensures auth state persists correctly across app restarts on mobile.
- **Compiled Backend:** Cloud Functions are pre-compiled from TypeScript to optimized JavaScript (`lib/`) for faster execution.

---

## 🛠 Setup & Installation

### Prerequisites
- Node.js (v20+)
- Expo CLI (`npx expo`)
- Firebase CLI (`npm install -g firebase-tools`)
- EAS CLI (for builds)

### 1. Environment Configuration
Create a `.env` file in the root directory:
```env
EXPO_PUBLIC_FIREBASE_API_KEY=your_api_key
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
EXPO_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
EXPO_PUBLIC_FIREBASE_APP_ID=your_app_id

# Set to true to use local emulators
EXPO_PUBLIC_USE_FIREBASE_EMULATOR=true
```

### 2. Install Dependencies
```bash
# Root (Frontend)
npm install

# Functions (Backend)
cd functions
npm install
npm run build
```

### 3. Running Locally (Emulator Suite)
The project is configured to work with the Firebase Emulator Suite for a fully offline dev experience.
```bash
# Start Emulators (from root)
firebase emulators:start

# Start Expo (new terminal)
npx expo start
```

---

## 📖 Usage Examples

### Deep Linking
The app supports the `quicklime://` scheme.
- **Event Detail:** `quicklime://workspace/{id}/events/{eventId}`
- **Routine View:** `quicklime://workspace/{id}/routine`

### Programmatic Function Call (Backend)
Example of how the frontend triggers a workspace creation:
```typescript
import { httpsCallable } from 'firebase/functions';
import { functions } from './lib/firebase';

const createWorkspace = httpsCallable(functions, 'createWorkspace');
const result = await createWorkspace({ name: "CSE Batch 2025" });
console.log(result.data.inviteCode); // "A1B2C3"
```

### Typography System
Usage of custom design tokens in code:
```tsx
<Typography variant="h1">Today</Typography> // Instrument Sans 28pt
<Typography variant="time">10:00 AM</Typography> // Geist Mono
```

---

## 🎨 Design Philosophy
Quicklime follows **Swiss Editorial Minimalism**:
- **Typography:** Instrument Sans (Grotesque) for UI; Geist Mono for data.
- **Colors:** Warm off-white backgrounds (#F7F6F3), Deep Sage accent (#2D6A4F).
- **Structure:** No borders where whitespace can suffice. No shadows where elevation can be expressed through color.

---

## 📚 Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

---

## 🤝 Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.

---
*Created and maintained by the Quicklime Team. Distributed under the MIT License.*
