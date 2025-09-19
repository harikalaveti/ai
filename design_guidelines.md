# Dwarka Temple Management Platform - Design Guidelines

## Design Approach
**Reference-Based Approach**: Drawing inspiration from spiritual/heritage sites like Airbnb (for booking flows), modern temple websites, and government heritage platforms. The design should honor traditional Indian aesthetics while maintaining modern usability for a diverse user base spanning elderly devotees to tech-savvy pilgrims.

## Core Design Elements

### A. Color Palette
**Light Mode:**
- Primary: 27 85% 35% (Deep saffron/temple orange)
- Secondary: 45 75% 25% (Sacred gold accent)
- Background: 45 20% 96% (Warm off-white)
- Text: 30 15% 15% (Dark brown)

**Dark Mode:**
- Primary: 27 70% 55% (Lighter saffron)
- Secondary: 45 60% 70% (Muted gold)
- Background: 25 25% 8% (Deep temple brown)
- Text: 45 20% 90% (Warm off-white)

### B. Typography
- **Primary Font**: Inter (Google Fonts) - Clean, multilingual support
- **Accent Font**: Poppins (Google Fonts) - For headings and temple names
- **Hierarchy**: 
  - Hero: 48px bold Poppins
  - Section Headers: 32px semibold Poppins
  - Body: 16px regular Inter
  - Captions: 14px medium Inter

### C. Layout System
**Tailwind Spacing**: Use consistent units of 2, 4, 8, 12, 16 for all spacing
- Micro spacing: p-2, m-2
- Component spacing: p-4, gap-4
- Section spacing: py-8, my-8
- Large sections: py-12, my-16

### D. Component Library

**Core Components:**
- **Cards**: Elevated with subtle shadows, rounded corners (rounded-lg)
- **Buttons**: Primary (saffron), Secondary (outline with gold), CTA (gradient)
- **Navigation**: Sticky header with temple logo, breadcrumb trails
- **Data Displays**: Real-time crowd meters, queue status indicators
- **Forms**: Clean inputs with validation states, accessibility labels
- **Overlays**: Modal dialogs for booking, emergency alerts with blur backdrop

**Temple-Specific Elements:**
- Crowd density heat maps with color coding
- Virtual queue progress indicators
- Live darshan streaming player
- Festival calendar with event highlights
- Emergency alert banners (red accent: 0 85% 55%)

## Images Section

**Hero Image**: Large hero section featuring Dwarka Temple's iconic architecture at sunset/sunrise, overlaid with gradient (27 85% 35% to transparent). Include call-to-action buttons with blurred backgrounds using backdrop-blur-sm.

**Supporting Images**:
- Temple interior photography for darshan sections
- Deity images with respectful framing
- Pilgrimage journey illustrations
- Festival celebration photography
- Architectural detail shots for heritage sections

**Image Treatment**: Warm color grading consistent with saffron theme, respectful compositions honoring sacred space, high-quality photography emphasizing spiritual atmosphere.

## Key UX Principles

**Accessibility First**: Large touch targets (min 44px), high contrast ratios, screen reader support, multilingual toggle prominent in header.

**Spiritual Respect**: Peaceful animations (fade-ins only), respectful imagery treatment, appropriate use of traditional motifs without cultural appropriation.

**Emergency Ready**: Clear visual hierarchy for safety alerts, prominent emergency contact placement, intuitive crowd density indicators using universal color coding (green/yellow/red).

**Mobile-First**: Responsive design prioritizing mobile experience for on-site temple visitors, thumb-friendly navigation zones, offline-capable core features.

The design should balance reverence for the sacred space with modern functionality, ensuring both elderly devotees and young pilgrims can navigate confidently while maintaining the spiritual dignity of Dwarka Temple.