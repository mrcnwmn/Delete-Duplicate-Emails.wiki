Often, you reply or forward an email, and both the forwarded and original email remains in your mailbox. Mac Mail does a decent job of organizing threads so you can expand them to see the conversation. Still, the emails remain, taking up space, and generally making it a little harder to find the message you need.

At least one mailbox must be selected. It will examine all the selected mailboxes.

When verifying mail, this script first looks at the subject, ignoring "Re:" and "Fwd:" parts of the subject. It looks at the attachment names, and if they match it then looks and the message body. If the body of an older email is contained within the body of a newer email, the older email is marked for deletion. Of two emails with the same subject, only the older email will be considered for deletion.

_Note: Attachments are not actually compared. This would take too long. The script just verifies that the names of the attachments are the same. This means it's possible that an email with a unique attachment will be deleted. This said, typically if the attachment is a document - it will have a unique name, and newer emails with the same filename will most likely be a newer versions of the same document. Most of similarly named attachments are screenshots or part of a signature._

Emails with be moved to the trash of the same account.

After the script is run, it's often a good idea to check the Trash folder, and check emails with attachments to make sure there is nothing that's absolutely needed.