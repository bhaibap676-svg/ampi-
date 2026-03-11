# Ampil - Marketplace App Specification

## 1. Project Overview

**Project Name:** Ampil  
**Project Type:** Responsive Web Application (Mobile, PC, Laptop, Android, iOS)  
**Core Functionality:** A hybrid marketplace app combining OLX-style classifieds with Flipkart-style e-commerce, featuring digital storefronts (Digital Dukaans) for sellers.  
**CEO:** Mr. Dip  
**Tagline:** "Aapki Apni Dukaan, Aapka Apna Bazaar"

## 2. UI/UX Specification

### Layout Structure

**Header (Fixed)**
- Logo "Ampil" on left with shopping bag icon
- Search bar (center) - expandable on mobile
- Icons: User account, Cart, Notifications (right)
- CEO Mr. Dip featured badge

**Navigation**
- Main toggle: "Bazaar" (OLX-style) | "Mall" (Flipkart-style)
- Category filters below toggle
- Bottom navigation (mobile): Home, Search, Sell, Orders, Profile

**Content Areas**
- Hero banner with CEO message and featured stores
- Product/listing grid (2 columns mobile, 4 columns desktop)
- Seller store cards
- Quick sell section for individuals

**Footer**
- About, Help, Terms, Privacy
- Social links
- Language selector (Hindi/English)

### Visual Design

**Color Palette**
- Primary: #FF6B35 (Vibrant Orange - represents Indian warmth)
- Secondary: #004E89 (Deep Blue - trust & reliability)
- Accent: #2ECC71 (Green - success/growth)
- Background: #F8F9FA (Light gray)
- Text Primary: #1A1A2E (Dark navy)
- Text Secondary: #6C757D (Gray)
- White: #FFFFFF
- Danger: #E74C3C

**Typography**
- Headings: 'Poppins', sans-serif (bold, modern)
- Body: 'Open Sans', sans-serif
- Hindi support: 'Noto Sans Devanagari'
- Font sizes:
  - H1: 32px (desktop), 24px (mobile)
  - H2: 24px (desktop), 20px (mobile)
  - H3: 18px (desktop), 16px (mobile)
  - Body: 14px
  - Small: 12px

**Spacing System**
- Base unit: 8px
- Padding: 8px, 16px, 24px, 32px
- Margins: 8px, 16px, 24px
- Border radius: 8px (cards), 4px (buttons), 50% (avatars)

**Visual Effects**
- Box shadows: 0 2px 8px rgba(0,0,0,0.1)
- Hover transitions: 0.3s ease
- Card hover: translateY(-4px)
- Button hover: brightness(1.1)
- Loading shimmer effect

### Components

**1. Toggle Switch (Bazaar/Mall)**
- Pill-shaped toggle
- Active state: filled with primary color
- Smooth slide animation

**2. Product Card**
- Image (aspect ratio 1:1)
- Title, price, location
- Seller badge (Verified/Unverified)
- Quick action buttons (Chat/Buy Now)

**3. Store Card (Digital Dukaan)**
- Store banner image
- Store name, location
- Rating stars
- "Mr. Dip Verified" badge
- Product count

**4. Quick Sell Card**
- Large image
- "Contact Seller" button
- Price negotiable indicator
- Posted time

**5. Authentication Modal**
- Phone number input with country code
- OTP input (6 digits)
- Google/Apple login options

**6. Seller Verification Badge**
- Gold shield icon for verified
- Verification date
- Store approval status

## 3. Functionality Specification

### Core Features

**1. Dual Mode Navigation**
- Toggle between "Bazaar" (used goods) and "Mall" (new products from stores)
- Persistent state across sessions

**2. Authentication System**
- Phone OTP verification (Indian format +91)
- Email login alternative
- Guest browsing allowed

**3. Digital Dukaan (Store Creation)**
- Store name, description, banner
- Business category selection
- Location mapping (Google Maps integration ready)
- Document upload for verification (ID, Business proof)
- Admin approval workflow

**4. Product Listing**
- For Bazaar: Quick sell form (photo, description, price, location)
- For Mall: Full product details (name, description, price, stock, images)
- Category selection
- Condition (New/Used/Refurbished)

**5. Search & Filter**
- Keyword search
- Category filter
- Price range slider
- Location filter
- Sort by: Latest, Price Low-High, Price High-Low

**6. Buying Experience (Flipkart-style)**
- Add to cart
- Buy now
- Multiple payment options (UPI, Cards, COD display)
- Order tracking

**7. Chat System (OLX-style)**
- In-app chat between buyer and seller
- Price negotiation
- Image sharing

**8. Seller Dashboard**
- View orders
- Manage products
- Sales analytics
- Verification status

### User Interactions

- Tap product → Product detail page
- Long press → Quick actions menu (mobile)
- Swipe between Bazaar/Mall modes
- Pull to refresh
- Infinite scroll pagination

### Data Handling

- Local storage for cart and preferences
- Mock API structure for products/stores
- State management for user session

### Edge Cases

- No products found → Empty state with illustration
- Network error → Offline indicator
- Invalid OTP → Error message with retry
- Store pending approval → Limited dashboard access

## 4. Acceptance Criteria

### Visual Checkpoints
- [ ] Header displays logo, search, and icons correctly
- [ ] Toggle switches smoothly between Bazaar and Mall
- [ ] Product cards show image, title, price, and seller info
- [ ] Verified stores show gold badge
- [ ] Mobile view has bottom navigation
- [ ] Responsive layout works on all screen sizes
- [ ] Colors match the specified palette

### Functional Checkpoints
- [ ] Can toggle between Bazaar and Mall modes
- [ ] Search bar accepts input and filters products
- [ ] Categories filter products correctly
- [ ] Product cards show correct information
- [ ] Add to cart updates cart count
- [ ] Quick sell form is accessible
- [ ] Store cards link to store pages
- [ ] Authentication modal opens

### Performance
- [ ] Page loads under 3 seconds
- [ ] Smooth animations (60fps)
- [ ] Images lazy load
- [ ] No console errors
