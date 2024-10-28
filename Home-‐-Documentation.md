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

## Technical Architecture

### Core Components

1. **Storage Management**

```13:73:content.js
class StorageManager {
  /**
   * Retrieves prompts from Chrome storage.
   * @returns {Promise<Array>} Resolves with the list of prompts.
   */
  static getPrompts() {
    return new Promise((resolve) => {
      chrome.storage.sync.get('prompts', data => {
        resolve(data.prompts || []);
      });
    });
  }

  /**
   * Saves a new prompt to Chrome storage.
   * @param {Object} prompt - The prompt object to save.
   * @returns {Promise<void>}
   */
  static savePrompt(prompt) {
    return new Promise((resolve) => {
      chrome.storage.sync.get('prompts', data => {
        const prompts = data.prompts || [];
        prompts.push(prompt);
        chrome.storage.sync.set({ prompts }, () => {
          console.log('New prompt saved');
          resolve();
        });
      });
    });
  }

  /**
   * Sets up a listener for storage changes.
   * @param {Function} callback - The callback to execute on changes.
   */
  static onChange(callback) {
    chrome.storage.onChanged.addListener(callback);
  }
  /**
   * Retrieves the button position from storage.
   * @returns {Promise<{x: number, y: number}>} The saved position or default values.
   */
  static getButtonPosition() {
    return new Promise((resolve) => {
      chrome.storage.sync.get('buttonPosition', data => {
        resolve(data.buttonPosition || { x: 75, y: 100 }); // Default position
      });
    });
  }

  /**
   * Saves the button position to storage.
   * @param {Object} position - The position object with x and y coordinates.
   */
  static saveButtonPosition(position) {
    return new Promise((resolve) => {
      chrome.storage.sync.set({ buttonPosition: position }, resolve);
    });
  }
}
```


2. **UI Management**

