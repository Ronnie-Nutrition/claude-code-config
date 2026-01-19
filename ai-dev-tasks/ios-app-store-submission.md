# Rule: iOS App Store Submission Checklist

## Goal

To guide an AI assistant through the complete iOS App Store submission process, from App Store Connect setup through successful submission. This checklist ensures nothing is missed and provides a systematic approach to app releases.

## Process Overview

1. **Receive App Details:** User provides app name, bundle ID, and feature summary
2. **Work Through Checklist:** Progress through each section, confirming completion
3. **Verify Everything:** Before submission, verify all items are complete
4. **Submit:** Guide through final archive and submission

## Pre-Submission Checklist

### 1. Development Complete
- [ ] App builds without errors or warnings
- [ ] All features tested on device
- [ ] No placeholder content or test data
- [ ] App version and build number updated
- [ ] Bundle ID matches App Store Connect

### 2. App Store Connect - App Creation
- [ ] App created in App Store Connect
- [ ] Bundle ID registered in Certificates, Identifiers & Profiles
- [ ] Primary language set
- [ ] App name (30 characters max)
- [ ] Subtitle (30 characters max, optional)
- [ ] Primary category selected
- [ ] Secondary category (optional)

### 3. App Store Connect - App Information
- [ ] Privacy Policy URL (required)
- [ ] Support URL (required)
- [ ] Marketing URL (optional)
- [ ] Content rights confirmed (if applicable)
- [ ] Age rating questionnaire completed

### 4. Pricing & Availability
- [ ] Price tier selected (or Free)
- [ ] Availability by country/region configured
- [ ] Pre-order settings (if applicable)

### 5. App Privacy
- [ ] Data collection types declared
- [ ] Data usage purposes specified
- [ ] Data linked to user vs not linked specified
- [ ] Tracking disclosure completed

---

## In-App Purchases (If Applicable)

### Subscription Setup
- [ ] Subscription Group created
- [ ] Subscription Group Display Name set
- [ ] Subscription Group Localization added

### For Each Product (Subscription, Consumable, Non-Consumable):
- [ ] Reference Name (internal)
- [ ] Product ID (must match code exactly, e.g., `com.company.app.product`)
- [ ] Price/Pricing Schedule set
- [ ] Duration (for subscriptions)
- [ ] Localization - Display Name (user-facing)
- [ ] Localization - Description (user-facing)
- [ ] Review Screenshot uploaded (matches app screenshot dimensions)
- [ ] Review Notes (optional, explains IAP to reviewer)
- [ ] Status: Ready to Submit

### Product ID Verification
```
Code Product IDs must EXACTLY match App Store Connect:
- com.yourcompany.yourapp.product1
- com.yourcompany.yourapp.product2
```

---

## Support Pages (GitHub Pages)

### Repository Setup
- [ ] GitHub repository created (e.g., `username/appname-ios`)
- [ ] GitHub Pages enabled (Settings > Pages > Source: Deploy from branch)
- [ ] `docs/` folder created with `_config.yml`

### Required Pages
| Page | Path | URL |
|------|------|-----|
| Home | `docs/index.md` | `https://username.github.io/appname-ios/` |
| Support | `docs/support/index.md` | `https://username.github.io/appname-ios/support/` |
| Privacy | `docs/privacy/index.md` | `https://username.github.io/appname-ios/privacy/` |
| Terms | `docs/terms/index.md` | `https://username.github.io/appname-ios/terms/` |

### Page Content Requirements

**Support Page Should Include:**
- App name and description
- FAQ section (General, Features, Troubleshooting)
- Contact email for support
- Response time expectation

**Privacy Policy Should Include:**
- What data is collected
- How data is used
- Third-party services (analytics, AI APIs, etc.)
- Data retention policy
- User rights (deletion, export)
- Contact information
- Last updated date

**Terms of Use Should Include (especially for subscriptions):**
- Service description
- Subscription terms and billing
- Cancellation policy
- Refund policy (Apple handles via App Store)
- Acceptable use
- Limitation of liability
- Contact information

### URL Verification
- [ ] All URLs return 200 (not 404)
- [ ] URLs entered in App Store Connect match exactly
- [ ] HTTPS is working

---

## Screenshots

### Required Sizes

**iPhone Screenshots:**
| Display | Dimensions | Devices |
|---------|------------|---------|
| 6.9" | 1320 x 2868 or 1260 x 2736 | iPhone 16 Pro Max, 15 Pro Max |
| 6.7" | 1290 x 2796 | iPhone 16 Plus, 15 Plus, 14 Pro Max |
| 6.5" | 1284 x 2778 | iPhone 14 Plus, 13 Pro Max, 12 Pro Max |
| 5.5" | 1242 x 2208 | iPhone 8 Plus, 7 Plus, 6s Plus |

