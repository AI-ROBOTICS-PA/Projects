# NUSIGHTS Platform - User Manual

## Document Information
- **Version:** 1.0
- **Last Updated:** November 12, 2025
- **Platform:** NUSIGHTS Educational Platform
- **Support:** support@nusights.app

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [User Roles & Permissions](#2-user-roles--permissions)
3. [Guest User Guide](#3-guest-user-guide)
4. [Student User Guide](#4-student-user-guide)
5. [Teacher User Guide](#5-teacher-user-guide)
6. [Organization Admin Guide](#6-organization-admin-guide)
7. [Platform Admin Guide](#7-platform-admin-guide)
8. [E-Commerce Features](#8-e-commerce-features)
9. [Blockly Programming](#9-blockly-programming)
10. [Troubleshooting](#10-troubleshooting)
11. [FAQ](#11-frequently-asked-questions)
12. [Support & Resources](#12-support--resources)

---

## 1. Getting Started

### 1.1 System Requirements

**Supported Browsers:**
- Google Chrome 100+ (Recommended)
- Mozilla Firefox 100+
- Microsoft Edge 100+
- Safari 15+

**Minimum Screen Resolution:**
- 1366 x 768 pixels
- Mobile responsive (768px and above)

**Internet Connection:**
- Broadband connection (5 Mbps minimum)
- Required for real-time features and SignalR

### 1.2 Accessing the Platform

**URL:** `https://nusights.app` (or your deployed URL)

**Login Page:**
1. Navigate to `https://nusights.app/login`
2. Enter your email address
3. Enter your password
4. Click **"Sign In"** button

**First-Time Registration:**
1. Navigate to `https://nusights.app/register`
2. Fill in the registration form:
   - Email address (required)
   - First Name (required)
   - Last Name (required)
   - Password (8+ characters, 1 uppercase, 1 number)
   - Confirm Password
   - Organization Code (6-character code, optional)
3. Click **"Register"**
4. Check your email for verification link
5. Click verification link to activate account

### 1.3 User Interface Overview

**Main Navigation (Shell App):**
- **Home:** Dashboard and overview
- **Products:** E-commerce catalog
- **Cart:** Shopping cart (authenticated users)
- **Admin:** Admin panel (admin users only)
- **Profile:** User settings and preferences
- **Logout:** Sign out of the platform

**Theme:**
- Primary Color: Orange (#FF6B35)
- Background: Light cream (#FFF5EB)
- Modern, card-based interface
- Responsive design for mobile/tablet

---

## 2. User Roles & Permissions

### 2.1 Role Hierarchy

| Role | Level | Description | Permissions |
|------|-------|-------------|-------------|
| **Guest** | 0 | Unauthenticated visitor | View products only |
| **Student** | 1 | Registered learner | View products, purchase, access assigned classes |
| **Teacher** | 2 | Educator | All Student permissions + create classes, manage students |
| **OrgAdmin** | 3 | Organization administrator | All Teacher permissions + manage organization users |
| **AppAdmin** | 4 | Platform administrator | Full system access + manage all organizations |

### 2.2 Permission Matrix

| Feature | Guest | Student | Teacher | OrgAdmin | AppAdmin |
|---------|-------|---------|---------|----------|----------|
| Browse Products | ✅ | ✅ | ✅ | ✅ | ✅ |
| Add to Cart | ❌ | ✅ | ✅ | ✅ | ✅ |
| Place Orders | ❌ | ✅ | ✅ | ✅ | ✅ |
| View Order History | ❌ | ✅ | ✅ | ✅ | ✅ |
| Join Classes | ❌ | ✅ | ✅ | ✅ | ✅ |
| Create Classes | ❌ | ❌ | ✅ | ✅ | ✅ |
| Manage Students | ❌ | ❌ | ✅ | ✅ | ✅ |
| Manage Organization | ❌ | ❌ | ❌ | ✅ | ✅ |
| Manage All Users | ❌ | ❌ | ❌ | ❌ | ✅ |
| Manage Products | ❌ | ❌ | ❌ | ❌ | ✅ |
| View Analytics | ❌ | ❌ | ✅ | ✅ | ✅ |

---

## 3. Guest User Guide

### 3.1 Browsing Products

**Accessing the Catalog:**
1. Navigate to **Products** in the main menu
2. Browse categories on the left sidebar
3. Use search bar to find specific products

**Product Details:**
- Click on any product card to view:
  - Product name and description
  - Price and currency
  - Stock availability
  - Product images (gallery)
  - Specifications
  - Related products

**Limitations:**
- Cannot add items to cart
- Cannot place orders
- Prompted to register/login when attempting purchases

### 3.2 Registering an Account

**Step-by-Step Registration:**

1. Click **"Register"** in the top-right corner
2. Fill in the registration form:
   ```
   Email: your.email@example.com
   First Name: John
   Last Name: Doe
   Password: SecurePass123!
   Confirm Password: SecurePass123!
   Organization Code: ABC123 (optional)
   ```
3. Click **"Create Account"**
4. Check email for verification message
5. Click verification link
6. Account activated - you can now login

**Organization Code:**
- 6-character alphanumeric code
- Provided by your school/organization
- Optional - can be added later in profile
- Links you to your organization automatically

---

## 4. Student User Guide

### 4.1 Dashboard

**Student Dashboard Overview:**
- **My Classes:** List of enrolled classes
- **Recent Orders:** Order history summary
- **Recommended Products:** Personalized suggestions
- **Announcements:** Class and platform updates

### 4.2 Shopping Features

**Adding Items to Cart:**
1. Browse products catalog
2. Click on desired product
3. Click **"Add to Cart"** button
4. Adjust quantity if needed
5. View cart icon (updates with item count)

**Managing Cart:**
1. Click **Cart** icon in navigation
2. View all items in cart
3. Update quantities with +/- buttons
4. Remove items with trash icon
5. View subtotal, tax, and total

**Checkout Process:**
1. Review items in cart
2. Click **"Proceed to Checkout"**
3. Fill in shipping information:
   - First Name, Last Name
   - Address, City, State, ZIP
   - Phone number
4. Select payment method (configured by admin)
5. Review order summary
6. Click **"Place Order"**
7. Receive order confirmation email

### 4.3 Class Features

**Viewing Classes:**
1. Navigate to **My Classes** in dashboard
2. View all enrolled classes
3. Click on class card to view details

**Class Details:**
- Class name and description
- Teacher name and contact
- Schedule (days, time, room)
- Class roster
- Assignments and resources

**Joining a Class:**
1. Obtain class code from teacher
2. Navigate to **Join Class**
3. Enter class code
4. Click **"Join"**
5. Class appears in **My Classes**

### 4.4 Order History

**Viewing Orders:**
1. Navigate to **Profile** → **Orders**
2. View list of all orders
3. Filter by status:
   - Pending
   - Processing
   - Shipped
   - Delivered
   - Cancelled

**Order Details:**
- Order number (ORD-XXXXXX)
- Order date and status
- Items purchased (with prices)
- Shipping address
- Tracking number (when shipped)
- Payment status

---

## 5. Teacher User Guide

### 5.1 Teacher Dashboard

**Dashboard Components:**
- **My Classes:** All classes you teach
- **Students:** Total student count across classes
- **Upcoming Sessions:** Next scheduled classes
- **Class Analytics:** Engagement metrics

### 5.2 Class Management

**Creating a New Class:**

1. Navigate to **Admin** → **Classes**
2. Click **"Create New Class"** button
3. Fill in class details:
   ```
   Class Name: Introduction to Robotics
   Description: Learn basics of robotics programming
   Schedule:
     Days: Monday, Wednesday, Friday
     Start Time: 09:00 AM
     End Time: 10:30 AM
     Room: Lab 205
   Semester: Fall 2025
   Capacity: 24 students
   ```
4. Click **"Create Class"**
5. Class code generated automatically

**Managing Students:**

1. Open class details
2. Click **"Manage Students"** tab
3. View enrolled students list
4. Options:
   - **Add Student:** Search by email, click "Add"
   - **Remove Student:** Click trash icon
   - **View Student Profile:** Click student name
   - **Export Roster:** Download CSV

**Class Code:**
- 6-character unique code
- Share with students to join class
- Can be regenerated if needed

### 5.3 Class Communication

**Announcements:**
1. Open class details
2. Click **"Post Announcement"**
3. Enter title and message
4. Select recipients (all students, specific groups)
5. Click **"Send"**
6. Students receive email notification

**Real-Time Chat:**
- Uses SignalR for instant messaging
- Available during scheduled class times
- Send messages to entire class
- View student questions/responses

### 5.4 Class Resources

**Uploading Materials:**
1. Open class details
2. Click **"Resources"** tab
3. Click **"Upload File"**
4. Select file (PDF, DOCX, images)
5. Add description
6. Click **"Upload"**
7. Resource available to all students

**Supported File Types:**
- Documents: PDF, DOCX, PPTX
- Images: JPG, PNG, GIF
- Code: .BLK (Blockly files)
- Max size: 10MB per file

---

## 6. Organization Admin Guide

### 6.1 Organization Dashboard

**Admin Overview:**
- **Total Users:** Users in organization
- **Active Classes:** Currently running classes
- **Total Teachers:** Teacher count
- **Total Students:** Student count
- **Organization Stats:** Growth metrics

### 6.2 User Management

**Viewing Users:**
1. Navigate to **Admin** → **Users**
2. View all organization users
3. Filter by:
   - Role (Student, Teacher, OrgAdmin)
   - Status (Active, Inactive)
   - Search by name or email

**Adding Users:**

**Method 1: Manual Entry**
1. Click **"Add User"** button
2. Fill in user details:
   ```
   Email: teacher@school.edu
   First Name: Jane
   Last Name: Smith
   Role: Teacher
   Phone: +1-555-9876
   ```
3. Click **"Create User"**
4. User receives email with temporary password

**Method 2: Bulk Import**
1. Click **"Import Users"**
2. Download CSV template
3. Fill in user data
4. Upload completed CSV
5. Review and confirm import

**Editing Users:**
1. Click on user in list
2. Click **"Edit"** button
3. Modify fields as needed
4. Change role if necessary
5. Click **"Save Changes"**

**Deactivating Users:**
1. Select user
2. Click **"Deactivate"** button
3. Confirm action
4. User cannot login (data retained)

### 6.3 Organization Settings

**Organization Profile:**
1. Navigate to **Admin** → **Settings**
2. Update organization information:
   - Organization Name
   - Organization Code (6 chars, unique)
   - Contact Email
   - Contact Phone
   - Address details

**Feature Settings:**
- Enable/disable e-commerce
- Enable/disable Blockly programming
- Set max users limit
- Set max classes limit
- Configure branding (logo, colors)

### 6.4 Class Oversight

**Monitoring Classes:**
1. Navigate to **Admin** → **Classes**
2. View all classes across organization
3. Filter by:
   - Semester
   - Teacher
   - Status (Active, Inactive)

**Class Analytics:**
- Enrollment trends
- Class capacity utilization
- Teacher workload distribution
- Student engagement metrics

---

## 7. Platform Admin Guide

### 7.1 Platform Dashboard

**AppAdmin Overview:**
- **Total Organizations:** Count of all orgs
- **Total Users:** Platform-wide users
- **Total Products:** Catalog size
- **Total Orders:** All-time orders
- **Revenue Statistics:** Platform revenue

### 7.2 Organization Management

**Creating Organizations:**

1. Navigate to **Admin** → **Organizations**
2. Click **"Create Organization"**
3. Fill in details:
   ```
   Name: Riverside High School
   Org Code: RHS001
   Type: School
   Contact Email: admin@riverside.edu
   Contact Phone: +1-555-9876
   Address: 123 Main St, Springfield, IL 62701
   Max Users: 500
   Max Classes: 50
   ```
4. Click **"Create"**
5. Assign organization admin

**Managing Organizations:**
- View all organizations
- Edit organization details
- Activate/deactivate organizations
- View organization analytics
- Export organization data

### 7.3 Product Management

**Adding Products:**

1. Navigate to **Admin** → **Products**
2. Click **"Add Product"**
3. Fill in product details:
   ```
   Name: LEGO Mindstorms EV3 Large Motor
   Description: High-performance motor for robotics
   Category: Motors
   Price: $29.99
   SKU: LEGO-EV3-MOTOR-L
   Stock: 50
   ```
4. Upload product images
5. Add specifications
6. Set tags
7. Click **"Save Product"**

**Managing Inventory:**
- Update stock quantities
- Set low-stock alerts
- Disable out-of-stock products
- Bulk update prices
- Import/export product data

**Categories:**
- Create/edit categories
- Set category images
- Define display order
- Manage category hierarchy

### 7.4 Order Management

**Viewing Orders:**
1. Navigate to **Admin** → **Orders**
2. View all platform orders
3. Filter by:
   - Status
   - Date range
   - Customer
   - Organization

**Processing Orders:**
1. Click on order
2. View order details
3. Update status:
   - Pending → Processing
   - Processing → Shipped
   - Shipped → Delivered
4. Add tracking number (if shipped)
5. Send status update email to customer

**Order Analytics:**
- Revenue by period
- Top-selling products
- Order volume trends
- Average order value
- Customer retention metrics

### 7.5 Platform Settings

**General Settings:**
- Platform name and logo
- Default currency
- Tax rates
- Shipping costs
- Email templates

**Security Settings:**
- JWT token expiration
- Password requirements
- Session timeout
- Rate limiting
- CORS configuration

**Integration Settings:**
- SendGrid API key (email)
- Payment gateway credentials
- Azure Cosmos DB connection
- Azure Storage connection
- SignalR configuration

---

## 8. E-Commerce Features

### 8.1 Product Catalog

**Browsing Products:**
- **Category Navigation:** Click categories on left sidebar
- **Search:** Use search bar for keywords
- **Filters:** Filter by price, availability, tags
- **Sorting:** Sort by price, name, newest, featured

**Product Card Information:**
- Product image
- Product name
- Price (with currency)
- Stock status
- "Add to Cart" button
- "View Details" link

### 8.2 Shopping Cart

**Cart Features:**
- Persistent cart (saved across sessions)
- Real-time price updates
- Quantity adjustment
- Item removal
- Subtotal calculation
- Tax calculation (8.5% default)
- Shipping cost ($5.00 flat rate)
- **Total Price** display

**Cart Management:**
```
Cart Item Example:
┌─────────────────────────────────────┐
│ LEGO EV3 Motor                      │
│ Price: $29.99                       │
│ Quantity: [- 2 +]           [Trash] │
│ Subtotal: $59.98                    │
└─────────────────────────────────────┘

Subtotal:    $84.97
Tax (8.5%):  $7.22
Shipping:    $5.00
─────────────────────
Total:       $97.19
```

### 8.3 Checkout Process

**Step 1: Review Cart**
- Verify all items and quantities
- Review pricing

**Step 2: Shipping Information**
```
First Name: John
Last Name: Doe
Address: 456 Oak Avenue
City: Springfield
State: IL
ZIP Code: 62702
Country: USA
Phone: +1-555-0123
```

**Step 3: Payment** (Future Enhancement)
- Payment method selection
- Card information (secured)
- Billing address

**Step 4: Confirmation**
- Order summary
- Email confirmation sent
- Order number provided
- Track order status

---

## 9. Blockly Programming

### 9.1 Blockly Overview

**What is Blockly?**
- Visual programming environment
- Drag-and-drop code blocks
- Learn programming concepts
- Generate executable code
- Robot control integration

### 9.2 Accessing Blockly

1. Navigate to **Programming** in main menu
2. Select **"New Project"** or open existing
3. Blockly workspace opens

### 9.3 Blockly Interface

**Workspace Components:**
- **Toolbox (Left):** Available blocks organized by category
- **Canvas (Center):** Workspace for assembling blocks
- **Code Preview (Right):** Generated code view
- **Toolbar (Top):** Save, Load, Run, Clear buttons

**Block Categories:**
- **Logic:** If/else, comparison, boolean
- **Loops:** Repeat, while, for each
- **Math:** Arithmetic, random, constants
- **Text:** String operations, print
- **Variables:** Create and use variables
- **Functions:** Define custom functions
- **Robot:** Motor control, sensor reading (EV3)

### 9.4 Creating Programs

**Example: Move Robot Forward**

1. Drag **"set motor power"** block from Robot category
2. Set motor to "B+C" (both drive motors)
3. Set power to 50%
4. Drag **"wait"** block from Logic
5. Set wait time to 2 seconds
6. Drag **"stop motors"** block
7. Click **"Run"** to execute

**Visual Representation:**
```
┌────────────────────────────┐
│ Set Motor B+C power to 50% │
└──────────┬─────────────────┘
           │
┌──────────▼─────────────────┐
│ Wait 2 seconds             │
└──────────┬─────────────────┘
           │
┌──────────▼─────────────────┐
│ Stop all motors            │
└────────────────────────────┘
```

### 9.5 Saving & Loading Projects

**Saving:**
1. Click **"Save"** button
2. Enter project name
3. Choose location (local or cloud)
4. Click **"Save"**

**Loading:**
1. Click **"Load"** button
2. Browse saved projects
3. Select project
4. Click **"Open"**

---

## 10. Troubleshooting

### 10.1 Login Issues

**Problem: Cannot login with correct credentials**

**Solutions:**
1. Verify email is correct (case-sensitive)
2. Reset password:
   - Click "Forgot Password?"
   - Enter email
   - Check email for reset link
   - Create new password
3. Check account status (may be deactivated)
4. Clear browser cache and cookies
5. Try different browser

**Problem: Email verification link not working**

**Solutions:**
1. Check spam/junk folder
2. Request new verification email
3. Contact support with email address

### 10.2 Cart & Checkout Issues

**Problem: Items disappearing from cart**

**Solutions:**
1. Ensure you're logged in
2. Check if products are still available
3. Clear browser cache
4. Try re-adding items

**Problem: Cannot complete checkout**

**Solutions:**
1. Verify all required fields filled
2. Check internet connection
3. Disable browser extensions (ad blockers)
4. Try different payment method
5. Contact support with order details

### 10.3 Class Issues

**Problem: Cannot join class with code**

**Solutions:**
1. Verify class code is correct (6 characters)
2. Check if class has reached capacity
3. Confirm class is active
4. Contact teacher for valid code

**Problem: Not seeing class in dashboard**

**Solutions:**
1. Refresh page
2. Verify enrollment status with teacher
3. Check account organization matches class
4. Logout and login again

### 10.4 Performance Issues

**Problem: Slow page loading**

**Solutions:**
1. Check internet connection speed
2. Clear browser cache
3. Disable unnecessary browser extensions
4. Close other tabs/applications
5. Try different browser

**Problem: Features not working**

**Solutions:**
1. Enable JavaScript in browser
2. Update browser to latest version
3. Check browser compatibility
4. Disable ad blockers
5. Try incognito/private mode

---

## 11. Frequently Asked Questions

### 11.1 Account & Registration

**Q: How do I get an organization code?**  
**A:** Organization codes are provided by your school or organization administrator. Contact them directly to obtain your code.

**Q: Can I change my organization after registering?**  
**A:** Yes, update your organization code in **Profile → Settings**. Changes may require admin approval.

**Q: How do I reset my password?**  
**A:** Click "Forgot Password?" on login page, enter your email, and follow the reset link sent to your inbox.

**Q: Can I have multiple roles?**  
**A:** Yes, users can have multiple roles (e.g., Teacher + OrgAdmin). Permissions are cumulative.

### 11.2 Shopping & Orders

**Q: What payment methods are accepted?**  
**A:** Currently configured by platform admin. Typically credit/debit cards via integrated payment gateway.

**Q: How long does shipping take?**  
**A:** Shipping times vary by location. Typical delivery is 5-7 business days. Track orders via tracking number.

**Q: Can I cancel an order?**  
**A:** Orders can be cancelled while in "Pending" or "Processing" status. Contact support to cancel.

**Q: What is the return policy?**  
**A:** Returns accepted within 30 days of delivery for unused items. Contact support to initiate return.

### 11.3 Classes & Teaching

**Q: How many students can join a class?**  
**A:** Class capacity is set by teacher when creating class. Default is 24 students, can be customized.

**Q: Can students join multiple classes?**  
**A:** Yes, students can join unlimited classes across organizations.

**Q: How do I remove a student from a class?**  
**A:** Open class details, click "Manage Students", and click trash icon next to student name.

**Q: Can I co-teach a class?**  
**A:** Currently one primary teacher per class. Feature for co-teachers planned for future release.

### 11.4 Technical Questions

**Q: Is my data secure?**  
**A:** Yes, all data encrypted with TLS 1.2+, passwords hashed with BCrypt, JWT tokens for authentication.

**Q: Can I export my data?**  
**A:** Admins can export user and class data via CSV. Contact support for data export requests.

**Q: Is the platform mobile-friendly?**  
**A:** Yes, responsive design supports tablets and larger mobile devices (768px+). Native app planned.

**Q: What browsers are supported?**  
**A:** Chrome 100+, Firefox 100+, Edge 100+, Safari 15+. Chrome recommended for best experience.

---

## 12. Support & Resources

### 12.1 Getting Help

**Support Channels:**

**Email Support:**
- **Email:** support@nusights.app
- **Response Time:** 24-48 hours
- **Hours:** Monday-Friday, 9 AM - 5 PM EST

**Live Chat:**
- Available in platform (bottom-right chat icon)
- Hours: Monday-Friday, 10 AM - 4 PM EST

**Documentation:**
- User Manual: [https://docs.nusights.app/user-manual](https://docs.nusights.app/user-manual)
- Video Tutorials: [https://docs.nusights.app/videos](https://docs.nusights.app/videos)
- FAQ: [https://docs.nusights.app/faq](https://docs.nusights.app/faq)

**Community:**
- User Forum: [https://community.nusights.app](https://community.nusights.app)
- Facebook Group: NUSIGHTS Users
- Twitter: @NUSIGHTS

### 12.2 Reporting Issues

**Bug Reports:**
1. Navigate to **Help → Report Issue**
2. Fill in bug report form:
   - Issue title
   - Detailed description
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots (if applicable)
3. Submit report
4. Receive ticket number via email

**Feature Requests:**
- Submit via **Help → Feature Request**
- Vote on existing requests in community forum
- Track status of requests in roadmap

### 12.3 Training Resources

**Video Tutorials:**
- Getting Started (10 min)
- Shopping & Checkout (8 min)
- Creating Classes (12 min)
- Blockly Programming Basics (15 min)
- Admin Panel Overview (20 min)

**Webinars:**
- Monthly live training sessions
- Q&A with product team
- Best practices sharing
- Register at [https://nusights.app/webinars](https://nusights.app/webinars)

**Documentation:**
- [Design Document](./DESIGN_DOCUMENT.md)
- [Architecture Document](./ARCHITECTURE_DOCUMENT.md)
- [Database ER Diagram](./DATABASE_ER_DIAGRAM.md)
- API Documentation (for developers)

### 12.4 Updates & Releases

**Release Notes:**
- Published monthly
- Available at [https://nusights.app/releases](https://nusights.app/releases)
- Subscribe to release notifications in profile settings

**Planned Features:**
- Mobile native apps (iOS/Android)
- Advanced analytics dashboard
- Integration with LMS platforms
- Co-teaching support
- Live video for classes
- Enhanced Blockly blocks for more robots

---

## Appendix A: Keyboard Shortcuts

| Action | Windows/Linux | macOS |
|--------|---------------|-------|
| Search Products | Ctrl + K | Cmd + K |
| Open Cart | Ctrl + Shift + C | Cmd + Shift + C |
| Navigate to Admin | Ctrl + Shift + A | Cmd + Shift + A |
| Logout | Ctrl + Shift + L | Cmd + Shift + L |
| Save Blockly Project | Ctrl + S | Cmd + S |
| Undo in Blockly | Ctrl + Z | Cmd + Z |
| Redo in Blockly | Ctrl + Y | Cmd + Shift + Z |

---

## Appendix B: Glossary

**Term** | **Definition**
---------|---------------
**AppAdmin** | Platform administrator with full system access
**Blockly** | Visual programming environment using drag-and-drop blocks
**Cart** | Shopping cart containing products to purchase
**Class** | Educational group with teacher and students
**Guest** | Unauthenticated visitor with limited access
**JWT** | JSON Web Token used for authentication
**MFE** | Micro-Frontend - modular frontend component
**OrgAdmin** | Organization administrator managing users and classes
**Organization** | School, university, or company using the platform
**Partition Key** | Database key for data distribution in Cosmos DB
**RBAC** | Role-Based Access Control for permissions
**SignalR** | Real-time communication library for WebSockets
**SKU** | Stock Keeping Unit - unique product identifier
**Student** | Registered learner with shopping and class access
**Teacher** | Educator who creates and manages classes
**TTL** | Time-To-Live - automatic data expiration

---

## Document Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-11-12 | NUSIGHTS Team | Initial user manual creation |

---

**End of User Manual**

**For additional support, contact:** support@nusights.app
