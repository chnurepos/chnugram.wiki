# 3. Non-Functional Requirements

## NFR Table

| # | Category | Requirement | Acceptance Criterion |
|---|---|---|---|
| NFR-01 | Performance | The login page loads in under 3 seconds under normal network conditions | Measured using browser DevTools / Lighthouse |
| NFR-02 | Performance | Chat list and conversation pages respond to user actions without noticeable delay | Verified during manual testing in browser |
| NFR-03 | Usability | A new user can log in and open a conversation without additional instructions | Usability test with a person unfamiliar with the system |
| NFR-04 | Usability | The interface clearly distinguishes chats, messages, and input controls | Reviewed during QA testing |
| NFR-05 | Responsiveness | The application interface is usable on desktop and mobile screen sizes | Tested in browser responsive mode and on a real device |
| NFR-06 | Responsiveness | On smaller screens, chat layout remains readable and usable without breaking UI elements | Manual testing on mobile viewport sizes |
| NFR-07 | Reliability | Sent messages are displayed correctly in the conversation after sending | Verified by manual testing of message flow |
| NFR-08 | Reliability | Chat history is displayed in correct chronological order | Verified by manual testing with multiple messages |
| NFR-09 | Compatibility | The application works correctly in Chrome, Firefox, and Edge (latest versions) | Manual testing in all three browsers |
| NFR-10 | Security | Only authenticated users can access personal chats and messaging functionality | Verified by attempting access without valid authentication |