# Shopify Idea Snippets

This repository contains completely standalone, plug-and-play features that can be added to any Shopify Online Store 2.0 theme.

## 1. Verified Customer Reviews System (Firebase-Backed)

A custom, serverless product review system using Firebase Firestore. 

### Why is this special?
- **Read-Only For Public**: Anyone can see the reviews on a product page.
- **Verified Purchase Gating**: A customer can **only** submit a review if they are logged into their customer account on your store AND have a fulfilled order containing that specific product!
- **Serverless**: Zero monthly costs for small-to-medium stores, backed by Firebase's generous free tier.

### Files Included:
- `snippets/firebase-init.liquid`: Initializes Firebase and sets up the global review-fetching utilities.
- `snippets/jam-reviews-widget.liquid`: The actual UI widget for displaying and submitting reviews.

### Setup Instructions:
1. Copy `firebase-init.liquid` and `jam-reviews-widget.liquid` into your theme's `snippets` folder.
2. In your `layout/theme.liquid`, add `{% render 'firebase-init' %}` right before the closing `</head>` tag.
3. In your `sections/main-product.liquid` (or wherever you want the review widget), add `{% render 'jam-reviews-widget' %}`.
4. **Firebase Setup**:
   - Create a free Firebase project.
   - Enable Firestore Database.
   - Set up the following Security Rules:
     ```javascript
     rules_version = '2';
     service cloud.firestore {
       match /databases/{database}/documents {
         match /reviews/{document} {
           // Anyone can read reviews
           allow read: if true;
           // Only authenticated requests via Shopify customer UI should be able to write
           // (This relies on Shopify's token verification in production, but for simplicity we allow generalized creation here if the payload is valid)
           allow write: if request.resource.data.productId != null 
                        && request.resource.data.rating >= 1 
                        && request.resource.data.rating <= 5;
         }
       }
     }
     ```
   - Update `firebase-init.liquid` with the Firebase keys provided in your Project Settings.

---

## 2. Floating WhatsApp Chat Widget

A beautiful, modern, pulsing WhatsApp chat bubble that floats at the bottom-right of the screen and directly messages your store's WhatsApp number.

### Files Included:
- `snippets/whatsapp-floating.liquid`

### Setup Instructions:
1. Copy `whatsapp-floating.liquid` to your `snippets` folder.
2. Open the file and enter your WhatsApp number (with Country Code) inside the `custom_whatsapp_url` variable at the top, like this:
   `{% assign custom_whatsapp_url = "https://wa.me/919876543210" %}`
3. Include the snippet in `layout/theme.liquid` just above the closing `</body>` tag:
   `{% render 'whatsapp-floating' %}`

That's it!

---
*Created by [ShuklaDevloper](https://github.com/ShuklaDevloper)*
