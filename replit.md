# UP Vendas Clone

### Overview
This project is a clone of UP Vendas, a fintech platform for direct sales management. It automates payment splitting and multi-level commission distribution for resellers. The platform offers financial management, branding customization, and order tracking, supporting a multi-tenant architecture with hierarchical levels for administration, company management, reseller operations, and end-customer interactions.

### User Preferences
I prefer clear and concise explanations. When making changes, please outline the proposed modifications and their impact before proceeding. I value iterative development and detailed explanations for complex features. Do not make changes to files related to `changelogs`, `update logs`, or `date-wise entries`.

### System Architecture
The system utilizes a modern web stack with a multi-tenant architecture supporting four hierarchical levels: Platform (Admin Master), Company/Brand, Reseller/Consultant, and End Customer. This ensures segregated data and customizable experiences.

- **Frontend**: React, TypeScript, and Vite, with UI components styled using `shadcn-ui` and Tailwind CSS. React Query manages data fetching.
- **Backend**: Supabase, leveraging PostgreSQL for the database and Edge Functions for serverless logic.
- **UI/UX**: Provides dynamic branding capabilities (accent color, palette, logos with automatic color extraction). Includes comprehensive admin and reseller dashboards for product management, sales tracking, and financial oversight. Realtime synchronization of branding changes via Supabase Realtime subscriptions.
- **Key Features**:
    - Automated multi-level commission calculation and distribution with dynamic tiers.
    - Payment link generation for resellers.
    - Financial management, including withdrawal processing with D+1 (PIX), D+30 (Card), and D+0 (Cash) rules.
    - Real-time stock updates, order tracking, and a Point of Sale (POS) system supporting PIX, Card, and Cash payments.
    - Store builder interface for resellers with drag-and-drop customization and product filtering.
    - Smart inventory management with best-selling product tracking, configurable low stock thresholds, and real-time alerts via toast notifications and a notification bell.
    - Reseller analytics dashboard showing monthly sales volume, reseller profit, and company profit breakdown per reseller with expandable monthly history.

### External Dependencies
- **Supabase**: PostgreSQL database and Edge Functions. Requires `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`.
- **Stripe**: Payment processing and automated payment splitting. Requires `STRIPE_SECRET_KEY` and `STRIPE_PUBLISHABLE_KEY`.
- **shadcn-ui**: Component library for UI development.
- **React Query**: Data fetching, caching, and state management.
- **Vite**: Build tool and development server.
- **npm**: Package manager.