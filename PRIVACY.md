# YouTube Share privacy policy

YouTube Share stores only what it needs to share videos between friends:

- **Your profile:** the email address, name and profile picture of the Google account you sign in with.
- **Your friends:** who you are friends with, and friend requests and invite links you created.
- **Shares:** which YouTube video you sent, to whom, when, the optional note and start time, and whether the recipient has seen it.
- **Likes:** who liked which shared video, and when. The sender sees every like; in a group share, the group's members do too.
- **Comments:** what you wrote on a shared video, when, and when you last read each conversation. On a group share the sender and the group's members see the comments; on a direct share only the sender and that recipient do. A deleted comment's text is erased.
- **Video details:** the public title, channel name and thumbnail of shared videos.

When notifications are enabled in the Android app, a Firebase Cloud Messaging (FCM) device token is stored with your account in the Supabase `device_tokens` table. The app removes the token from that table when you sign out or turn off notifications in the app.

Push notifications are delivered through FCM. Their payload includes the event type (share, like or comment), the share and YouTube video IDs, the actor's display name, and whether the event is on your share. When relevant it also includes the video title, start time, group name, a direct conversation's recipient ID, and a short comment preview. The Android app does not collect any additional data beyond the device token and the data described above.

YouTube Share does **not** collect your watch history, the pages you visit, or anything from YouTube beyond the video you choose to share.

Data is stored in a Supabase (Postgres) database and is only visible to you and the people you share with. Signing out removes the cached copies from your browser. To delete your account and data, open an issue on this repository or contact the maintainer.
