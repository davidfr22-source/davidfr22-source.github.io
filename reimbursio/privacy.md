---
layout: privacy
app: Reimbursio
effective_date: 2026-12-16
storage: device_optional_services
sharing: false
collects_data: true
deletion_note: Your iPhone may keep your saved Google sign-in and Claude API key after the app is gone. To remove them, sign out of Google and remove the Claude key in Reimbursio's Settings before you delete the app.
permissions:
  - name: Camera
    why: to scan your medical receipts. You can choose photos or files instead.
third_parties:
  - name: Google Drive and Google Sheets
    purpose: optional backup. Only if you sign in with Google, the app saves copies of your receipts and ledger to your own Google Drive.
    policy: https://policies.google.com/privacy
  - name: Anthropic (Claude)
    purpose: optional receipt reading. Only if you add your own Claude API key, the app may send a receipt and the text on it to Anthropic to read the date, provider and amount.
    policy: https://www.anthropic.com/legal/privacy
---
<h2>Information the developer receives</h2>
<p>None. Your receipts and ledger go only to the services above, and only if you turn them on. The developer has no server and can't see your records, your Google account or your API key.</p>

<h2>How Reimbursio uses your Google account</h2>
<p>Signing in with Google is optional. If you do:</p>
<ul>
  <li><strong>What it can access:</strong> only the files and folders Reimbursio creates in your Google Drive. It can't see anything else there. It also receives your basic Google profile, such as your email address, and shows the address in Settings so you know which account is in use.</li>
  <li><strong>What it does:</strong> creates a folder and a spreadsheet, and adds, updates, renames or removes its own files and rows to match your ledger.</li>
  <li><strong>What it stores:</strong> your Google sign-in is kept in the iPhone's secure keychain.</li>
  <li><strong>What it never does:</strong> sell Google data, use it for advertising, use it to train AI models, or share it with anyone.</li>
</ul>
<p>Reimbursio's use and transfer of information received from Google APIs adheres to the <a href="https://developers.google.com/terms/api-services-user-data-policy">Google API Services User Data Policy</a>, including the Limited Use requirements.</p>

<h2>Stopping the backup</h2>
<p>Sign out in Reimbursio's Settings at any time. You can also remove its access from your <a href="https://myaccount.google.com/connections">Google Account connections</a>. Files already in your Drive are yours and stay there until you delete them, even if you delete the app.</p>
