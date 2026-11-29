# AI Usage Notes

## Tools used

- **ChatGPT (OpenAI):** Used to understand the assignment brief, clarify the expected user journey, compare implementation approaches, plan architecture/UI, troubleshoot issues, and help structure documentation.
- **GitHub Copilot:** Used as a coding assistant during implementation.
- **Google Stitch:** Used to explore UI design references based on the app requirements. The selected design direction was then implemented and adapted in the iOS project.

Record the exact model/version only if you can verify it from the tool's interface or history.

## Agent instruction files

No `CLAUDE.md`, `AGENTS.md`, or `.cursor/rules` file was described as being used for this project. If any such file was used or committed, list it here.

## Plan/specification

The assignment description was the primary specification. The work was planned before implementation, with approximately **40–45 minutes** spent clarifying the requirements, considering the UI, choosing the architecture, and outlining the user flow.

The implementation was then divided into the network/API layer, view-model/presentation logic, UIKit screens, product browsing and selection, product details, cart behaviour, and the enquiry/email flow.

## Key prompts or AI-assisted moments

These are summaries of the actual work described, rather than verbatim prompt transcripts:

1. Shared the project description with ChatGPT to understand the acceptance criteria and identify the required screens and user journey.
2. Gave the app requirements to Google Stitch to explore UI design references.
3. Used AI assistance while considering the architecture and separation between networking, view models, and view controllers.
4. Used coding assistance while implementing API data handling, the home screen's category/product sections, and product detail actions.
5. Used assistance while implementing the enquiry form and preparing an email with the form values pre-filled.

Replace these summaries with exact prompts if the assignment reviewer specifically asks for verbatim prompts.

## What AI got wrong / how issues were checked

AI-generated suggestions can be incomplete or may not match the existing project structure and actual device behaviour. Suggestions were treated as guidance and checked against the assignment, the code, and local Xcode behaviour.

One important limitation in the email approach is that opening a pre-filled email composer does not send the message automatically and does not guarantee that the recipient receives it. The user must tap **Send**, and the device must have a compatible email app/configuration. The project should display a suitable fallback/error message if the email flow cannot be opened.

During project setup, a missing `project.pbxproj` error also showed that the project archive/folder structure needed to be checked rather than assuming a downloaded archive was ready to open.

## Transparency

AI tools supported planning, design exploration, coding, and troubleshooting. The project implementation and its behaviour should be described according to what is actually present in the repository; do not claim unimplemented features or unverified test results.
