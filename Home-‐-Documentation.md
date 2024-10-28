I'll create comprehensive documentation for the Simple Prompt Manager Chrome extension.

# Simple Prompt Manager Documentation

## Overview

Simple Prompt Manager is a Chrome extension that helps users manage and quickly insert prompts into various AI chatbot platforms including ChatGPT, Claude, Gemini, NotebookLM, and Poe. The extension focuses on simplicity and ease of use while providing powerful prompt management features.

## Features

1. **Universal Compatibility**
- Works with multiple AI platforms:
  - ChatGPT (chatgpt.com)
  - Claude (claude.ai)
  - Google Gemini (gemini.google.com)
  - NotebookLM (notebooklm.google.com)
  - Poe (poe.com)

2. **Prompt Management**
- Create and save custom prompts
- Edit existing prompts
- Delete prompts
- Import/Export prompts in JSON format
- Search through saved prompts

3. **User Interface**
- Floating button interface that can be positioned anywhere on the screen
- Dark mode support
- Drag-and-drop positioning of the prompt manager button
- Hover-based menu activation


### Data Structure

Prompts are stored with the following structure:
```javascript
{
  id: string,          // UUID for unique identification
  title: string,       // Prompt title
  content: string,     // Prompt content
  createdAt: string,   // ISO timestamp
  updatedAt?: string   // ISO timestamp for updates
}
```

## Installation

1. Install from Chrome Web Store
2. The extension will automatically activate on supported AI chatbot platforms
3. A floating button will appear on the supported websites

## Usage

### Managing Prompts

1. **Creating a Prompt**
   - Click the extension icon in Chrome toolbar
   - Enter prompt title and content
   - Click "Save prompt"

2. **Using a Prompt**
   - On any supported AI platform, hover over the floating button
   - Select desired prompt from the list
   - Prompt will be automatically inserted into the chat input

3. **Editing/Deleting Prompts**
   - Hover over a prompt in the popup window
   - Click the edit (pencil) or delete (trash) icon
   - For editing, modify the content and click "Update"

4. **Import/Export**
   - Use the Import/Export buttons in the popup
   - Exports are saved as JSON files
   - Imported prompts are merged with existing ones based on timestamps

### Search Functionality

- Type in the search box to filter prompts
- Searches both titles and content
- Supports keyboard navigation (Up/Down arrows)
- Press Enter to select a prompt

## Technical Notes

### Storage
- Uses Chrome's sync storage for cross-device synchronization
- Prompts are automatically synced across browsers
- Storage format is JSON-based

### Security

```16:18:manifest.json
    "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'"
  },
```

- Implements content security policy
- Restricts script and object sources to extension only

### Performance
- Lazy loading of prompt list
- Efficient DOM manipulation
- Debounced search functionality
- Optimized storage operations

## Browser Support

- Chrome/Chromium-based browsers
- Supports both light and dark modes
- Responsive design for different screen sizes

## Development

### Project Structure
```
├── manifest.json           # Extension configuration
├── popup.html             # Main popup interface
├── settings.html          # Settings page
├── styles.css            # Global styles
├── javascript/
│   ├── content.js        # Main content script
│   ├── inputBoxHandler.js # Input detection/handling
│   ├── prompts.js        # Prompt management
│   ├── importExport.js   # Import/Export functionality
│   ├── links.js          # External link handling
│   └── utils.js          # Utility functions
└── icons/                # Extension icons and assets
```

### Building and Testing
1. Clone the repository
2. Load unpacked extension in Chrome
3. Make changes and reload extension
4. Test on supported platforms

## Future Enhancements
1. Support for additional AI platforms
2. Prompt categories/tags
3. Cloud backup options
4. Prompt sharing capabilities
5. Template variables support

This documentation provides a comprehensive overview of the Simple Prompt Manager extension. For specific implementation details, refer to the individual code files and comments within the source code.