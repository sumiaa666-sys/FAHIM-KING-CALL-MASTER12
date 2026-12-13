# FAHIM KING – DUAL EXPRESS CALL MASTER

এটি Android Studio-তে খোলার জন্য Kotlin source project।

## কী করে
- Android Notification Access চালু করলে অন্যান্য অ্যাপের কল-জাতীয় নোটিফিকেশন শনাক্ত করার চেষ্টা করে।
- নোটিফিকেশনে `Answer`, `Accept`, বা `Join` action থাকলে সেটি ড্যাশবোর্ডে আলাদা ANSWER বাটন হিসেবে দেখায়।
- MASTER ANSWER শুধু সেই নোটিফিকেশনগুলোর action পাঠায় যেগুলোতে ওই action সত্যিই দেওয়া আছে।

## গুরুত্বপূর্ণ সীমাবদ্ধতা
- এটি Dual Express বা Messenger-এর private call interface নিয়ন্ত্রণ করে না।
- Dual Express-এর ক্লোন করা অ্যাপের নোটিফিকেশন Android-এ দৃশ্যমান হতে হবে।
- নোটিফিকেশনে Answer/Accept/Join action না থাকলে অ্যাপ কল ধরতে পারবে না; বাটন নিষ্ক্রিয় থাকবে।
- Android-এর Notification Access অনুমতি দিলেই সব কলের action পাওয়া যায় না।
- Master action সবসময় সব কল ধরবে—এমন নিশ্চয়তা নেই। Android বা মূল অ্যাপ action প্রত্যাখ্যান করতে পারে।
- এই প্রকল্পটি source code; সরাসরি ইনস্টলযোগ্য APK নয়।

## Build
1. Android Studio-তে এই ফোল্ডার Open করুন।
2. Gradle sync সম্পন্ন করুন।
3. Build > Build APK(s) নির্বাচন করুন।
4. ফোনে ইনস্টল করার আগে Android-এর Notification Access অনুমতি নিজে চালু করুন।

## Privacy
Notification listener এই অ্যাপের ড্যাশবোর্ডে কল-জাতীয় নোটিফিকেশনের শিরোনাম/বার্তা দেখায়। কোনো সার্ভারে ডেটা পাঠায় না।