```78:768:content.js
class UIManager {
  /**
   * Initializes and injects the Prompt Manager button into the page.
   * @param {Array} prompts - List of prompt objects to display.
   */
  static async injectPromptManagerButton(prompts) {
    // Prevent duplicate injections
    if (document.getElementById('prompt-button-container')) {
      console.log('Prompt button container already exists.');
      return;
    }

    // Retrieve saved button position
    const position = await StorageManager.getButtonPosition();

    // Create container for the button and prompt list
    const container = document.createElement('div');
    container.id = 'prompt-button-container';
    Object.assign(container.style, {
      position: 'fixed',
      zIndex: '9999',
      bottom: `${position.y}px`,
      right: `${position.x}px`,
      width: '40px',
      height: '40px',
      userSelect: 'none',
      cursor: 'move', // Indicates draggable element
    });
    console.log('Container created');

    // Create the Prompt Manager button
    const button = document.createElement('button');
    button.id = 'prompt-button';

    // Define button styles
    const buttonStyles = {
      width: '100%',
      height: '100%',
      backgroundColor: '#3375b1',
      backgroundRepeat: 'no-repeat',
      backgroundSize: '50%',
      backgroundPosition: 'center',
      cursor: 'pointer',
      color: '#000',
      borderRadius: '50%',
      boxShadow: '0 2px 8px rgba(0, 0, 0, 0.15)',
      transition: 'all 0.3s ease', // Smooth transitions
    };
    // Apply styles to the button
    Object.entries(buttonStyles).forEach(([key, value]) => {
      button.style[key] = value;
    });

    // Add hover effect using CSS
    const style = document.createElement('style');
    style.textContent = `
      #prompt-button:hover {
        background-color: #285d8f !important;
      }
    `;
    document.head.appendChild(style);

    button.title = 'Prompt Manager';
    console.log('Button created');

    // Set the button icon
    const iconUrl = chrome.runtime.getURL('icons/icon-button.png');
    button.style.backgroundImage = `url(${iconUrl})`;

    // Append button to the container
    container.appendChild(button);
    console.log('Button appended to container');

    // Create the prompt list dropdown
    const promptList = UIManager.createPromptList(prompts);
    container.appendChild(promptList);

    // Append the container to the body
    document.body.appendChild(container);
    console.log('Container appended to body');

    // Initialize variables for handling prompt list visibility
    let closeTimer = null;
    let isOpen = false;  // Tracks if the prompt list is open
    const CLOSE_DELAY = 1000; // 1 second delay before closing

    // Event listener for button click to toggle prompt list
    button.addEventListener('click', (e) => {
      e.stopPropagation();
      if (isOpen) {
        UIManager.hidePromptList(promptList);
        isOpen = false;
      } else {
        UIManager.showPromptList(promptList);
        isOpen = true;
      }
    });
    // Event listeners for hover to show/hide prompt list
    button.addEventListener('mouseenter', (e) => {
      e.stopPropagation();
      if (closeTimer) {
        clearTimeout(closeTimer);
        closeTimer = null;
      }
      UIManager.showPromptList(promptList);
      isOpen = true;
    });

    button.addEventListener('mouseleave', (e) => {
      e.stopPropagation();
      startCloseTimer(e);
    });

    promptList.addEventListener('mouseenter', () => {
      if (closeTimer) {
        clearTimeout(closeTimer);
        closeTimer = null;
      }
    });

    promptList.addEventListener('mouseleave', (e) => {
      startCloseTimer(e);
    });

    /**
     * Starts a timer to close the prompt list after a delay.
     * @param {MouseEvent} event - The mouse event triggering the timer.
     */
    function startCloseTimer(event) {
      if (closeTimer) {
        clearTimeout(closeTimer);
      }
      
      closeTimer = setTimeout(() => {
        const buttonRect = button.getBoundingClientRect();
        const listRect = promptList.getBoundingClientRect();
        const mouseX = event.clientX;
        const mouseY = event.clientY;

        const isOverButton = (
          mouseX >= buttonRect.left && 
          mouseX <= buttonRect.right && 
          mouseY >= buttonRect.top && 
          mouseY <= buttonRect.bottom
        );

        const isOverList = (
          mouseX >= listRect.left && 
          mouseX <= listRect.right && 
          mouseY >= listRect.top && 
          mouseY <= listRect.bottom
        );

        if (!isOverButton && !isOverList) {
          UIManager.hidePromptList(promptList);
          isOpen = false;
        }
        closeTimer = null;
      }, CLOSE_DELAY);
    }
    // Event listener to close prompt list when clicking outside
    document.addEventListener('click', (e) => {
      if (isOpen && !button.contains(e.target) && !promptList.contains(e.target)) {
        UIManager.hidePromptList(promptList);
        isOpen = false;
      }
    });

    // Add drag functionality to the container
    let isDragging = false;
    let currentX;
    let currentY;
    let initialX;
    let initialY;

    container.addEventListener('mousedown', startDragging);
    document.addEventListener('mousemove', drag);
    document.addEventListener('mouseup', stopDragging);

    /**
     * Handler to initiate dragging of the container.
     * @param {MouseEvent} e - The mouse event.
     */
    function startDragging(e) {
      // Only start drag if the button itself is being dragged
      if (e.target.id === 'prompt-button') {
        isDragging = true;
        
        const rect = container.getBoundingClientRect();
        initialX = e.clientX;
        initialY = e.clientY;
        
        // Store initial right/bottom values
        currentX = parseInt(container.style.right);
        currentY = parseInt(container.style.bottom);
        
        container.style.transition = 'none'; // Disable transitions during drag
      }
    }
    /**
     * Handler to perform dragging of the container.
     * @param {MouseEvent} e - The mouse event.
     */
    function drag(e) {
      if (isDragging) {
        e.preventDefault();
        
        // Calculate movement delta
        const deltaX = initialX - e.clientX;
        const deltaY = initialY - e.clientY;
        
        // Update position based on movement
        let newX = currentX + deltaX;
        let newY = currentY + deltaY;

        // Constrain within window bounds
        newX = Math.min(Math.max(newX, 0), window.innerWidth - container.offsetWidth);
        newY = Math.min(Math.max(newY, 0), window.innerHeight - container.offsetHeight);

        container.style.right = `${newX}px`;
        container.style.bottom = `${newY}px`;
      }
    }

    /**
     * Handler to stop dragging and save the new position.
     */
    async function stopDragging() {
      if (isDragging) {
        isDragging = false;
        container.style.transition = 'all 0.3s ease'; // Re-enable transitions

        // Save the new button position to storage
        await StorageManager.saveButtonPosition({
          x: parseInt(container.style.right),
          y: parseInt(container.style.bottom)
        });
      }
    }
  }
  /**
   * Creates the prompt list dropdown element.
   * @param {Array} prompts - List of prompt objects.
   * @returns {HTMLElement} The prompt list element.
   */
  static createPromptList(prompts) {
    const promptList = document.createElement('div');
    promptList.id = 'prompt-list';
    Object.assign(promptList.style, {
      position: 'absolute',
      bottom: '50px',
      right: '0',
      backgroundColor: '#fff',
      border: '1px solid #ccc',
      padding: '10px',
      borderRadius: '8px',
      boxShadow: '0 2px 8px rgba(0, 0, 0, 0.15)',
      display: 'none',
      width: '200px',
      zIndex: '10000',
      opacity: '0',
      transform: 'translateY(20px)',
      transition: 'opacity 0.1s ease, transform 0.1s ease',
    });

    // Create a scrollable container for prompts
    const promptsContainer = document.createElement('div');
    Object.assign(promptsContainer.style, {
      maxHeight: '300px', // Adjusted to accommodate search bar
      overflowY: 'auto',
      marginBottom: '8px'
    });

    // Populate the prompts container with individual prompt items
    prompts.forEach(prompt => {
      const promptItem = UIManager.createPromptItem(prompt);
      promptsContainer.appendChild(promptItem);
    });

    promptList.appendChild(promptsContainer);
    promptList.appendChild(UIManager.createBottomMenu());

    return promptList;
  }
  /**
   * Creates an individual prompt item element.
   * @param {Object} prompt - The prompt object.
   * @returns {HTMLElement} The prompt item element.
   */
  static createPromptItem(prompt) {
    const promptItem = document.createElement('div');
    Object.assign(promptItem.style, {
      padding: '4px',
      borderRadius: '6px',
      fontFamily: 'Helvetica, Verdana, Geneva, Tahoma, sans-serif',
      fontSize: '14px',
      color: '#222222',
      cursor: 'pointer',
      transition: 'background-color 0.2s ease'
    });
    promptItem.textContent = prompt.title;

    // Event: Insert prompt into input box on click
    promptItem.addEventListener('click', async () => {
      const inputBox = InputBoxHandler.getInputBox();
      if (!inputBox) {
        console.error('Input box not found.');
        return;
      }

      // Get the parent prompt list element
      const promptList = document.getElementById('prompt-list');
      if (!promptList) {
        console.error('Prompt list not found.');
        return;
      }

      await PromptManager.insertPrompt(inputBox, prompt.content, promptList);
    });

    // Hover effects handled by CSS
    promptItem.addEventListener('mouseover', () => {
      if (promptItem.style.backgroundColor !== '#f0f0f0') {
        promptItem.style.backgroundColor = '#f5f5f5';
      }
    });

    promptItem.addEventListener('mouseout', () => {
      if (promptItem.style.backgroundColor !== '#f0f0f0') {
        promptItem.style.backgroundColor = '';
      }
    });

    return promptItem;
  }
  /**
   * Creates the bottom menu with the "Save Prompt" button and search input.
   * @returns {HTMLElement} The bottom menu element.
   */
  static createBottomMenu() {
    const bottomMenu = document.createElement('div');
    Object.assign(bottomMenu.style, {
      position: 'sticky',
      bottom: '0',
      backgroundColor: '#fff',
      borderTop: '1px solid #eee',
      paddingTop: '8px'
    });

    // Create search input for filtering prompts
    const searchInput = document.createElement('input');
    searchInput.id = 'prompt-search-input';
    searchInput.type = 'text';
    searchInput.placeholder = 'Type to search';
    Object.assign(searchInput.style, {
      width: '100%',
      paddingLeft: '5px',
      paddingTop: '2px',
      paddingBottom: '2px',
      color: '#222222',
      fontSize: '12px',
      fontFamily: 'Helvetica, Verdana, Geneva, Tahoma, sans-serif',
      borderRadius: '6px',
      border: '1px solid #3375b1',
      boxSizing: 'border-box',
      minHeight: '12px',
      userSelect: 'none',
      WebkitUserSelect: 'none', // For WebKit browsers
    });

    let selectedIndex = -1;
    // Keyboard navigation for the search input
    searchInput.addEventListener('keydown', (e) => {
      const visiblePrompts = Array.from(document.querySelectorAll('#prompt-list > div:first-child > div'))
        .filter(item => item.style.display !== 'none');
      
      switch(e.key) {
        case 'ArrowDown':
          e.preventDefault();
          selectedIndex = Math.min(selectedIndex + 1, visiblePrompts.length - 1);
          updateSelection(visiblePrompts);
          break;
        case 'ArrowUp':
          e.preventDefault();
          selectedIndex = Math.max(selectedIndex - 1, -1);
          updateSelection(visiblePrompts);
          break;
        case 'Enter':
          e.preventDefault();
          if (selectedIndex >= 0 && selectedIndex < visiblePrompts.length) {
            visiblePrompts[selectedIndex].click();
          } else if (visiblePrompts.length === 1) {
            visiblePrompts[0].click();
          }
          break;
        case 'Escape':
          e.preventDefault();
          selectedIndex = -1;
          updateSelection(visiblePrompts);
          const promptList = document.getElementById('prompt-list');
          if (promptList) {
            UIManager.hidePromptList(promptList);
          }
          break;
      }
    });
    /**
     * Updates the selection highlight based on keyboard navigation.
     * @param {Array} visiblePrompts - Array of visible prompt elements.
     */
    function updateSelection(visiblePrompts) {
      visiblePrompts.forEach((item, index) => {
        if (index === selectedIndex) {
          item.style.backgroundColor = '#f0f0f0';
        } else {
          item.style.backgroundColor = '';
        }
      });

      // Ensure the selected item is visible within the scrollable area
      if (selectedIndex >= 0) {
        const selectedItem = visiblePrompts[selectedIndex];
        selectedItem.scrollIntoView({ block: 'nearest' });
      }
    }

    // Reset selection when filtering prompts
    searchInput.addEventListener('input', (e) => {
      const searchTerm = e.target.value.toLowerCase();
      const promptItems = document.querySelectorAll('#prompt-list > div:first-child > div');
      
      selectedIndex = -1; // Reset selection
      promptItems.forEach(async item => {
        // Get the corresponding prompt object from storage
        const prompts = await StorageManager.getPrompts();
        const prompt = prompts.find(p => p.title === item.textContent);
        
        if (prompt) {
          const title = prompt.title.toLowerCase();
          const content = prompt.content.toLowerCase();
          // Show item if either title or content includes the search term
          item.style.display = (title.includes(searchTerm) || content.includes(searchTerm)) ? 'block' : 'none';
          item.style.backgroundColor = ''; // Clear any highlighting
        }
      });
    });
    // Create "Save Prompt" button
    const saveButton = document.createElement('button');
    saveButton.textContent = 'Save prompt';
    Object.assign(saveButton.style, {
      width: '100%',
      padding: '5px',
      backgroundColor: '#3375b1',
      fontSize: '12px',
      fontFamily: 'Helvetica, Verdana, Geneva, Tahoma, sans-serif',
      color: '#fff',
      border: 'none',
      borderRadius: '6px',
      cursor: 'pointer',
      marginBottom: '8px',
      display: 'none' // Initially hidden
    });

    // Check initial content state to determine button visibility
    const inputBox = InputBoxHandler.getInputBox();
    if (inputBox) {
      const content = PromptManager.getInputContent(inputBox);
      saveButton.style.display = content.trim() ? 'block' : 'none';
    }

    // Event listener for saving a new prompt
    saveButton.addEventListener('click', () => {
      const inputBox = InputBoxHandler.getInputBox();
      if (inputBox) {
        const content = PromptManager.getInputContent(inputBox);
        
        if (content.trim()) {
          saveButton.style.display = 'none';
          searchInput.style.display = 'none'; // Hide search input when saving
          const titleInputDiv = UIManager.createTitleInputDiv(content);
          const promptList = document.getElementById('prompt-list');
          promptList.appendChild(titleInputDiv);
        } else {
          alert('The input area is empty. Please enter some text before saving.');
        }
      }
    });
    bottomMenu.appendChild(saveButton);
    bottomMenu.appendChild(searchInput);
    return bottomMenu;
  }
  /**
   * Creates the title input section for saving a new prompt.
   * @param {string} content - The content of the prompt.
   * @returns {HTMLElement} The title input div.
   */
  static createTitleInputDiv(content) {
    const titleInputDiv = document.createElement('div');
    titleInputDiv.style.marginTop = '4px';
    
    // Create a "Save" button for the title input
    const saveTitleButton = document.createElement('button');
    saveTitleButton.textContent = 'Save';
    Object.assign(saveTitleButton.style, {
      width: '100%',
      padding: '5px',
      backgroundColor: '#3375b1',
      color: '#fff',
      border: 'none',
      borderRadius: '6px',
      cursor: 'pointer',
      fontSize: '12px',
      fontFamily: 'Helvetica, Verdana, Geneva, Tahoma, sans-serif',
      marginBottom: '8px' // Add space below the button
    });
    
    // Create an input field for the prompt title
    const titleInput = document.createElement('input');
    titleInput.type = 'text';
    titleInput.placeholder = 'Enter title';
    Object.assign(titleInput.style, {
      fontSize: '12px',
      fontFamily: 'Helvetica, Verdana, Geneva, Tahoma, sans-serif',
      borderRadius: '6px',
      width: '100%',
      padding: '3px',
      boxSizing: 'border-box',
      color: '#222222',
    });
    // Append the "Save" button and title input to the div
    titleInputDiv.appendChild(saveTitleButton);
    titleInputDiv.appendChild(titleInput);

    // Event listener for saving the new prompt
    saveTitleButton.addEventListener('click', async () => {
      const title = titleInput.value.trim();
      if (title) {
        await StorageManager.savePrompt({ title, content });
        titleInputDiv.remove();
        
        // Show the "Save Prompt" button and search input again
        const promptList = document.getElementById('prompt-list');
        if (promptList) {
          const saveButton = promptList.querySelector('button:last-child');
          const searchInput = document.getElementById('prompt-search-input');
          if (saveButton) saveButton.style.display = 'block';
          if (searchInput) {
            searchInput.style.display = 'block';
            searchInput.focus(); // Focus the search input after saving
          }
        }
        
        // Refresh the prompt list with the newly added prompt
        const prompts = await StorageManager.getPrompts();
        UIManager.refreshPromptList(prompts);
      } else {
        alert('Please enter a title for the prompt.');
      }
    });
    return titleInputDiv;
  }
  /**
   * Toggles the visibility of the prompt list.
   * @param {HTMLElement} promptList - The prompt list element.
   */
  static togglePromptList(promptList) {
    // Toggle between showing and hiding the prompt list
    if (!promptList) {
      console.error('Prompt list not found for toggle.');
      return;
    }

    if (promptList.style.display === 'none') {
      UIManager.showPromptList(promptList);
    } else {
      UIManager.hidePromptList(promptList);
    }
  }

  /**
   * Shows the prompt list with animation and focuses the search input.
   */
  static showPromptList() {
    const promptList = document.getElementById('prompt-list');
    if (promptList) {
      promptList.style.display = 'block';
      setTimeout(() => {
        promptList.style.opacity = '1';
        promptList.style.transform = 'translateY(0)';
        UIManager.focusSearchInput(); // Focus search input when showing list
      }, 0);
    }
  }

  /**
   * Hides the prompt list with animation and resets search/filter states.
   * @param {HTMLElement} promptList - The prompt list element.
   */
  static hidePromptList(promptList) {
    if (!promptList) {
      console.error('Prompt list not found for hiding.');
      return;
    }

    // Animate hiding the prompt list
    promptList.style.opacity = '0';
    promptList.style.transform = 'translateY(20px)';
    
    // Reset search input and prompt item visibility
    const searchInput = document.getElementById('prompt-search-input');
    if (searchInput) {
      searchInput.value = '';
    }
    
    // Reset all prompt items to visible and clear any highlighting
    const promptItems = document.querySelectorAll('#prompt-list > div:first-child > div');
    promptItems.forEach(item => {
      item.style.display = 'block';
      item.style.backgroundColor = '';
    });

    // After animation, hide the prompt list
    setTimeout(() => {
      if (promptList) {
        promptList.style.display = 'none';
      }
    }, 300);
  }
  /**
   * Refreshes the prompt list with updated prompts.
   * @param {Array} prompts - List of updated prompt objects.
   */
  static refreshPromptList(prompts) {
    const promptList = document.getElementById('prompt-list');
    if (!promptList) {
      console.error('Prompt list not found for refresh.');
      return;
    }

    // Clear existing content in the prompt list
    promptList.innerHTML = '';

    // Create a new scrollable container for prompts
    const promptsContainer = document.createElement('div');
    Object.assign(promptsContainer.style, {
      maxHeight: '350px',
      overflowY: 'auto',
      marginBottom: '8px'
    });

    // Add updated prompts to the container
    prompts.forEach(prompt => {
      const promptItem = UIManager.createPromptItem(prompt);
      promptsContainer.appendChild(promptItem);
    });

    // Append the new prompts container and bottom menu to the prompt list
    promptList.appendChild(promptsContainer);
    promptList.appendChild(UIManager.createBottomMenu());
  }

  /**
   * Focuses the search input field within the prompt list.
   */
  static focusSearchInput() {
    const searchInput = document.getElementById('prompt-search-input');
    if (searchInput) {
      // Ensure focus occurs after the current execution stack
      window.requestAnimationFrame(() => {
        searchInput.focus();
        searchInput.select(); // Optionally select any existing text
      });
    }
  }
}
```


