Coi cách tạo project fireabase:
https://github.com/volong24071995/Firebase

Sau khi tạo xong tạo db cho 2 loại firebase database và firebasestore vs server public

Lấy các giá trị config

Config lại rules cho firebasestore:

rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    // This rule allows anyone with your Firestore database reference to view, edit,
    // and delete all data in your Firestore database. It is useful for getting
    // started, but it is configured to expire after 30 days because it
    // leaves your app open to attackers. At that time, all client
    // requests to your Firestore database will be denied.
    //
    // Make sure to write security rules for your app before that time, or else
    // all client requests to your Firestore database will be denied until you Update
    // your rules
    match /{document=**} {
      allow read, write: if true;
    }
  }
}

Cài node.js
Run cmd tại patch source code:
npm install
npm start

Cài live server cho visual code
Run source done