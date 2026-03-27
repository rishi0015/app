# Siyarasoi Foundation Landing Page - Product Requirements Document

## Original Problem Statement
Build a landing page for NGO "Siyarasoi Foundation" that provides free meals to needy people in Ayodhya region.

## User Choices & Requirements
1. **Sections**: Hero + Mission + Impact Stats + How to Help (Donate/Volunteer) + Contact
2. **Color Theme**: Trust & hope (soft blues, greens, warm accents)
3. **Primary Actions**: Both donate and volunteer equally
4. **Integration**: Contact form only (no payment gateway for now)
5. **Content Highlight**: "Free meal for everyone"

## Architecture & Tech Stack
- **Frontend**: React with Shadcn UI components, TailwindCSS
- **Backend**: FastAPI (not implemented yet)
- **Database**: MongoDB (not connected yet)
- **Deployment**: Emergent platform

## Branding Assets
- **Logo**: Custom circular logo with temple imagery and food donation symbolism
- **Tagline (Hindi)**: अन्नदान ही महादान (Anndan hi Mahadaan)
- **Tagline (English)**: Donation of food is the greatest donation
- **Logo Location**: `/app/frontend/public/siyarasoi-logo.jpg`

## What's Been Implemented (December 2025)

### ✅ Phase 1: Frontend with Mock Data (Completed)
1. **Header Component** (`/app/frontend/src/components/Header.jsx`)
   - Sticky navigation with scroll effect
   - Mobile responsive menu
   - Smooth scrolling to sections
   - **Custom logo with tagline integration**

2. **Hero Section** (`/app/frontend/src/components/Hero.jsx`)
   - Full-screen hero with background image
   - Compelling headline: "Feeding Hope, Nourishing Lives"
   - Dual CTAs: "Make a Difference" and "Learn More"
   - Quick stats display
   - Wave decoration at bottom

3. **Mission Section** (`/app/frontend/src/components/Mission.jsx`)
   - Three mission cards with icons
   - Featured image with overlay text
   - Hover effects on cards

4. **Impact Stats** (`/app/frontend/src/components/ImpactStats.jsx`)
   - Four stat cards: 50,000+ Meals, 2,000+ People Daily, 15+ Points, 100% Free
   - Gradient background (teal/emerald tones)
   - Icon-based visualization

5. **How to Help** (`/app/frontend/src/components/HowToHelp.jsx`)
   - Two main options: Donate and Volunteer
   - Featured image section
   - CTA buttons linking to contact form

6. **Contact Form** (`/app/frontend/src/components/Contact.jsx`)
   - Full contact form with validation
   - Contact information cards (Address, Phone, Email)
   - Dropdown for inquiry type
   - Toast notifications for submissions (using Sonner)
   - Currently using MOCK data submission

7. **Footer** (`/app/frontend/src/components/Footer.jsx`)
   - Multi-column layout with links
   - Contact information
   - **Custom logo with tagline in both Hindi and English**
   - Social proof messaging

8. **Mock Data** (`/app/frontend/src/mock.js`)
   - Impact statistics
   - Mission points
   - How to help options
   - Contact form submission (mocked)

9. **Styling** (`/app/frontend/src/App.css`)
   - Custom scrollbar (teal theme)
   - Smooth scrolling
   - Selection color customization
   - Transitions for interactive elements

## Design Features Implemented
- ✅ Trust & hope color theme (teal, emerald, cyan tones)
- ✅ No dark gradients or purple/pink combinations
- ✅ Lucide-react icons (no emoji icons)
- ✅ Shadcn UI components for consistency
- ✅ Responsive design (mobile + desktop)
- ✅ Smooth scroll navigation
- ✅ Hover effects and transitions
- ✅ Glass-morphism effects in hero section
- ✅ Professional typography and spacing

## Prioritized Backlog

### P0 - Backend Development (Next Phase)
1. **Contact Form API**
   - POST `/api/contact` endpoint
   - Store contact submissions in MongoDB
   - Email notification system (optional)
   - Form validation on backend

2. **MongoDB Models**
   - ContactSubmission model (name, email, phone, helpType, message, timestamp)

### P1 - Enhanced Features
1. **Admin Dashboard**
   - View contact submissions
   - Manage volunteers
   - Track donation inquiries

2. **Newsletter Signup**
   - Email collection for updates
   - Integration with email service

3. **Testimonials Section**
   - Stories from beneficiaries
   - Volunteer testimonials

4. **Gallery**
   - Photos from distribution events
   - Impact stories with images

### P2 - Future Enhancements
1. **Payment Gateway Integration**
   - Razorpay/Stripe for donations
   - Donation tracking

2. **Volunteer Management**
   - Volunteer registration portal
   - Shift scheduling

3. **Real-time Impact Counter**
   - Live meal count updates
   - Distribution point map

4. **Multi-language Support**
   - Hindi translation
   - Regional language options

## Next Action Items
1. Get user approval for frontend design
2. Build backend API for contact form
3. Connect MongoDB for data persistence
4. Test end-to-end contact form submission
5. Deploy and share live URL

## Notes
- All images selected are culturally appropriate and respectful
- Color scheme follows trust & hope theme (teal/emerald)
- Mobile responsive and accessible
- Ready for backend integration
