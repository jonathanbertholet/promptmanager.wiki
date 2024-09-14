Here is a sample **Privacy Policy** for your ChatGPT Prompt Manager Chrome Extension that you can add to your GitHub repository. This policy is designed to explain how your extension handles user data and its compliance with privacy practices.

---

## Privacy Policy for ChatGPT Prompt Manager Chrome Extension

**Last Updated:** 14/09/2024

### Introduction

The ChatGPT Prompt Manager Chrome Extension ("the Extension") provides users with the ability to save, manage, and insert predefined prompts into the ChatGPT interface for efficiency and convenience. This Privacy Policy explains how the Extension handles user data, the data it accesses, and how user privacy is protected.

### Data Collection and Use

The Extension does not collect, store, or transmit any personal data from users. All user-defined prompts are stored locally within the browser using the Chrome `storage.sync` API, which enables synchronization across devices when users are logged into their Chrome accounts. This data is only accessible by the user and is not transmitted or shared with any external servers or third-party services.

#### Specifically:
- **Prompts Data**: Any prompts saved by the user are stored locally and are synced across devices using the Chrome `storage.sync` API. This data is only accessible to the user within the Chrome browser and is not sent to any external parties.
  
- **Active Tab Permission**: The `activeTab` permission allows the Extension to interact with the active ChatGPT tab, injecting a dropdown of saved prompts for user convenience. This is only done within the active tab when the user is interacting with the ChatGPT interface.

- **Downloads Permission**: The `downloads` permission is used solely to allow users to export their saved prompts to a CSV file. No data is collected during this process.

### Data Sharing

The Extension does not share, sell, or otherwise distribute any personal data or saved prompt data to third parties. The data remains solely on the user's device and is only accessible by the user through the browser.

### Data Security

The Extension stores user data locally using Chrome's secure `storage.sync` API. Chrome handles the security and privacy of this storage. There is no external server that stores or processes user data, meaning that no sensitive information is transmitted over the internet.

### Permissions Used

- **`storage` Permission**: This is used to store and sync user-defined prompts locally and across devices.
- **`scripting` Permission**: This allows the Extension to inject a dropdown into the ChatGPT page for prompt management.
- **`activeTab` Permission**: This is required to modify the active ChatGPT tab by injecting the prompt dropdown.
- **`downloads` Permission**: This is needed to allow users to export their prompts as a CSV file.
  
These permissions are strictly used for the functionality of the Extension and do not result in the transmission of any personal data to external servers.

### Changes to This Privacy Policy

This Privacy Policy may be updated from time to time. If any significant changes are made, they will be reflected in this document and the last updated date will be revised. Users are encouraged to review this policy periodically to stay informed about how their data is being handled.

### Contact Information

If you have any questions or concerns about this Privacy Policy or the data practices of the ChatGPT Prompt Manager Chrome Extension, you can contact us at:

- Email: jbappstore459@gmail.com

---

### Summary

- **No personal data is collected**.
- **All prompt data is stored locally** using Chrome's `storage.sync` API.
- **Permissions are used solely** for the functionality of the Extension, with no third-party access or data sharing.

---

You can add this **Privacy Policy** to your GitHub repository and link it from your Chrome Web Store listing as required. Feel free to update the placeholders (like the date and contact email) as necessary.

Let me know if you'd like any additional modifications or clarifications!