3. **Input Box Handler**

```7:152:inputBoxHandler.js
class InputBoxHandler {
    /**
     * Detects and retrieves the input box from supported websites.
     * @returns {HTMLElement|null} The input box element or null if not found.
     */
    static getInputBox() {
      const url = window.location.hostname;
  
      // ChatGPT (chat.openai.com)
      if (url.includes('chatgpt.com')) {
        const inputBox = document.getElementById('prompt-textarea');
        if (inputBox) {
          console.log('Input box found: ChatGPT');
          return inputBox;
        }
      }
  
      // Gemini (gemini.google.com)
      if (url.includes('gemini.google.com')) {
        const inputBox = document.querySelector('div.ql-editor[contenteditable="true"]');
        if (inputBox) {
          console.log('Input box found: Gemini');
          return inputBox;
        }
      }
  
      // NotebookLM (notebooklm.google.com)
      if (url.includes('notebooklm.google.com')) {
        const inputBox = document.querySelector('textarea');
        if (inputBox) {
          console.log('Input box found: NotebookLM');
          return inputBox;
        }
      }
  
      // Claude (claude.ai)
      if (url.includes('claude.ai')) {
        const inputBox = document.querySelector('div[contenteditable="true"]');
        if (inputBox) {
          console.log('Input box found: Claude');
          return inputBox;
        }
      }
  
      // Poe (poe.com)
      if (url.includes('poe.com')) {
        const inputBox = document.querySelector('textarea[class^="GrowingTextArea_textArea__"]');
        if (inputBox) {
          console.log('Input box found: Poe');
          return inputBox;
        }
      }
  
      // If no input box is found, log an error
      console.error('Input box not found on this page.');
      return null;
    }
    /**
     * Waits for the input box to be available in the DOM.
     * @returns {Promise<HTMLElement>} Resolves with the input box element.
     */
    static waitForInputBox() {
      return new Promise((resolve, reject) => {
        const checkExist = setInterval(() => {
          const inputBox = InputBoxHandler.getInputBox();
          if (inputBox) {
            clearInterval(checkExist);
            resolve(inputBox);
          }
        }, 500); // Check every 500ms
  
        // Timeout after 10 seconds
        setTimeout(() => {
          clearInterval(checkExist);
          reject("Input box not found after 10 seconds.");
        }, 10000);
      });
    }
    /**
     * Inserts a prompt into the detected input box.
     * @param {HTMLElement} inputBox - The input box element.
     * @param {string} content - The prompt content to insert.
     * @param {HTMLElement} promptList - The prompt list element to hide after insertion.
     */
    static async insertPrompt(inputBox, content, promptList) {
      if (!inputBox || !content || !promptList) {
        console.error('Missing required parameters for insertPrompt');
        return;
      }
  
      inputBox.focus();
      try {
        if (inputBox.contentEditable === 'true') {
          // For contenteditable elements (e.g., ChatGPT and Claude)
          inputBox.innerHTML = '';
          const textNode = document.createTextNode(content + '  '); // Add two spaces
          inputBox.appendChild(textNode);
  
          // Move cursor to the end of the content
          const range = document.createRange();
          range.selectNodeContents(inputBox);
          range.collapse(false);
          const sel = window.getSelection();
          sel.removeAllRanges();
          sel.addRange(range);
  
          // Trigger input event to notify the application of the change
          inputBox.dispatchEvent(new Event('input', { bubbles: true }));
  
        } else if (inputBox.tagName.toLowerCase() === 'textarea') {
          // For textarea elements (e.g., NotebookLM & Poe)
          inputBox.value = content + '  '; // Add two spaces
          inputBox.dispatchEvent(new Event('input', { bubbles: true }));
          inputBox.dispatchEvent(new Event('change', { bubbles: true }));
  
          // Adjust textarea height if necessary to fit content
          inputBox.style.height = 'auto';
          inputBox.style.height = `${inputBox.scrollHeight}px`;
        } else {
          console.error('Unknown input box type.');
          return;
        }
  
        // Hide the prompt list after inserting the prompt
        UIManager.hidePromptList(promptList);
      } catch (error) {
        console.error('Error inserting prompt:', error);
      }
    }
    /**
     * Retrieves the content from the input box.
     * @param {HTMLElement} inputBox - The input box element.
     * @returns {string} The content of the input box.
     */
    static getInputContent(inputBox) {
      if (inputBox.contentEditable === 'true') {
        return inputBox.innerText;
      } else if (inputBox.tagName.toLowerCase() === 'textarea') {
        return inputBox.value;
      }
      return '';
    }
  }
```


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