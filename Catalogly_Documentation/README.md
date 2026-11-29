# Catalogly iOS App

Catalogly is an iOS proof of concept for browsing products, filtering by category, searching, viewing product details, managing a cart, and submitting a product enquiry.

## Features

- **Home:** Displays featured products and category-based product browsing.
- **Categories:** Selecting a category updates the products shown.
- **Search:** Lets users find products.
- **Product details:** Shows product information and provides Add to Cart and Add Inquiry actions.
- **Cart:** Displays products added to the cart.
- **Enquiry:** Collects the customer's name, phone number, email, requested quantity, and an optional message. Submitting opens an email composition flow with a prepared subject/body and the entered details, so the user can review and send it.
- **Profile:** Placeholder screen; authentication and profile management are outside the current PoC.

## Assumptions and scope

The current flow assumes the user is already logged in. Login, registration, and profile management are not implemented because the work focuses on the product discovery, cart, and enquiry journey.

Opening a pre-filled email does **not** mean the enquiry has been sent. The user must review and tap **Send** in the email app. Sending also depends on a compatible email app/configuration on the device.

See [DECISIONS.md](DECISIONS.md), [IMPLEMENTATION.md](IMPLEMENTATION.md), and [AI_USAGE.md](AI_USAGE.md) for implementation choices and development notes.

## Run the project

1. Open `Catalogly.xcodeproj` in Xcode on a Mac, select the app scheme and an iOS Simulator/device, and allow Xcode to resolve any required dependencies.
2. Select a development team if required, then press **Run** (▶). If Xcode reports that `project.pbxproj` is missing, re-extract the complete project archive and verify that the `.xcodeproj` bundle contains `project.pbxproj`.

## Known limitations

- The Profile screen is currently a placeholder.
- Authentication and persistent user accounts are not included.
- Cart persistence across app launches is not guaranteed unless separately implemented.
- Email delivery is user-driven through the configured email app; the app cannot confirm receipt.
- Backend/API setup and availability are required for any data endpoints used by the app. The iOS app should call the project backend rather than calling the Fake Store API directly, as required by the assignment.
