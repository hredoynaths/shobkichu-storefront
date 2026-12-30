# Firebase setup

The storefront uses Firebase Authentication for customer sign-in and Cloud Firestore for shared products, delivery charges, and customer profiles. Admin signup is not public; access is granted by adding an account UID to the Firestore `admins` collection.

## Enable services and publish

1. In Firebase Console, select project `shobkichu-com-bd`.
2. Under **Authentication → Sign-in method**, enable **Email/Password**.
3. Create a Firestore database in production mode.
4. From this repository folder, run `firebase login`.
5. Deploy the site and Firestore rules with `firebase deploy --only hosting,firestore:rules`.

## Grant the first admin access

1. Use **Sign up** on the storefront to create the account that should manage the shop.
2. In Firebase Console, open **Authentication → Users** and copy that account's UID.
3. Open **Firestore Database → Data** and create a collection named `admins`.
4. Create a document whose document ID is exactly the copied UID. Add a string field such as `createdAt` with value `owner-approved`.
5. Log out and back in on the storefront. The account will now see the Admin dashboard.

Only project owners who can edit Firestore data can grant admin access. Never add an admin option to public signup.

## Current dashboard scope

Admins can add, edit, and delete shared products, change delivery charges, see customer profile counts, and disable or re-enable customer profiles. A disabled customer is signed out when their storefront session is next checked, but their Firebase Authentication identity remains. Permanently deleting Auth identities requires a trusted Admin SDK service, which is not included here. Orders and payment details are not saved or sent; no payment gateway is connected.