**iPad Screenshots:**
| Display | Dimensions | Devices |
|---------|------------|---------|
| 13" | 2064 x 2752 | iPad Pro M4, iPad Air M2 |
| 12.9" | 2048 x 2732 | iPad Pro 2nd gen |

### Screenshot Checklist
- [ ] iPhone 6.7" or 6.9" screenshots (1-10 images)
- [ ] iPhone 6.5" screenshots (can reuse 6.7" if scaled)
- [ ] iPhone 5.5" screenshots (if supporting older devices)
- [ ] iPad 13" screenshots (if iPad app)
- [ ] iPad 12.9" screenshots (if iPad app)
- [ ] Screenshots show key features
- [ ] No placeholder or debug content visible
- [ ] Status bar looks appropriate

### Screenshot Tips
- Use Simulator for perfect dimensions: File > Screenshot
- Show the most compelling features first
- Consider adding marketing text overlays (optional)
- Ensure light/dark mode consistency

---

## App Store Listing

### Version Information
- [ ] Version number (e.g., 1.0.0)
- [ ] What's New text (for updates, can skip for initial)

### Description
- [ ] App description (up to 4000 characters)
- [ ] First sentence is compelling (visible before "more")
- [ ] Key features highlighted
- [ ] No pricing information in description
- [ ] No mentions of other platforms

### Keywords
- [ ] Keywords added (100 characters max, comma-separated)
- [ ] No spaces after commas
- [ ] No duplicate words from app name
- [ ] Relevant search terms included

### Promotional Text (Optional)
- [ ] Up to 170 characters
- [ ] Can be updated without new build

---

## Build & Upload

### Xcode Preparation
- [ ] Signing certificate valid
- [ ] Provisioning profile correct (App Store Distribution)
- [ ] Version number matches App Store Connect
- [ ] Build number incremented

### Archive Process
```
1. Select "Any iOS Device" as destination
2. Product > Archive
3. Wait for archive to complete
4. Organizer opens automatically
5. Click "Distribute App"
6. Select "App Store Connect"
7. Select "Upload"
8. Follow prompts, accept defaults
9. Wait for upload and processing
```

### Post-Upload
- [ ] Build appears in App Store Connect (may take 5-30 minutes)
- [ ] Build processing completes
- [ ] No build issues or warnings
- [ ] Build selected for submission

---

## Final Submission

### Pre-Submit Verification
- [ ] All app information complete
- [ ] All screenshots uploaded
- [ ] Build selected
- [ ] In-app purchases linked (if applicable)
- [ ] All URLs working

### Submission Questions
- [ ] Export compliance (encryption) - Usually "No" for standard apps
- [ ] Content rights - Confirm you have rights to all content
- [ ] Advertising identifier - Select if using IDFA

### Submit
- [ ] Click "Submit for Review"
- [ ] App status changes to "Waiting for Review"

---

## Post-Submission

### TestFlight (Optional)
- [ ] Internal testing enabled
- [ ] External testing group created (if needed)
- [ ] Beta App Review submitted (for external)

### Monitor Review
- App Review typically takes 24-48 hours
- Check for rejection reasons in Resolution Center
- Respond promptly to any App Review questions

### Common Rejection Reasons
1. **Guideline 2.1** - App Completeness (crashes, placeholder content)
2. **Guideline 2.3** - Accurate Metadata (screenshots don't match app)
3. **Guideline 3.1.1** - In-App Purchase issues
4. **Guideline 4.2** - Minimum Functionality
5. **Guideline 5.1.1** - Privacy (data collection not declared)

---

## Quick Reference Commands

### Xcode
```bash
# Clean build folder
Cmd + Shift + K

# Build for testing
Cmd + B

# Archive
Product > Archive
```

### App Store Connect URLs
- App Store Connect: https://appstoreconnect.apple.com
- Certificates & Profiles: https://developer.apple.com/account/resources/

### GitHub Pages
```bash
# Verify GitHub Pages URL format
https://[username].github.io/[repo-name]/[path]/
```

---

## AI Instructions

When helping with iOS App Store submission:

1. **Start by asking:** What stage is the app at? (Development, Ready to submit, Rejected, etc.)
2. **Work through sections:** Go through each applicable section of this checklist
3. **Verify product IDs:** Always confirm IAP product IDs match between code and App Store Connect
4. **Check URLs:** Verify all support/privacy/terms URLs are live before submission
5. **Review description:** Ensure App Store description accurately reflects current app features
6. **Be thorough:** Don't skip items - missing pieces cause rejections

## Output

When using this checklist, maintain a status document or use the conversation to track:
- Completed items
- Items needing attention
- Blockers or questions for the user
