Current as of 20 Feb, 2026
## App page
### Legend
(refer to the purple numbers 1-11 in desktop UI and mobile UI)
1. Chat input textbox
2. Send message button. If button is loading, it means messages cannot be sent at that moment.
3. Conversation history appears here. Blue = AI message, orange = your message
4. Username. Clicking on your username will reveal the email and text embedding algorithm
5. LLM model name
6. Delete account
7. Delete conversation history. Useful for troubleshooting "context length exceeded" error.
8. Repair AI. Deletes tool messages that were sent but did not receive results. Useful for troubleshooting "system message" error.
9. Print usage costs for current session
10. Log out
11. Mobile only. Drop-down icon. Click to toggle hide/reveal.

### Desktop interface
<img width="1080" height="auto" alt="Desktop UI layout" src="https://github.com/user-attachments/assets/e1c3c42c-cf57-4501-93a9-19282f8c9845" />

### Mobile interface 
Mobile UI is triggered when device width <768px
<img width="1080" height="auto" alt="Mobile UI layout" src="https://github.com/user-attachments/assets/ebd27e8f-3403-4f28-8f39-6b892039a848" />

### 9. Print usage cost

<img width="1080" height="auto" alt="print usage cost" src="https://github.com/user-attachments/assets/9c884d02-5852-47ca-89ab-a92c089f7080" />

12. Accumulated cost for this session. Input, user message; output, AI message.
13. Accumulated LLM-tokens consumed for this session

These metrics reset to 0 after you log out. The input cost starts at $0.03 because of the system prompt, which also counts as user input.

### 4. Username
Double clicking on the username will toggle this tray. You can see the text-embedding algorithm and your email.
<img width="1080" height="auto" alt="wiki-hidden-info" src="https://github.com/user-attachments/assets/d3507b4c-c983-4e8b-a6c3-f835aae7ca47" />

