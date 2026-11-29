# Decisions and Assumptions

## Assumptions

- **Existing session:** The app flow assumes the user is already logged in. Authentication, registration, and account management were not part of the implemented PoC. The Profile tab is therefore a placeholder.
- **Primary user journey:** The priority is product discovery → product details → cart or enquiry.
- **Enquiry fields:** The form captures full name, phone number, email, quantity, and an optional message.
- **Email hand-off:** On submission, the app prepares an email containing the relevant customer and enquiry details and opens an email composition flow. The user remains responsible for reviewing and sending it.
- **Data source:** Product data is obtained through the app's network/API layer. The iOS client should use the project backend, rather than calling the Fake Store API directly, in line with the assignment requirement.

## Requirements simplified or deferred

- **Login/profile:** Deferred because the PoC assumes an authenticated user and focuses on the product flow.
- **Automated email delivery:** Not implemented. A pre-filled email composer is used so the user can inspect and send the message. This avoids adding an email-delivery service and credentials to the client.
- **Advanced cart capabilities:** The current cart focuses on reflecting products added during the app flow. Quantity editing, checkout, order creation, and durable cart persistence can be added later if required.
- **Production-level resilience:** Additional retry policies, offline support, advanced error reporting, and broader edge-case handling are deferred beyond the PoC.

## How the design can grow

- Keep networking in a dedicated network/API layer so endpoint and response changes do not have to be handled directly in view controllers.
- Keep presentation/data-flow logic in view models where used, separating it from UIKit screen code.
- Keep product, category, cart, and enquiry responsibilities logically separate so each can be extended independently.
- The cart can move to a persistent store or a shared cart service when cross-session persistence is needed.
- The enquiry flow can later submit to a backend endpoint that validates and records enquiries and sends email server-side.
- Add unit tests for response decoding, view-model logic, category/search behaviour, cart updates, and enquiry validation; add UI tests for the main journey.

