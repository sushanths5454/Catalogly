# Implementation and Development Workflow

## Overview

Catalogly is an iOS proof of concept built around a product discovery and enquiry journey. The implementation described here uses UIKit screens, a network/API layer, and view-model logic.

## Development plan

Approximately 40–45 minutes were spent on planning before implementation. During this stage, the requirements were reviewed, UI references were explored, the main screens and user journey were identified, and the architecture was considered.

The implementation then followed this sequence:

1. **Project setup:** Created the Xcode project and organised the initial code.
2. **Networking and data flow:** Added a network layer to perform API requests and decode the returned data into the expected models. View-model logic and view controllers were used to connect data to the UI.
3. **Home screen:** Built the tab-based app structure. The home screen presents products and category options; a collection view is used for category selection and a table view below it presents product content.
4. **Category selection:** Implemented selection behaviour so the product content can respond to the selected category.
5. **Product details:** Added a product detail screen with navigation/back behaviour, product information, an Add to Cart action, and an Add Inquiry action.
6. **Cart:** Added cart behaviour so products selected with Add to Cart appear in the Cart tab. This documentation does not assume cart data persists after the app is closed unless that behaviour is implemented separately.
7. **Enquiry form:** Added fields for full name, phone number, email, quantity, and an optional message.
8. **Email hand-off:** On submission, the app prepares an email template populated with the entered form details and opens the email composition flow for the user to review and send.
9. **Profile placeholder:** Left the Profile screen blank/placeholder because the working assumption is that the user is already logged in and profile/authentication is outside the current scope.

## Main user flow

Home → browse or select a category/search → open a product → add it to the cart or choose Add Inquiry → fill in the enquiry form → submit → review the pre-filled email and tap Send.

## Architecture responsibilities

- **Network/API layer:** Makes requests and handles response decoding.
- **View models:** Hold or prepare presentation data and coordinate view-facing logic where implemented.
- **View controllers and views:** Display the home, product details, cart, and enquiry UI, and respond to user actions.
- **Cart logic:** Tracks products added to the cart and makes them visible in the Cart tab.
- **Email composition:** Creates the enquiry subject/body from form values and hands the draft to a compatible email application.

The exact class names and boundaries should be updated to match the final source code.

## Validation checklist

Before submission, verify the following against the running app:

- [ ] App launches in the selected simulator/device.
- [ ] Product data loads successfully from the configured backend/API.
- [ ] Category selection updates the displayed products.
- [ ] Search returns the expected products.
- [ ] Product detail navigation and back navigation work.
- [ ] Adding a product updates the Cart tab.
- [ ] Required enquiry fields are validated.
- [ ] The email draft contains the correct customer details, quantity, optional message, and product context.
- [ ] The user can review the email before sending.
- [ ] The app handles an unavailable email app/configuration gracefully.
- [ ] No unimplemented functionality is claimed in the README.
