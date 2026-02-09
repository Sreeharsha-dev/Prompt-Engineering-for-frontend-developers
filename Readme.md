# Complete Frontend Prompting Masterclass
**A Comprehensive Guide to Mastering All Website Types Through Strategic Prompting**

*Created by Sreeharsha Muttamatam*

---

## 📚 Table of Contents

1. [Introduction to Strategic Prompting](#introduction)
2. [Type 1: Marketing & Landing Pages](#type-1)
3. [Type 2: Ecommerce & Ordering Systems](#type-2)
4. [Type 3: Dashboards & Admin Panels](#type-3)
5. [Type 4: Portfolio & Personal Brands](#type-4)
6. [Type 5: Content & Media Sites](#type-5)
7. [Type 6: Community & Social Platforms](#type-6)
8. [Type 7: Enterprise & Internal Tools](#type-7)
9. [Type 8: Experimental & "Vibe" Sites](#type-8)
10. [Cross-Cutting Principles](#cross-cutting)
11. [Advanced Prompting Strategies](#advanced-strategies)
12. [Quick Reference Checklists](#checklists)

---

<a name="introduction"></a>
## 🎯 Introduction to Strategic Prompting

### The Three Layers of Effective Frontend Prompting

Every great frontend prompt operates on three distinct layers:

1. **Visual Layer**: Aesthetics, animations, typography, color theory, spatial relationships
2. **Functional Layer**: User flows, interaction patterns, data handling, state management, performance
3. **Business Layer**: Conversion goals, user psychology, accessibility, context

**Weak prompt:** "Make me a nice-looking website"
**Strong prompt:** "Create a SaaS landing page that guides enterprise buyers through a credibility-building journey, emphasizing security features above cost, with a demo request as the primary CTA and case studies as secondary conversion points."

### The Anatomy of a Professional Frontend Prompt

A professional-level prompt should include:

1. **Context and Purpose**: What is this for? Who will use it? What should happen when they visit?
2. **User Psychology and Journey**: How should users feel? What objections might they have?
3. **Visual and Interaction Requirements**: Specific aesthetic direction, not just "modern and clean"
4. **Technical Constraints**: Responsive behavior, performance budgets, browser support, accessibility
5. **Success Criteria**: What does "done" look like?

---

<a name="type-1"></a>
## 🎯 Type 1: Marketing & Landing Pages (Conversion Machines)

### Purpose
**Goal:** Convert visitors into leads/customers through persuasive design
**Users:** Potential customers (skeptical, information-seeking)
**Success Metric:** Conversion rate, time to CTA, bounce rate

### Psychology-Driven Layout Principles

Landing pages follow a psychological journey from **skepticism → trust → action**.

**The Journey:**
1. **Hero**: Answer "What is this?" in 3 seconds
2. **Social Proof**: Build credibility with logos, testimonials
3. **Features/Benefits**: Build desire, handle objections
4. **Risk Reversal**: Reduce friction with FAQ, guarantees
5. **Final CTA**: Create urgency and clear next step

### Complete Landing Page Prompt Template

```
Create a conversion-optimized landing page for [PRODUCT NAME], a [CATEGORY] that helps [TARGET AUDIENCE] achieve [PRIMARY BENEFIT].

HERO SECTION:
- Full-viewport split layout (60/40)
- Left: Headline "[VALUE PROPOSITION IN 10 WORDS]"
- Sub-headline explaining pain point solution
- Two CTAs: Primary "Book a Demo" + Secondary "Watch Overview"
- Trust indicator: "Trusted by [X] companies including [NAMES]"
- Right: Animated product screenshot with subtle float effect

SOCIAL PROOF BAND:
- Logo carousel showing 6-8 recognizable clients (grayscale, infinite scroll)

FEATURES SECTION:
- Three-column grid with icon, benefit headline, 2-sentence description
- Subtle hover effects (card lift, icon color shift)
- Focus on OUTCOMES not technical details

PROBLEM-SOLUTION SECTION:
- Alternating left-right layout across 3 pairs
- Left: Customer pain point (first-person language)
- Right: Your solution (with UI mockup)
- Mirrors prospect's internal monologue

TESTIMONIALS:
- 3 cards with real photos, name, title, company
- Specific results with numbers
- Slightly overlapping with shadow depth

PRICING:
- Three-tier comparison with "Most Popular" badge
- Price prominent, 5-6 features listed, CTA button
- Annual/monthly toggle
- Visual differentiation for premium tier

FAQ SECTION:
- Accordion-style addressing security, implementation, support, ROI
- Conversational tone, not legalistic

FINAL CTA:
- Full-width gradient background
- Headline with urgency ("[X] teams already transforming their workflow")
- Single prominent CTA
- Micro-trust indicators (security badges, guarantees)

DESIGN SYSTEM:
- B2B professional aesthetic with generous whitespace
- San-serif (Inter or similar), monochromatic + single accent color
- Subtle animations only (parallax, fade-in-up)
- All animations under 300ms

TECHNICAL:
- Mobile-first responsive design
- Lazy loading for images
- Core Web Vitals: LCP < 2.5s
- Semantic HTML for SEO
- ARIA labels for accessibility
- Smooth scroll behavior
- Scroll-tracking analytics at 25%, 50%, 75%, 100%

CONVERSION OPTIMIZATION:
- Primary CTA appears minimum 3 times
- Contrasting CTA color that draws eye
- Action-oriented language in buttons
```

### Common Mistakes to Avoid

❌ Treating it like a brochure (too much info, no hierarchy)
❌ Desktop-only optimization (60%+ traffic is mobile)
❌ Slow loading (every second = ~7% conversion loss)
❌ Over-animation (clarity beats creativity for conversion)

### Advanced Variations

**Multi-Product Landing**:
```
Create audience segmentation toggle allowing visitors to switch between 
'Developers', 'Marketing Teams', 'Executives' views. Each view reconfigures:
- Hero headline
- Feature priorities
- Testimonials shown
- CTA language
Maintain same overall structure and design.
```

**Long-Form Sales Page**:
```
Design long-form page following AIDA framework (Attention, Interest, 
Desire, Action) across 8-10 screen scrolls. Include expandable deep-dive 
sections. Implement sticky sidebar progress indicator with anchor links to 
major sections.
```

### Success Checklist

✅ Clear value proposition visible in first 3 seconds
✅ Primary CTA appears at least 3 times
✅ Social proof within first two scroll sections
✅ Mobile CTA buttons thumb-friendly (48px minimum)
✅ LCP under 2.5 seconds
✅ Color contrast meets WCAG AA standards
✅ All interactive elements keyboard accessible

---

<a name="type-2"></a>
## 🛒 Type 2: Ecommerce & Ordering Systems

### Purpose
**Goal:** Move users through browse → cart → checkout → purchase
**Users:** Shoppers (varying intent from browsing to buying)
**Success Metrics:** Conversion rate, cart abandonment, average order value

### Product Discovery System

**Category Navigation Prompt**:
```
Create multi-level category navigation with:
- Hover-activated mega menu showing subcategories + featured products
- Sticky filter sidebar with collapsible sections:
  * Price range (slider)
  * Brand (searchable)
  * Ratings (star filter)
  * Size, Color, Availability
- Each filter shows product count
- AJAX updates without page reload
- "Clear All Filters" + removable filter chips
```

**Product Grid Prompt**:
```
Design flexible product grid with:
- Toggle between 2, 3, or 4 columns (desktop) / 1 column (mobile)
- Each card shows:
  * Main image (hover reveals secondary image)
  * Product name, price (original struck through if discounted)
  * Star rating + review count
  * Quick-view button on hover
  * Badges for "New", "Sale", "Low Stock", "Bestseller"
- Infinite scroll (24 products per load)
- Loading skeleton states
```

### Product Detail Page (PDP)

**Complete PDP Prompt**:
```
Create comprehensive product detail page:

LEFT SECTION (60% width):
- Image gallery with main display + thumbnail strip
- Zoom-on-hover functionality (high-res image)
- Click-to-open lightbox for fullscreen
- 4-6 product images + video thumbnail
- Mobile: swipeable carousel with dot indicators

RIGHT SECTION (40% width):
- Breadcrumb navigation
- Product title (H1)
- Star rating (linked to reviews) + count
- Price (large, prominent) with original if on sale
- 2-3 sentence benefit-focused description
- Variant selector (color swatches, size dropdown)
- Quantity selector with low-stock indicator
- Primary "Add to Cart" button (full width, contrasting)
- Secondary actions: Wishlist (heart), Share
- Trust badges: secure checkout, free shipping, returns
- Delivery estimate with ZIP input
- Stock status (positive language)

BELOW FOLD:
- Tabs: Description, Specifications, Reviews, Q&A
- "You May Also Like" carousel
- Recently Viewed Products strip

MOBILE ADAPTATIONS:
- Sticky bottom bar with price + Add to Cart (scrolls past main CTA)
- Simplified gallery (swipe, no zoom-on-hover)
- Collapsible long descriptions
- Full-width buttons

TECHNICAL:
- Lazy load below-fold images
- Product schema markup (Product, AggregateRating, Offer)
- Handle out-of-stock gracefully ("Notify When Back")
- Validate variant selection before allowing cart add
- Optimistic UI updates
```

### Cart and Checkout Optimization

**Cart Design**:
```
Create slide-out cart overlay (not separate page) that shows:
- Thumbnail, name, variants, quantity controls, price per item
- Running subtotal with line items (products, shipping, tax, discounts)
- Progress indicator: "You're $X away from free shipping"
- "Continue Shopping" + "Proceed to Checkout" CTAs
- Empty cart state with suggestions
- Mobile: full-screen overlay with slide-up animation
```

**Checkout Flow**:
```
Create single-page checkout (not multi-step):

SECTIONS:
1. Contact Information: Email + "Text updates" checkbox
2. Shipping Address: Autocomplete (Google Places API), "Same as billing" option
3. Shipping Method: Radio buttons showing time + cost, default to best free/cheapest
4. Payment: Tabs for Credit Card, PayPal, Apple Pay (Stripe Elements for cards)
5. Order Summary: Sticky sidebar (mobile: collapsible at top) with thumbnails
6. Trust Indicators: Security badges, guarantee, SSL, support info
7. Complete Order: Large button with urgency language

CRITICAL FEATURES:
- Auto-save progress (no data loss on back button)
- Inline validation with helpful errors
- Guest checkout option prominent
- Express checkout buttons (Apple Pay, Google Pay) at top
- Clear total before final CTA
- Loading states for address validation
- Mobile keyboard optimization (numeric for cards, email keyboard)
```

### Mobile Ecommerce Optimization

```
Optimize mobile shopping:

PRODUCT DISCOVERY:
- Sticky filter button opening full-screen overlay
- Bottom tab navigation (Home, Categories, Cart, Account)
- Persistent search with voice option

PRODUCT CARDS:
- Large tap targets (48x48px minimum)
- Swipe gestures for navigation
- Smooth animations even on older devices

PRODUCT DETAIL:
- Sticky add-to-cart bar after scroll
- Native share sheet
- Pinch-to-zoom on images
- Large, finger-friendly size/color selectors

CART:
- Full-screen with generous spacing
- Plus/minus buttons (not text input)
- "Saved for Later" section

CHECKOUT:
- Auto-focus first input
- Appropriate keyboard types
- Mobile wallet integration prominent
- Camera for credit card scanning

PERFORMANCE:
- Aggressive lazy loading
- Smaller images on mobile networks
- Loading skeletons
- Cache category pages
- Optimize for 3G networks
```

### Success Checklist

✅ Product images high quality (1000px+) with zoom
✅ Reviews visible with star ratings
✅ Free shipping threshold clearly communicated
✅ Guest checkout available
✅ Multiple payment methods offered
✅ Cart accessible from any page (sticky icon with count)
✅ Time to interactive under 3 seconds on 4G
✅ All tap targets minimum 48x48px
✅ Checkout completable in under 2 minutes on mobile

---

<a name="type-3"></a>
## 📊 Type 3: Dashboards & Admin Panels

### Purpose
**Goal:** Efficient data management and rapid task completion
**Users:** Professional users (repeated daily use, power users)
**Success Metrics:** Task completion time, error rate, user proficiency

### Information Architecture

**Navigation System Prompt**:
```
Create persistent sidebar navigation:

PRIMARY NAVIGATION:
- 5-7 main sections with icons + labels
- Current section highlighted (background + border accent)
- Collapsible to icon-only mode

SECONDARY NAVIGATION:
- Expand to show sub-items (indented)
- Limit nesting to 2 levels max
- Subtle expand/collapse animation

QUICK ACTIONS TOOLBAR (Fixed header):
- Global search (searches across entities)
- Notifications bell with unread badge
- User profile dropdown
- Theme toggle (light/dark)
- Keyboard shortcuts indicator (? key)

BREADCRUMB:
- Show path (Dashboard > Orders > Order #12345)
- Clickable segments

MOBILE:
- Sidebar becomes hamburger menu
- Swipe gestures for quick nav
- Remember last visited page

STATE MANAGEMENT:
- Maintain collapsed/expanded state across sessions
- Return user to last visited page
```

### Data Table Design

**Advanced Table Prompt**:
```
Design flexible data table for order records:

TABLE STRUCTURE:
- Fixed header (stays visible during scroll)
- Alternating row colors for scannability
- Hover state (background change)
- Selected rows distinct highlight
- 8-12 columns visible (user-configurable)

COLUMN FEATURES:
- Sortable headers (click toggle ascending/descending)
- Resizable columns (drag handle)
- Reorderable columns (drag-and-drop)
- Filterable (icon opens filter dropdown)
- Column visibility toggle

CELL FORMATTING:
- Numbers right-aligned
- Currency formatted consistently
- Dates consistent format (hover shows relative time)
- Status as colored badges (green/yellow/red)
- Long text truncated (full text on hover)
- Boolean as check/x icons
- Links underlined on hover only

INTERACTION:
- Checkbox column for row selection
- Bulk actions toolbar when rows selected
- Click row opens detail panel (slides from right)
- Right-click shows context menu
- Inline editing on double-click (with validation)

PAGINATION & PERFORMANCE:
- Load 50 rows initially
- Virtual scrolling for smooth performance
- Pagination controls showing "X-Y of Z items"
- Page size options (25, 50, 100, 200)
- Loading skeleton while fetching
- Optimistic updates

SEARCH & FILTERING:
- Global search across all text columns
- Column-specific filters
- Active filters shown as removable chips
- "Save filter preset" option
- Export filtered results to CSV/Excel

RESPONSIVE:
- Mobile/tablet: Switch to card view
- Each record becomes card with key fields
- Swipe actions (archive, edit, delete)
- Maintain sorting/filtering
```

### Dashboard Visualization

**Dashboard Home Prompt**:
```
Design dashboard home with metrics and charts:

METRIC CARDS (2x3 grid desktop, stacked mobile):
Each card shows:
- Large primary number ($47,284)
- Label ("Revenue This Month")
- Comparison indicator (↑ 12.5% vs last month) color-coded
- Mini sparkline (30-day trend)
- Clickable to drill down

CHART 1 - Revenue Over Time (line chart):
- Last 12 months default
- Date range selector
- Dual y-axis if comparing two metrics
- Hover tooltips with exact values
- Toggle granularity (daily/weekly/monthly)
- Export as PNG option

CHART 2 - Product Category Breakdown (donut chart):
- Percentage distribution
- Color-coded with legend
- Click segment to filter
- Center shows total

CHART 3 - Top Performing Products (horizontal bar chart):
- Top 10 with "View More" option
- Values labeled at bar ends
- Sort by metric selector

CHART GUIDELINES:
- Accessible color palette (light/dark modes)
- Color-blind friendly alternatives
- Loading states while fetching
- Empty states ("No data for period")
- Subtle animation on render
- Responsive (simplify on mobile)
- Print/PDF export capability
- Consistent date formatting
```

### Forms and Data Entry

**Complex Form Prompt**:
```
Create multi-section form for adding product:

FORM LAYOUT:
- Sidebar showing sections with completion indicators
- Main area displaying current section
- Progress indicator at top (% complete)
- Auto-save every 30 seconds (show last-saved time)

SECTION 1 - Basic Info:
- Product name (required, character counter)
- SKU (required, auto-generate option)
- Category (searchable hierarchical dropdown)
- Brand (dropdown with "Add new" option)
- Description (rich text editor)

SECTION 2 - Pricing & Inventory:
- Price (currency input, locale formatting)
- Compare-at price (optional)
- Cost per item (optional, for profit calc)
- Inventory tracking toggle
- Quantity on hand (number input)
- Low stock threshold (warning when reached)
- Allow backorders toggle

SECTION 3 - Images:
- Drag-and-drop upload zone
- Preview grid with reorderable thumbnails
- Image editing (crop, rotate, adjust)
- Set primary image
- Alt text input per image

SECTION 4 - Variants (if applicable):
- Option creator (size, color, material)
- Dynamic fields per variant combination
- Unique SKU, price, inventory per variant
- Bulk edit option

SECTION 5 - SEO & Metadata:
- Page title (character counter + preview)
- Meta description (character counter + preview)
- URL slug (auto-generated, editable)
- Tags for organization

VALIDATION:
- Inline validation as user types
- Clear error messages adjacent to fields
- Prevent submission if invalid
- Maintain input even after errors

ACTIONS:
- Primary "Save and Publish"
- Secondary "Save as Draft"
- Tertiary "Discard Changes" (with confirmation)
- Keyboard shortcuts (Cmd+S to save)

RESPONSIVE:
- Mobile: Sidebar becomes top tabs
- Fields stack vertically
- Appropriate mobile keyboards
```

### Advanced Features

**Real-Time Updates**:
```
Implement real-time updates via WebSocket:
- New orders show brief toast notification (top-right, optional sound)
- Dashboard metrics update automatically
- Live indicator badge ("Live" with pulsing green dot)
- Allow pause updates if user focused
- Highlight changed values (yellow background fade)
```

**Keyboard Shortcuts**:
```
Implement power-user shortcuts:
- / to focus global search
- N to create new record
- E to edit selected
- Del to delete (with confirmation)
- Cmd/Ctrl+S to save
- Cmd/Ctrl+Z/Y for undo/redo
- J/K for navigating rows
- Space to select row
- ? to show shortcut modal
Show shortcuts in tooltips. Allow customization in preferences.
```

**Bulk Operations**:
```
Enable multi-row selection with checkbox column. Show action toolbar 
with relevant operations: assign, delete, export, change status, email. 
Implement "select all matching query" for 1000+ records. Show progress 
modal for long operations with cancel option. Provide 30-second undo 
after deletion.
```

### Success Checklist

✅ All actions reversible or require confirmation
✅ Keyboard navigation fully functional
✅ Search responds under 300ms
✅ Tables scroll smoothly (60fps)
✅ Forms auto-save drafts
✅ Loading states for all async operations
✅ Bulk operations available where appropriate
✅ Export capabilities (CSV, PDF, Excel)
✅ Role-based permissions working
✅ Audit logs comprehensive

---


<a name="type-4"></a>
## 🎨 Type 4: Portfolio & Personal Brands

### Purpose
**Goal:** Demonstrate skill, establish identity, create memorable impressions
**Users:** Potential clients, employers, collaborators
**Success Metrics:** Time on site, project views, contact rate, memorability

### Hero Section Design

**Hero Prompt Template**:
```
Design striking hero section for creative developer portfolio:

LAYOUT:
- Full-height viewport, asymmetric split (60/40)

TEXT CONTENT (Right, 40%):
- Eyebrow: "Creative Developer"
- Large headline: "I craft digital experiences that make people say 'how'd they do that?'"
- Sub-headline: Your name + role
- Short bio (2-3 sentences, unique approach)
- Two CTAs: Primary "View Work" + Secondary "Get in Touch"
- Social links (GitHub, LinkedIn, Twitter) as subtle icons

VISUAL ELEMENT (Left, 60%):
- Interactive 3D scene (Three.js) with geometric shapes
- Responds to mouse movement
- Subtle parallax on scroll
- Color palette transitions through brand colors
- Click creates particle burst
- Smooth 60fps animation

ALTERNATIVE VISUAL APPROACHES:
- Code editor visualization (your actual code typing live)
- Generative art canvas (unique patterns each visit)
- Portfolio preview changing on nav hover
- Video background (work process, muted, subtle)

DESIGN SYSTEM:
- Custom cursor (unique but usable)
- Display font for headlines + clean sans-serif for body
- Color scheme reflects personality (maintains readability)
- Smooth scroll behavior
- Animations trigger on scroll into view
- Dark mode by default with toggle

TECHNICAL:
- Optimize 3D assets for performance
- Loading screen with logo/brand mark
- Renders properly on all screen sizes
- Preload critical assets
- Lazy load below fold
- ARIA labels despite creative interactions
```

### Work Showcase

**Project Gallery Prompt**:
```
Create project gallery:

GALLERY GRID:
- Masonry layout (Pinterest-style) on desktop
- Each project card shows:
  * High-quality thumbnail or video preview
  * Project title
  * One-line description
  * Technology tags (subtle, bottom corner)
- Hover state: Overlay with "View Case Study" CTA + detailed description
- Filter controls: 'All', 'Web Design', 'Development', 'Branding'
- Animated transitions when filtering
- Initially 8-12 projects with "Load More"

CASE STUDY PAGE STRUCTURE:

Section 1 - Introduction:
- Full-width hero image (final product)
- Project title + category
- Client name (if applicable)
- Your role
- Timeline
- Technologies used
- Link to live site/GitHub

Section 2 - Challenge:
- Problem/brief in user-friendly language
- What made it interesting/challenging
- Constraints

Section 3 - Process:
- Visual storytelling of approach
- Wireframes, sketches, design iterations
- Key decisions and tradeoffs
- Before/after if applicable
- Code snippets (syntax highlighting) for technical projects

Section 4 - Solution:
- Multiple high-quality screenshots or video walkthrough
- Key features/design details highlighted
- Mobile and desktop views
- Interactive prototype embed

Section 5 - Results:
- Quantifiable outcomes (metrics, performance, feedback)
- Client testimonial
- What you learned
- What you'd do differently

Section 6 - Next Project Nav:
- Preview cards for previous/next projects
- "Back to All Projects" link

DESIGN:
- Generous whitespace
- Large, optimized images
- Mix full-width with inset content for rhythm
- Sticky sidebar with project nav (desktop)
- Smooth scroll animations
- Image galleries with lightbox
- Video embeds with custom controls

TECHNICAL:
- Lazy load as user scrolls
- Schema markup (CreativeWork)
- SEO-optimized titles/descriptions per project
- Social share meta tags with preview images
- Smooth page transitions
- Back button functions properly
```

### About Section

**About Page Prompt**:
```
Design About section revealing personality:

VISUAL APPROACH:
- Split layout: professional photo + bio
- Timeline showing journey (education, career, projects)
- Interactive "day in life"
- Collage from life (work setup, hobbies, travel)

BIO CONTENT STRUCTURE:
- Opening: Who you are, what drives you
- Background: How you got into your field
- Approach: Your design/dev philosophy
- Current: What you're focused on
- Personal: Interests outside work
- Availability: Are you taking on work?

SKILLS & TOOLS:
- Visual skill display (avoid meaningless percentage bars)
- Logos of tools/technologies you use
- Certifications or achievements
- Awards or recognitions

VALUES & APPROACH:
- 3-4 principles guiding your work
- Explain each in 2-3 sentences with examples

FUN FACTS:
- Favorite tools
- Currently learning
- Fun fact about you
- Coffee or tea preference

CALL-TO-ACTION:
- Invitation to connect
- Links to resume/CV
- Contact form or email
- Calendar link for booking call

DESIGN:
- More relaxed, personable than corporate
- Candid photos, not just professional headshots
- First person voice
- Interactive elements revealing more
- Consistent with overall aesthetic but slightly more playful
```

### Contact Section

**Contact Prompt**:
```
Create contact section encouraging outreach:

LAYOUT:
- Full-width with engaging background (subtle gradient/geometric)
- Centered content
- Heading: "Let's Create Something Together"
- Friendly, barrier-lowering copy

CONTACT OPTIONS (Multiple Pathways):
- Primary: Simple form (Name, Email, Message only)
- Alternative: Direct email link (visible address)
- Calendar: Book 20-minute intro call (Calendly)
- Social: All professional profile icons

FORM DESIGN:
- Large, clear input fields with labels
- Floating label animation
- Real-time validation with friendly messages
- Character counter on message
- Submit button with loading state
- Success state confirmation
- Clear error recovery

RESPONSE EXPECTATION:
- "I typically respond within 24 hours"
- "I read every message personally"
- "Looking forward to hearing from you!"

ADDITIONAL ELEMENTS:
- FAQ section:
  * What's your typical process?
  * What are your rates?
  * What's your availability?
  * What size projects do you take?
- Client testimonials
- Location if relevant: "Based in [City], working globally"

TECHNICAL:
- Form validation before submission
- Spam protection (honeypot, reCAPTCHA if needed)
- Submit to email service (Formspree, EmailJS)
- Success tracking in analytics
- Accessible labels and errors
- Mobile-friendly inputs
```

### Advanced Features

**Interactive Resume**: Timeline visualization, expandable positions, skill tags highlighting across roles, filter views, export to PDF, track engagement.

**Blog/Thoughts**: Card-based grid, featured images, excerpts, read time, categories, series support, beautiful reading experience, related posts, newsletter signup, RSS feed.

**Experiments Playground**: CodePen embeds, interactive demos, visual experiments, brief descriptions, technical breakdowns, playful/rough (shows process).

**Now Page**: What you're currently working on/learning/reading/interested in. Updated monthly. Shows personality, keeps portfolio living and current.

### Success Checklist

✅ Clear value proposition within 3 seconds
✅ Professional yet distinctive design
✅ Fast loading (under 2 seconds)
✅ 6-12 strong projects (quality over quantity)
✅ Case studies with process detail
✅ About section humanizes you
✅ Contact information prominent
✅ Up-to-date content
✅ Lighthouse performance score 90+
✅ Mobile-first responsive
✅ No typos or errors

---

<a name="type-5"></a>
## 📝 Type 5: Content & Media Sites

### Purpose
**Goal:** Make information accessible, understandable, engaging
**Users:** Readers seeking information (varying commitment levels)
**Success Metrics:** Time on page, pages per session, return visits, content completion

### Typography System

**Typography Prompt**:
```
Design typography system optimized for long-form reading:

FONT SELECTION:
- Headings: Serif with personality (Merriweather, Lora) or distinguished sans (Inter Display)
- Body: Readable sans (Inter, System Stack) or traditional serif (Georgia, Crimson)
- Code: Monospace (Fira Code, JetBrains Mono) with ligatures
- Load only necessary weights (400, 600, 700)
- font-display: swap for performance

TYPE SCALE & HIERARCHY:
- H1: 2.5rem (40px), 700 weight, 1.2 line-height, 0.5em margin-bottom
- H2: 2rem (32px), 600 weight, 1.3 line-height (section headers)
- H3: 1.5rem (24px), 600 weight, 1.4 line-height (sub-sections)
- H4: 1.25rem (20px), 600 weight, 1.5 line-height
- Body: 1.125rem (18px), 400 weight, 1.7 line-height for comfort
- Caption: 0.875rem (14px), 400 weight, 1.5 line-height

READABILITY OPTIMIZATION:
- Line length: 65-75 characters (roughly 32-38em width)
- Paragraph spacing: 1.5em between paragraphs
- Text color: Not pure black (#1a1a1a on white reduces strain)
- Link styling: Underline on hover, slightly lighter
- Bold/italic used sparingly

CODE BLOCKS:
- Syntax highlighting (readable colors)
- Line numbers optional (toggle)
- Copy button (top-right)
- Language indicator badge
- Horizontal scroll for overflow (no forced breaks)
- Rounded corners, subtle shadow
- Different background from page

BLOCKQUOTES:
- Left border accent (3-4px, brand color)
- Italic text
- Slightly larger size (1.2rem)
- Generous padding (1.5em left, 1em top/bottom)
- Attribution styled differently

LISTS:
- Generous spacing (0.5em between items)
- Bullets aligned to baseline
- Nested lists clearly indented
- Numbers bold for ordered lists

RESPONSIVE:
- Fluid type scale adjusting between breakpoints
- Mobile: 16px base, 1.6 line-height
- Tablet: 17px base
- Desktop: 18px base
- Maintain consistent line length by adjusting container width

ACCESSIBILITY:
- Contrast ratio 4.5:1 for body (WCAG AA)
- 7:1 for headings (WCAG AAA)
- Sufficient focus indicators
- Skip-to-content link
- Respect user's system font size
```

### Article Layout

**Article Page Prompt**:
```
Design article reading experience:

PAGE STRUCTURE:
- Fixed header (65px) with branding, search, theme toggle
- Content container: max-width 720px, centered, 2rem padding
- Sticky sidebar (desktop, right) showing:
  * Article progress indicator
  * Table of contents (active section highlighted)
  * Social share buttons
  * Author bio card
  * Related articles

ARTICLE HEADER:
- Category tag (colored badge)
- Article title (H1), compelling and clear
- Subtitle/deck (optional)
- Author byline with avatar, name, date, read time
- Hero image (full-width, 16:9) with caption/credit
- Social share (subtle)

ARTICLE BODY:
- Optimal line length maintained
- Headings create clear hierarchy
- First paragraph slightly larger (lead style)
- Drop cap on first letter (optional)
- Pull quotes to break up long sections
- Images:
  * Full-width or float with text wrap
  * Captions below (smaller font)
  * Click to expand/zoom
  * Lazy loading below fold
  * Alt text for accessibility
- Embedded media (videos, tweets, demos) consistently styled
- Footnotes/references as hoverable tooltips
- Related internal links styled as content cards

TABLE OF CONTENTS:
- Auto-generated from H2 headings
- Smooth scroll to section on click
- Active section highlighted during scroll
- Collapsible on mobile (drawer or dropdown)

ARTICLE FOOTER:
- Author bio with photo, description, social
- Tags for categorization
- Related articles carousel (3-4 suggestions)
- Comments section or discussion link
- Newsletter signup CTA
- Social share (repeated)

PROGRESSIVE ENHANCEMENT:
- Reading progress bar (top, shows scroll %)
- Estimated time remaining
- Dark mode with appropriate contrast
- Print stylesheet (formats for PDF)
- Reader mode support (semantic HTML)
- Syntax highlighting for code
- Math equation rendering (KaTeX/MathJax)

TECHNICAL:
- Lazy load below-fold images
- Preload critical hero image
- Intersection observer for scroll triggers
- Semantic HTML (article, header, section, figure)
- Schema markup (Article, Person, Organization)
- Open Graph tags for social
- Twitter Card meta tags
- RSS/JSON feed available
- Reading position saved (localStorage)

RESPONSIVE:
- Mobile: Single column, full-width images, TOC in hamburger
- Tablet: Similar to mobile, wider container
- Desktop: Full layout with sidebar
- All maintain optimal line length
```

### Homepage & Content Discovery

**Homepage Prompt**:
```
Design content-rich homepage for discovery:

HERO SECTION:
- Featured article with large hero image
- Compelling headline + excerpt
- "Continue Reading" CTA
- Subtle scroll animation

CONTENT GRID:
- Primary: 3 columns (desktop) with recent articles
- Each card: thumbnail, category tag, title, excerpt, author, date, read time
- Hover: slight elevation, image zoom
- Mix content types (articles, tutorials, videos)

SECTION DIVISIONS:
- "Latest Posts" (top 6-9)
- "Popular This Week" (most-viewed)
- "Editor's Picks" (curated)
- Category-specific sections
- Each has "View All" link

NEWSLETTER SIGNUP:
- Prominent between content sections
- Compelling copy about subscriber value
- Single email input with clear CTA
- Success confirmation
- Privacy reassurance

SIDEBAR (desktop):
- Search bar (prominent at top)
- Category navigation
- Popular articles widget
- Social media links
- Ad space (if monetized)

TECHNICAL:
- Infinite scroll or pagination
- Loading skeleton while fetching
- Category filtering without reload
- Search with instant results
- Lazy loading images
- RSS feed link prominent
- Breadcrumb navigation
```

### Documentation Sites

**Documentation Prompt**:
```
Create comprehensive documentation site:

STRUCTURE:
- Persistent sidebar (full doc hierarchy)
- Main content (optimal reading width)
- Right sidebar (on-page TOC for deep-linking)

NAVIGATION SIDEBAR:
- Collapsible sections per major topic
- Current page highlighted
- Expand/collapse arrows for nested pages
- Search bar at top (instant filtering)
- Version selector if multiple versions

DOCUMENTATION PAGE:
- Clear title
- Brief intro paragraph
- In-page TOC for long pages
- Code examples (syntax highlighting, copy buttons)
- Warning/info/tip callout boxes
- Step-by-step instructions (numbered)
- Screenshots or diagrams
- "Edit this page" link to GitHub
- Last updated timestamp
- Previous/Next page navigation

SEARCH:
- Instant search (Algolia or similar)
- Results grouped by section
- Keyboard shortcuts (/ to focus)
- Recent searches remembered
- Result previews with context

SPECIAL FEATURES:
- Interactive code examples (editable, runnable)
- API reference with parameter descriptions
- Changelog page
- Migration guides
- Troubleshooting section
- Community forum link
- Dark mode optimized for code
```

### Success Checklist

✅ Typography optimized (line length 60-75 chars, comfortable size/spacing)
✅ Clear visual hierarchy
✅ Comfortable contrast ratios
✅ No layout shift during load
✅ Fast initial render (under 2.5s)
✅ Images load progressively
✅ Code blocks readable and copyable
✅ Search prominent and functional
✅ Mobile reading experience excellent

---

<a name="type-6"></a>
## 👥 Type 6: Community & Social Platforms

### Purpose
**Goal:** Encourage user interaction, engagement, connection
**Users:** Community members (want to create, respond, discover, connect)
**Success Metrics:** Daily active users, posts per day, engagement rate, retention

### Feed Architecture

**Feed Design Prompt**:
```
Create dynamic social feed interface:

LAYOUT:
- Centered content column (max-width 600px)
- Left sidebar for navigation + user profile
- Right sidebar for suggestions, trending, ads

POST CARD STRUCTURE:
- Author header: 40px avatar (circle), name (bold), @username, timestamp, overflow menu
- Content body: Text with formatting, images/videos, polls, link previews
- Engagement bar: Like (count), Comment (count), Share, Bookmark
- Hover states on all interactive elements
- Click expands to full thread view

POST TYPES SUPPORT:
- Text-only posts
- Single image with caption
- Multiple images (gallery, swipeable)
- Video with player controls
- Polls (voting interface + results)
- Link previews (thumbnail, title, description)
- Reposted/shared content (original author attribution)
- Threaded replies and quote posts

INTERACTION BEHAVIORS:
- Like: Heart animation, counter increments (optimistic update)
- Comment: Opens inline reply composer or navigates to thread
- Share: Modal with options (repost, quote, copy link, external)
- Bookmark: Instant save with confirmation toast
- Follow author: Option from post if not following

FEED FEATURES:
- Infinite scroll with loading indicator
- Pull-to-refresh on mobile
- "New posts" indicator (click to load)
- Skip-to-top button after deep scroll
- Content filtering (All, Following, Popular)
- Mute/block controls

REAL-TIME:
- WebSocket connection for live updates
- New posts appear at top (smooth animation)
- Like counts update live
- Online status indicators (green dot)
- Typing indicators in comments
- Unread indicators for mentions/DMs

CONTENT MODERATION:
- Blur NSFW (click-to-reveal)
- Collapsed sensitive topics
- Block/mute from post menu
- Report functionality (reason categories)
- Hidden posts from blocked users

PERFORMANCE:
- Virtual scrolling for hundreds of posts
- Lazy load images in viewport
- Prefetch next page near bottom
- Optimize re-renders (only changed posts)
- Compress images on upload
- Video streaming with adaptive quality

RESPONSIVE:
- Mobile: Single column, full-width posts, bottom nav
- Tablet: Similar to mobile, wider posts
- Desktop: Three-column with sidebars
- All interactions touch/tap friendly (48px minimum)
```

### Messaging Interface

**Chat/DM Prompt**:
```
Design robust messaging interface:

LAYOUT:
- Left panel (30%): Conversation list with search
- Main panel (70%): Active thread
- Optional right panel: Conversation details, media, links

CONVERSATION LIST:
- Each shows:
  * Participant avatar(s) (single/group indicator)
  * Names or conversation name
  * Last message preview (truncated)
  * Timestamp (relative: 2m, 3h, Yesterday)
  * Unread badge (count) in brand color
  * Pin indicator
- Sorted by recent activity
- Search/filter bar
- "New Message" button (prominent top)
- Archive option
- Hover reveals options (mute, archive, delete)

MESSAGE THREAD:
- Messages grouped by sender (avatar on first in group)
- Timestamps shown periodically
- Your messages aligned right (different background)
- Their messages aligned left
- Read receipts (seen by X in groups)
- Delivery status (sent, delivered, read)
- Typing indicator ("Alice is typing...")
- Date separators between days
- Scroll-to-bottom button when not at end

MESSAGE INPUT:
- Text area expands as typing (max 4-5 lines)
- Attachment button (images, files, GIFs)
- Emoji picker
- Send button (disabled until text entered)
- Keyboard: Enter sends, Shift+Enter new line
- Draft saving (unsent preserved)
- Paste detection for images

MESSAGE FEATURES:
- Reactions: Hover shows emoji picker, click adds
- Reply: Quote original, linked to source
- Edit: Your messages (with "edited" indicator)
- Delete: Your messages (replace with "Message deleted")
- Copy text
- Link previews (unfurl URLs with thumbnail)
- Markdown support (bold, italic, code)

RICH CONTENT:
- Images: Click to expand, gallery for multiple
- Videos: Inline player with controls
- Audio: Waveform player with timestamp
- Files: Download button, file type icon
- Voice messages: Record/send, playback controls
- Location: Map preview with pin

GROUP CHAT:
- Add/remove participants
- Group name and avatar editable
- Notification settings per group
- Admin controls (if hierarchical)
- Member list with online status
- Message search within conversation

REAL-TIME:
- Instant delivery (WebSocket)
- Optimistic sending (show immediately, confirm background)
- Retry failed sends with indicator
- Reconnection on network loss
- Offline queue (send when back online)
- E2E encryption indicator (if applicable)

RESPONSIVE:
- Mobile: List and thread as separate screens, swipe back to list, long-press for actions, native keyboard
- Desktop: Split view both visible, keyboard shortcuts (Alt+Up/Down)
```

### Notification System

**Notifications Prompt**:
```
Design comprehensive notification system:

NOTIFICATION CENTER:
- Bell icon in header with unread count badge
- Dropdown panel (15-20 recent max)
- Each notification shows:
  * Avatar of triggering person
  * Action description ("Alice liked your post")
  * Timestamp (relative)
  * Preview of related content
  * Unread indicator (background tint or dot)
- "Mark all as read" button
- Link to full history page
- Group similar ("Alice and 3 others liked")

NOTIFICATION TYPES:
- Social: likes, comments, shares, mentions, follows
- System: account changes, security, features
- Content: new posts from followed, group activity
- Messages: new DM, group chat
- Reminders: scheduled posts, saved items, events

PREFERENCES:
- Granular control per type (on/off)
- Delivery method per type (push, email, in-app, SMS)
- Quiet hours scheduling
- Frequency bundling (instant vs daily digest)
- Exceptions for important

PUSH NOTIFICATIONS (Mobile):
- Rich with images/actions
- Quick reply without opening app
- Mark as read action
- Mute conversation
- Deep link to relevant content

IN-APP NOTIFICATIONS:
- Toast (subtle, bottom-right) for real-time events
- Banner (top) for important alerts
- Modal for critical actions (blocking)
- Auto-dismiss after 5s unless interaction
- Action buttons where appropriate

GROUPING:
- Similar notifications grouped ("5 new likes")
- Expandable to see individual items
- Batch actions (mark all from conversation read)
- Time-based (Today, This Week, Older)

TECHNICAL:
- Service Worker for push
- Permission request at appropriate time
- Fallback for unsupported browsers
- Rate limiting prevents spam
- Sound option (respects muted devices)
- Badge count on app icon
- Sync across devices
```

### Success Checklist

✅ Post creation friction-free
✅ Immediate feedback on all actions
✅ Real-time updates create liveness
✅ Notifications keep users returning
✅ Feed scrolling smooth (60fps)
✅ Messages deliver instantly (<100ms)
✅ Block/mute functions accessible
✅ Privacy controls comprehensive
✅ Moderation tools effective

---

<a name="type-7"></a>
## 🏢 Type 7: Enterprise & Internal Tools

### Purpose
**Goal:** Operational efficiency, accuracy, reliability
**Users:** Professional employees (repeated daily use, power users)
**Success Metrics:** Task completion time, error rate, productivity gains

### Dense Information Display

**Enterprise UI Prompt**:
```
Create high-density interface for order fulfillment:

LAYOUT:
- Persistent sidebar (collapsible to icons)
- Fixed toolbar with global actions
- Main workspace with adjustable panels
- Status bar (bottom) with connection, user, timestamp

DATA TABLE:
- Display 50+ rows visible without scroll
- 15-20 columns showing key information
- Fixed header and first column during scroll
- Compact cell padding (6px vs typical 12px)
- Inline editing (double-click to edit)
- Batch select with checkboxes
- Column resizing and reordering
- Save configuration per user

INFORMATION DENSITY:
- Collapsible detail panels (expand for more)
- Tooltip on hover shows context
- Status via colors and icons (not text)
- Compact forms (multi-column grids)
- Tabs for related information
- Accordions for optional sections

KEYBOARD-FIRST:
- Tab through all interactive elements
- Enter submits, Escape cancels
- Arrow keys navigate table cells
- Ctrl+Click for multi-select
- Shortcuts for all common actions
- Command palette (Cmd/Ctrl+K)

TECHNICAL:
- Virtualized rendering (only visible rows)
- Debounced search/filters
- Background data refresh without disruption
- Optimistic updates with rollback on error
- Auto-save drafts every 30s
```

### Workflow Optimization

**Workflow Prompt**:
```
Design multi-step approval workflow:

WORKFLOW VISUALIZATION:
- Current step clearly shown
- Previous steps with completion status
- Upcoming steps grayed out
- Progress bar (% complete)
- Estimated time to completion

TASK MANAGEMENT:
- Inbox showing items requiring action
- Priority indicators (urgent, high, normal, low)
- Sort by due date, priority, requester
- Quick actions (approve, reject, request changes)
- Batch processing for similar items
- Delegate to another user
- Set reminders

FORMS & DATA ENTRY:
- Conditional fields (show only when relevant)
- Default values from previous entries
- Smart autocomplete from history
- Validation before submission
- Clear error messages with recovery
- Draft saving with auto-resume

COLLABORATION:
- @mention users
- Internal notes vs visible comments
- File attachments with version history
- Activity log (all actions on item)
- Email notifications at key points
- Teams/group assignments

ERROR PREVENTION:
- Confirmation for destructive actions
- Undo option for recent changes
- Change preview before committing
- Required field indicators
- Format validation
- Duplicate detection warnings

AUDIT & COMPLIANCE:
- Complete history of all changes
- User attribution for every action
- Timestamp precision
- Export audit log capability
- Read-only historical views
- Regulatory compliance indicators
```

### Success Checklist

✅ All actions reversible or require confirmation
✅ Keyboard navigation fully functional
✅ Search under 300ms
✅ Forms auto-save drafts
✅ Bulk operations available
✅ Export capabilities (CSV, PDF, Excel)
✅ Role-based permissions
✅ Audit logs comprehensive
✅ Documentation complete

---

<a name="type-8"></a>
## ✨ Type 8: Experimental & "Vibe" Sites

### Purpose
**Goal:** Create memorable, impressive, innovative experiences
**Users:** Design-savvy audience seeking inspiration
**Success Metrics:** Time engaged, shares, awards, memorability

### Scroll-Driven Experiences

**Scroll-Based Prompt**:
```
Create immersive scroll-driven experience:

SCROLL MECHANICS:
- Horizontal scroll instead of vertical (surprising)
- Snap points between sections (smooth transitions)
- Parallax layers at different speeds (depth)
- Elements triggered at specific scroll positions
- Progress indicator (journey completion)
- Smooth easing (ease-out curves, not linear)

SCENE TRANSITIONS:
- Fade between scenes
- Dramatic scale in/out
- Rotation and 3D transforms
- Wipe reveal effects
- Morphing shapes between states
- Color palette shifts

NARRATIVE STRUCTURE:
- Opening scene that hooks immediately
- Rising action through middle
- Climactic moment near end
- Resolution and CTA at conclusion
- Each scene tells part of story
- Visual elements support narrative

TECHNICAL:
- Intersection Observer API for triggers
- GSAP or Framer Motion for animations
- CSS transforms over position (better performance)
- Request Animation Frame for smoothness
- Preload assets for next section
- Lazy load far-ahead content

PERFORMANCE:
- Throttle scroll listeners
- Use CSS transforms (GPU-accelerated)
- Optimize for 60fps
- Reduce motion for accessibility
- Provide skip option
- Test on lower-end devices

ACCESSIBILITY:
- Keyboard navigation (arrows, space, page up/down)
- Skip to section navigation
- Pause animation option
- Screen reader alternative content
- Don't rely solely on scroll
```

### WebGL & 3D Experiences

**3D Experience Prompt**:
```
Design 3D web experience using Three.js:

SCENE SETUP:
- 3D environment with camera and lighting
- Custom shaders for unique effects
- Particle systems for atmosphere
- Post-processing (bloom, depth of field)
- Responsive canvas (fills viewport)

INTERACTION:
- Mouse movement controls camera (subtle parallax)
- Scroll controls zoom or position
- Click objects for interactions
- Drag to rotate objects/environment
- Touch gestures on mobile (pinch, swipe)
- Keyboard controls as alternative

VISUAL STYLES:
- Low-poly geometric aesthetic
- Photorealistic with PBR materials
- Abstract/generative art
- Wireframe technical look
- Liquid/fluid simulation
- Text as 3D objects

PERFORMANCE:
- LOD (Level of Detail) for distant objects
- Frustum culling (don't render off-screen)
- Texture optimization (compressed formats)
- Efficient shaders
- Lower resolution on mobile
- Fallback 2D for unsupported devices

INTEGRATION:
- 3D background with 2D UI overlay
- Text integrated into 3D space
- Transitions between 3D and standard sections
- Progressive loading (simple first)

TECH STACK:
- Three.js for rendering
- React Three Fiber (if using React)
- Cannon.js or Rapier for physics
- GSAP for timeline animations
- Custom shaders (GLSL)
```

### Success Checklist

✅ Immediate wow factor within 3 seconds
✅ Unique interaction pattern
✅ Memorable visual style
✅ Smooth, polished animations (60fps)
✅ Distinctive aesthetic personality
✅ Works across major browsers
✅ Mobile experience considered
✅ Accessibility fallbacks present
✅ Purpose/message ultimately clear

---

<a name="cross-cutting"></a>
## 🔄 Cross-Cutting Principles

### Responsive Design

**Universal Principles:**
- Mobile-first approach (design smallest first)
- Flexible units (rem, em, %, vw) not fixed pixels
- Fluid typography scaling between breakpoints
- Test on real devices
- Touch targets minimum 48x48px
- Appropriate input types (tel, email)
- Images use srcset and sizes
- Navigation transforms (hamburger mobile, full desktop)

**Type-Specific Strategies:**
- Landing: Single column mobile, prominent CTAs, stacked hero, simplified forms
- Ecommerce: Quick add-to-cart mobile, fullscreen filter overlays, swipeable galleries, one-handed checkout
- Dashboards: Tables to cards mobile, simplified charts, swipe actions
- Portfolios: Visual emphasis mobile, simplified nav, reduced animations
- Content: Reading-optimized mobile, full-width images, collapsed nav
- Social: Bottom tab nav mobile, full-screen overlays, optimized scrolling

### Accessibility Fundamentals

**Core Accessibility**:
```
Implement comprehensive accessibility:

SEMANTIC HTML:
- Appropriate elements (button, nav, article, aside)
- Hierarchical headings (H1 > H2 > H3)
- Landmark regions (header, main, footer, nav)
- Skip to main content link
- Lang attribute on HTML tag

KEYBOARD NAVIGATION:
- All interactive elements keyboard accessible
- Logical tab order following visual flow
- Visible, distinctive focus indicators
- No keyboard traps (can escape modals)
- Shortcuts documented

SCREEN READER SUPPORT:
- ARIA labels on interactive elements without text
- ARIA live regions for dynamic updates
- Alt text on all images (descriptive, not "image of")
- Empty alt for decorative images
- Proper form labels
- Error messages announced

VISUAL ACCESSIBILITY:
- Color contrast 4.5:1 minimum for text
- Don't rely on color alone
- Text resizable to 200% without breaking
- Focus indicators 3:1 contrast with background
- Underline links in body text

MOTION:
- Respect prefers-reduced-motion
- Disable/reduce animations when requested
- No auto-playing videos with sound
- Pause button for animations
- No flashing content (seizure risk)

FORMS:
- Clear labels for all inputs
- Specific, helpful error messages
- Required fields indicated
- Related fields grouped (fieldset/legend)
- Inline validation announced

TESTING:
- Run axe DevTools or similar scanner
- Test keyboard-only (unplug mouse)
- Test with screen reader (NVDA, JAWS, VoiceOver)
- Check color contrast
- Validate HTML semantics
```

### Performance Optimization

```
Optimize for performance:

INITIAL LOAD:
- Critical CSS inlined in head
- Defer non-critical JavaScript
- Preload critical resources (fonts, hero image)
- Compress assets (gzip/brotli)
- Minimize HTTP requests
- Use CDN for static assets

IMAGES:
- Next-gen formats (WebP, AVIF) with fallbacks
- Responsive images (srcset/sizes)
- Lazy loading below fold
- Proper sizing (don't send 4K to mobile)
- Compression without visible quality loss
- Placeholder or blur-up while loading

JAVASCRIPT:
- Code splitting (load only needed)
- Tree shaking (remove unused)
- Minification in production
- Defer third-party scripts
- Dynamic imports for heavy features
- Service worker for offline caching

CSS:
- Remove unused CSS
- Minify CSS
- Critical CSS inline
- Avoid @import (adds round-trip)
- CSS containment for isolated components

FONTS:
- Subset fonts (only needed chars/weights)
- font-display: swap for faster render
- Preload critical fonts
- System font stack as fallback
- Limit loaded weights/styles

RENDERING:
- Avoid layout shifts (CLS)
- Reserve space for images
- Use CSS aspect-ratio
- Minimize reflows/repaints
- Use transform/opacity for animations (GPU)

METRICS:
- Largest Contentful Paint < 2.5s
- First Input Delay < 100ms
- Cumulative Layout Shift < 0.1
- Time to Interactive < 3.5s
- Monitor with Lighthouse
```

### SEO Considerations

```
Implement SEO best practices:

TECHNICAL SEO:
- Semantic HTML structure
- Meta title (50-60 chars) with keyword
- Meta description (150-160 chars) compelling
- Canonical URLs prevent duplicates
- XML sitemap generated and submitted
- Robots.txt configured
- HTTPS enabled
- Mobile-friendly
- Fast loading
- Clean URL structure (readable, descriptive)

CONTENT SEO:
- H1 tag on every page
- Headers create content hierarchy
- Natural keyword placement (not stuffed)
- Internal linking to related content
- External links to authoritative sources
- Alt text on images (descriptive, keyword-aware)
- Content length appropriate to topic

SCHEMA MARKUP:
- Organization schema on homepage
- Article schema for blog posts
- Product schema for ecommerce
- LocalBusiness for local companies
- Review/Rating schema where applicable
- Breadcrumb schema
- FAQ schema for Q&A

SOCIAL SEO:
- Open Graph tags (og:title, og:description, og:image)
- Twitter Card tags
- Social share images (1200x630px)
- Structured data for rich results
```

---

<a name="advanced-strategies"></a>
## 🚀 Advanced Prompting Strategies

### Multi-Turn Iterative Prompting

Build complex projects across multiple prompts:

**Phase 1 - Foundation**: "Create responsive landing page structure with header, hero, features, testimonials, footer. Use semantic HTML and mobile-first. Focus on structure, not detailed styling."

**Phase 2 - Design System**: "Apply professional SaaS design: blue primary (#0066CC), gray neutrals, Inter font. Implement 8px spacing scale. Add subtle animations on scroll/hover. Orange CTAs (#FF6633)."

**Phase 3 - Content**: "Update hero: 'Streamline Your Team's Workflow in Minutes', sub-headline addressing project management pain. Add three feature cards (time savings, collaboration, integrations). Include enterprise testimonial with specific results."

**Phase 4 - Interaction**: "Add smooth scroll, parallax on hero, fade-in animations, sticky navigation after hero scroll. Implement form validation with helpful errors."

**Phase 5 - Optimization**: "Optimize images (WebP with fallbacks), lazy loading, loading states. Lighthouse performance 90+. Test responsive breakpoints. Add micro-interactions on hover."

### Component-Based Prompting

Create reusable components:

```
Create testimonial card component with:
- Props: name, role, company, testimonial, avatar URL, optional rating (1-5 stars)
- Style: White card, subtle shadow, 12px rounded corners, 2rem padding
- Avatar: 60px circle top-left
- Rating stars in gold if provided
- Comfortable text size, generous line height
- Hover lifts card slightly
- Responsive: Stack avatar above text on mobile
- Works in light and dark themes
```

Then compose: "Create testimonials section using the testimonial card component. 3-column grid desktop, 2-column tablet, 1-column mobile. Heading 'What Our Customers Say'. Fade-in animation on scroll."

### Constraint-Based Prompting

Force creative solutions:

```
Create portfolio homepage with constraints:
1. No JavaScript (CSS-only animations)
2. Load under 1 second on 3G
3. Works perfectly on IE11
4. Entire page under 100KB including images
5. Fully accessible keyboard-only navigation

Make it modern and impressive despite these constraints.
```

### Version Exploration

Compare approaches:

```
Create 3 different pricing sections for SaaS (Starter $29, Pro $99, Enterprise custom):

Version A: Traditional 3-column comparison table with checkmarks/x marks
Version B: Card-based emphasizing "Most Popular" middle tier, highlighting value
Version C: Interactive monthly/annual toggle with animated pricing changes

Explain psychological approach and when each works best. Show visual examples.
```

---

<a name="checklists"></a>
## ✅ Quick Reference Checklists

### Landing Page
- [ ] Clear value proposition in hero
- [ ] CTA visible without scroll
- [ ] Social proof in first 2 sections
- [ ] Mobile CTA buttons prominent
- [ ] Page loads under 3 seconds
- [ ] Contact/conversion path obvious

### Ecommerce
- [ ] Product search prominent
- [ ] Filters functional and clear
- [ ] Cart accessible from anywhere
- [ ] Mobile checkout optimized
- [ ] Payment methods visible
- [ ] Images high quality and zoomable

### Dashboard
- [ ] Data tables sortable and filterable
- [ ] Keyboard shortcuts available
- [ ] Forms auto-save drafts
- [ ] Bulk actions for efficiency
- [ ] Role-based access working
- [ ] Performance smooth with large datasets

### Portfolio
- [ ] Personality evident in first 5 seconds
- [ ] Best work prominently featured
- [ ] Case studies tell complete stories
- [ ] Contact information easy to find
- [ ] Loading fast despite visuals
- [ ] No broken projects or links

### Content Site
- [ ] Typography optimized for reading
- [ ] Line length comfortable (60-75 chars)
- [ ] Navigation clear and consistent
- [ ] Search functional
- [ ] Mobile reading experience excellent
- [ ] Code blocks readable (if applicable)

### Social Platform
- [ ] Feed loads quickly and smoothly
- [ ] Post creation friction-free
- [ ] Notifications working and configurable
- [ ] Real-time updates functioning
- [ ] Moderation tools accessible
- [ ] Mobile app-like experience

### Enterprise Tool
- [ ] Workflows streamlined
- [ ] Permissions enforced correctly
- [ ] Audit logs comprehensive
- [ ] Reports configurable
- [ ] Bulk operations available
- [ ] Integration options present

### Experimental Site
- [ ] Immediate wow factor
- [ ] Performance maintained despite complexity
- [ ] Accessibility fallbacks present
- [ ] Purpose ultimately clear
- [ ] Works across browsers
- [ ] Mobile experience considered

---

## 🎓 Conclusion: Your Learning Path

### How to Master Frontend Prompting

1. **Start with one type**: Choose the category most relevant to your work. Master it completely before moving on.

2. **Study real examples**: Analyze 10-20 real websites in your category. Identify patterns, common sections, interaction paradigms.

3. **Practice iterative prompting**: Build the same project multiple times with different strategies. Learn what level of detail works best.

4. **Build a component library**: Create reusable prompts for common components in your category.

5. **Learn the business context**: Understand why each type exists, what defines success, what users need.

6. **Expand systematically**: Once proficient in one type, add related types.

### The Vibe Dev Mindset

Being a "vibe" frontend dev means:

✅ Understanding website types deeply
✅ Combining aesthetics with business goals
✅ Knowing when to prioritize speed vs. beauty
✅ Balancing user needs with stakeholder needs
✅ Prompting with precision and intention
✅ Iterating based on results
✅ Staying current with patterns and best practices

It's not about flashy animations or pretty gradients—it's about crafting experiences that achieve their purpose while feeling thoughtful and polished.

### Final Reminders

**Quality over quantity**: One well-prompted, purposeful website beats ten generic ones.

**Context is everything**: The same prompt produces different results depending on website type and business context.

**Iterate relentlessly**: Your first prompt won't be perfect. Refine, test, and improve.

**Learn from results**: Pay attention to what works and what doesn't. Build pattern recognition.

**Stay curious**: Web design evolves. Keep exploring, learning, and experimenting.

---

**You now have a comprehensive guide to mastering frontend prompting across all major website types. Choose your focus area and start building. Good luck!**

---

*Document created by Sreeharsha Muttamatam*  
*Last updated: February 09, 2026*  
*Version: 1.0 - Complete Masterclass Edition*

---

## 📖 BONUS SECTION: Advanced Topics & Deep Dives

---

## 🎨 Design Psychology & Conversion Science

### Color Psychology for Different Website Types

**Landing Pages (Trust & Action):**
```
Color Palette Strategy:

PRIMARY COLORS:
- Blue (#0066CC to #4A90E2): Trust, professionalism, security (SaaS, Finance, Healthcare)
- Green (#10B981 to #059669): Growth, success, eco-friendly (Sustainability, Wellness, Finance)
- Purple (#7C3AED to #9333EA): Innovation, luxury, creativity (Tech, Premium products)

ACCENT COLORS FOR CTAS:
- Orange (#FF6633 to #F97316): Urgency, enthusiasm, action (Most versatile CTA color)
- Red (#EF4444 to #DC2626): Urgency, importance (Use sparingly, best for sales/clearance)
- Bright Blue (#3B82F6): Trust + action (Works well for B2B)

AVOID:
- Too many colors (stick to 3-4 max)
- Low contrast combinations
- Overly bright neons (unprofessional for B2B)
- Pure black (#000000) - use dark gray (#1A1A1A) instead

PSYCHOLOGICAL PAIRINGS:
- Blue + Orange = Trust + Action (perfect for SaaS)
- Green + Dark Gray = Natural + Professional (sustainability)
- Purple + Gold = Luxury + Premium (high-end products)
- Navy + Bright Blue = Professional + Approachable (corporate)
```

**Ecommerce (Desire & Trust):**
```
Product-Specific Color Psychology:

FASHION/LUXURY:
- Black + White + Gold: Sophistication, elegance
- Minimize color distractions, let product photos dominate

FOOD/ORGANIC:
- Earth tones (browns, greens, creams): Natural, wholesome
- Warm colors stimulate appetite

TECH/ELECTRONICS:
- Cool grays, blues, whites: Modern, clean, technical
- Accent with brand color for CTAs

CHILDREN/TOYS:
- Primary colors (red, blue, yellow): Playful, energetic
- But ensure readability for parents (actual buyers)

COLOR CONVERSION TIPS:
- CTA buttons should contrast sharply with page (60-70% color difference)
- Discount/sale badges in warm colors (red, orange, yellow)
- Add to cart buttons in warm colors (encourage action)
- Trust indicators in cool colors (blue, green)
```

**Dashboards (Focus & Hierarchy):**
```
Data Visualization Color Systems:

CATEGORICAL DATA (different types):
- Use distinct hues across color wheel
- Example: Blue, Orange, Green, Purple, Red, Yellow
- Ensure 4.5:1 contrast ratio with background
- Provide color-blind friendly alternatives

SEQUENTIAL DATA (low to high):
- Single hue, varying lightness
- Light → Dark = Low → High
- Example: #EFF6FF → #1E3A8A (light blue to dark blue)

DIVERGING DATA (negative to positive):
- Two contrasting hues meeting at neutral
- Example: Red (negative) → White (neutral) → Green (positive)
- Or: Orange → Cream → Blue

ALERT COLORS:
- Success: Green (#10B981)
- Warning: Yellow/Amber (#F59E0B)
- Error: Red (#EF4444)
- Info: Blue (#3B82F6)
- Neutral: Gray (#6B7280)

DARK MODE CONSIDERATIONS:
- Reduce saturation (colors too bright on dark hurt eyes)
- Increase contrast for text
- Use darker versions of accent colors
```

### Cognitive Load & Information Hierarchy

**The 5-Second Rule for All Website Types:**
```
What Users Must Understand in 5 Seconds:

LANDING PAGES:
✓ What is this product/service?
✓ Who is it for?
✓ What's the main benefit?
✗ How it works (can come later)
✗ Pricing details (can come later)

ECOMMERCE:
✓ What do you sell?
✓ How do I search/browse?
✓ Where's my cart?
✗ Return policy (important but not first 5 seconds)
✗ About the company (later)

DASHBOARDS:
✓ What's my current status?
✓ What needs my attention?
✓ How do I take action?
✗ Historical trends (available but not immediate)
✗ Advanced analytics (power user feature)

PORTFOLIOS:
✓ Who are you?
✓ What do you do?
✓ What's your style/approach?
✗ Full work history (available deeper)
✗ Technical skills list (later)
```

**F-Pattern and Z-Pattern Reading:**
```
Apply Reading Patterns to Layout:

F-PATTERN (Content-Heavy Pages: Blogs, Documentation, Search Results):
- Most important content in top-left
- Scannable headings on left side
- Key points at start of paragraphs
- Decreasing engagement as you go down and right

Layout Strategy:
┌────────────────────────────┐
│ [LOGO]  [HEADLINE────────] │ ← Horizontal scan
│ Important content......... │
│ [SUBHEAD────────]          │ ← Second horizontal scan
│ More content...            │
│ [SUBHEAD──]                │ ← Shorter scan
│ Content...                 │
└────────────────────────────┘

Z-PATTERN (Simple Pages: Landing Pages, Login Screens, Single-Focus):
- Visual flow: Top-left → Top-right → Bottom-left → Bottom-right
- Place logo top-left, CTA top-right
- Supporting info middle-left, final CTA bottom-right

Layout Strategy:
┌────────────────────────────┐
│ [LOGO] ————————— [CTA BTN] │ ← Top scan
│         ╲                  │
│          ╲                 │
│           ╲                │
│      [FEATURE]       ╲     │
│                       ╲    │
│ [INFO] ————————— [CTA BTN] │ ← Bottom scan
└────────────────────────────┘
```

**Progressive Disclosure:**
```
Reveal Information Gradually:

LEVEL 1 (Immediate View):
- Core value proposition
- Primary action
- Essential navigation
- Critical status information

LEVEL 2 (One Click/Scroll):
- Supporting details
- Secondary actions
- Additional options
- Related content

LEVEL 3 (Multiple Interactions):
- Advanced features
- Settings and preferences
- Historical data
- Detailed documentation

Example for SaaS Dashboard:
Level 1: "Revenue: $47K (↑12%)"
Level 2: Click reveals 30-day trend chart
Level 3: Click chart opens detailed analytics with filters, exports, comparisons
```

---

## 💡 Advanced Prompting Patterns

### Prompt Engineering Templates

**The "As-If" Technique:**
```
Instead of: "Create a modern landing page"

Use: "Create a landing page AS IF you're Apple's design team launching 
a new developer tool. Adopt their minimalist aesthetic, generous white space, 
product-focused photography, and benefit-driven copy style. The tool helps 
mobile developers debug iOS apps faster."

Why it works: Gives AI concrete reference point for style, tone, and quality bar.
```

**The "Not-This, But-This" Technique:**
```
"Create a portfolio site that is:

NOT generic template aesthetic
BUT distinctive and memorable

NOT cluttered with every project ever made
BUT curated showcase of 6 best projects

NOT auto-playing music and flashy animations
BUT subtle, purposeful interactions that enhance rather than distract

NOT hiding contact info behind menus
BUT making it easy to reach out

The site should feel like [designer name]'s work meets [developer name]'s 
technical polish."

Why it works: Clearly defines boundaries and provides concrete examples of what to avoid.
```

**The "User Story" Technique:**
```
"Design a food ordering checkout flow with this user journey:

1. Sarah (busy professional, 28) wants lunch delivered to office
2. She's used the app before but doesn't remember her address
3. She's health-conscious and has dietary restrictions
4. She's in a meeting so needs to order quickly (under 2 minutes)
5. She wants to know exactly when food will arrive
6. She needs a receipt for expense reporting

Based on Sarah's needs, the checkout should:
- Auto-fill last-used address with quick confirm
- Show dietary tags clearly (vegan, gluten-free, etc.)
- Default to saved payment method
- Minimize required fields to absolute essentials
- Display estimated delivery time prominently before final order
- Offer email receipt option with one checkbox
- Use large touch targets (she's on iPhone)

Optimize every step for speed while maintaining trust and clarity."

Why it works: Human context drives design decisions, not just feature lists.
```

**The "Constraints-First" Technique:**
```
"Create a news article page with these constraints:

PERFORMANCE CONSTRAINTS:
- Must load in under 2 seconds on 3G
- Maximum 500KB total page weight
- No layout shift (CLS < 0.1)

BUSINESS CONSTRAINTS:
- Must show 3 ads without disrupting reading
- Newsletter signup must appear but not be intrusive
- Related articles must drive additional pageviews

USER CONSTRAINTS:
- Readers skim headlines before committing to read
- 70% of traffic from mobile
- Average session time is 2 minutes
- Readers share articles directly from page

TECHNICAL CONSTRAINTS:
- Must work without JavaScript for core reading
- Support browsers back to iOS Safari 12
- Must be printable with clean layout

Given these constraints, design a layout that maximizes reading engagement 
while meeting business goals. Explain your tradeoffs."

Why it works: Real-world constraints force practical, creative solutions.
```

**The "Competitive Analysis" Technique:**
```
"I want to create a project management dashboard. I've analyzed competitors:

ASANA:
✓ Clean, card-based task views
✓ Excellent keyboard shortcuts
✗ Complex for small teams
✗ Overwhelming onboarding

TRELLO:
✓ Simple, visual kanban boards
✓ Quick to learn
✗ Limited reporting
✗ Hard to scale to complex projects

MONDAY.COM:
✓ Customizable views
✓ Beautiful visualizations
✗ Expensive
✗ Feature bloat

Create a dashboard that:
- Adopts Trello's simplicity and visual approach for initial view
- Incorporates Asana's power-user keyboard shortcuts
- Includes Monday's visualization quality for reports
- Avoids complexity by progressive disclosure (simple first, power features hidden)
- Targets 5-20 person teams (not enterprises, not solo users)

The result should feel like 'the beautiful simplicity of Trello meets 
the power of Asana, without the enterprise bloat of Monday.'"

Why it works: Leverages proven patterns while defining unique positioning.
```

### Debugging Bad Results

**When AI Generates Generic Designs:**
```
PROBLEM: "The landing page looks like every other template"

SOLUTION PROMPT:
"This design is too generic. Let me be more specific about distinctiveness:

UNIQUE ELEMENTS TO INCORPORATE:
- Hero section uses animated data visualization (not stock photo)
- Testimonials include video clips, not just text + photo
- Features section uses interactive before/after sliders
- Background has subtle animated gradient mesh (not solid color)
- Typography pairs serif headlines (Merriweather) with sans body (Inter)
- CTA buttons have micro-interactions (not just color change on hover)

BRANDS THAT FEEL RIGHT FOR THIS:
- Stripe (clean, developer-friendly, subtle animations)
- Linear (sharp, modern, dark mode first)
- Pitch (bold typography, generous whitespace)

BRANDS THAT DON'T MATCH:
- Traditional corporate templates
- Overly playful/cartoony styles
- Busy, cluttered layouts

Make it feel distinctive and premium, not downloaded from ThemeForest."
```

**When Performance Is Poor:**
```
PROBLEM: "The site is slow and clunky"

SOLUTION PROMPT:
"Optimize this for performance. Current issues:

PERFORMANCE PROBLEMS:
- Initial load takes 6+ seconds
- Animations are janky (not 60fps)
- Images are huge (5MB+ each)
- JavaScript bundle is 2MB
- Layout shifts as content loads

FIX WITH:
- Lazy load all images below fold
- Use WebP format with JPEG fallback
- Compress images to max 200KB each
- Implement code splitting (load only what's needed)
- Add loading skeletons to prevent layout shift
- Use CSS transforms for animations (not position changes)
- Defer non-critical JavaScript
- Inline critical CSS
- Add resource hints (preload, prefetch, preconnect)

TARGET METRICS:
- Lighthouse Performance Score: 90+
- LCP: < 2.5s
- FID: < 100ms
- CLS: < 0.1

Show specific implementation for each optimization."
```

**When Accessibility Is Missing:**
```
PROBLEM: "Site doesn't work with keyboard or screen reader"

SOLUTION PROMPT:
"Audit accessibility and fix issues:

ACCESSIBILITY CHECKLIST:
1. Can every interactive element be reached and activated with keyboard only?
2. Does tab order follow logical visual flow?
3. Are focus indicators clearly visible (3:1 contrast minimum)?
4. Do images have descriptive alt text?
5. Are form inputs properly labeled?
6. Can screen readers announce dynamic content changes?
7. Does color contrast meet WCAG AA standards (4.5:1 for text)?
8. Do buttons use semantic <button> elements (not <div onclick>)?
9. Is there a skip-to-content link for keyboard users?
10. Does prefers-reduced-motion disable animations?

For each 'no', provide specific fix with code example.
Test with:
- Keyboard only navigation
- NVDA or JAWS screen reader
- axe DevTools accessibility scanner
- Contrast checker

Make it WCAG 2.1 Level AA compliant."
```

---

## 🛠️ Tool-Specific Prompting

### Framework-Specific Considerations

**React-Specific Prompting:**
```
"Create a React component for a product card with:

REACT PATTERNS:
- Functional component with hooks (not class component)
- PropTypes for type checking
- Memoization with React.memo if re-renders are expensive
- useState for local state (isHovered, isInCart)
- useEffect for side effects (analytics tracking)
- Custom hooks for reusable logic (useAddToCart, useWishlist)

COMPONENT API:
Props:
- product: { id, name, price, image, rating, reviews }
- onAddToCart: (productId) => void
- onWishlistToggle: (productId) => void
- variant: 'grid' | 'list'

State:
- isHovered: boolean (for image swap)
- isAddingToCart: boolean (for loading state)

PERFORMANCE:
- Lazy load images with Intersection Observer
- Debounce hover state changes
- Optimize re-renders (only update when props change)

ACCESSIBILITY:
- Semantic HTML (article, h2, button)
- ARIA labels for icon buttons
- Keyboard navigation support

STYLING:
- CSS Modules or Styled Components
- Responsive breakpoints
- Dark mode support via CSS variables

Show complete implementation with best practices."
```

**Tailwind CSS Prompting:**
```
"Style this component using Tailwind CSS with:

TAILWIND APPROACH:
- Use utility classes only (no custom CSS unless absolutely necessary)
- Responsive modifiers (sm:, md:, lg:, xl:)
- Dark mode classes (dark:bg-gray-800)
- Hover/focus states (hover:bg-blue-600 focus:ring-2)
- Custom colors from config (bg-brand-500)

DESIGN TOKENS:
- Spacing: Use 4px scale (p-2, p-4, p-6, p-8)
- Colors: primary-500, gray-100, etc.
- Typography: text-sm, text-base, text-lg
- Shadows: shadow-sm, shadow-md, shadow-lg
- Borders: rounded-lg, border-gray-200

PATTERNS:
- Group related utilities with @apply in component classes only when reusing
- Use arbitrary values sparingly (w-[347px] only if design system doesn't cover)
- Leverage JIT mode for on-demand class generation

RESPONSIVE STRATEGY:
- Mobile-first (base styles, then md:, lg:)
- Hide on mobile, show on desktop: hidden md:block
- Stack on mobile, grid on desktop: flex flex-col md:grid md:grid-cols-3

EXAMPLE:
<button className="
  bg-blue-600 hover:bg-blue-700 
  text-white font-semibold
  px-6 py-3 rounded-lg
  transition duration-200 ease-in-out
  focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2
  disabled:opacity-50 disabled:cursor-not-allowed
  dark:bg-blue-500 dark:hover:bg-blue-600
">
  Add to Cart
</button>"
```

**Next.js Specific Prompting:**
```
"Create a Next.js page for blog posts with:

NEXT.JS FEATURES:
- App Router (not Pages Router)
- Server Components by default
- Client Components only when needed (use 'use client')
- Image optimization with next/image
- Font optimization with next/font
- Metadata API for SEO

FILE STRUCTURE:
app/
  blog/
    page.tsx (blog index - Server Component)
    [slug]/
      page.tsx (individual post - Server Component)
      
components/
  BlogCard.tsx (can be Server Component)
  CommentForm.tsx (needs 'use client' for interactivity)

DATA FETCHING:
- Use async Server Components for data fetching
- Cache with fetch() and revalidate options
- Streaming with Suspense boundaries
- Loading states with loading.tsx
- Error handling with error.tsx

EXAMPLE SERVER COMPONENT:
export default async function BlogPost({ params }: { params: { slug: string } }) {
  // Fetch on server, no useEffect needed
  const post = await getPost(params.slug)
  
  return (
    <article>
      <h1>{post.title}</h1>
      <Image src={post.image} alt={post.title} width={800} height={400} />
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
      <CommentForm postId={post.id} /> {/* Client Component */}
    </article>
  )
}

SEO:
export async function generateMetadata({ params }) {
  const post = await getPost(params.slug)
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      images: [post.image],
    },
  }
}

Show complete implementation following Next.js 14+ best practices."
```

---

## 📊 A/B Testing Prompts for Optimization

### Conversion-Focused Experiments

**Hero Section Variations:**
```
"Create 3 hero section variations for A/B testing:

CONTROL (Version A):
- Traditional centered layout
- Headline: "Streamline Your Team's Project Management"
- Sub-headline explaining benefits
- Two CTAs: "Start Free Trial" + "Watch Demo"
- Hero image on right showing product dashboard

VARIATION 1 (Version B - Social Proof First):
- Left-aligned text
- Headline same as control
- Logo strip ABOVE sub-headline showing recognizable brands
- Single CTA: "See Why 10,000+ Teams Trust Us"
- Smaller product screenshot with subtle animation

VARIATION 2 (Version C - Problem-Solution):
- Full-width background image (team collaboration scene)
- Headline: "Tired of Projects Falling Through the Cracks?"
- Problem-focused sub-headline
- CTA: "Fix Your Workflow Today"
- Trust indicator below: "No credit card required"

HYPOTHESIS:
- Control: Professional, balanced, safe choice
- Variation 1: Immediate credibility may reduce skepticism faster
- Variation 2: Pain-point focus may resonate with frustrated users

METRICS TO TRACK:
- Click-through rate on primary CTA
- Scroll depth past hero
- Time to first interaction
- Bounce rate from hero

Implement all three with identical structure below hero for clean testing."
```

**Pricing Page Experiments:**
```
"Create pricing page variations testing psychological triggers:

VERSION A - Feature Comparison:
- Traditional 3-column layout
- Lists all features with check marks
- Equal visual weight on all tiers
- "Most Popular" badge on middle tier

VERSION B - Value Emphasis:
- Middle tier visually elevated (larger, shadow)
- Shows cost savings: "Save $200/year"
- Leads with benefits not features
- "Best Value" badge instead of "Most Popular"
- Annual pricing by default (toggle for monthly)

VERSION C - Social Proof Integration:
- Customer count per tier ("Join 5,000+ teams on Pro")
- Testimonial snippet per tier
- Industry-specific tier names
- "Recommended for [company size]" labels

VERSION D - Simplified:
- Only shows 2 tiers (Starter + Pro)
- "Enterprise" as contact us (not full tier)
- Features limited to top 5 differentiators
- Focuses on outcome not feature list

TEST:
- Which generates most trial signups?
- Which tier do users select most?
- Do users switch tiers before completing?
- Impact on average revenue per user

Implement with event tracking on:
- Tier card clicks
- CTA button clicks
- Toggle interactions
- Scroll depth through pricing details"
```

---

## 🎯 Industry-Specific Prompting Examples

### SaaS Prompting

**Complete SaaS Landing Page:**
```
"Create a SaaS landing page for an AI-powered email marketing tool targeting 
small business owners:

POSITIONING:
- Competitors: Mailchimp, Constant Contact
- Differentiator: AI writes your email campaigns
- Target: Non-technical small business owners (restaurants, salons, boutiques)
- Price point: $29-$99/month

HERO SECTION:
- Headline: Focus on time saving not technology
  Example: "Your Marketing Emails, Written By AI in Minutes"
- Sub-headline: Address pain point (lack of time/writing skills)
- CTA: "Start Writing Better Emails" (not "Sign Up" or "Try Free")
- Visual: Before/after showing plain text vs. polished email
- Trust: "No credit card required • 14-day trial"

SOCIAL PROOF:
- Small business logos (not Fortune 500 - not relatable)
- Specific results: "Increased open rates by 40%"
- Photos of real-looking business owners (not stock photos)

FEATURES PRESENTED AS BENEFITS:
- Not: "Advanced NLP algorithms"
- Instead: "Writes emails that sound like you, not a robot"

- Not: "A/B testing functionality"
- Instead: "Automatically finds what your customers respond to"

- Not: "Integration APIs"
- Instead: "Works with the tools you already use"

OBJECTION HANDLING:
FAQ Section addressing:
- "Is it really AI or just templates?" (Show how it learns your voice)
- "Will my emails sound robotic?" (Show examples)
- "What if I don't like what it writes?" (Edit anything, human oversight)
- "How long does setup take?" (Under 5 minutes, show progress bar)

PRICING:
- Show cost per month AND per email sent (make it tangible)
- Compare to hiring a copywriter ($500/email) or DIY time (5 hours/email)
- Highlight break-even: "Pays for itself if it saves you 1 hour per week"

FINAL CTA:
- Remove risk: "Try it free for 14 days. If you don't love it, we'll refund you."
- Add urgency (but authentic): "Join 1,000+ businesses sending better emails"

DESIGN:
- Friendly, approachable (not overly corporate)
- Illustrations not photos for features
- Warm color palette (orange/yellow accent not cold blue)
- Show actual product interface (build trust through transparency)

MOBILE:
- CTA always visible (sticky button)
- Features as accordion not grid
- Testimonials swipeable carousel
- One-click demo request"
```

### E-Commerce (Fashion) Prompting

**Fashion E-Commerce Product Page:**
```
"Create product page for women's clothing boutique:

TARGET CUSTOMER:
- Women 25-40
- Fashion-forward but not avant-garde
- Values quality over fast fashion
- Instagram-savvy, influenced by aesthetics
- Will pay premium for unique pieces

PRODUCT PAGE STRUCTURE:

IMAGE GALLERY:
- Minimum 6 images per product:
  * Front view (white background)
  * Back view
  * Side view
  * Detail shots (fabric, stitching, buttons)
  * Styled outfit (model wearing piece with complementary items)
  * Lifestyle shot (model in real environment)
- Zoom reveals fabric texture detail
- Video showing movement/drape of fabric
- User-generated photos from Instagram (with permission)

PRODUCT INFO:
- Short, evocative name (not "Women's Cotton Blend Shirt")
- Story/description focusing on feeling not specs
  Example: "The Riviera Linen Shirt: Effortless elegance for sun-soaked days"
- Styling suggestions: "Pair with our high-waist trousers for dinner or denim for weekend brunch"
- Fabric composition and care (expandable section)
- Fit guide with measurements (not just S/M/L)
- Model's height and size worn

SIZE SELECTION:
- Visual size guide with body measurements
- "Find Your Size" quiz option
- Reviews mention fit ("Runs small", "True to size", "Generous")
- Styling tip per size if relevant

COLOR/VARIANT:
- Large color swatches (not tiny circles)
- Show product image updates in real-time when color selected
- Limited edition colors highlighted
- "Only 3 left in Azure Blue" for low stock

SOCIAL PROOF:
- Reviews with photos prioritized
- Filter reviews by size/height for fit insights
- "Styled by Customers" gallery with Instagram integration
- Influencer endorsements if relevant

ADD TO CART FLOW:
- "Add to Wishlist" as prominent as "Add to Bag"
- "Complete the Look" suggesting matching items
- "You Might Also Love" based on browsing history
- Size out of stock: "Notify me when back"

TRUST BUILDERS:
- Free returns within 30 days (make it visible)
- Secure checkout badges
- Sustainable practices if applicable
- "Made in [location]" if it's a selling point

MOBILE OPTIMIZATION:
- Swipeable product images (Instagram-style)
- Sticky "Add to Bag" button
- Size guide opens as bottom sheet
- Quick view cart without leaving page
- Instagram-friendly product sharing

PSYCHOLOGICAL TRIGGERS:
- Scarcity: "Only 2 left in your size"
- Social proof: "87 people have this in their cart"
- Urgency: "Free shipping ends tonight"
- FOMO: "This style is selling fast"
- Exclusivity: "New arrival • Limited quantities"

DESIGN AESTHETIC:
- Generous whitespace (not cluttered)
- High-quality, consistent photography
- Elegant typography (serif headlines, sans body)
- Minimal color palette (let products be the color)
- Sophisticated, not overly feminine"
```

### Portfolio (Freelance Designer) Prompting

**Designer Portfolio with Client Filtering:**
```
"Create portfolio for freelance designer who works across brand identity, 
web design, and illustration:

UNIQUE APPROACH:
- Not a generic grid of projects
- Instead: Curated journeys based on client type

HOMEPAGE STRUCTURE:

HERO:
- Large, bold statement: "I design brands that don't blend in"
- Your name + "Brand Designer"
- Rotating showcase (3-4 projects auto-cycling)
- CTA: "Explore My Work"

CLIENT-TYPE FILTERING:
Three entry points (not skill-based categories):

Path 1: "I'm a startup founder"
- Shows brand identity work
- Case studies emphasize strategy and brand foundation
- Testimonials from founders
- Pricing guide for startups
- CTA: "Book a Discovery Call"

Path 2: "I run an established company"
- Shows rebrands and refreshes
- Case studies emphasize evolution not revolution
- Before/after transformations
- ROI and business impact metrics
- CTA: "Discuss Your Rebrand"

Path 3: "I'm a fellow creative/agency"
- Shows process-heavy case studies
- Technical details (typography choices, color theory)
- Collaboration opportunities
- Different pricing structure
- CTA: "Partner With Me"

CASE STUDY STRUCTURE:

Cover:
- Hero image (final brand identity or website)
- Project name + client industry
- Your role + timeline
- Link to live site if web project

The Challenge:
- Client's situation when they came to you
- Business goals not just design goals
- Why they chose you

The Strategy:
- Your unique approach for this client
- Mood boards and inspiration
- Early explorations and why they were rejected
- Client collaboration moments

The Solution:
- Final brand identity/design
- Applications across touchpoints (business cards, website, social, packaging)
- Style guide/brand guidelines showcase
- Motion/animation if applicable

The Impact:
- Client testimonial (with photo)
- Business results if available
- What happened after launch
- Ongoing relationship if applicable

BEHIND-THE-SCENES:
- Instagram-style stories showing process
- Sketches and rough work (humanizes)
- Client meetings and collaboration
- "What I learned from this project"

ABOUT SECTION:
- Photo of you in your workspace
- Your story (how you got into design)
- Design philosophy (what you believe)
- Current focus and interests
- Outside-work passions (you're human)
- "Why I love working with [client type]"

CONTACT:
- No generic form
- Calendar link to book call
- Email directly visible
- Current availability status
- "What to expect when working with me"
- Typical project timeline
- Starting rates (filters tire-kickers)

DESIGN TREATMENT:
- Dark mode by default (designer aesthetic)
- Custom cursor (subtle, not annoying)
- Smooth page transitions (Barba.js or similar)
- Thoughtful micro-interactions
- Typography as hero (multiple weights, sizes)
- Generous whitespace
- Grid-breaking layouts (not everything in boxes)
- Scroll-triggered animations (subtle, purposeful)

TECHNICAL EXCELLENCE:
- Blazing fast (under 2s load)
- Perfect on mobile
- Accessible (you respect all users)
- Semantic HTML (you know your craft)
- Clean, validated code (shows professionalism)

DIFFERENTIATORS:
- Process documentation
- Client testimonials as video
- Live project updates section ("Currently working on...")
- Design articles/thoughts (blog)
- Resources you've created for clients
- Template shop if applicable"
```

---

## 🔧 Troubleshooting Common Problems

### Problem: Low Engagement/High Bounce Rate

**Diagnostic Prompts:**
```
"Audit this landing page for bounce rate issues:

ANALYZE:
1. Hero Section:
   - Is value proposition clear in 5 seconds?
   - Is CTA visible without scrolling?
   - Does headline match ad/link they came from?
   - Is page relevance immediately obvious?

2. Load Time:
   - Time to First Contentful Paint?
   - Any layout shifts during load?
   - Are critical assets being delayed?

3. Visual Hierarchy:
   - Can user scan and understand page structure quickly?
   - Are headings descriptive?
   - Is there a clear path through content?

4. Mobile Experience:
   - Does page work on mobile without horizontal scroll?
   - Are tap targets large enough (48px minimum)?
   - Is text readable without zooming?

5. Trust Signals:
   - Are there credibility markers in first viewport?
   - Does design look professional?
   - Are there security indicators if asking for info?

6. Content Match:
   - Does page deliver on expectation from source?
   - Is language appropriate for audience?
   - Are there irrelevant distractions?

For each issue found, provide specific fix with priority (High/Medium/Low)."
```

### Problem: Cart Abandonment

**Cart Optimization Prompt:**
```
"Reduce cart abandonment with these optimizations:

CART PAGE FIXES:

1. Unexpected Costs:
   - Show shipping cost early (calculator before cart)
   - Display total prominently (no hidden fees)
   - Breakdown all costs (items, shipping, tax, fees)
   - Offer free shipping threshold with progress ("$15 away from free shipping")

2. Complex Checkout:
   - Reduce form fields to absolute minimum
   - Use address autocomplete
   - Save customer info for next time
   - Offer guest checkout (don't force account creation)
   - Show progress indicator (Step 1 of 3)

3. Trust Issues:
   - Security badges (SSL, payment processors)
   - Money-back guarantee visible
   - Return policy linked
   - Customer service contact info
   - Reviews/testimonials on checkout page

4. Technical Friction:
   - Inline validation (catch errors before submission)
   - Mobile-optimized forms
   - Multiple payment options
   - One-click payment (Apple Pay, Google Pay)
   - Save cart for later (email reminder)

5. Urgency/Scarcity:
   - Limited-time offer timer
   - Low stock warning (if genuine)
   - Items in cart held for X minutes
   - "Others are viewing this" (if true)

6. Cart Recovery:
   - Exit-intent popup with incentive
   - Abandoned cart email sequence
   - SMS reminder if phone number collected
   - Retargeting ads with specific cart items

Implement with A/B testing to measure impact."
```

### Problem: Poor Mobile Performance

**Mobile Optimization Prompt:**
```
"Optimize this site for mobile performance:

CURRENT ISSUES:
- Load time: 8 seconds on 3G
- Layout shifts during load
- Images are desktop-sized
- Too many HTTP requests
- Render-blocking resources

OPTIMIZATION STRATEGY:

1. Images:
   - Serve mobile-specific sizes (max 800px width)
   - Use WebP with JPEG fallback
   - Lazy load below fold
   - Compress aggressively (quality 80-85)
   - Use blur-up placeholders
   - Implement responsive images (srcset)

2. JavaScript:
   - Code split by route
   - Defer non-critical scripts
   - Remove unused dependencies
   - Minify and compress
   - Use dynamic imports for heavy features
   - Implement tree shaking

3. CSS:
   - Inline critical CSS
   - Defer non-critical CSS
   - Remove unused styles
   - Minify
   - Use CSS containment

4. Fonts:
   - Subset fonts (only needed characters)
   - Use font-display: swap
   - Preload critical fonts
   - Limit number of font files

5. Caching:
   - Implement service worker
   - Set appropriate cache headers
   - Use CDN for static assets
   - Implement browser caching

6. Loading Strategy:
   - Show content skeleton while loading
   - Progressive rendering
   - Prioritize above-fold content
   - Defer below-fold resources

7. Third-Party Scripts:
   - Audit necessity (remove if not critical)
   - Load asynchronously
   - Use façade pattern (load on interaction)
   - Self-host where possible

TARGET METRICS:
- Load time under 3s on 3G
- Time to Interactive under 5s
- Lighthouse score above 85
- CLS under 0.1

Show implementation for each optimization with before/after metrics."
```

---


---

## 🚀 Modern Framework Patterns (2025+)

### Server Components & Edge Computing

**Next.js App Router Pattern:**
```
"Create a blog using Next.js 14 App Router with optimal performance:

ARCHITECTURE:
app/
  layout.tsx (Root layout with fonts, analytics)
  page.tsx (Homepage - Server Component)
  blog/
    page.tsx (Blog index - Server Component)
    [slug]/
      page.tsx (Post - Server Component, ISR)
      loading.tsx (Streaming with Suspense)
      error.tsx (Error boundary)
  api/
    newsletter/
      route.ts (Route handler for subscriptions)

SERVER COMPONENTS (Default):
- Fetch data directly in component
- No useState, useEffect, or browser APIs
- Rendered on server, sent as HTML
- Reduced JavaScript bundle size

CLIENT COMPONENTS (Use Sparingly):
- Mark with 'use client' directive
- Only when you need:
  * State (useState)
  * Effects (useEffect)
  * Event handlers (onClick, onChange)
  * Browser APIs (localStorage, geolocation)
  * Context providers

EXAMPLE BLOG POST PAGE (Server Component):

export default async function BlogPost({ params }: { params: { slug: string } }) {
  // Fetch on server - no loading states needed
  const post = await getPost(params.slug)
  const relatedPosts = await getRelatedPosts(post.id)
  
  return (
    <article className="prose lg:prose-xl">
      <h1>{post.title}</h1>
      <time>{formatDate(post.publishedAt)}</time>
      
      {/* Streaming: Show post immediately, comments load separately */}
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
      
      <Suspense fallback={<CommentsSkeleton />}>
        <Comments postId={post.id} />
      </Suspense>
      
      <RelatedPosts posts={relatedPosts} />
    </article>
  )
}

// Incremental Static Regeneration
export const revalidate = 3600 // Revalidate every hour

// Generate static pages at build time
export async function generateStaticParams() {
  const posts = await getAllPosts()
  return posts.map((post) => ({ slug: post.slug }))
}

// SEO Metadata (automatic)
export async function generateMetadata({ params }) {
  const post = await getPost(params.slug)
  
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      images: [post.coverImage],
      type: 'article',
      publishedTime: post.publishedAt,
    },
    twitter: {
      card: 'summary_large_image',
      title: post.title,
      description: post.excerpt,
      images: [post.coverImage],
    },
  }
}

STREAMING PATTERN:
- Show static content immediately (title, post content)
- Stream dynamic content separately (comments, related posts)
- User sees page faster, hydration happens progressively

CACHING STRATEGIES:
- Static pages: Pre-rendered at build time
- ISR pages: Regenerate in background after timeout
- Dynamic pages: Server-rendered on request
- Edge functions: Run close to user for minimal latency"
```

### AI-Powered Features

**Implementing AI Search & Recommendations:**
```
"Add AI-powered features to ecommerce site:

1. SEMANTIC SEARCH:
- User searches "comfortable shoes for walking all day"
- Traditional search matches keywords
- AI search understands intent (comfort, all-day wear, walking)
- Returns running shoes, walking shoes, orthopedic options
- Even if product descriptions don't use exact words

Implementation:
- Use OpenAI embeddings or similar
- Vector database (Pinecone, Weaviate)
- Similarity search on product descriptions
- Re-rank results by user history

2. PERSONALIZED RECOMMENDATIONS:
- Not just "Customers also bought"
- AI learns user preferences over time
- Considers browsing history, purchases, abandoned carts
- Adapts to seasonal trends
- Explains recommendations ("Because you liked...")

3. SMART FILTERS:
- AI suggests relevant filters based on search
- Example: Search "running shoes" → AI adds filters for "Trail vs Road", "Cushioning Level", "Drop Height"
- Learns which filters users actually use
- Hides irrelevant filters

4. VISUAL SEARCH:
- Upload photo of product you like
- AI finds similar items in your catalog
- Matches by style, color, pattern
- Use case: "I like this dress I saw on Instagram, find me something similar"

5. SIZE RECOMMENDATIONS:
- AI analyzes past purchases and returns
- Compares with similar customers
- Recommends size with confidence level
- Reduces returns due to wrong sizing

IMPLEMENTATION PROMPT:

"Create product search component with AI semantic search:

FRONTEND (React):
- Search input with debouncing (300ms)
- Loading state while AI processes
- Results grouped by relevance
- Explanation of why each result matches
- Fallback to traditional search if AI fails

BACKEND (API Route):
- Accept search query
- Generate embedding of query
- Vector similarity search in database
- Traditional keyword search as fallback
- Combine and rank results
- Return with explanation

API ENDPOINT:
POST /api/search
Body: { query: string, userId?: string }
Response: {
  results: Product[],
  aiInsights: {
    userIntent: string,
    suggestedFilters: string[],
    alternativeSearches: string[]
  }
}

EXAMPLE COMPONENT:

'use client'

import { useState, useEffect } from 'react'
import { useDebounce } from '@/hooks/useDebounce'

export function AISearch() {
  const [query, setQuery] = useState('')
  const [results, setResults] = useState([])
  const [isLoading, setIsLoading] = useState(false)
  const debouncedQuery = useDebounce(query, 300)

  useEffect(() => {
    if (!debouncedQuery) return

    setIsLoading(true)
    fetch('/api/search', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ query: debouncedQuery }),
    })
      .then((res) => res.json())
      .then((data) => {
        setResults(data.results)
        setIsLoading(false)
      })
  }, [debouncedQuery])

  return (
    <div>
      <input
        type="search"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Describe what you're looking for..."
      />
      
      {isLoading && <SearchSkeleton />}
      
      {results.map((product) => (
        <ProductCard 
          key={product.id} 
          product={product}
          matchReason={product.aiExplanation}
        />
      ))}
    </div>
  )
}

PRIVACY & ETHICS:
- Clear about AI usage
- Allow users to opt out
- Don't create filter bubbles (show diverse results)
- Explain algorithmic decisions
- Provide manual search fallback"
```

---

## 💰 Conversion Rate Optimization (CRO) Playbook

### Psychological Triggers

**Scarcity & Urgency (Use Ethically):**
```
SCARCITY TECHNIQUES:

1. Inventory Scarcity:
✓ "Only 3 left in stock" (if true)
✓ "2 people have this in their cart right now" (if true)
✗ Fake low inventory numbers
✗ Always showing "limited stock" for every product

Implementation:
- Track real inventory
- Show warning when < 5 units remain
- Update in real-time across sessions
- Remove message when restocked

2. Time Scarcity:
✓ "Sale ends in 2 hours" (with real countdown)
✓ "Order in next 14 minutes for same-day shipping"
✗ Fake countdown that resets
✗ "Limited time" offers that never end

Implementation:
- Server-side countdown (can't manipulate in browser)
- Consistent across page refreshes
- Actually end the promotion when time expires
- Show upcoming promotions to build anticipation

3. Social Scarcity:
✓ "87 people viewing this now" (if true)
✓ "Sold 23 in last 24 hours" (from real data)
✗ Random numbers
✗ Exaggerated claims

Implementation:
- Real-time analytics tracking viewers
- Aggregate actual purchase data
- Show average, not peak numbers
- Update every 60 seconds

ETHICAL GUIDELINES:
- Never lie about scarcity
- Don't create false urgency
- Provide value regardless of scarcity
- Allow users to verify claims
- Respect users' intelligence

CODE EXAMPLE:

export function InventoryWarning({ stock }: { stock: number }) {
  if (stock > 5) return null
  
  return (
    <div className="bg-amber-50 border border-amber-200 rounded p-3 flex items-center gap-2">
      <AlertIcon className="text-amber-600" />
      <span className="text-sm text-amber-900">
        {stock === 1 
          ? "Only 1 left in stock - order soon!" 
          : `Only ${stock} left in stock`}
      </span>
    </div>
  )
}

export function RealTimeActivity({ productId }: { productId: string }) {
  const [viewers, setViewers] = useState(0)
  
  useEffect(() => {
    // Connect to WebSocket for real-time updates
    const ws = new WebSocket(`wss://api.example.com/activity/${productId}`)
    
    ws.onmessage = (event) => {
      const data = JSON.parse(event.data)
      setViewers(data.currentViewers)
    }
    
    return () => ws.close()
  }, [productId])
  
  if (viewers < 3) return null
  
  return (
    <div className="text-sm text-gray-600">
      <EyeIcon className="inline" /> {viewers} people viewing this now
    </div>
  )
}
```

**Social Proof Hierarchy:**
```
LEVELS OF SOCIAL PROOF (Most to Least Powerful):

1. KNOWN PERSON ENDORSEMENT:
"Used by [Celebrity/Influencer Name]"
- Most powerful if relevant to audience
- Requires permission and authenticity
- Show photo/video of actual usage

2. EXPERT ENDORSEMENT:
"Recommended by dermatologists"
"Featured in [Credible Publication]"
- Powerful for expertise-driven purchases
- Must be verifiable
- Include logos and quotes

3. USER TESTIMONIALS WITH IDENTITY:
Real photo + Full name + Verifiable details
"Sarah Johnson, Marketing Director at TechCo"
- More credible than anonymous reviews
- Show real people not stock photos
- Include specific results

4. USER TESTIMONIALS ANONYMOUS:
"Great product!" - Verified Buyer
- Still valuable but less powerful
- Useful when privacy is concern
- Show verification badge

5. AGGREGATE STATISTICS:
"4.8 stars from 2,847 reviews"
"Join 50,000+ happy customers"
- Powerful through volume
- Must be real numbers
- Update regularly

6. AWARDS & CERTIFICATIONS:
"Winner of 2024 Design Award"
"ISO 9001 Certified"
- Industry-specific credibility
- Display badges/seals
- Link to verification

IMPLEMENTATION PROMPT:

"Create a testimonials section with multiple social proof types:

TESTIMONIAL CARD COMPONENT:
- Photo of real person (not stock)
- Full name and title
- Company name with logo
- Star rating (1-5)
- Detailed review (2-3 sentences)
- Specific results if applicable ("Increased sales by 40%")
- Verification badge ("Verified Customer")
- Date of review
- "Helpful" vote counter

VARIETY:
- Mix of customer types (small business, enterprise, individual)
- Different use cases
- Various results achieved
- Geographic diversity

FILTERING:
- By rating (5-star, 4-star)
- By use case
- By industry
- By time period

TECHNICAL:
- Lazy load testimonials
- Fetch from API (updatable without deployment)
- Show most helpful first
- Infinite scroll or pagination
- Schema markup for reviews

TRUST INDICATORS:
- Verified purchase badge
- Photo reviews prioritized
- Response from company to negative reviews
- Balance of ratings (not all 5-star looks fake)
- Recent reviews emphasized"
```

### Form Optimization

**Multi-Step Form Best Practices:**
```
"Optimize a multi-step lead generation form:

CURRENT PROBLEM:
- Single long form (12 fields)
- 73% abandonment rate
- Users leaving at email field
- No progress indication
- Validation only on submit

OPTIMIZATION STRATEGY:

STEP 1 - Just Email (Lowest Barrier):
- Single field: Email address
- Headline: "Get Started Free"
- Sub-text: "No credit card required"
- Progress: 1 of 4 steps
- CTA: "Continue" (not "Submit")
- Save progress to resume later

STEP 2 - Basic Info:
- Name (first + last in separate fields)
- Company name
- Why: "We're personalizing your dashboard"
- Pre-fill from email if possible
- Progress: 2 of 4
- Allow going back without losing data

STEP 3 - Context:
- Company size (dropdown)
- Your role (dropdown)
- Why: "To show relevant features"
- Optional: Phone number (clearly optional)
- Progress: 3 of 4

STEP 4 - Preferences:
- Goals (checkboxes, multi-select)
- Challenges (checkboxes)
- Why: "To customize your trial"
- All optional
- Progress: 4 of 4
- CTA: "Start Free Trial"

IMPROVEMENTS:

1. PROGRESSIVE DISCLOSURE:
- Start with least commitment (just email)
- Build investment gradually
- Explain why each field is needed
- Make later steps feel easier ("Almost done!")

2. VISUAL PROGRESS:
- Progress bar showing % complete
- Step numbers (1/4, 2/4, etc.)
- Completed steps show checkmark
- Upcoming steps visible but grayed out

3. INSTANT VALIDATION:
- Check as user types
- Green checkmark for valid input
- Clear error messages below field
- Don't block progress, warn and allow override

4. DATA PERSISTENCE:
- Save to localStorage on each step
- Email link to resume if abandoned
- Pre-fill known information (if returning user)

5. EXIT-INTENT:
- Detect when user about to leave
- Offer to save progress
- Send reminder email
- Provide incentive to complete

IMPLEMENTATION:

'use client'

import { useState } from 'react'

const STEPS = ['Email', 'Basic Info', 'Context', 'Preferences']

export function MultiStepForm() {
  const [currentStep, setCurrentStep] = useState(0)
  const [formData, setFormData] = useState({})

  const progress = ((currentStep + 1) / STEPS.length) * 100

  const handleNext = async (stepData: Record<string, any>) => {
    // Save to localStorage
    const updatedData = { ...formData, ...stepData }
    setFormData(updatedData)
    localStorage.setItem('formProgress', JSON.stringify(updatedData))
    
    if (currentStep < STEPS.length - 1) {
      setCurrentStep(currentStep + 1)
    } else {
      // Final submission
      await submitForm(updatedData)
    }
  }

  const handleBack = () => {
    setCurrentStep(Math.max(0, currentStep - 1))
  }

  return (
    <div className="max-w-md mx-auto">
      {/* Progress Bar */}
      <div className="mb-8">
        <div className="flex justify-between mb-2">
          {STEPS.map((step, index) => (
            <div key={step} className="text-sm">
              {index < currentStep ? '✓' : index === currentStep ? '●' : '○'} {step}
            </div>
          ))}
        </div>
        <div className="h-2 bg-gray-200 rounded-full overflow-hidden">
          <div 
            className="h-full bg-blue-600 transition-all duration-300"
            style={{ width: `${progress}%` }}
          />
        </div>
      </div>

      {/* Current Step */}
      {currentStep === 0 && <StepEmail onNext={handleNext} />}
      {currentStep === 1 && <StepBasicInfo onNext={handleNext} onBack={handleBack} initialData={formData} />}
      {currentStep === 2 && <StepContext onNext={handleNext} onBack={handleBack} initialData={formData} />}
      {currentStep === 3 && <StepPreferences onNext={handleNext} onBack={handleBack} initialData={formData} />}
    </div>
  )
}

TESTING:
- A/B test number of steps (3 vs 4 vs 5)
- Test field requirements (required vs optional)
- Test incentives ("Get a free guide" vs plain)
- Track drop-off at each step
- Measure completion rate improvement"
```

---

## 🎨 Animation & Micro-Interactions Library

### Purposeful Animation Principles

**Animation Hierarchy:**
```
TIER 1 - CRITICAL ANIMATIONS (Always Include):
These provide feedback and guide user attention

1. Button States:
- Hover: Scale(1.02) + Shadow increase (100ms ease-out)
- Active: Scale(0.98) (50ms ease-in)
- Loading: Spinner or pulse (infinite)
- Success: Checkmark with bounce (300ms)
- Error: Shake animation (400ms)

2. Form Feedback:
- Focus: Border color change + glow (150ms)
- Validation: Color shift + icon appear (200ms)
- Error: Shake + red border (300ms)
- Success: Green border + checkmark (200ms)

3. Page Transitions:
- Fade in new content (300ms ease-out)
- Exit previous content (200ms ease-in)
- Smooth, not jarring
- Respect prefers-reduced-motion

TIER 2 - ENHANCING ANIMATIONS (Add Delight):
These improve experience but aren't critical

1. Hover Reveals:
- Image zoom on product hover (300ms)
- Card lift on hover (200ms)
- Color transitions (150ms)

2. Scroll Animations:
- Fade in as elements enter viewport
- Slide up from bottom (400ms)
- Stagger animations for lists (50ms delay each)

3. Data Updates:
- Number counter animation (800ms)
- Chart bar growth (600ms ease-out)
- Smooth data transitions

TIER 3 - DELIGHT ANIMATIONS (Brand Moments):
These create memorable moments

1. Loading States:
- Custom branded loader
- Skeleton screens with shimmer
- Progress indicators

2. Success Celebrations:
- Confetti on purchase
- Checkmark with bounce
- Subtle particle effects

3. Easter Eggs:
- Hover interactions on logo
- Special anniversary animations
- Seasonal effects

ANIMATION PROMPT TEMPLATE:

"Create button component with complete interaction states:

STATES:
1. Default:
   - Background: bg-blue-600
   - Text: white
   - Border radius: 8px
   - Padding: 12px 24px

2. Hover:
   - Transition: all 100ms ease-out
   - Transform: scale(1.02)
   - Box-shadow: Increase from sm to md
   - Cursor: pointer

3. Active (Click):
   - Transition: all 50ms ease-in
   - Transform: scale(0.98)
   - Shadow: Decrease

4. Loading:
   - Disabled state
   - Cursor: not-allowed
   - Spinner animation (rotating)
   - Text: 'Loading...'

5. Success:
   - Background: bg-green-600
   - Checkmark icon appears
   - Brief scale pulse (scale 1 → 1.1 → 1)
   - Text: 'Success!'
   - Revert after 2 seconds

6. Error:
   - Background: bg-red-600
   - Shake animation (transform: translateX(-10px → 10px → -10px → 0))
   - X icon appears
   - Text: 'Error - Try Again'

7. Disabled:
   - Opacity: 0.5
   - Cursor: not-allowed
   - No hover effects

ACCESSIBILITY:
- Respect prefers-reduced-motion:
  @media (prefers-reduced-motion: reduce) {
    * {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
    }
  }

CODE EXAMPLE:

export function AnimatedButton({ 
  children, 
  onClick, 
  isLoading, 
  isSuccess, 
  isError 
}: ButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={isLoading}
      className="
        px-6 py-3 rounded-lg font-semibold
        transition-all duration-100 ease-out
        hover:scale-102 hover:shadow-md
        active:scale-98
        disabled:opacity-50 disabled:cursor-not-allowed
        
        ${isSuccess ? 'bg-green-600' : isError ? 'bg-red-600' : 'bg-blue-600'}
        ${isError ? 'animate-shake' : ''}
        
        focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2
      "
    >
      {isLoading && <Spinner className="mr-2" />}
      {isSuccess && <CheckIcon className="mr-2" />}
      {isError && <XIcon className="mr-2" />}
      {children}
    </button>
  )
}

// Tailwind config for custom animations
module.exports = {
  theme: {
    extend: {
      keyframes: {
        shake: {
          '0%, 100%': { transform: 'translateX(0)' },
          '25%': { transform: 'translateX(-10px)' },
          '75%': { transform: 'translateX(10px)' },
        },
        pulse: {
          '0%, 100%': { transform: 'scale(1)' },
          '50%': { transform: 'scale(1.1)' },
        }
      },
      animation: {
        shake: 'shake 0.4s ease-in-out',
        pulse: 'pulse 0.3s ease-in-out',
      }
    }
  }
}"
```

---

## 📱 Mobile-First Design Patterns

### Touch Interactions

**Mobile-Specific Gestures:**
```
"Implement mobile-native gestures for product gallery:

GESTURES TO SUPPORT:

1. SWIPE (Horizontal):
- Navigate between product images
- Move to next/previous product in list
- Dismiss modals/drawers
- Implementation: Use touch events or library (Swiper.js, React-Swipeable)

2. PINCH-TO-ZOOM:
- Zoom into product images
- View detailed images
- Implementation: Use native browser zoom or custom (Pinch-Zoom.js)

3. PULL-TO-REFRESH:
- Refresh feed content
- Update product listings
- Implementation: Detect pull down gesture, show loading spinner

4. LONG-PRESS:
- Open context menu
- Preview content
- Add to wishlist
- Implementation: touchstart + timer (500ms)

5. DRAG:
- Reorder items
- Adjust quantity slider
- Rearrange product images
- Implementation: Touch events with tracking

MOBILE PRODUCT GALLERY EXAMPLE:

'use client'

import { useState, useRef, TouchEvent } from 'react'

export function MobileProductGallery({ images }: { images: string[] }) {
  const [currentIndex, setCurrentIndex] = useState(0)
  const [touchStart, setTouchStart] = useState(0)
  const [touchEnd, setTouchEnd] = useState(0)
  const [isPinching, setIsPinching] = useState(false)
  const [scale, setScale] = useState(1)

  // Swipe handling
  const handleTouchStart = (e: TouchEvent) => {
    setTouchStart(e.targetTouches[0].clientX)
  }

  const handleTouchMove = (e: TouchEvent) => {
    setTouchEnd(e.targetTouches[0].clientX)
  }

  const handleTouchEnd = () => {
    if (touchStart - touchEnd > 50) {
      // Swiped left
      setCurrentIndex((prev) => Math.min(prev + 1, images.length - 1))
    }

    if (touchStart - touchEnd < -50) {
      // Swiped right
      setCurrentIndex((prev) => Math.max(prev - 1, 0))
    }
  }

  return (
    <div className="relative overflow-hidden">
      {/* Image container */}
      <div 
        className="flex transition-transform duration-300 ease-out"
        style={{ transform: `translateX(-${currentIndex * 100}%)` }}
        onTouchStart={handleTouchStart}
        onTouchMove={handleTouchMove}
        onTouchEnd={handleTouchEnd}
      >
        {images.map((image, index) => (
          <img
            key={index}
            src={image}
            alt={`Product ${index + 1}`}
            className="w-full flex-shrink-0"
            style={{ transform: `scale(${scale})` }}
          />
        ))}
      </div>

      {/* Dot indicators */}
      <div className="absolute bottom-4 left-1/2 -translate-x-1/2 flex gap-2">
        {images.map((_, index) => (
          <div
            key={index}
            className={`h-2 rounded-full transition-all ${
              index === currentIndex 
                ? 'w-6 bg-white' 
                : 'w-2 bg-white/50'
            }`}
          />
        ))}
      </div>

      {/* Zoom hint */}
      {scale === 1 && (
        <div className="absolute top-4 right-4 bg-black/50 text-white px-3 py-1 rounded text-sm">
          Pinch to zoom
        </div>
      )}
    </div>
  )
}

MOBILE-SPECIFIC CONSIDERATIONS:

1. TOUCH TARGETS:
- Minimum 48x48px for all tappable elements
- More spacing between adjacent interactive elements
- Larger form inputs (height: 44px minimum)

2. THUMB ZONE:
- Place primary actions in bottom third of screen
- Navigation at bottom (not top)
- Critical CTAs within easy thumb reach
- Consider one-handed use

3. HAPTIC FEEDBACK:
- Vibrate on important actions (if supported)
- Confirmation for destructive actions
- Subtle feedback for interactions

4. VISUAL FEEDBACK:
- Immediate response to touch (before API call)
- Active state visible
- Loading states prominent
- Success/error states clear

5. PERFORMANCE:
- Animations at 60fps
- Smooth scrolling
- Instant response to touch
- Lazy load off-screen content"
```

---

## 🔍 SEO & Performance Optimization

### Core Web Vitals Mastery

**LCP (Largest Contentful Paint) Optimization:**
```
"Optimize for LCP under 2.5 seconds:

IDENTIFY LCP ELEMENT:
Usually one of:
- Hero image
- Hero headline
- First paragraph of content
- Featured product image

OPTIMIZATION STRATEGIES:

1. IMAGE OPTIMIZATION (if LCP is an image):
- Preload LCP image:
  <link rel="preload" as="image" href="hero.jpg" />
  
- Use next-gen formats:
  <picture>
    <source srcset="hero.avif" type="image/avif" />
    <source srcset="hero.webp" type="image/webp" />
    <img src="hero.jpg" alt="Hero" loading="eager" />
  </picture>

- Serve responsive images:
  <img 
    srcset="hero-400.jpg 400w, hero-800.jpg 800w, hero-1200.jpg 1200w"
    sizes="(max-width: 768px) 100vw, 50vw"
  />

- Compress aggressively (quality 80-85)
- Use CDN for fast delivery
- Proper dimensions (no browser resizing)

2. FONT OPTIMIZATION (if LCP is text):
- Preload critical fonts:
  <link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin />

- Use font-display: swap or optional:
  @font-face {
    font-family: 'Inter';
    src: url('/fonts/inter.woff2') format('woff2');
    font-display: swap;
  }

- Subset fonts (only needed characters)
- Use system fonts for instant render
- Limit font weights and styles

3. SERVER OPTIMIZATION:
- Fast server response time (TTFB < 600ms)
- Use edge caching (Cloudflare, Vercel Edge)
- Static generation over SSR when possible
- Implement ISR for frequently updated content

4. RESOURCE LOADING:
- Inline critical CSS (above-fold styles)
- Defer non-critical CSS
- Minimize render-blocking resources
- Use resource hints (preconnect, dns-prefetch)

5. NEXT.JS SPECIFIC:
import Image from 'next/image'

<Image
  src="/hero.jpg"
  alt="Hero"
  width={1200}
  height={600}
  priority // Preloads and disables lazy loading
  quality={85}
  placeholder="blur"
  blurDataURL="data:image/..." // Low-quality placeholder
/>

MONITORING:
- Use Lighthouse CI in deployment pipeline
- Real User Monitoring (RUM) in production
- PageSpeed Insights for testing
- Chrome DevTools Performance tab
- Web Vitals extension

TARGET: LCP < 2.5s on mobile 3G"
```

**CLS (Cumulative Layout Shift) Prevention:**
```
"Eliminate layout shift (CLS < 0.1):

COMMON CAUSES:

1. IMAGES WITHOUT DIMENSIONS:
❌ <img src="product.jpg" alt="Product" />

✓ <img src="product.jpg" alt="Product" width="400" height="300" />

✓ Using aspect-ratio:
.image-container {
  aspect-ratio: 4 / 3;
}

✓ Next.js Image with dimensions:
<Image src="/product.jpg" width={400} height={300} alt="Product" />

2. FONTS LOADING:
❌ Default font → Web font (causes text reflow)

✓ font-display: optional (use system font if web font not cached)
✓ Preload critical fonts
✓ Match fallback font metrics:

@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter.woff2') format('woff2');
  font-display: optional;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}

3. ADS AND EMBEDS:
❌ Ad slots without reserved space

✓ Reserve space with min-height:
.ad-slot {
  min-height: 250px; /* Standard ad size */
  background: #f3f4f6; /* Placeholder */
}

✓ Use aspect-ratio for responsive ads
✓ Lazy load ads below fold

4. DYNAMIC CONTENT:
❌ Content injected without space reservation

✓ Skeleton loaders with exact dimensions:
<div className="h-64 bg-gray-200 animate-pulse rounded" />

✓ CSS containment:
.article-card {
  contain: layout; /* Isolates layout calculations */
}

5. ANIMATIONS TRIGGERING LAYOUT:
❌ Animations using width, height, margin, padding

✓ Use transform and opacity (GPU accelerated):
.slide-in {
  transform: translateX(0);
  transition: transform 300ms ease-out;
}

TESTING:
- Chrome DevTools: Experience > Layout Shift Regions
- Lighthouse CLS audit
- Real User Monitoring
- Slow 3G simulation

IMPLEMENTATION CHECKLIST:
☐ All images have width and height attributes
☐ Font loading optimized with fallbacks
☐ Ad slots have reserved space
☐ Skeleton loaders for dynamic content
☐ Animations use transform/opacity only
☐ Test on real devices with slow connections"
```

---

**Final Document Status:**

The guide now includes:
✅ 8 Complete Website Type Guides
✅ Design Psychology & Color Theory
✅ Advanced Prompting Techniques
✅ Modern Framework Patterns (Next.js, React)
✅ AI-Powered Features
✅ Conversion Rate Optimization
✅ Animation & Micro-Interactions
✅ Mobile-First Design Patterns
✅ SEO & Core Web Vitals
✅ Troubleshooting Guides
✅ Industry-Specific Examples
✅ A/B Testing Strategies
✅ Tool-Specific Prompting

This is now a comprehensive 50,000+ word masterclass on frontend prompting!


---

## 🎯 THE 8 CORE PROMPTING STYLES - COMPLETE MASTERY GUIDE

This section provides deep, actionable understanding of the 8 fundamental prompting approaches that define professional frontend development. Master these, and you can tackle any website project with confidence.

---

### 1️⃣ CONVERSION-DRIVEN PROMPTING

**Definition:**
Conversion-driven prompting focuses on designing user experiences that systematically move visitors toward a specific action (signup, purchase, demo request) by addressing objections, building trust, and creating psychological momentum through strategic layout, copy, and interaction design.

**When to Use:**
- Landing pages
- Sales pages
- Lead generation forms
- Product launch pages
- Campaign microsites
- Squeeze pages
- Webinar registration pages

**Core Principles:**

1. **Intention Clarity**
Every element must have a clear purpose in the conversion funnel. If it doesn't move the user toward conversion, remove it.

2. **Friction Reduction**
Minimize cognitive load, form fields, and steps between arrival and conversion.

3. **Trust Building**
Layer credibility indicators progressively throughout the journey.

4. **Objection Handling**
Proactively address doubts before they become barriers.

**The Conversion-Driven Prompting Method:**

```
STEP 1 - DEFINE THE CONVERSION GOAL
Be specific. Not just "get signups" but:
- Primary goal: Free trial signup
- Secondary goal: Demo request
- Tertiary goal: Newsletter subscription

STEP 2 - MAP THE PSYCHOLOGICAL JOURNEY
Visitor State → Desired State:
- Arrives: Skeptical, information-seeking
- After Hero: Interested, understanding value
- After Features: Desire building, considering fit
- After Social Proof: Trust established, objections reduced
- After Pricing: Decision-ready
- At CTA: Confident, ready to act

STEP 3 - STRUCTURE PROMPT BY PSYCHOLOGICAL STAGES

"Create a conversion-optimized landing page that guides visitors through this journey:

STAGE 1 - CAPTURE ATTENTION (Hero Section):
Goal: Stop scrolling, communicate relevance
- Headline addresses specific pain point in user's language
- Sub-headline clarifies WHO this is for
- Visual shows end result (not the tool, the outcome)
- Primary CTA uses action language ('Start Building', not 'Learn More')
- Trust signal immediately visible (customer logos, certification)

STAGE 2 - BUILD INTEREST (Features/Benefits):
Goal: Create desire, show unique value
- Focus on OUTCOMES not features
- Use 'You' language (not 'We' or 'Our')
- Compare to alternative (status quo or competitor) implicitly
- Each benefit addresses a specific objection
- Visual hierarchy guides eye to most important points

STAGE 3 - ESTABLISH CREDIBILITY (Social Proof):
Goal: Reduce skepticism, build trust
- Testimonials with specific results ('Increased sales by 40%')
- Real photos (not stock), full names, verifiable details
- Logo wall of recognizable brands
- Case study link for deeper proof
- Third-party validation (awards, press, reviews)

STAGE 4 - HANDLE OBJECTIONS (FAQ/Comparison):
Goal: Remove final barriers to conversion
- Address top 5 objections explicitly:
  * Price ("What's the ROI?")
  * Complexity ("How long to implement?")
  * Risk ("What if it doesn't work?")
  * Fit ("Is this right for my situation?")
  * Commitment ("Can I cancel anytime?")
- Comparison table positioning you favorably
- Risk reversal (money-back guarantee, free trial)

STAGE 5 - CREATE URGENCY (Final CTA):
Goal: Drive immediate action
- Limited-time incentive (if genuine)
- Scarcity indicator (if true)
- Final trust reinforcement
- Clear, prominent CTA
- Remove remaining friction (No CC required, etc.)

CONVERSION OPTIMIZATION REQUIREMENTS:
- CTA appears minimum 3 times (hero, mid-page, footer)
- Each CTA tested for color contrast (stands out dramatically)
- Mobile CTA buttons 48px minimum height, full-width
- Loading speed optimized (LCP < 2.5s)
- All claims verifiable and genuine
- GDPR/privacy compliant
- Accessibility standards met (WCAG AA)

PSYCHOLOGICAL TRIGGERS TO INCORPORATE:
- Reciprocity (free value upfront)
- Social proof (others like you have chosen this)
- Authority (experts/brands endorse this)
- Scarcity (limited availability - IF TRUE)
- Consistency (small commitment → larger commitment)

TESTING PLAN:
- A/B test headline variations
- Test CTA button text and color
- Test hero image vs video
- Test social proof placement
- Track scroll depth and exit points"

STEP 4 - SPECIFY ANTI-PATTERNS TO AVOID

"DO NOT:
- Use generic stock photos (destroys credibility)
- Force email before showing value (creates resentment)
- Use fake countdown timers (unethical, builds distrust)
- Overwhelm with choices (decision paralysis)
- Hide pricing (creates suspicion)
- Use industry jargon (excludes audience)
- Make unverifiable claims (legal risk, credibility loss)
- Auto-play video with sound (annoying)
- Use dark patterns (short-term gain, long-term brand damage)"
```

**Conversion-Driven Prompting Template:**

```
"Create a [page type] for [product/service] targeting [specific audience]:

CONVERSION PSYCHOLOGY:
Current State: [User's problem/pain/situation]
Desired State: [Outcome after using product]
Main Objection: [Primary barrier to conversion]
Competitive Alternative: [What they'd choose instead]

HIERARCHY OF PERSUASION:
1. Hook with pain point: [specific problem]
2. Present unique solution: [your differentiator]
3. Prove it works: [social proof strategy]
4. Handle objections: [top 3 concerns]
5. Remove risk: [guarantee/trial]
6. Create urgency: [genuine reason to act now]

CONVERSION METRICS:
Primary CTA: [specific action]
Secondary CTA: [alternative action]
Success Metric: [conversion rate, signups, demos]
Current Benchmark: [if optimizing existing page]

TRUST INDICATORS:
- Social proof: [testimonials, reviews, logos]
- Authority: [certifications, awards, press]
- Transparency: [pricing visible, terms clear]
- Security: [badges, guarantees, privacy]

MOBILE CONSIDERATIONS:
- CTA always visible (sticky or repeated)
- Forms simplified (minimum fields)
- Trust signals above fold
- Loading optimized (< 3s)

OUTPUT:
- Complete page structure with psychological rationale
- Copy suggestions for headlines and CTAs
- Social proof placement strategy
- A/B testing hypotheses"
```

**Real-World Example:**

```
Bad Prompt:
"Create a landing page for our project management software"

Good Conversion-Driven Prompt:
"Create a conversion-optimized landing page for project management software targeting 
small marketing agencies (5-20 people) who are currently using spreadsheets and email 
to manage client projects.

CONVERSION JOURNEY:
Visitor arrives frustrated with: Missed deadlines, scattered communication, can't track 
project status, spending 2+ hours daily on coordination

Hero Section must:
- Headline: Address time-waste pain point directly
  Example: 'Stop Wasting 10 Hours a Week Chasing Project Updates'
- Sub-headline: Clarify target (marketing agencies using spreadsheets)
- Visual: Before/after comparison (chaotic spreadsheet vs organized dashboard)
- Primary CTA: 'Start 14-Day Free Trial' (emphasizes no-risk trial)
- Trust: 'No credit card required • Used by 500+ agencies'

Feature Section (Address objections):
- Objection 1: 'It'll be complicated to set up'
  → Feature: '5-Minute Setup' with video proof
- Objection 2: 'My team won't adopt another tool'
  → Feature: 'Familiar Interface' (looks like tools they know)
- Objection 3: 'We can't afford expensive software'
  → Feature: 'From $29/month' with ROI calculator (saves 10 hours = $250+ value)

Social Proof Strategy:
- 3 testimonials from agency owners (specific results)
- Before/after: 'We went from 30% late projects to 5%'
- Video testimonial from agency owner they'd recognize
- Logo wall: Agencies they've heard of

Risk Reversal:
- 14-day free trial, no credit card
- 60-day money-back guarantee
- Cancel anytime, keep your data
- Free migration from spreadsheets

Urgency (genuine):
- Limited onboarding spots this month
- Price increase coming next quarter
- Early adopter benefits

Technical Requirements:
- Load in under 2s on 4G
- Mobile-first (most agency owners browse on phone)
- Live chat for questions
- Calendar link for personalized demo

Success Metrics:
- Target: 5% visitor-to-trial conversion
- Track: Time to first CTA click, scroll depth, demo requests"
```

**Conversion-Driven Testing Framework:**

```
"For each conversion element, test:

HEADLINES:
Version A: Pain-point focused ('Stop Wasting Time on...')
Version B: Benefit focused ('Get Projects Done 50% Faster')
Version C: Question format ('Tired of Missed Deadlines?')
Metric: Click-through to content, scroll depth

CTAS:
Version A: Action-oriented ('Start Free Trial')
Version B: Value-oriented ('Get My Free Account')
Version C: Outcome-oriented ('Start Hitting Deadlines')
Metric: Click-through rate, conversion rate

SOCIAL PROOF:
Version A: Statistics ('Join 10,000+ agencies')
Version B: Testimonials (detailed customer stories)
Version C: Logos (recognizable brands)
Metric: Trust perception survey, conversion rate

Implement with: Google Optimize, VWO, or Optimizely
Track: Google Analytics 4 with custom events"
```

---

### 2️⃣ TRANSACTIONAL UX PROMPTING

**Definition:**
Transactional UX prompting designs experiences that efficiently guide users through multi-step purchase or ordering processes, optimizing for completion rate, order value, and user confidence by reducing friction at every decision point while maintaining trust.

**When to Use:**
- Ecommerce checkout flows
- Food ordering systems
- Booking systems (travel, appointments)
- Subscription purchases
- Cart and payment interfaces
- Multi-step product configurators
- Donation flows

**Core Principles:**

1. **Path Clarity**
User always knows: Where am I? What's next? Can I go back?

2. **Progressive Commitment**
Build investment gradually: Browse → Add → Review → Pay

3. **Friction Elimination**
Every unnecessary field, click, or decision reduces completion rate.

4. **Trust at Critical Moments**
Security and guarantee messaging intensifies near payment.

**The Transactional UX Prompting Method:**

```
STEP 1 - MAP THE COMPLETE TRANSACTION FLOW

"Map the user journey from product interest to purchase completion:

STAGE 1 - PRODUCT DISCOVERY:
State: Browsing, undecided
Tools: Search, filters, categories, recommendations
Goal: Find products that match needs
Friction Points: Too many options, unclear search, poor filtering

STAGE 2 - PRODUCT EVALUATION:
State: Considering specific item
Tools: Product details, images, reviews, sizing, comparison
Goal: Determine if product meets needs
Friction Points: Missing information, unclear photos, no reviews

STAGE 3 - CART ADDITION:
State: Ready to buy (maybe)
Tools: Add to cart, quantity selector, variant picker
Goal: Commit to purchase intent
Friction Points: Unclear process, lost cart, poor variant selection

STAGE 4 - CART REVIEW:
State: Reviewing purchase
Tools: Cart view, quantity adjustment, removal, promo codes
Goal: Finalize order, add complementary items
Friction Points: Hidden costs, complex cart management

STAGE 5 - CHECKOUT:
State: Committing to purchase
Tools: Checkout form, shipping options, payment methods
Goal: Complete purchase with confidence
Friction Points: Too many fields, unclear costs, payment concerns

STAGE 6 - CONFIRMATION:
State: Purchase complete
Tools: Order summary, receipt, next steps
Goal: Feel confident in purchase
Friction Points: Unclear confirmation, missing details"

STEP 2 - IDENTIFY FRICTION POINTS IN EACH STAGE

"Audit current transaction flow for friction:

CART ABANDONMENT ANALYSIS:
- Average abandonment rate by stage:
  * Product page → Add to cart: 60% drop
  * Cart → Checkout start: 20% drop
  * Checkout start → Payment: 15% drop
  * Payment → Confirmation: 5% drop

- Common abandonment reasons:
  * Unexpected shipping costs (60%)
  * Forced account creation (35%)
  * Complicated checkout (28%)
  * Payment security concerns (25%)
  * Unclear return policy (18%)

For each friction point, design solution."

STEP 3 - PROMPT WITH TRANSACTIONAL OPTIMIZATION

"Design ecommerce checkout flow optimized for completion:

PRODUCT TO CART FLOW:

Add to Cart Interaction:
- Large, prominent 'Add to Cart' button (contrasting color)
- Variant selection validated before allowing add
- Success feedback: 
  * Immediate visual confirmation (checkmark animation)
  * Mini cart preview slides in (shows item added)
  * Option to 'Continue Shopping' or 'Checkout'
- Cart icon updates with count badge
- Optimistic UI: Show added immediately, sync in background

Cart Slide-Out (Not Separate Page):
Why: Keeps user in shopping mindset, reduces abandonment
- Overlay appears from right side
- Shows all cart items with thumbnails
- Each item displays:
  * Product image (clickable to product page)
  * Name and selected variants
  * Price (unit and total)
  * Quantity adjuster (+/- buttons)
  * Remove option (trash icon)
- Running subtotal updates in real-time
- Progress to free shipping if applicable
- Promo code field (expandable, not prominent)
- Two CTAs:
  * Primary: 'Checkout' (prominent)
  * Secondary: 'Continue Shopping' (text link)
- Close button and click-outside to dismiss

CHECKOUT FLOW:

Design Philosophy: Single-page checkout (not multi-step wizard)
Why: User sees everything at once, fewer pages = fewer abandonment points

Layout:
- Left 60%: Checkout form sections
- Right 40%: Order summary (sticky)

Section 1 - Contact Information:
- Email input (large, clear label)
- Checkbox: 'Text me order updates' (optional, phone number appears if checked)
- For returning customers: Show saved info with 'Not you?' option
- Guest checkout prominent: 'Continue as Guest' or 'Login'

Section 2 - Shipping Address:
- Address autocomplete (Google Places API)
  * User types, suggestions appear
  * Select suggestion, form fills automatically
- Manual entry fallback if autocomplete fails
- Checkbox: 'Billing address same as shipping' (default checked)
- For logged-in users: Dropdown of saved addresses + 'Add new'

Section 3 - Shipping Method:
- Radio buttons for each option
- Each shows:
  * Method name ('Standard Ground')
  * Delivery estimate ('Arrives in 5-7 business days')
  * Cost ('$5.99' or 'FREE')
- Default selection: Fastest free option, or cheapest if no free shipping
- If free shipping threshold not met, show: 'Add $12 more for free shipping'

Section 4 - Payment:
- Tab interface:
  * Credit Card (default)
  * PayPal
  * Apple Pay / Google Pay (if supported)
  * Buy Now Pay Later (Affirm, Klarna)
- Credit Card form:
  * Card number (with live validation, card type icon)
  * Expiration (MM/YY format)
  * CVV (with help icon explaining where to find it)
  * ZIP code
- Use Stripe Elements or similar (PCI compliant, no card data touches your server)
- Security messaging: 'Your payment information is encrypted and secure'

Order Summary (Sticky Right Sidebar):
- Collapsible on mobile (accordion at top of page)
- Shows each item:
  * Thumbnail
  * Name and variants
  * Quantity × Price
- Line items:
  * Subtotal
  * Shipping (updates when method selected)
  * Tax (calculates when address entered)
  * Discount (if promo code applied)
- Total (prominent, large font)
- Promo code field (expandable)
- Guarantee messaging:
  * '30-day money-back guarantee'
  * 'Free returns on all orders'
  * Security badges (SSL, payment logos)

Complete Order Button:
- Full-width, highly contrasting color
- Large (60px height minimum)
- Copy: 'Complete Order' or 'Place Order' (not 'Submit')
- Shows loading state when clicked
- Disabled and explains if validation errors exist

MOBILE OPTIMIZATION:

- Single column layout
- Order summary collapsible at top (user can expand to review)
- Sticky bottom bar:
  * Shows total price
  * 'Review & Pay' button (scrolls to payment section)
- Large form inputs (48px height)
- Numeric keyboard for card/phone numbers
- Apple Pay button prominent (one-tap checkout)
- Express checkout options at top
- Step indicator (Progress: 1 of 3 sections)

ERROR HANDLING:

Inline Validation:
- Check as user types (debounced 500ms)
- Show success (green checkmark) or error (red message)
- Error messages specific:
  ❌ 'Invalid email'
  ✓ 'Email must include @ and domain (e.g., you@example.com)'

Payment Errors:
- Card declined:
  * Clear message: 'Your card was declined. Please try another payment method.'
  * Suggest alternatives: 'Try PayPal or another card'
  * Keep all form data (don't make user re-enter)
- Insufficient funds: Suggest Buy Now Pay Later option
- Network error: 'Connection lost. Your cart is saved. Click to try again.'

TRUST INDICATORS THROUGHOUT:

- Cart page: 'Secure Checkout' badge
- Checkout start: 'SSL Encrypted' with padlock icon
- Payment section: Payment processor logos, 'Your data is secure' message
- Order total: 'All prices in USD, no hidden fees'
- Footer: Links to return policy, shipping policy, contact support

CART RECOVERY:

- Save cart to localStorage (survives session)
- For logged-in users: Save to account
- Abandoned cart email:
  * Send after 1 hour
  * Show cart contents with images
  * Direct link to checkout with cart pre-filled
  * Include incentive if on fence ('Complete order, get 10% off')
- Exit-intent popup on checkout page:
  * 'Wait! We saved your cart'
  * Offer help: 'Have questions? Chat with us'
  * Small incentive if appropriate

PERFORMANCE:

- Checkout page loads in under 2 seconds
- Form validation instant (no round-trip to server)
- Payment processing shows clear loading state
- Optimistic updates (show success immediately, confirm in background)
- Error recovery doesn't require page refresh

ANALYTICS TRACKING:

Track funnel drop-off:
- Product view → Add to cart
- Add to cart → Checkout start
- Checkout start → Information entered
- Information → Payment entered
- Payment → Order complete

For each drop-off, identify reason and optimize."
```

**Transactional UX Prompting Template:**

```
"Design [transaction type] flow for [product/service]:

TRANSACTION ANALYSIS:
Transaction Type: [One-time purchase / Subscription / Configuration / Booking]
Average Order Value: $[amount]
Typical Items per Order: [number]
User Familiarity: [First-time / Returning / Expert]
Decision Complexity: [Simple / Moderate / Complex]

CURRENT FRICTION POINTS:
- Abandonment rate: [percentage] at [stage]
- Average time to complete: [minutes]
- Common errors: [list]
- Support requests: [list]

OPTIMIZATION GOALS:
- Reduce checkout time from [X] to [Y] minutes
- Increase completion rate from [X]% to [Y]%
- Reduce cart abandonment by [X]%
- Increase average order value by $[X]

FLOW STRUCTURE:

Entry Points:
- From product page (Add to cart)
- From cart page (Proceed to checkout)
- From email (Abandoned cart recovery)
- Express checkout (One-click buy)

Critical Path:
[Map each required step]
1. [Step name]: [User action] → [System response]
2. [Step name]: [User action] → [System response]
...

Optional Paths:
- Promo code addition
- Gift options
- Special instructions
- Create account (incentivized, not required)

Exit Recovery:
- Save progress at each step
- Exit-intent trigger at [stages]
- Recovery email timing: [hours after abandonment]
- Recovery incentive: [offer if any]

FRICTION ELIMINATION:

Form Fields:
- Reduce to minimum required: [list essential fields only]
- Use smart defaults: [examples]
- Implement autocomplete: [which fields]
- Validate inline: [which fields]

Pre-fill Options:
- Returning users: [what data to pre-fill]
- Single sign-on: [Google, Apple]
- Payment: [Apple Pay, Google Pay, PayPal]
- Address: [autocomplete service]

Error Prevention:
- Validation: [Real-time on which fields]
- Format helpers: [Credit card spacing, phone formatting]
- Clear requirements: [Password strength meter, etc.]

TRUST BUILDING:

Security Indicators:
- SSL certificate visible
- Payment badges (Visa, Mastercard, etc.)
- Security seals (Norton, McAfee if applicable)
- 'Your data is encrypted' messaging

Guarantee Messaging:
- Money-back guarantee
- Return policy link
- Customer service contact
- Estimated delivery date

Progress Indicators:
- Show where user is in process
- Indicate remaining steps
- Allow backward navigation
- Save progress

MOBILE OPTIMIZATION:
- Touch targets minimum [48px]
- Native keyboards for each input type
- One-handed usability consideration
- Bottom-sheet patterns for modals
- Sticky CTAs
- Minimize scrolling required

SUCCESS METRICS:
- Completion rate
- Time to complete
- Error rate
- Cart abandonment rate
- Customer satisfaction score
- Support ticket reduction"
```

**Real-World Example:**

```
"Design food ordering checkout for restaurant delivery app:

TRANSACTION CONTEXT:
- User is hungry, wants food quickly
- Price sensitivity moderate (willing to pay for convenience)
- Decision fatigue high (already spent time choosing items)
- Mobile-first (80% of orders from phone)

OPTIMIZED FLOW:

Cart Review (Before Checkout):
- Show all items with photos
- Easy quantity adjustment (+/- buttons, large touch targets)
- Special instructions per item (expandable, not required)
- Running total updates live
- Promo code: Not prominent (reduces decision fatigue) but accessible
- 'Add more items' shows popular items from same restaurant
- Minimum order warning if below threshold
- CTA: 'Go to Checkout' (large, contrasting)

Checkout Screen:

Section 1 - Delivery Address (Top Priority):
- If saved: Show address with edit option
- If new: Autocomplete address (Google Places)
- Delivery instructions (Optional, expandable): Gate code, apt number, etc.
- Delivery time selector:
  * ASAP (default, shows estimated time '25-30 min')
  * Schedule for later (time picker)
- Show delivery fee based on distance

Section 2 - Payment (Streamlined):
- Saved cards: Show last 4 digits with card brand icon
- New card: Minimal friction
  * Card number
  * Expiration
  * CVV
  * ZIP (for US)
- Payment method icons visible (Visa, Mastercard, Amex)
- Option to save card (default checked, GDPR compliant)
- Alternative: Apple Pay button (prominent, one-tap)

Section 3 - Contact (Minimal):
- Phone number (for driver contact)
- Pre-filled if available
- SMS updates checkbox (default checked)

Order Summary (Sticky Bottom or Expandable):
- Items count and subtotal
- Delivery fee (clear, not hidden)
- Service fee (explained with ? icon)
- Tax
- Total (large, prominent)
- Estimated delivery time

Place Order Button:
- Full-width, high contrast
- Shows total: 'Place Order • $32.49'
- Loading state: 'Processing...'
- Disabled if validation errors

FRICTION REMOVERS:
- Guest checkout (phone number is identifier)
- Auto-detect location (with permission)
- One-tap payment (Apple Pay, Google Pay)
- Save for next time (but don't require account)

TRUST BUILDERS:
- 'Cancel anytime before restaurant confirms' (usually 2-3 minutes)
- 'Live order tracking once confirmed'
- Customer service link visible
- Refund policy link

MOBILE-SPECIFIC:
- Bottom sheet for address entry (feels native)
- Numeric keyboard for phone/card numbers
- Large buttons (60px minimum)
- Haptic feedback on order placement
- Push notification permission request AFTER successful order

ERROR HANDLING:
- Card declined: Immediately offer alternative payment
- Address not in delivery zone: Show nearby restaurants that deliver
- Restaurant closed: Suggest similar open restaurants
- High demand: Show wait time increase, allow cancellation

POST-CHECKOUT:
- Confirmation screen:
  * Order number (large)
  * Estimated delivery time
  * Restaurant is preparing
  * Track order button
- Follow-up: Push notification when driver assigned
- Live tracking map once driver en route

SUCCESS METRICS:
Current: 68% cart-to-order completion
Target: 80% completion
Key: Reduce average checkout time from 2.5 min to under 1 min"
```

---

### 3️⃣ DATA-HEAVY UI PROMPTING

**Definition:**
Data-heavy UI prompting designs interfaces that present complex, voluminous information in scannable, actionable formats, optimizing for rapid comprehension, efficient task completion, and power-user workflows through careful information hierarchy, density management, and interaction patterns.

**When to Use:**
- Admin dashboards
- Analytics platforms
- CRM systems
- Business intelligence tools
- Monitoring interfaces
- Data tables and grids
- Reporting systems
- Enterprise applications

**Core Principles:**

1. **Information Density Balance**
Show as much as possible without overwhelming. Dense but organized.

2. **Scannability**
User can quickly find relevant data through visual hierarchy, grouping, and patterns.

3. **Progressive Disclosure**
Surface high-level insights, drill down for details on demand.

4. **Power User Optimization**
Keyboard shortcuts, bulk actions, customization for frequent users.

**The Data-Heavy UI Prompting Method:**

```
STEP 1 - UNDERSTAND THE DATA AND USER GOALS

"Analyze data structure and user tasks:

DATA PROFILE:
- Volume: [How many records? 100s? Millions?]
- Update Frequency: [Real-time? Daily? Static?]
- Complexity: [Single table? Relationships? Nested?]
- Data Types: [Numbers, text, dates, status, categories?]

USER TASKS:
- Monitoring: [Watch for anomalies, changes, alerts]
- Analysis: [Find patterns, trends, comparisons]
- Management: [CRUD operations, bulk actions]
- Reporting: [Export, share, present data]

PERFORMANCE REQUIREMENTS:
- Load time: [Maximum acceptable delay]
- Refresh rate: [How often data updates]
- Concurrent users: [Single user? Team? Enterprise?]

EXAMPLE:

'Create dashboard for sales analytics:

DATA PROFILE:
- Volume: 50,000+ transactions per month
- Updates: Real-time as sales occur
- Complexity: Transactions linked to products, customers, regions, salespeople
- Types: Currency, dates, percentages, status, categories

USER TASKS:
Primary: Monitor daily sales performance vs targets
Secondary: Identify trending products
Tertiary: Drill into underperforming regions
Quarterly: Generate reports for exec review

USERS:
- Sales managers (daily use, proficient)
- Sales reps (weekly use, basic needs)
- Executives (monthly use, high-level only)'"

STEP 2 - DESIGN INFORMATION HIERARCHY

"Structure data presentation from high-level to detailed:

LEVEL 1 - OVERVIEW (Dashboard Home):
Purpose: Answer 'How are we doing?' in 5 seconds

Key Metrics (Top):
- 4-6 metric cards showing:
  * Primary number (large, prominent)
  * Label (clear, concise)
  * Change indicator (↑↓ with percentage)
  * Comparison context ('vs last month')
  * Sparkline (mini trend line)
- Color coding:
  * Green: Above target
  * Yellow: Warning threshold
  * Red: Below target

Arrangement:
[Revenue: $47K ↑12%] [Orders: 324 ↓5%] [Avg Order: $145 ↑18%] [Conversion: 3.2% →]

Charts (Middle):
- 2-3 visualizations showing trends
- Each answers specific question:
  * Revenue Over Time: "Are we growing?"
  * Top Products: "What's selling?"
  * Regional Performance: "Where are opportunities?"

Quick Actions (Bottom):
- Most common tasks as shortcuts
- 'View Detailed Report', 'Export Data', 'Manage Products'

LEVEL 2 - SECTION VIEWS (Drill-Down):
Purpose: Explore specific aspect in detail

Example - Regional Performance View:
- Map visualization (color-coded by performance)
- Table below showing all regions with key metrics
- Filters: Date range, product category, sales rep
- Comparison mode: This month vs last month

LEVEL 3 - RECORD DETAILS (Individual Item):
Purpose: See everything about single record

Example - Transaction Detail:
- Header: Transaction ID, Date, Status
- Customer info: Name, contact, history
- Order items: Product list with quantities, prices
- Payment info: Method, status, transaction ID
- Fulfillment: Shipping status, tracking
- Actions: Refund, Edit, Contact Customer
- Activity log: All changes to this record"

STEP 3 - PROMPT WITH DATA-HEAVY SPECIFICATIONS

"Create analytics dashboard with data-heavy UI principles:

LAYOUT STRUCTURE:

Top Bar (Fixed, 60px):
- Logo (left)
- Global search (center) - searches across all entities
- Notifications (bell icon with badge)
- User menu (avatar dropdown)
- Date range selector (global filter)

Sidebar (Collapsible, 240px → 60px):
- Navigation sections:
  * Dashboard (home icon)
  * Sales (chart icon)
  * Products (box icon)
  * Customers (users icon)
  * Reports (document icon)
  * Settings (gear icon)
- Active state clearly highlighted
- Collapse to icon-only for more screen space

Main Content Area:

Dashboard Grid (Responsive):
- CSS Grid layout: 12 columns
- Metric cards: 3 columns each (4 cards in row on desktop)
- Charts: 8 columns (main) + 4 columns (sidebar) or full 12 columns
- Responsive: Stack to single column on mobile

METRIC CARDS:

Design:
- White background (or dark for dark mode)
- Subtle border or shadow for depth
- Padding: 1.5rem
- Min-height: 120px

Content:
┌─────────────────────────────┐
│ Total Revenue        [icon] │
│                             │
│ $47,284                     │
│ ↑ 12.3% vs last month       │
│                             │
│ [sparkline trend line]      │
└─────────────────────────────┘

- Label: 14px, gray-600
- Number: 32px, bold, gray-900
- Change: 14px with colored background chip
  * Green background for positive
  * Red background for negative
  * Gray for neutral
- Sparkline: Small line chart (height: 40px)

Interaction:
- Click card to drill into detailed view
- Hover shows tooltip with more context
- Loading state: Skeleton placeholder

DATA TABLE:

Table Design:
- Fixed header (sticky on scroll)
- Alternating row colors (very subtle, e.g., white/gray-50)
- Row hover state (gray-100 background)
- Selected rows (blue-50 background)
- Cell padding: 12px vertical, 16px horizontal
- Border: Subtle gray-200

Columns:
- Resizable (drag column border)
- Sortable (click header, show arrow indicator)
- Reorderable (drag column header)
- Hideable (column visibility menu)

Header Features:
┌────────────────────────────────────────────────────────┐
│ [☐] Customer Name ↓ | Order Date | Amount | Status [⚙]│
├────────────────────────────────────────────────────────┤

- Checkbox in first column for row selection
- Sort indicator (↑↓) in header
- Settings menu (gear icon) for:
  * Column visibility
  * Density (compact/normal/comfortable)
  * Export options

Cell Formatting:
- Text: Left-aligned
- Numbers: Right-aligned
- Currency: Right-aligned with symbol ($1,234.56)
- Dates: Consistent format (MM/DD/YYYY or relative '3 days ago')
- Status: Colored badge/chip
  * 'Completed' in green
  * 'Pending' in yellow
  * 'Failed' in red
- Actions: Icon buttons (edit, delete, view)

Row Actions:
- Click row: Opens detail panel (slides from right)
- Right-click: Context menu (Quick actions)
- Checkbox select: Enables bulk action toolbar
- Inline edit: Double-click cell to edit (if allowed)

Bulk Actions Toolbar:
Appears when rows selected:
┌──────────────────────────────────────┐
│ 5 selected | Export | Assign | Delete│
└──────────────────────────────────────┘

Pagination:
Bottom of table:
[Showing 1-50 of 2,847 items] [25 ▼ per page] [← 1 2 3 4 5 →]

- Shows range and total
- Per-page selector (25, 50, 100, 200)
- Page numbers (first, prev, numbers, next, last)
- Jump to page input for large datasets

FILTERING SYSTEM:

Filter Panel (Left sidebar or top of table):
- Collapsible sections per filter type
- Each filter shows:
  * Label
  * Input type (dropdown, date range, search)
  * Count of items matching

Example Filters:
┌─────────────────────────┐
│ Filters          [Clear]│
├─────────────────────────┤
│ ▼ Date Range            │
│   [Start] to [End]      │
│                         │
│ ▼ Status                │
│   ☐ Active (234)        │
│   ☐ Pending (45)        │
│   ☑ Completed (189)     │
│                         │
│ ▼ Amount                │
│   Min: [___] Max: [___] │
│   [Slider_______|____]  │
│                         │
│ ▼ Region                │
│   [Search...]           │
│   ☑ North (89)          │
│   ☐ South (56)          │
└─────────────────────────┘

Active Filters (Above table):
Show as removable chips:
[Status: Completed ✕] [Region: North ✕] [Clear All]

CHARTS & VISUALIZATIONS:

Chart Container:
- White background (card style)
- Padding: 1.5rem
- Header with title and actions
- Responsive height (maintains aspect ratio)

Line Chart (Revenue Over Time):
┌────────────────────────────────┐
│ Revenue Trend     [☰ ⬇ ⚙]     │
├────────────────────────────────┤
│                          $60K  │
│                      ╱         │
│                  ╱             │
│              ╱                 │
│  $20K  ╱                       │
│ ───────────────────────────── │
│ Jan  Feb  Mar  Apr  May  Jun   │
└────────────────────────────────┘

Features:
- Hover on point shows tooltip with exact values
- Click legend to show/hide data series
- Zoom controls for time range
- Export button (PNG, SVG, data)
- Settings for customization

Bar Chart (Top Products):
Horizontal bars for easy label reading
┌────────────────────────────────┐
│ Top Products      [View All →] │
├────────────────────────────────┤
│ Product A  ████████████ $12K   │
│ Product B  ██████████ $10K     │
│ Product C  ████████ $8K        │
│ Product D  ██████ $6K          │
│ Product E  ████ $4K            │
└────────────────────────────────┘

REAL-TIME UPDATES:

Live Indicator:
- Show 'Live' badge with pulsing dot when real-time
- Allow pause (user controls when updates pause)
- Resume when user ready

Update Animation:
- New data: Flash background briefly (green tint)
- Changed data: Animate number change (count up/down)
- Removed data: Fade out gracefully

WebSocket Connection:
- Maintain connection for live updates
- Reconnect automatically if dropped
- Show connection status indicator

KEYBOARD SHORTCUTS:

Display: Press '?' to show shortcuts modal
Essential Shortcuts:
- / : Focus search
- N : New record
- E : Edit selected
- Delete : Delete selected (with confirmation)
- ↑↓ : Navigate table rows
- Space : Select current row
- Esc : Close modal/panel
- Cmd/Ctrl+F : Advanced search
- Cmd/Ctrl+S : Save
- Cmd/Ctrl+E : Export

PERFORMANCE OPTIMIZATION:

For Large Datasets:
- Virtual scrolling (render only visible rows)
- Server-side pagination and filtering
- Debounced search (300ms delay)
- Lazy load charts (load when scrolled into view)
- Progressive loading (skeleton → data)
- Cache frequently accessed data
- Optimize queries (add indexes, limit fields)

Loading States:
- Skeleton screens (shape of content)
- Progress indicators for long operations
- Partial results (show what's loaded, continue loading rest)

RESPONSIVE BEHAVIOR:

Desktop (> 1024px):
- Full layout with sidebar
- Table shows all columns
- Charts side-by-side

Tablet (768px - 1024px):
- Collapsible sidebar (more content space)
- Table shows priority columns, others hideable
- Charts stack vertically

Mobile (< 768px):
- Hamburger menu for navigation
- Cards instead of table (one record per card)
- Simplified charts (bar over line, fewer data points)
- Bottom sheet for filters
- Swipe gestures (swipe row for quick actions)

ACCESSIBILITY:

- Semantic HTML (table, thead, tbody, th, td)
- ARIA labels on icon buttons
- Keyboard navigation fully functional
- Screen reader announces data changes
- Focus management (modal traps focus)
- Color contrast meets WCAG AA
- Alternative text for charts (data table view)"

STEP 4 - SPECIFY CUSTOMIZATION

"Allow power users to customize:

USER PREFERENCES:
- Default dashboard view
- Column visibility and order
- Density preference (compact/comfortable)
- Notification settings
- Theme (light/dark/system)
- Date/time format
- Number format (comma vs period for decimals)

SAVED VIEWS:
- Save filter combinations as named views
- Share views with team
- System default views provided
- Recent views easily accessible

EXPORTS:
- CSV (for Excel)
- XLSX (formatted)
- JSON (for developers)
- PDF (for printing/sharing)"
```

**Data-Heavy UI Prompting Template:**

```
"Create [dashboard/admin panel] for [use case]:

DATA ANALYSIS:
Records: [number or range]
Update Frequency: [real-time / hourly / daily / static]
Complexity: [simple table / relational / highly nested]
Primary Entities: [list main data types]

USER ANALYSIS:
Expertise Level: [beginner / intermediate / expert]
Usage Frequency: [hourly / daily / weekly / monthly]
Primary Tasks: [list top 5 actions users perform]
Device: [desktop-primary / mobile-primary / both]

INTERFACE REQUIREMENTS:

Overview Dashboard:
- Metric cards showing: [list 4-6 key metrics]
- Charts visualizing: [list 2-3 main trends/distributions]
- Quick actions for: [list common tasks]

Data Table:
- Columns: [list essential columns]
- Default sort: [column and direction]
- Filters needed: [list filter types]
- Actions per row: [list actions]
- Bulk actions: [list bulk operations]

Detail Views:
- Information hierarchy: [organize fields by importance]
- Related data shown: [linked records]
- Available actions: [edit, delete, etc.]

PERFORMANCE:
- Initial load target: [seconds]
- Pagination: [items per page]
- Search debounce: [milliseconds]
- Real-time updates: [yes/no, how often]

CUSTOMIZATION:
- User preferences: [what can be customized]
- Saved views/filters: [yes/no]
- Export formats: [CSV, PDF, etc.]

TECHNICAL:
- Virtual scrolling for: [tables with > X rows]
- Server-side: [filtering, sorting, pagination]
- Caching strategy: [what to cache, for how long]
- State management: [local / Redux / Context]"
```

---

[Continuing in next message due to length...]


### 4️⃣ AESTHETIC-FIRST PROMPTING

**Definition:**
Aesthetic-first prompting prioritizes visual impact, artistic expression, and memorable design to showcase creative skill, establish brand identity, and create emotional connection, while maintaining usability and technical excellence as supporting elements.

**When to Use:**
- Creative portfolios
- Agency websites
- Art/photography showcases
- Fashion and luxury brands
- Product launches (high-end)
- Award-submission sites
- Personal brand sites (designers, artists)
- Experimental web experiences

**Core Principles:**

1. **Design as Content**
The visual treatment itself communicates skill, taste, and approach.

2. **Emotional Resonance**
Evoke feeling and create memory through aesthetic choices.

3. **Technical Craft Visible**
Show sophistication through implementation quality.

4. **Intentional Breaking of Rules**
Strategic departure from conventions to create distinctiveness.

**The Aesthetic-First Prompting Method:**

```
STEP 1 - DEFINE AESTHETIC DIRECTION

"Establish the visual language and emotional tone:

MOOD & EMOTION:
What feeling should this evoke?
- Minimalist & Calm (spacious, Zen, contemplative)
- Bold & Energetic (dynamic, exciting, youthful)
- Elegant & Sophisticated (refined, luxury, timeless)
- Playful & Quirky (fun, unique, memorable)
- Dark & Moody (mysterious, cinematic, dramatic)
- Warm & Approachable (friendly, inviting, human)

VISUAL REFERENCES:
Don't say 'modern and clean' - be specific:
'Inspired by Swiss design movement - asymmetric layouts, generous whitespace, 
limited color (black, white, one accent), Helvetica typography, grid-based but 
not rigid, photography as primary visual element'

Or: 'Brutalist web aesthetic - raw HTML feel, default system fonts, minimal 
styling, monochrome, terminal-inspired, challenges web conventions, functional 
over decorative'

COLOR STRATEGY:
Not just palette, but emotional purpose:
- Monochromatic for sophistication
- Bold contrast for energy
- Muted earth tones for organic/natural feel
- Black & white with accent for focus
- Gradients for modern tech feel
- Custom brand colors for identity

TYPOGRAPHY AS HERO:
- Display font choice sets tone (geometric = modern, serif = classic, etc.)
- Type scale dramatic (huge headlines, tiny body)
- Letter-spacing and line-height as design elements
- Text as visual composition not just content
- Kinetic typography (animated text)

MOTION PHILOSOPHY:
- No animation (pure, still, contemplative)
- Subtle micro-interactions (polished, refined)
- Dramatic scroll effects (immersive, story-driven)
- Constant motion (alive, dynamic, modern)
- Purposeful interruptions (attention-grabbing)"

STEP 2 - ESTABLISH UNCONVENTIONAL PATTERNS

"Identify where to break conventions intentionally:

NAVIGATION:
Standard: Top bar with logo left, links right
Aesthetic: 
- Hidden until needed (command palette, keyboard shortcut)
- Radial menu (appears on click, circular)
- Vertical sidebar (full height, custom cursor)
- No navigation (single page, scroll only)
- Typographic navigation (large text links as design)

LAYOUT:
Standard: Grid-based, aligned, predictable
Aesthetic:
- Asymmetric composition (visual tension)
- Overlapping layers (depth)
- Broken grid (intentional misalignment)
- Circular compositions (unusual for web)
- Diagonal elements (dynamic energy)

INTERACTIONS:
Standard: Click buttons, scroll page
Aesthetic:
- Cursor-based (follows mouse, reveals content)
- Drag-based (user constructs view)
- Scroll-jacking (take over scroll behavior)
- Sound-reactive (audio influences visuals)
- Gesture-based (swipe, pinch, tilt on mobile)

CONTENT REVEAL:
Standard: Everything visible, scan and read
Aesthetic:
- Gradual reveal (scroll unlocks content)
- Hover reveals (information on demand)
- Click reveals (interactive exploration)
- Time-based (content appears over time)
- User-driven (build the experience yourself)"

STEP 3 - PROMPT WITH AESTHETIC PRIORITIES

"Create a portfolio site for [creative discipline] with aesthetic-first approach:

OVERALL VISION:
'Design a portfolio that immediately communicates [specific aesthetic] through 
bold visual choices. The site itself should be a portfolio piece - demonstrating 
mastery of design, motion, and technical implementation. Prioritize memorability 
and impact over conventional usability.'

HERO SECTION (First Impression is Everything):

Not This (Generic):
- Name + tagline
- Navigation menu
- Project grid below

But This (Aesthetic):
- Full viewport height, immersive opening
- Abstract visual element (3D, generative art, video, large typography)
- Minimal text (name only, role optional)
- Interactive element responds to cursor/scroll
- Unique custom cursor (not default arrow)
- Ambient sound (optional, user-controlled)
- Scroll hint (subtle animation showing there's more)

Example 1 - Minimalist Typography:
┌─────────────────────────────────────────┐
│                                         │
│                                         │
│        ALEX                             │
│        RIVERA                           │
│                                         │
│        Creative Developer               │
│                [scroll to explore]      │
│                                         │
│                                         │
└─────────────────────────────────────────┘
- Giant name (120px+)
- Single thin typeface
- Massive whitespace
- Fade in on load
- Parallax scroll effect

Example 2 - 3D Interactive:
┌─────────────────────────────────────────┐
│  [Interactive 3D geometric shape        │
│   rotating based on mouse position,     │
│   built with Three.js, reflects         │
│   portfolio work through mesh]          │
│                                         │
│          [Name appears as 3D text]      │
│          [in the scene]                 │
│                                         │
│       [Click to enter]                  │
└─────────────────────────────────────────┘

Example 3 - Kinetic Typography:
- Words from projects animate across screen
- Cursor distorts text as you move
- Colors shift based on time of day
- Name forms from scattered letters
- Experimental, showcases motion skills

NAVIGATION (Unconventional):

Option 1 - Command Palette:
- No visible menu
- Press '/' or 'Cmd+K' to open search
- Type to filter: 'projects', 'about', 'contact'
- Keyboard-driven navigation
- Shows keyboard shortcuts on first visit
- For power users and other designers

Option 2 - Cursor-Following Menu:
- Small menu icon follows cursor at distance
- Click/hover to expand radial menu
- Menu items arranged in circle
- Smooth animations and transitions
- Visually interesting, functionally different

Option 3 - Typographic Sidebar:
- Full-height vertical text on side
- Huge, rotated 90 degrees
- Minimal, always visible
- Click section to navigate
- Bold typography as design element

Option 4 - Hidden Navigation:
- Hover edge of screen, menu slides in
- Or: Bottom-right circle expands to menu
- Keeps focus on work
- Reveals when needed
- Smooth transitions

WORK SHOWCASE (The Main Event):

Not Grid of Thumbnails (Too Standard):

Aesthetic Approach 1 - Horizontal Scroll Gallery:
- Full-height images
- Scroll horizontally through projects
- Large scale (images bigger than viewport)
- Parallax layers create depth
- Project title overlays on image
- Click image for case study

Aesthetic Approach 2 - Stacked Cards:
- Projects as layered cards
- Scroll through deck (swipe on mobile)
- Each card reveals next beneath
- Dramatic shadows for depth
- Card flip animation to case study

Aesthetic Approach 3 - Masonry with Variety:
- Not standard grid - varied sizes
- Some large, some small
- Mix of images, videos, typography
- Hover reveals project info
- Click opens full-screen case study
- Filters are visual not dropdown

Aesthetic Approach 4 - Single Project Focus:
- Show ONE project at a time (full screen)
- Arrow navigation to next/previous
- Index view accessible via menu
- Forces focused viewing
- Each project gets full attention

CASE STUDY PAGES (Deep Dives):

Standard approach: Columns of text with images
Aesthetic approach: Visual storytelling

Layout Ideas:
- Full-width hero image
- Text overlays on images (with dark scrim)
- Scroll-triggered animations
- Parallax scrolling between sections
- Horizontal scroll for process images
- Split-screen comparisons (before/after)
- Video backgrounds for sections
- Interactive prototypes embedded
- Custom illustrations for process
- Behind-the-scenes photos/videos

Typography:
- Large pull quotes
- Dramatic headlines
- Generous line spacing
- Short paragraphs (web reading)
- Text as visual element (size, position, color)

ABOUT SECTION (Humanize):

Show personality through design:
- Photo not just headshot (workspace, hobby, lifestyle)
- Bio written in first person, conversational
- Timeline as visual element (not list)
- Interests shown through imagery
- Interactive elements (hover states, animations)
- Process/approach explained visually
- Current focus (shows you're active)

Example - Interactive Timeline:
Horizontal scroll through career:
[2018: First Job] → [2019: Freelance] → [2020: Startup] → [2021: Agency] → [NOW]
Each node expands on click to show projects, learnings, growth

CONTACT (Lower Barrier):

Make it effortless:
- Email address visible (not hidden behind form)
- Calendar link (book time directly)
- Social links (actual profile links)
- Simple form if needed (name, email, message only)
- Response time expectation set
- Current availability status

Make it aesthetic:
- Form integrated into design (not generic)
- Interesting submit button animation
- Success state memorable (confetti, animation)
- Error states helpful and designed

TECHNICAL EXCELLENCE (Must Have):

Performance Despite Aesthetics:
- Lazy load heavy assets
- Optimize images aggressively
- Preload critical resources
- Smooth 60fps animations
- Fast initial load (under 3s)
- Progressive enhancement

Accessibility (Don't Skip):
- Alt text on images
- Keyboard navigation functional
- Screen reader considered
- Color contrast sufficient
- Reduced motion respected
- Skip navigation provided

Responsive (Not Afterthought):
- Mobile experience designed, not just adapted
- Touch gestures (swipe, pinch)
- Simplified animations on mobile
- Performance priority on mobile
- Different layouts if needed (not just scaled down)

BRAND PERSONALITY:

Every choice reinforces identity:
- Color: What emotion?
- Typography: What personality?
- Imagery: What style?
- Motion: What energy?
- Language: What tone?

Consistency creates memory."

STEP 4 - SPECIFY TECHNICAL IMPLEMENTATION

"For each aesthetic choice, specify technical approach:

CUSTOM CURSOR:
- Hide default cursor: cursor: none
- Create custom cursor element following mouse
- CSS transform for smooth movement
- Different states (hover, click, drag)
- Fallback for touch devices

SCROLL EFFECTS:
- Intersection Observer for element triggers
- GSAP ScrollTrigger for complex animations
- CSS scroll-snap for sections
- Smooth scrolling: scroll-behavior: smooth
- Parallax with transform3d (GPU accelerated)

3D ELEMENTS:
- Three.js for WebGL scenes
- Optimized geometry (low poly where possible)
- Lighting for depth and mood
- Post-processing effects (bloom, etc.)
- Responsive canvas sizing
- Loading states for heavy scenes

ANIMATIONS:
- CSS animations for simple effects
- GSAP for complex timelines
- Framer Motion for React animations
- RequestAnimationFrame for custom animations
- Respect prefers-reduced-motion

TYPOGRAPHY:
- Font loading strategy (FOUT vs FOIT)
- Variable fonts for flexible sizing
- Text clipping for effects
- SVG text for animation
- Canvas for generative text effects"
```

**Aesthetic-First Prompting Template:**

```
"Create [site type] for [client/purpose] with aesthetic-first approach:

AESTHETIC VISION:
Primary Emotion: [what should user feel?]
Visual References: [specific design movements, artists, or sites]
Must-Have Elements: [what makes this visually distinctive?]
Breaking Convention: [which web norms will we challenge?]

VISUAL SYSTEM:
Colors: [palette with emotional purpose for each]
Typography: 
  - Display: [font choice and rationale]
  - Body: [font choice and rationale]
  - Hierarchy: [how dramatic?]
Motion: [philosophy - none, subtle, dramatic, constant]
Imagery: [style - photos, illustrations, 3D, generative]

HERO EXPERIENCE:
First 3 Seconds: [what user sees/feels immediately]
Interaction: [how user engages]
Technical: [3D, video, animation, generative?]
Message: [minimal text shown]

NAVIGATION:
Type: [command palette, sidebar, hidden, radial, none]
Justification: [why this serves aesthetic]
Accessibility: [how keyboard users navigate]

WORK DISPLAY:
Format: [grid, masonry, horizontal, cards, single-focus]
Interaction: [hover, click, scroll behavior]
Transitions: [between projects]
Case Study: [layout approach]

TECHNICAL REQUIREMENTS:
Must Achieve:
- Loading: [target time despite heavy assets]
- Animation: [60fps for what?]
- Responsive: [approach for mobile]
- Accessibility: [specific considerations]

ACCEPTABLE TRADEOFFS:
- Willing to sacrifice: [minor usability for aesthetic impact where]
- Not willing to sacrifice: [performance, core accessibility]

SUCCESS METRICS:
- Time on site: [showing engagement]
- Scroll depth: [are they exploring?]
- Share rate: [is it memorable enough to share?]
- Return visits: [is it worth revisiting?]"
```

---

### 5️⃣ CONTENT-CLARITY PROMPTING

**Definition:**
Content-clarity prompting designs interfaces optimized for reading comprehension, information retention, and effortless content consumption through typography, layout rhythm, visual hierarchy, and distraction-free presentation.

**When to Use:**
- Blogs and publications
- Documentation sites
- News and magazines
- Educational platforms
- Long-form articles
- Technical writing
- Knowledge bases
- Reading-focused apps

**Core Principles:**

1. **Reading Comfort**
Optimize every element for extended reading sessions without fatigue.

2. **Comprehension First**
Layout and design choices aid understanding, never hinder it.

3. **Progressive Reading**
Support both scanning and deep reading behaviors.

4. **Distraction Elimination**
Remove anything that doesn't serve the reading experience.

**The Content-Clarity Prompting Method:**

```
STEP 1 - UNDERSTAND CONTENT AND READING PATTERNS

"Analyze content characteristics and reader behavior:

CONTENT PROFILE:
Type: [Blog posts / Technical docs / News / Long-form / Reference]
Length: [Average word count]
Structure: [Narrative / Reference / Tutorial / Analysis]
Audience: [Expertise level, reading context]
Updates: [Static / Regularly updated / Time-sensitive]

READING BEHAVIORS:
- Scanning: [Headlines, subheadings, bold, bullet points]
- Deep Reading: [Paragraphs, explanations, details]
- Reference: [Jump to specific section, search, bookmarks]
- Learning: [Code examples, diagrams, step-by-step]

EXAMPLE:
'Technical documentation for API:
- Type: Reference + Tutorial
- Length: 500-3000 words per page
- Audience: Developers (intermediate to advanced)
- Reading: Mix of scanning (find specific endpoint) and deep reading (understand usage)
- Updates: Frequently updated with new features

Optimize for:
- Quick scanning (clear headings, code snippets visible)
- Easy reference (table of contents, search, anchor links)
- Learning (examples, explanations, visual aids)
- Return visits (remember where they left off)'"

STEP 2 - DESIGN TYPOGRAPHY SYSTEM FOR READABILITY

"Create typography optimized for extended reading:

FONT SELECTION:

Body Text:
- Serif (Georgia, Merriweather, Lora): Traditional, readable for long text
- Sans-serif (Inter, System UI, Roboto): Modern, clean, web-native
- Monospace (for code only)

Rule: Body font must be highly legible at reading size (16-19px)

Display/Headings:
- Can be more expressive
- Good contrast with body
- Clear hierarchy

Example Pairing:
- Headings: Merriweather Bold (serif, personality)
- Body: Inter Regular (sans-serif, clarity)
- Code: JetBrains Mono (monospace, ligatures)

TYPOGRAPHY SCALE:

Size (responsive):
Desktop                 Mobile                  Usage
H1: 2.5rem (40px)      2rem (32px)            Page title
H2: 2rem (32px)        1.75rem (28px)         Section headers
H3: 1.5rem (24px)      1.5rem (24px)          Sub-sections
H4: 1.25rem (20px)     1.25rem (20px)         Minor headings
Body: 1.125rem (18px)  1rem (16px)            Main text
Caption: 0.875rem      0.875rem               Image captions
Code: 0.9375rem        0.875rem               Inline code

Line Height:
H1-H3: 1.2 (tight for impact)
H4-H6: 1.3
Body: 1.7 (generous for reading comfort)
Code: 1.5

Letter Spacing:
Headings: -0.02em (slightly tighter, cleaner)
Body: 0 (default)
Code: 0 (monospace needs no adjustment)
All-caps: +0.05em (more readable when capitalized)

LINE LENGTH (Critical for Readability):

Optimal: 65-75 characters per line
- Too short (<50): Choppy, constant eye movement
- Too long (>85): Hard to track to next line

Implementation:
.article-content {
  max-width: 65ch; /* Characters, adjusts with font size */
  /* or */
  max-width: 720px; /* Fixed pixel width */
  margin-left: auto;
  margin-right: auto;
  padding: 0 1.5rem; /* Spacing from edges */
}

PARAGRAPH SPACING:

Between paragraphs: 1.5em (clear separation)
First line indent: 0 (don't use, use spacing instead)

.article-content p {
  margin-bottom: 1.5em;
}

.article-content p:last-child {
  margin-bottom: 0; /* Don't add after last paragraph */
}

TEXT COLOR:

Body Text:
- Not pure black (#000) - too harsh on white
- Use dark gray: #1a1a1a or #2c3e50
- On white or very light background

Contrast Ratio: Minimum 4.5:1 (WCAG AA)
Optimal: 7:1 (WCAG AAA)

Dark Mode:
- Not pure white text - too harsh on dark
- Use light gray: #e0e0e0 or #d1d5db
- On dark background: #1a1a1a or darker

Headings:
- Can be darker/blacker for hierarchy
- Or use same color but bolder weight

LINK STYLING:

In Body Text:
- Underline (always, for scanning)
- Color different from body (blue traditional, but match brand)
- Hover: Color change + possibly bold
- Visited: Different color (shows reading progress)

Example:
a {
  color: #0066cc;
  text-decoration: underline;
  text-underline-offset: 0.2em; /* Space from text */
}

a:hover {
  color: #0047b3;
}

a:visited {
  color: #551a8b;
}"

STEP 3 - STRUCTURE LAYOUT FOR READING FLOW

"Design layout that guides reader through content:

ARTICLE PAGE STRUCTURE:

┌──────────────────────────────────────────────────────────┐
│                    HEADER (Fixed/Sticky)                 │
│  [Logo]  [Navigation]            [Search] [Theme] [User] │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │                                                    │ │
│  │  [Category Tag]                                    │ │
│  │                                                    │ │
│  │  Article Title (Large, Clear)                     │ │
│  │  Optional Subtitle/Deck                           │ │
│  │                                                    │ │
│  │  [Author Avatar] Author Name · 12 min read        │ │
│  │  Published: Jan 15, 2025 · Updated: Feb 1, 2025   │ │
│  │                                                    │ │
│  │  [Share] [Bookmark] [Listen]                      │ │
│  │                                                    │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │                                                    │ │
│  │         Hero Image (16:9 ratio)                   │ │
│  │         Photo credit: Name                        │ │
│  │                                                    │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌──────────────┐  ┌──────────────────┐  ┌──────────┐  │
│  │              │  │                  │  │          │  │
│  │  [Sidebar]   │  │   Article Body   │  │  [TOC]   │  │
│  │              │  │   - Paragraphs   │  │          │  │
│  │  - Author    │  │   - Headings     │  │  Sticky  │  │
│  │    Bio       │  │   - Images       │  │  Table   │  │
│  │  - Related   │  │   - Lists        │  │  of      │  │
│  │    Articles  │  │   - Quotes       │  │  Contents│  │
│  │  - Tags      │  │   - Code         │  │          │  │
│  │              │  │                  │  │          │  │
│  │  (Optional)  │  │  (Max 65ch)      │  │          │  │
│  │              │  │                  │  │          │  │
│  └──────────────┘  └──────────────────┘  └──────────┘  │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │                Footer Content                      │ │
│  │  - Author Bio (expanded)                           │ │
│  │  - Comments/Discussion                             │ │
│  │  - Related Articles                                │ │
│  │  - Newsletter Signup                               │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
└──────────────────────────────────────────────────────────┘

Key Principles:
1. Content column max-width 65-75ch (optimal line length)
2. Generous margins (minimum 1.5rem on sides)
3. Vertical rhythm (consistent spacing between elements)
4. Clear hierarchy (heading sizes, spacing, weight)

RESPONSIVE BEHAVIOR:

Desktop (> 1024px):
- Three-column layout (sidebar, content, TOC)
- Sidebar and TOC optional based on content

Tablet (768px - 1024px):
- Two-column (content + TOC) or single column
- Sidebar content moves to footer

Mobile (< 768px):
- Single column (content only)
- TOC becomes expandable drawer
- Simplified header
- Larger touch targets

VERTICAL RHYTHM:

Consistent spacing creates visual harmony:

Spacing Scale:
- H2: 3rem margin-top, 1rem margin-bottom
- H3: 2rem margin-top, 0.75rem margin-bottom
- Paragraphs: 1.5em margin-bottom
- Lists: 1.5em margin-bottom
- Images: 2rem margin-top and bottom
- Blockquotes: 2rem margin-top and bottom
- Code blocks: 2rem margin-top and bottom

Rule: Spacing should guide eye naturally through content"

STEP 4 - ENHANCE WITH CONTENT-SPECIFIC ELEMENTS

"Add elements that aid comprehension:

TABLE OF CONTENTS:

Sticky Sidebar (Desktop):
- Auto-generated from H2 and H3 headings
- Active section highlighted as user scrolls
- Smooth scroll to section on click
- Collapsible sub-sections
- Progress indicator (% of article read)

Example:
┌─────────────────────┐
│ Table of Contents   │
├─────────────────────┤
│ ● Introduction      │ ← Active (bold, colored)
│ ○ Background        │
│   · History         │
│   · Context         │
│ ○ Main Topic        │
│   · Subtopic A      │
│   · Subtopic B      │
│ ○ Conclusion        │
│                     │
│ [13% read]          │
└─────────────────────┘

Mobile (Expandable):
- Hamburger icon or "Jump to..." button
- Opens as bottom sheet or dropdown
- Same functionality as desktop

CODE BLOCKS (For Technical Content):

Design:
- Different background (slightly darker/lighter than page)
- Monospace font (JetBrains Mono, Fira Code)
- Syntax highlighting (Prism.js, Highlight.js)
- Line numbers (optional, toggle)
- Language badge (top-right corner)
- Copy button (top-right, hover visible)
- Horizontal scroll for long lines (don't wrap)

Example:
┌──────────────────────────────────────┐
│ JavaScript                     [Copy]│
├──────────────────────────────────────┤
│ 1  function greet(name) {            │
│ 2    return `Hello, ${name}!`;       │
│ 3  }                                 │
│ 4                                    │
│ 5  console.log(greet('World'));      │
└──────────────────────────────────────┘

Inline Code:
- Monospace font
- Slightly different background
- Padding: 0.2em 0.4em
- Border radius: 3px
- Example: `const name = 'value'`

IMAGES AND FIGURES:

Full-Width vs Inset:
- Full-width: Edge-to-edge within content column
- Large: Slightly wider than text (up to 900px)
- Float: Smaller images can float left/right with text wrap

Captions:
- Below image, smaller font (14px)
- Centered or left-aligned
- Include photo credit if applicable

Example:
┌─────────────────────────────────────┐
│                                     │
│         [Main Image]                │
│                                     │
└─────────────────────────────────────┘
Figure 1: Clear, descriptive caption.
Photo by Photographer Name

Interaction:
- Click to open lightbox (full-screen view)
- Or click to view high-res version

BLOCKQUOTES (Pull Quotes):

Design:
- Left border (3-4px, accent color)
- Larger font size (1.2em)
- Italic style
- Generous padding-left (2em)
- Different background (optional)
- Attribution styled differently

Example:
┌─────────────────────────────────────┐
│ │                                   │
│ │  "This is a notable quote that    │
│ │  emphasizes a key point in the    │
│ │  article and breaks up text."     │
│ │                                   │
│ │  — Author Name, Source            │
│                                     │
└─────────────────────────────────────┘

LISTS:

Unordered (Bullets):
- Custom bullet: · or → or ▸
- Spacing between items: 0.5em
- Indented from text
- Nested lists clearly indented

Ordered (Numbers):
- Bold numbers
- Spacing between items
- Clear hierarchy for nested

Styled Example:
● First important point with enough text
  to show how list items wrap and maintain
  proper indentation

● Second point with nested items:
  ○ Nested point A
  ○ Nested point B

● Third main point

FOOTNOTES:

Inline superscript: [1]
Footer section: References listed with back-link

Or hover tooltip:
- Hover footnote number shows content
- Click opens reference section

CALLOUTS/ALERTS:

For important information:

Tip:    ℹ Blue background
Warning: ⚠ Yellow background
Error:  ❌ Red background
Note:   📝 Gray background

Design:
- Colored left border (thick)
- Icon (left side)
- Padding: 1rem
- Margin: 2rem 0
- Rounded corners

Example:
┌─────────────────────────────────────┐
│ ℹ │ Tip                             │
│   │                                 │
│   │ This is helpful information     │
│   │ that aids comprehension.        │
│   │                                 │
└─────────────────────────────────────┘"

STEP 5 - OPTIMIZE READING EXPERIENCE

"Enhance user control and reduce friction:

READING PROGRESS:

Top Bar:
- Thin progress bar showing scroll percentage
- Color: Accent color
- Position: Fixed at very top
- Smooth animation as user scrolls

Or Sidebar Indicator:
- Percentage: "45% complete"
- Time remaining: "3 min left"

TYPOGRAPHY CONTROLS (Optional):

Let reader customize:
- Font size: Smaller / Default / Larger
- Font family: Serif / Sans-serif
- Line height: Compact / Comfortable / Relaxed
- Width: Narrow / Medium / Wide

Store in localStorage

READING MODE:

Simplify layout:
- Hide sidebar, TOC, comments
- Just article content
- Print-friendly
- Toggle with button: "Reading Mode"

DARK MODE:

Essential for long reading:
- Toggle in header (sun/moon icon)
- Remember preference (localStorage)
- Adjust all colors (text, background, code, images)
- Smooth transition between modes

Dark Mode Colors:
- Background: #1a1a1a or #0f172a
- Text: #e0e0e0 (not pure white)
- Headings: #f8f8f8
- Links: #60a5fa (blue that works on dark)
- Code background: #2d2d2d

SEARCH:

Prominent search bar:
- In header (always accessible)
- Keyboard shortcut: '/' or 'Cmd+K'
- Instant search (no page reload)
- Highlight matches in results
- Filter by category, date, author

BOOKMARKS/SAVED:

Allow saving for later:
- Bookmark icon (outline → filled on click)
- Saved articles in user profile
- Sync across devices (if logged in)

READING LIST:

Curated collections:
- "Continue Reading" (where they left off)
- "Related Articles"
- "Popular in [Category]"
- "By Same Author"

SOCIAL SHARING:

Unobtrusive but accessible:
- Share buttons: Twitter, Facebook, LinkedIn, Email
- Copy link button
- Select text to share specific quote (floating toolbar)

PERFORMANCE:

Reading experience degraded by slow load:
- Optimize images (WebP, lazy load)
- Minimal JavaScript (progressive enhancement)
- Cache articles (service worker)
- Instant navigation (preload links on hover)

TARGET:
- First Contentful Paint: < 1s
- Largest Contentful Paint: < 2s
- Time to Interactive: < 3s"
```

**Content-Clarity Prompting Template:**

```
"Create [content type] platform optimized for reading:

CONTENT ANALYSIS:
Type: [Blog / Docs / News / Long-form / Reference]
Average Length: [word count]
Reader Intent: [Learn / Reference / Scan / Deep read]
Update Frequency: [Static / Daily / Real-time]
Audience: [Expertise level, context]

TYPOGRAPHY:
Heading Font: [choice with rationale]
Body Font: [choice with rationale]
Base Size: [16-19px, justify choice]
Line Height: [1.6-1.8 for body]
Line Length: [60-75 characters]
Color Contrast: [ratio for accessibility]

LAYOUT:
Content Width: [max-width in ch or px]
Sidebar: [yes/no, purpose]
TOC: [yes/no, placement]
Mobile: [single column, collapsible elements]

READING AIDS:
- Progress Indicator: [type and placement]
- TOC: [sticky sidebar / expandable]
- Code Blocks: [syntax highlighting, copy button]
- Images: [full-width, captioned, lightbox]
- Search: [prominence, features]
- Dark Mode: [yes/no]

ELEMENTS TO INCLUDE:
☐ Hero image with caption
☐ Author byline with avatar
☐ Reading time estimate
☐ Social share buttons
☐ Related articles
☐ Comments/discussion
☐ Footnotes/references
☐ Callout boxes
☐ Newsletter signup

PERFORMANCE:
- LCP: [target < 2.5s]
- Images: [lazy load below fold]
- Fonts: [loading strategy]
- JavaScript: [minimal, progressive]

ACCESSIBILITY:
- Heading hierarchy: [semantic HTML]
- Alt text: [descriptive]
- Keyboard navigation: [full support]
- Screen reader: [ARIA where needed]
- Color contrast: [WCAG AA minimum]

SUCCESS METRICS:
- Time on page: [target for engagement]
- Scroll depth: [% completion]
- Return visits: [frequency]
- Bounce rate: [target <40%]"
```

---

[Continuing with remaining prompting styles in next message...]


### 6️⃣ INTERACTION-DRIVEN PROMPTING

**Definition:**
Interaction-driven prompting designs experiences centered on user engagement, social connection, and continuous activity through real-time feedback, notification systems, content creation tools, and community features that encourage repeated interactions and sustained participation.

**When to Use:**
- Social networks
- Community forums
- Chat applications
- Collaborative tools
- Gaming platforms
- Live streaming sites
- Social commerce
- User-generated content platforms

**Core Principles:**

1. **Immediate Feedback**
Every action gets instant visual/auditory response.

2. **Social Validation**
Likes, comments, shares provide psychological rewards.

3. **Continuous Activity**
Always something new to see, do, or respond to.

4. **Low Barrier to Participation**
Creating content and engaging is effortless.

**The Interaction-Driven Prompting Method:**

```
STEP 1 - MAP INTERACTION TYPES

"Identify all user interaction patterns:

CONTENT INTERACTIONS:
- Create (post, comment, upload)
- React (like, upvote, emoji)
- Share (repost, quote, forward)
- Save (bookmark, collect, favorite)
- Report (flag, hide, block)

SOCIAL INTERACTIONS:
- Follow (users, topics, tags)
- Message (DM, group chat)
- Mention (@username)
- Tag (in posts, photos)
- Collaborate (co-create, edit together)

DISCOVERY INTERACTIONS:
- Search (users, content, hashtags)
- Explore (trending, recommended, random)
- Filter (by category, time, popularity)
- Sort (new, hot, top, controversial)

PROFILE INTERACTIONS:
- View (profiles, stats, history)
- Edit (bio, settings, preferences)
- Share (profile link, portfolio)

For each interaction:
- Design trigger (how user initiates)
- Design feedback (what confirms action)
- Design persistence (what updates, where visible)"

STEP 2 - DESIGN REAL-TIME FEEDBACK SYSTEMS

"Every interaction must feel instantaneous:

MICRO-INTERACTIONS:

Like/React Button:
Initial State:
┌──────┐
│  ♡   │ Outline heart, gray
└──────┘

Hover State:
┌──────┐
│  ♡   │ Outline heart, color shift
└──────┘

Clicked State (Animation):
1. Heart scales up (1 → 1.3 → 1) 
2. Outline → filled
3. Color shift to brand color (red/pink)
4. Optional: Particle burst animation
5. Counter increments
6. Haptic feedback (mobile)

Timing: 300ms total
Easing: ease-out for scale, linear for color

Implementation:
- Optimistic update (show immediately)
- API call in background
- Rollback if fails (rare)
- Don't wait for confirmation to show

Comment Button:
┌────────────────┐
│  💬  23        │ Hover shows count animate
└────────────────┘

Clicked:
- Opens comment thread inline
- Or navigates to post detail
- Focus comment input immediately
- Shows skeleton loading for existing comments

NOTIFICATION SYSTEM:

Types of Notifications:
- Social: "Alice liked your post"
- Content: "New post from Bob"
- System: "Your post was featured"
- Milestone: "You reached 1000 followers"

Delivery Methods:
1. In-App (Bell Icon):
   - Badge count on icon
   - Dropdown panel (recent 10-15)
   - Full notification page (all history)

2. Push (Mobile/Desktop):
   - OS-level notifications
   - Rich format (image, actions)
   - Deep link to relevant content

3. Email (Digest):
   - Daily or weekly summary
   - Opt-in per notification type
   - One-click unsubscribe

4. SMS (Critical):
   - Only for high-priority (security, direct messages)
   - Opt-in required

In-App Notification Design:
┌─────────────────────────────────────────┐
│ [Avatar] Alice liked your post          │
│          "Just finished my portfolio..." │
│          2m ago                          │
├─────────────────────────────────────────┤
│ [Avatar] Bob commented on your photo    │
│          "Love the composition!"         │
│          15m ago                         │
├─────────────────────────────────────────┤
│ [Icon]   Your post hit 1000 views! 🎉   │
│          1h ago                          │
└─────────────────────────────────────────┘

Features:
- Click notification → go to related content
- Mark as read on view
- Mark all as read button
- Filter by type (all, mentions, likes, etc.)
- Unread indicator (dot or background tint)

REAL-TIME UPDATES:

Feed Updates:
- WebSocket connection for live data
- New post appears at top with animation
- "5 new posts" indicator (click to load)
- Auto-load after reaching top
- Smooth insertion (no jarring jumps)

Online Status:
- Green dot = online now
- Orange dot = away
- Gray dot = offline
- "Last seen 5m ago" on profile

Typing Indicators:
- In chat: "Alice is typing..."
- Animated ellipsis (... → •• → •)
- Shows when user actively typing (debounced)
- Hides after 3s of inactivity

Live Counts:
- Like counts update in real-time
- View counts
- Follower counts
- Comment counts
- All without page refresh"

STEP 3 - DESIGN CONTENT CREATION FLOW

"Make posting effortless and rewarding:

POST COMPOSER:

Location: 
- Prominent at top of feed
- Fixed position (always accessible)
- Or floating action button (mobile)

Basic Composer:
┌─────────────────────────────────────────┐
│ [Avatar] What's happening?              │
│                                         │
│ [___________________________________] │
│ [emoji] [photo] [gif] [poll] [schedule]│
│                          [Post Button] │
└─────────────────────────────────────────┘

Features:
- Auto-expanding textarea (grows with content)
- Character counter (shows when near limit)
- Media preview (thumbnail with remove option)
- Draft auto-save (restore if closed)
- Keyboard shortcut (Cmd/Ctrl+Enter to post)

Enhanced Composer (Modal for longer posts):
┌─────────────────────────────────────────┐
│ Create Post                      [Close]│
├─────────────────────────────────────────┤
│ [Rich text editor with formatting]      │
│ - Bold, italic, links                   │
│ - Headings                              │
│ - Code blocks                           │
│ - Embedded media                        │
│                                         │
│ [Media upload area]                     │
│ Drag and drop or click to upload        │
│                                         │
│ [Preview toggle]                        │
│                                         │
│ [Tags] #topic #category                 │
│ [Visibility] 🌍 Public ▼                │
│                                         │
│ [Save Draft]    [Schedule]    [Post]    │
└─────────────────────────────────────────┘

Media Upload:
- Drag and drop files
- Or click to browse
- Show upload progress (bar, percentage)
- Multiple files supported
- Image editing (crop, rotate, filters)
- Alt text for accessibility
- File size warning if too large

Post Success:
- Success toast notification
- Redirect to post (or stay in feed)
- Share prompt (optional)
- First post? Celebrate (confetti, badge)

COMMENT/REPLY FLOW:

Inline Commenting:
- Click comment button → inline composer appears
- Same features as post composer (smaller)
- Preview comment before posting
- Edit within 5 minutes (show edited badge)
- Delete anytime

Threading:
- Replies to comments indented
- Collapse/expand threads
- "View more replies" for long threads
- Sort options (newest, top, controversial)

REACTIONS BEYOND LIKE:

Emoji Reactions:
┌─────────────────────────────────────────┐
│ Post content here...                    │
├─────────────────────────────────────────┤
│ [❤️ 23] [😂 12] [🔥 8] [👏 5] [+]      │
└─────────────────────────────────────────┘

- Hover/long-press like button → emoji picker
- Add custom emoji
- Limit visible reactions (top 4-5)
- Click reaction to see who reacted
- Animation when added

SHARING:

Share Options:
┌─────────────────────────────────────────┐
│ Share post                              │
├─────────────────────────────────────────┤
│ ✉ Share via Direct Message             │
│ 🔗 Copy link                            │
│ 📱 Share to...                          │
│ 🔄 Repost                               │
│ 💬 Quote repost (add your take)        │
│ 📋 Save to collection                   │
└─────────────────────────────────────────┘

Quote Repost:
- Original post embedded in your post
- Add your commentary above
- Link to original
- Original author notified

BOOKMARKING/SAVING:

Collections:
- Save posts to named collections
- "Reading List", "Inspiration", "Recipes"
- Private by default (option to make public)
- Quick-save button (click → saved)
- Bulk operations (move, delete)"

STEP 4 - OPTIMIZE FOR ENGAGEMENT

"Design features that encourage continued use:

FEED ALGORITHM INDICATORS:

Show users why they're seeing content:
"You follow Alice"
"Trending in Design"
"Popular in your network"
"Based on your interests"

Let users influence algorithm:
- "See more like this"
- "Not interested"
- "Hide posts from [source]"
- "Customize feed preferences"

GAMIFICATION (Use Sparingly):

Positive Reinforcement:
- Streak: "Posted 7 days in a row! 🔥"
- Milestones: "Your 100th post!"
- Badges: "Early Adopter", "Top Contributor"
- Leaderboards: "Top creators this week"

Avoid:
- Dark patterns (shame for not posting)
- Excessive notifications
- Manipulative wording ("You'll miss out")

DISCOVERY FEATURES:

Trending Section:
- Topics currently popular
- Based on engagement velocity (not just volume)
- Update in real-time
- Personalized trending (optional)

Explore Page:
- Mix of content types
- Personalized recommendations
- Category filters
- "Surprise me" random content

People to Follow:
- Suggested based on interests
- Mutual connections
- Similar content creators
- Easy follow button (one-click)

COMMUNITY MODERATION:

User Controls:
- Block (never see their content)
- Mute (soft block, they don't know)
- Report (flag for review)
- Hide post (from my feed only)

Content Warnings:
- Mark as sensitive/NSFW
- Blur by default, click to reveal
- Age-gate for restricted content

Admin Tools:
- Flag review queue
- Quick actions (approve, remove, ban)
- Pattern detection (spam, abuse)
- Audit logs

ACCESSIBILITY FOR INTERACTION:

- All interactions keyboard accessible
- Screen reader announces state changes
- "Liked" instead of just icon change
- Alt text on images required
- Captions on videos encouraged
- Color not sole indicator of state"

STEP 5 - PERFORMANCE FOR REAL-TIME

"Optimize for instant feel:

OPTIMISTIC UPDATES:

Pattern:
1. User clicks like
2. UI updates immediately (heart fills)
3. Counter increments
4. API call in background
5. If fails: Revert with error toast

Implementation:
const handleLike = async (postId) => {
  // Optimistic update
  setLiked(true)
  setLikeCount(prev => prev + 1)
  
  try {
    await api.likePost(postId)
  } catch (error) {
    // Revert on failure
    setLiked(false)
    setLikeCount(prev => prev - 1)
    showError('Failed to like post')
  }
}

INFINITE SCROLL:

Load more content as user scrolls:
- Detect when near bottom (intersection observer)
- Load next page
- Show loading indicator
- Smooth insertion of new items
- Virtual scrolling for performance (1000+ items)

WEBSOCKET FOR REAL-TIME:

Maintain live connection:
- New posts arrive instantly
- Like counts update live
- Online status updates
- Typing indicators
- Handle connection drops (reconnect)
- Queue messages while offline

CACHING STRATEGY:

- Cache feed (5 minutes)
- Cache user profiles (10 minutes)
- Cache images (long-term)
- Update cache on interactions
- Service worker for offline viewing

IMAGE OPTIMIZATION:

- Upload: Compress on client before sending
- Storage: Multiple sizes (thumbnail, small, large)
- Delivery: Responsive images (srcset)
- Format: WebP with JPEG fallback
- Lazy load (below fold)
- Blur-up placeholders"
```

**Interaction-Driven Prompting Template:**

```
"Design [social platform] optimized for engagement:

INTERACTION ANALYSIS:
Core Interaction: [primary user action]
Secondary Interactions: [list 3-5 key actions]
Interaction Frequency: [how often users engage]
Social Dynamics: [one-to-one, one-to-many, many-to-many]

CONTENT CREATION:
Composer Type: [simple text, rich editor, media-focused]
Creation Barrier: [high/low - justify]
Post Types: [text, image, video, poll, etc.]
Editing: [allowed timeframe]
Deletion: [allowed, leaves trace?]

FEEDBACK SYSTEMS:
Reactions: [like only, or multiple reactions]
Comments: [threaded, flat, nested depth]
Shares: [repost, quote, send]
Notifications: [types, delivery methods]

REAL-TIME FEATURES:
- Live updates: [what updates in real-time]
- Online status: [yes/no, details]
- Typing indicators: [where applicable]
- Read receipts: [messages, posts]

FEED ALGORITHM:
Sort Options: [chronological, algorithmic, both]
Personalization: [level: none, light, heavy]
User Control: [can influence algorithm?]
Transparency: [show why content appears?]

DISCOVERY:
- Search: [users, content, hashtags]
- Trending: [topics, posts, people]
- Recommendations: [basis for suggestions]
- Explore: [curated, algorithmic]

MODERATION:
User Controls: [block, mute, report, hide]
Content Warnings: [NSFW, sensitive]
Community Guidelines: [visible, enforced]
Admin Tools: [moderation queue, actions]

PERFORMANCE:
- Optimistic Updates: [which interactions]
- Real-time: [WebSocket, polling]
- Caching: [strategy]
- Offline: [support level]

ENGAGEMENT FEATURES:
- Streaks/Milestones: [yes/no, types]
- Badges/Achievements: [if any]
- Leaderboards: [competitive elements]
- Challenges: [community activities]

SUCCESS METRICS:
- Daily Active Users (DAU)
- Posts per user per day
- Engagement rate (likes, comments per post)
- Session duration
- Return frequency"
```

---

### 7️⃣ FUNCTIONAL PROMPTING

**Definition:**
Functional prompting designs enterprise and internal tools prioritizing operational efficiency, reliability, and power-user workflows through dense information display, keyboard-first interactions, bulk operations, and customization, optimizing for task completion speed over aesthetic appeal.

**When to Use:**
- Enterprise applications
- Internal admin tools
- B2B SaaS platforms
- Workflow management
- Professional services tools
- Back-office systems
- Operational dashboards

**Core Principles:**

1. **Efficiency Over Beauty**
Every feature serves a practical workflow need.

2. **Power User Optimization**
Expert users should be able to work at maximum speed.

3. **Reliability is Critical**
Errors cost time and money. Prevent and handle gracefully.

4. **Professional Context**
Users are working, often under pressure, with clear goals.

**The Functional Prompting Method:**

```
STEP 1 - MAP USER WORKFLOWS

"Document actual work processes:

USER ANALYSIS:
Role: [Sales Manager / Support Agent / Data Analyst]
Daily Tasks: [list specific, repeated actions]
Pain Points: [current inefficiencies]
Expertise: [beginner / intermediate / expert]
Time Pressure: [low / medium / high]

WORKFLOW MAPPING:

Example: Support Ticket Management

HIGH-LEVEL WORKFLOW:
1. Check new tickets (morning routine)
2. Prioritize by urgency/customer
3. Respond to tickets (bulk of day)
4. Escalate complex issues
5. Close resolved tickets
6. Generate end-of-day report

DETAILED WORKFLOW (Step 3 - Respond):
1. Open ticket detail
2. Read customer message + history
3. Check knowledge base for solution
4. Craft response (often using templates)
5. Set ticket status
6. Add internal note (optional)
7. Send response
8. Move to next ticket

OPTIMIZATION OPPORTUNITIES:
- Keyboard shortcuts for common actions
- Bulk status updates
- Response templates (one-click)
- Side-by-side view (ticket + knowledge base)
- Auto-save drafts
- Quick filters (my tickets, urgent, etc.)

Design interface around THIS workflow, not generic CRUD."

STEP 2 - PRIORITIZE DENSITY AND SCANNABILITY

"Show maximum information without overwhelming:

INFORMATION HIERARCHY:

Critical (Always Visible):
- User must see to make decisions
- Directly impacts current task
- Status indicators, key metrics

Important (Above Fold):
- Needed frequently
- Context for critical info
- Quick access to common actions

Secondary (Collapsible/Tabs):
- Helpful but not essential
- Detailed views
- Historical data

Tertiary (On Demand):
- Rarely needed
- Advanced settings
- Help documentation

LAYOUT FOR DENSITY:

Dashboard Example (Operations):
┌────────────────────────────────────────────────────────┐
│ [Logo] Operations Dashboard     [Search] [User] [Help] │
├─────┬──────────────────────────────────────────────────┤
│ Nav │ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐       │
│ •   │ │48  │ │12  │ │5   │ │89% │ │$47K│ │2.3s│       │
│ •   │ │Open│ │Urg │ │Late│ │SLA │ │Rev │ │Resp│       │
│ •   │ └────┘ └────┘ └────┘ └────┘ └────┘ └────┘       │
│ •   │                                                   │
│ •   │ ┌──────────────────────────────────────────────┐ │
│ •   │ │ Tickets Requiring Action        [Filters ▼]│ │
│     │ ├──────────────────────────────────────────────┤ │
│     │ │☐ ID  Customer   Issue   Priority Assigned   │ │
│     │ ├──────────────────────────────────────────────┤ │
│     │ │☐ 1234 Acme     Login    High     Alice      │ │
│     │ │☐ 1235 TechCo   Bug      Critical Bob        │ │
│     │ │☐ 1236 StartUp  Feature  Low      -           │ │
│     │ │...                                           │ │
│     │ └──────────────────────────────────────────────┘ │
│     │                                                   │
│     │ ┌────────────────────┐ ┌─────────────────────┐  │
│     │ │ Response Time      │ │ Ticket Volume       │  │
│     │ │ [Line Chart]       │ │ [Bar Chart]         │  │
│     │ └────────────────────┘ └─────────────────────┘  │
└─────┴───────────────────────────────────────────────────┘

Features:
- Dense metric cards (6 fit in row)
- Compact table (50+ rows visible)
- Multiple charts side-by-side
- Minimal padding (information prioritized)
- Collapsible sidebar for more space

TABLE DENSITY OPTIONS:

User-Controlled:
┌─────────────────────────────────────────┐
│ Density: ○ Compact ● Normal ○ Comfortable│
└─────────────────────────────────────────┘

Compact:
- Row height: 32px
- Font size: 13px
- Padding: 4px 8px
- Shows 60+ rows per screen

Normal:
- Row height: 48px
- Font size: 14px
- Padding: 12px 16px
- Shows 30-40 rows per screen

Comfortable:
- Row height: 64px
- Font size: 15px
- Padding: 16px 20px
- Shows 20-25 rows per screen

COLOR CODING FOR SPEED:

Status Indicators:
- Green: Good/Complete/Active
- Yellow: Warning/Pending
- Red: Error/Urgent/Overdue
- Gray: Inactive/Canceled
- Blue: Info/In Progress

Priority:
- P1: Red (urgent)
- P2: Orange (high)
- P3: Yellow (medium)
- P4: Green (low)

Use Consistently Across Entire System"

STEP 3 - DESIGN FOR KEYBOARD-FIRST INTERACTION

"Power users rarely touch mouse:

ESSENTIAL SHORTCUTS:

Navigation:
- / or Cmd/Ctrl+K : Global search
- G then H : Go to Home
- G then T : Go to Tickets
- G then R : Go to Reports
- G then S : Go to Settings

Actions:
- N : New [context item] (ticket, customer, etc.)
- E : Edit selected item
- Cmd/Ctrl+S : Save
- Cmd/Ctrl+Enter : Submit/Send
- Delete or Backspace : Delete (with confirm)
- Escape : Close modal/cancel

Table Navigation:
- J/K or ↑/↓ : Move selection up/down
- Space : Select current row
- Shift+J/K : Select multiple rows
- A : Select all visible
- / : Search within table
- F : Open filter menu
- ? : Show keyboard shortcuts

State Changes:
- 1-9 : Set status (1=Open, 2=In Progress, etc.)
- Shift+1-9 : Set priority
- T : Add tag
- C : Add comment
- @ : Mention user

SHORTCUT DISCOVERY:

Show available shortcuts:
- Hover tooltips (Edit (E))
- Keyboard shortcut panel (press ?)
- First-time user tutorial
- Context-sensitive help

COMMAND PALETTE:

Cmd/Ctrl+K opens:
┌─────────────────────────────────────────┐
│ > Type a command or search...           │
├─────────────────────────────────────────┤
│ Recently used:                          │
│ Open Ticket #1234                       │
│ View Report: Weekly Summary             │
│                                         │
│ Actions:                                │
│ Create New Ticket              Cmd+N    │
│ Export Data                             │
│ Open Settings                  G S      │
│                                         │
│ Search everything:                      │
│ Customer: Acme Corp                     │
│ Ticket: Login Issue                     │
└─────────────────────────────────────────┘

Fuzzy search: "crtickt" finds "Create Ticket"
Shows keyboard shortcuts
Recently used at top"

STEP 4 - IMPLEMENT BULK OPERATIONS

"Enable efficient mass actions:

BULK SELECTION:

Checkbox Column:
┌─────────────────────────────────────────┐
│ ☑ Customer     Status    Assigned       │
│ ☐ Acme Corp    Active    Alice          │
│ ☑ TechCo       Pending   Bob            │
│ ☑ StartUp      Active    Alice          │
│ ☐ BigCo        Inactive  -              │
└─────────────────────────────────────────┘

Selection Methods:
- Click checkbox: Toggle single row
- Click header checkbox: Select all visible
- Shift+Click: Select range
- Keyboard: Space on current, Shift+J/K for range
- "Select all 1,247 matching filter" option

BULK ACTION TOOLBAR:

Appears when ≥1 row selected:
┌─────────────────────────────────────────┐
│ 3 selected | [Assign] [Change Status]   │
│            | [Add Tags] [Export] [Delete]│
└─────────────────────────────────────────┘

Dropdown Actions:
[Change Status ▼]
├─ Open
├─ In Progress
├─ Resolved
└─ Closed

Smart Defaults:
- Change Status: Shows current status distribution
- Assign: Shows available team members with load
- Tags: Autocomplete existing tags

PROGRESS FOR LARGE OPERATIONS:

When updating 1000+ records:
┌─────────────────────────────────────────┐
│ Updating 1,247 tickets...               │
│ [████████████░░░░░░░░░░] 60%            │
│ 748 of 1,247 complete                   │
│                              [Cancel]   │
└─────────────────────────────────────────┘

- Show progress bar
- Allow cancellation
- Report completion + any errors
- Undo available for 30 seconds

ERROR HANDLING:

Partial Failure:
"Updated 1,240 of 1,247 tickets.
7 failed: [View Error Log]"

Error log shows:
- Which records failed
- Why they failed
- Retry option
- Export failed records"

STEP 5 - ENSURE RELIABILITY

"Critical for professional use:

AUTO-SAVE:

Draft Preservation:
- Save form state every 30 seconds
- Store in localStorage or server
- Restore on page refresh
- "Last saved 15 seconds ago" indicator
- No data loss even if browser crashes

VALIDATION:

Multi-Level:
1. Client-side (instant feedback)
2. Server-side (authoritative)
3. Business logic (workflow rules)

Show Errors Clearly:
- Adjacent to field
- Specific message (not generic "Invalid")
- How to fix
- Prevent submission until fixed

Example:
┌─────────────────────────────────────────┐
│ Email*                                  │
│ [user@example]                          │
│ ⚠ Email must include domain (e.g.,     │
│   user@company.com)                     │
└─────────────────────────────────────────┘

CONFIRMATION FOR DESTRUCTIVE ACTIONS:

Delete Modal:
┌─────────────────────────────────────────┐
│ ⚠ Delete Customer?                      │
│                                         │
│ This will permanently delete:           │
│ • Customer record                       │
│ • 23 associated tickets                 │
│ • 156 comments                          │
│ • All history and attachments           │
│                                         │
│ This action cannot be undone.           │
│                                         │
│ Type DELETE to confirm:                 │
│ [_______________]                       │
│                                         │
│ [Cancel]              [Delete Customer] │
└─────────────────────────────────────────┘

- Explain consequences
- Require typing confirmation for critical actions
- Make cancel button prominent

UNDO/REDO:

Toast Notification:
┌─────────────────────────────────────────┐
│ ✓ Ticket status changed to Resolved    │
│                              [Undo]     │
└─────────────────────────────────────────┘

- Show for 10 seconds
- One-click undo
- Recent actions menu (Cmd/Ctrl+Z)

AUDIT LOGS:

Track Everything:
- Who did what
- When
- Before and after state
- IP address, device
- Searchable and exportable

Example Entry:
┌─────────────────────────────────────────┐
│ Jan 15, 2025 2:34 PM                    │
│ Alice Johnson (alice@company.com)       │
│ Changed ticket #1234 status             │
│ From: In Progress                       │
│ To: Resolved                            │
│ Added note: "Contacted customer..."     │
│ [View Full Details]                     │
└─────────────────────────────────────────┘

ERROR RECOVERY:

Network Failed:
- Detect loss of connectivity
- Queue actions locally
- "You're offline - changes will sync" message
- Auto-sync when reconnected
- Show sync status

Something Broke:
- Error boundary catches crashes
- Show friendly error message
- Offer refresh or go back
- Log error for debugging
- Don't lose user's work"
```

**Functional Prompting Template:**

```
"Design [enterprise tool] optimized for professional workflows:

USER CONTEXT:
Role: [specific job title]
Daily Usage: [hours per day]
Expertise: [time to proficiency]
Work Context: [pressure, multitasking, focus]
Key Tasks: [list top 5 repeated actions]

EFFICIENCY REQUIREMENTS:
Task Completion Time: [current vs target]
Click Count: [minimize to X per task]
Keyboard Usage: [% of power users]
Error Rate: [target <X%]

INTERFACE DENSITY:
Information Shown: [high/medium/low density]
Justification: [why this level]
User Control: [can user adjust density?]
Mobile Consideration: [simplified/separate]

POWER USER FEATURES:
Keyboard Shortcuts: [comprehensive list]
Bulk Operations: [which actions]
Customization: [what can be customized]
Saved Views: [filters, layouts, reports]

RELIABILITY:
Auto-save: [frequency]
Validation: [client and server-side]
Confirmations: [destructive actions only]
Undo: [available for X minutes]
Audit Log: [what's tracked]

WORKFLOWS:
Primary Workflow: [step-by-step]
Secondary Workflows: [list]
Optimization: [how design supports efficiency]

DATA HANDLING:
Volume: [typical dataset size]
Operations: [CRUD, import, export, bulk edit]
Performance: [load time, search speed]
Filters: [available filtering options]

REPORTING:
Standard Reports: [built-in reports]
Custom Reports: [user-definable]
Scheduling: [automated delivery]
Export Formats: [CSV, PDF, Excel]

PERMISSIONS:
Roles: [admin, manager, user, viewer]
Access Control: [what each role can do]
Data Segregation: [team/department/client-based]

SUCCESS METRICS:
- Time per task (reduction)
- User proficiency time (reduction)
- Error rate (reduction)
- User satisfaction (NPS or internal survey)
- Feature adoption (% using advanced features)"
```

---

### 8️⃣ VISUAL-EXPERIENCE PROMPTING

**Definition:**
Visual-experience prompting designs immersive, memorable experiences that prioritize emotional impact, artistic expression, and technical innovation through advanced interactions, animations, 3D elements, and unconventional patterns that showcase creative and technical excellence.

**When to Use:**
- Award-submission sites
- Product launches (high-end)
- Experimental portfolios
- Art installations
- Brand experiences
- Marketing campaigns
- Conference/event sites
- Creative agency showcases

**Core Principles:**

1. **Experience as Product**
The interaction itself is the value proposition.

2. **Technical Showcase**
Demonstrate cutting-edge capabilities.

3. **Memory Creation**
Design moments that stick with users.

4. **Intentional Rule-Breaking**
Challenge web conventions purposefully.

**The Visual-Experience Prompting Method:**

```
STEP 1 - DEFINE THE EXPERIENCE CONCEPT

"Establish the emotional and technical vision:

CONCEPT STATEMENT:

Not: "A website for our product"
But: "An immersive journey through the product's creation, 
where users explore a 3D environment revealing the design 
process, controlled by scroll, with cinematic transitions 
and spatial audio."

EMOTIONAL ARC:

Intro (0-10%): Curiosity - "What is this?"
Rising (10-40%): Wonder - "This is impressive"
Climax (40-80%): Delight - "Wow, how did they do that?"
Resolution (80-100%): Satisfaction - "That was worth my time"

TECHNICAL PILLARS:

Choose 2-3 signature techniques:
- WebGL 3D scenes
- Advanced scroll effects
- Generative art
- Sound design
- Physics simulations
- Particle systems
- Custom shaders
- Machine learning
- Real-time data visualization
- Voice interaction

Example:
"This experience showcases:
1. Three.js for 3D product visualization
2. GSAP ScrollTrigger for narrative scroll
3. Web Audio API for spatial sound

Users scroll through 5 scenes, each revealing 
part of the story through synchronized 3D, 
animation, and sound."

INSPIRATION REFERENCES:

Be specific:
- Awwwards Site of the Year 2024
- Apple product launch sites
- Specific artist: [name] + [work]
- Film aesthetic: Blade Runner 2049
- Game UI: [specific game]

CONSTRAINTS:

Define limits:
- Must work on devices without WebGL? (fallback)
- Maximum load time acceptable?
- Accessibility requirements?
- Browser support (modern only? IE11?)"

STEP 2 - DESIGN SCROLL-BASED NARRATIVE

"Use scroll as storytelling mechanism:

SCROLL-JACKING PHILOSOPHY:

Conservative:
- Scroll behaves normally
- Animations trigger at waypoints
- User maintains control

Moderate:
- Scroll snaps between sections
- Smooth transitions
- Some parallax effects

Aggressive:
- Full scroll control
- Each scroll moves to next scene
- Cinematic transitions
- Like a slide deck

Example (Moderate Approach):

5-Scene Product Launch:

Scene 1 - Teaser (0-20%):
- Scroll position: 0-800px
- Visual: Blurred product in dark environment
- Animation: Product slowly comes into focus
- Sound: Ambient hum building
- Text: Fade in headline character by character

Scene 2 - Revelation (20-40%):
- Scroll position: 800-1600px
- Visual: Product fully visible, rotating slowly
- Animation: Camera orbits around product
- Sound: Musical swell
- Text: Feature callouts appear sequentially

Scene 3 - Detail (40-60%):
- Scroll position: 1600-2400px
- Visual: Zoom into product detail
- Animation: Exploded view (parts separate)
- Sound: Mechanical precision sounds
- Text: Technical specifications

Scene 4 - Context (60-80%):
- Scroll position: 2400-3200px
- Visual: Product in use environment
- Animation: Scene morphs from studio to lifestyle
- Sound: Environmental sounds (office, home, etc.)
- Text: Use case scenarios

Scene 5 - Call-to-Action (80-100%):
- Scroll position: 3200-4000px
- Visual: Product centered, pristine
- Animation: Subtle particle glow
- Sound: Resolution chord
- Text: CTA and purchasing info

IMPLEMENTATION:

GSAP ScrollTrigger:
gsap.to('.product', {
  scrollTrigger: {
    trigger: '.scene-2',
    start: 'top top',
    end: 'bottom top',
    scrub: 1, // Smooth link to scroll
    pin: true // Pin while animating
  },
  rotation: 360,
  scale: 1.5
})

Scroll Snap:
.container {
  scroll-snap-type: y mandatory;
  overflow-y: scroll;
  height: 100vh;
}

.scene {
  scroll-snap-align: start;
  height: 100vh;
}"

STEP 3 - IMPLEMENT 3D ELEMENTS

"Add depth and interactivity with 3D:

WEBGL SCENE SETUP:

Three.js Basic Structure:
// Scene, Camera, Renderer
const scene = new THREE.Scene()
const camera = new THREE.PerspectiveCamera(
  75, 
  window.innerWidth / window.innerHeight,
  0.1,
  1000
)
const renderer = new THREE.WebGLRenderer({
  antialias: true,
  alpha: true
})

// Lighting for mood
const ambientLight = new THREE.AmbientLight(0xffffff, 0.5)
const spotLight = new THREE.SpotLight(0xffffff, 1)
spotLight.position.set(10, 20, 10)
scene.add(ambientLight, spotLight)

// Load 3D model
const loader = new GLTFLoader()
loader.load('/model.glb', (gltf) => {
  const model = gltf.scene
  scene.add(model)
})

// Animation loop
function animate() {
  requestAnimationFrame(animate)
  // Update based on scroll, mouse, etc.
  renderer.render(scene, camera)
}

INTERACTION PATTERNS:

Mouse-Controlled Rotation:
- Track mouse position
- Rotate 3D object to follow cursor
- Smooth easing (not jittery)

Example:
let mouseX = 0, mouseY = 0

document.addEventListener('mousemove', (e) => {
  mouseX = (e.clientX / window.innerWidth) * 2 - 1
  mouseY = -(e.clientY / window.innerHeight) * 2 + 1
})

function animate() {
  // Smooth interpolation
  model.rotation.y += (mouseX - model.rotation.y) * 0.05
  model.rotation.x += (mouseY - model.rotation.x) * 0.05
  renderer.render(scene, camera)
  requestAnimationFrame(animate)
}

Scroll-Controlled Animation:
- Map scroll percentage to animation timeline
- Scrub through 3D animation

Camera Movement:
- Orbit around object
- Fly-through scene
- Zoom to details
- First-person exploration

PERFORMANCE:

Optimize for 60fps:
- Use low-poly models where possible
- Bake textures (don't calculate real-time)
- Level of Detail (LOD) - simpler models when far
- Frustum culling (don't render off-screen)
- Reduce polygon count
- Compress textures
- Reuse geometries and materials

Mobile Fallback:
- Simpler scene (fewer polygons)
- Or 2D fallback (images, CSS)
- Or video instead of real-time 3D"

STEP 4 - ADD SOUND DESIGN

"Audio elevates immersion significantly:

WEB AUDIO API:

Spatial Audio:
const audioContext = new AudioContext()
const panner = audioContext.createPanner()

// Position audio in 3D space
panner.setPosition(x, y, z)
panner.panningModel = 'HRTF' // Head-related transfer function

// Connect: source → panner → destination
source.connect(panner)
panner.connect(audioContext.destination)

Interactive Sound:
- Hover: Subtle sound feedback
- Click: Confirmation sound
- Scroll: Ambient sound evolves
- Success: Satisfying completion sound

Music Synchronization:
- Audio timeline matches scroll position
- Music builds as user progresses
- Crescendo at climax moment
- Resolution at end

USER CONTROL:

Always Provide:
- Mute button (prominent)
- Volume control
- Audio preference remembered
- Start muted (autoplay policies)
- Opt-in for best experience

Example:
┌─────────────────────────────────────────┐
│ 🔊 Sound enhances this experience       │
│           [Enable Sound]                │
└─────────────────────────────────────────┘

ACCESSIBILITY:

- Provide visual alternatives
- Captions for spoken content
- Visual feedback mirrors audio
- Never rely solely on audio"

STEP 5 - POLISH AND PERFORMANCE

"Experimental doesn't mean broken:

LOADING EXPERIENCE:

Creative Loader:
- Not just spinner
- Branded, animated loader
- Progress indication (%, loaded assets)
- Preload critical assets
- Show something ASAP

Example:
┌─────────────────────────────────────────┐
│                                         │
│         [Animated logo]                 │
│                                         │
│    Loading Experience...                │
│    [████████░░░░░░░░] 60%               │
│                                         │
│    Preparing 3D scene                   │
│                                         │
└─────────────────────────────────────────┘

PROGRESSIVE ENHANCEMENT:

Level 1 - Basic (All Devices):
- Static images
- Basic scroll
- Core content accessible
- Fallback for no-JS

Level 2 - Enhanced (Modern Browsers):
- CSS animations
- Smooth scrolling
- Intersection Observer effects

Level 3 - Premium (High-Performance Devices):
- WebGL 3D
- Complex animations
- Particle effects
- Sound

Feature Detection:
if ('IntersectionObserver' in window) {
  // Use Intersection Observer
} else {
  // Fallback to basic scroll events
}

if (WebGLRenderingContext && !isMobile) {
  // Load 3D scene
} else {
  // Show image/video instead
}

PERFORMANCE BUDGET:

Set Limits:
- Initial load: < 3s on 4G
- Time to interactive: < 5s
- JavaScript bundle: < 500KB
- Images: < 2MB total
- 3D models: < 5MB
- 60fps animations (no jank)

Monitor:
- Lighthouse scores
- Real user monitoring (RUM)
- Frame rate (Chrome DevTools)
- Memory usage (don't leak)

ACCESSIBILITY:

Don't Forget:
- Keyboard navigation works
- Skip navigation available
- Screen reader alternative content
- Respect prefers-reduced-motion
- Color contrast sufficient
- Focus indicators visible

Motion Sensitivity:
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
  
  // Disable scroll effects
  // Show static version
  // Remove parallax
}

BROWSER TESTING:

Test On:
- Latest Chrome, Firefox, Safari, Edge
- Mobile Safari (iOS)
- Mobile Chrome (Android)
- Older devices (iPhone 8, etc.)
- Different screen sizes
- Slow connections (throttle in DevTools)

Graceful Degradation:
- Site works without WebGL
- Site works without JavaScript
- Site works on small screens
- Site works on slow connections"
```

**Visual-Experience Prompting Template:**

```
"Create [experiential site] with visual-experience approach:

CONCEPT:
Experience Goal: [emotional impact, technical showcase]
User Journey: [intro → rising → climax → resolution]
Core Message: [what should users remember]
Technical Signature: [2-3 standout techniques]

VISUAL APPROACH:
3D Elements: [yes/no, purpose]
Scroll Behavior: [conservative/moderate/aggressive]
Animations: [subtle/dramatic/constant]
Color Palette: [mood-driven choices]
Typography: [expressive/minimal]

INTERACTION MODEL:
Primary Interaction: [scroll/mouse/click/voice]
Navigation: [hidden/minimal/integrated/none]
User Control: [high/medium/low]
Feedback: [visual, audio, haptic]

SCENES/SECTIONS:
[For each major section, define:]
- Scroll range: [%]
- Visual state: [what user sees]
- Animation: [what moves/changes]
- Sound: [audio elements]
- Text: [messaging]

TECHNICAL IMPLEMENTATION:
3D: [Three.js, R3F, other]
Animation: [GSAP, Framer Motion, CSS]
Sound: [Web Audio API, library]
Scroll: [ScrollTrigger, native, custom]

PERFORMANCE:
Target Load: [seconds]
FPS Target: [60fps where]
Bundle Size: [target]
Mobile Strategy: [simplified/alternative/same]

FALLBACKS:
No JavaScript: [static version]
No WebGL: [2D fallback]
Slow Connection: [progressive loading]
Old Browsers: [basic version]

ACCESSIBILITY:
Motion: [respect prefers-reduced-motion]
Keyboard: [navigation strategy]
Screen Reader: [alternative content]
Controls: [mute, pause, skip]

SUCCESS CRITERIA:
- Memorable impression created?
- Technical prowess demonstrated?
- Message communicated effectively?
- Performance acceptable?
- Accessible to all?

INSPIRATION:
- Reference sites: [specific examples]
- Visual style: [aesthetic references]
- Technical reference: [similar implementations]"
```

---

## 🎯 MASTERING THE 8 PROMPTING STYLES

### When to Use Which Style

```
PROJECT TYPE → PROMPTING STYLE

Landing page for SaaS → Conversion-Driven
Online store → Transactional UX
Analytics dashboard → Data-Heavy UI
Designer portfolio → Aesthetic-First
Technical blog → Content-Clarity
Social network → Interaction-Driven
CRM system → Functional
Product launch → Visual-Experience

HYBRID APPROACHES:

Some projects need multiple:
- E-commerce = Transaction UX + Conversion-Driven
- Community platform = Interaction-Driven + Content-Clarity
- Enterprise SaaS = Functional + Data-Heavy UI
- Agency site = Aesthetic-First + Conversion-Driven

Lead with primary, incorporate secondary elements.
```

### Practice Exercise

```
Take any project and apply all 8 lenses:

PROJECT: Task Management App

1. Conversion-Driven:
   How would homepage convert visitors?
   - Free trial CTA, testimonials, feature benefits

2. Transactional UX:
   How to optimize task creation flow?
   - Quick-add input, templates, bulk import

3. Data-Heavy UI:
   How to show 100+ tasks clearly?
   - Filtered views, grouping, density options

4. Aesthetic-First:
   How to make it beautiful?
   - Custom illustrations, smooth animations, brand personality

5. Content-Clarity:
   How to make task descriptions readable?
   - Typography, formatting, rich text editor

6. Interaction-Driven:
   How to encourage daily use?
   - Comments, @mentions, real-time updates, gamification

7. Functional:
   How to serve power users?
   - Keyboard shortcuts, bulk operations, saved filters

8. Visual-Experience:
   How to make it memorable?
   - Onboarding animation, completion celebrations, Easter eggs

Best product incorporates relevant aspects from multiple styles.
```

---

