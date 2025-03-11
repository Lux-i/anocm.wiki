**Requirements:**
* Purpose:
  - The focus of ‘anocm‘ is to allow anonymous and secure messaging between users. Users should retain their full privacy by default, having full control on how the server handles their communication.
* Scope:
  - anocm aims to provide a simple and secure messaging application. The project is being developed as part of the 'ITP-PROJEKT' at UAS Technikum Wien.
* Functional Requirements / Core-Features:
  - Anonymous access: No account registration is required; users can join as guests.
  - Non-Persistent Message Storage: Messages exist only in memory and disappear after the conversation ends.
  - End-to-End Encryption: All messages are encrypted before being transmitted.
  - Customizable Message Retention: Users can define how long messages remain in memory before deletion.
* Technical Requirements:
  - Backend Technology Stack: Node.js with Express
  - Database: RedisDB (for in-memory message storage only)
  - Programming Languages: HTML, CSS, JavaScript/TypeScript
  - Libraries/Frameworks: Pure JavaScript or React/Angular
  - Design: SCSS/Tailwind/Bootstrap
  - Data Handling: Messages should never be written on the disk
* Constraints:
  - Messages should never be stored persistently.
  - The system should not rely on third-party analytics or telemetry.
  - Encryption keys must remain user-controlled.
* Assumptions:
  - Users will accept the limitation that lost messages cannot be recovered.
  - Users understand that full anonymity depends on their correct usage of the service.
* Acceptance Criteria:
  - Users can send and receive encrypted messages.
  - Messages disappear after the defined time limit.
  - No logs or personally identifiable information are stored on the server.
  - The chat UI is simple and functional.
* Risks
  - Security vulnerabilities (dependency or protocol implementation based)
  - Performance issues

