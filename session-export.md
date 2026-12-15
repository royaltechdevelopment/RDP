Billmora Nebula Theme - Session Work Summary
=============================================
Date: Mon Dec 14 2026 (Session continued Tue Dec 15 2026)
Repository: https://github.com/royaltechdevelopment/RDP
Billmora Path: /var/www/billmora
Theme: portal/nebula

=====================================================================
1. LEGAL PAGES REDESIGN (terms, privacy, refund, dmca)
=====================================================================

Source: https://github.com/royaltechdevelopment/RDP/blob/main/billmora-nebula-legal-pages.zip

Files recovered from ZIP:
- resources/themes/portal/nebula/views/pages/terms.blade.php
- resources/themes/portal/nebula/views/pages/privacy.blade.php
- resources/themes/portal/nebula/views/pages/refund.blade.php
- resources/themes/portal/nebula/views/pages/dmca.blade.php

Image assets copied:
- public/themes/portal/nebula/images/legal/terms-of-service.webp
- public/themes/portal/nebula/images/legal/privacy-policy.webp
- public/themes/portal/nebula/images/legal/refund-policy.webp
- public/themes/portal/nebula/images/legal/dmca-policy.webp
- public/themes/portal/nebula/images/legal/gemini-image.png

Bracket Issue Fixed:
- All image src attributes used single braces { $portalTheme['assets'] }
- Changed to double braces {{ $portalTheme['assets'] }} for proper Blade evaluation
- This was causing images to render as literal text instead of resolved URLs

Footer Links Fixed:
- Removed duplicate theme links
- Each legal link (portal.terms, portal.privacy, portal.refund, portal.dmca) appears exactly once

Routes Verified:
- Route::view('/terms', 'portal::pages.terms')->name('portal.terms')
- Route::view('/privacy', 'portal::pages.privacy')->name('portal.privacy')
- Route::view('/refund', 'portal::pages.refund')->name('portal.refund')
- Route::view('/dmca', 'portal::pages.dmca')->name('portal.dmca')

All pages verified loading with HTTP 200. All image assets verified loading with HTTP 200.

=====================================================================
2. LEGAL PAGE LAYOUT ADJUSTMENTS
=====================================================================

Navbar Heading Overlap Fix:
- Changed hero section padding from pt-[calc(var(--nb-header-h)+2.75rem)]
  to pt-[calc(var(--nb-header-h)+3rem)] on all 4 legal pages
- Matches standard pattern used by contact, about, register, login, status, faqs pages

Policy Container Spacing:
- Increased "Need help with this policy?" container top margin from mt-8 to mt-48
- Added mb-32 bottom margin to policy grid container
- Total separation between policy content and help container: ~208px on desktop

Tags-to-Images Gap:
- Increased grid gap from lg:gap-12 to lg:gap-16 (48px to 64px)
- Adds more space between tags (Billmora / India · Uttar Pradesh) and images

Image Vertical Position:
- Changed grid alignment from items-center to items-start
- Added mt-12 to image container div
- Moves image down below the tags level

=====================================================================
3. LOGIN & REGISTER REDESIGN (auth pages)
=====================================================================

Source: https://github.com/royaltechdevelopment/RDP/blob/main/billmora-nebula-auth-pages.zip

Route Adaptations (ZIP route names -> existing Billmora routes):
- route('login')          -> route('client.login.store')  [form action]
- route('register')       -> route('client.register.store') [form action]
- route('password.request') -> route('client.password.forgot')
- route('register') [link]  -> route('client.register')
- route('login') [link]     -> route('client.login')
- route('terms')            -> route('portal.terms')
- route('privacy')          -> route('portal.privacy')

Field Adaptations (Register):
- ZIP single 'name' field -> split into 'first_name' + 'last_name' (matches RegisterController validation)
- 'email', 'password', 'password_confirmation' fields match controller validation

Backend Preserved:
- LoginController: unchanged (validation, CaptchaService, Auth::attempt, 2FA, logout)
- RegisterController: unchanged (validation, CaptchaService, bcrypt, email verification, billing)
- CSRF tokens preserved (@csrf)
- All middleware, validation, password security preserved

Files Modified:
- resources/themes/portal/nebula/views/auth/login.blade.php
- resources/themes/portal/nebula/views/auth/register.blade.php

=====================================================================
4. AUTH PAGE DESKTOP SPACING FIX
=====================================================================

Problem: Excessive empty vertical space between two-column content and footer on desktop.
Cause: main.flex-1 fills viewport height; short auth content leaves gap before footer.
       Also, 5vw top padding (64px on 1280px) was less than header height (72px).

Fix Applied:
- Top padding: clamp(calc(var(--nb-header-h) + 0.5rem), 4vw, 64px)
  (accounts for fixed navbar height + small gap, max 64px)
- Bottom padding: clamp(24px,4vw,48px) (reduced from 60px max)
- align-items: flex-start (already set) prevents vertical centering gap

Mobile: @media(max-width:760px) block untouched (padding:100px 16px 80px)

=====================================================================
5. NAVBAR BLUR INCREASE
=====================================================================

File: resources/themes/portal/nebula/views/layouts/partials/header.blade.php (line 61)

Changed: backdrop-blur-md -> backdrop-blur-xl
Applied to both navbar states (open/closed) in the :class ternary:
  'border-nb-line bg-nb-bg/40 backdrop-blur-xl' : 'border-transparent bg-transparent backdrop-blur-xl'

=====================================================================
6. COMPLETE BACKUP ZIP PUSHED TO GITHUB
=====================================================================

File: /tmp/billmora-complete-backup.zip (~29 MB, 13,653 files)
Pushed to: https://github.com/royaltechdevelopment/RDP
Branch: master
Commit: de5e4c6

Contents:
- var/www/billmora/         -> Complete Billmora app (13,638 files)
- etc/nginx/                -> Full nginx configuration (15 files)
- etc/nginx/sites-available/ -> Site configs (default, vayuplayzofficial.indevs.in)
- etc/nginx/sites-enabled/   -> Symlink to site config

=====================================================================
VERIFICATION RESULTS
=====================================================================

All 4 legal pages: HTTP 200 (terms, privacy, refund, dmca)
Auth pages: HTTP 200 (login, register)
All image assets: HTTP 200 (5 legal images)
No single-brace portalTheme remaining in legal files
All route names unique, no duplicates
Footer links appear exactly once each
View cache cleared after all changes

=====================================================================
WARNING
=====================================================================

The backup ZIP contains the .env file which may include sensitive
credentials (database passwords, API keys, OAuth secrets, etc.).
Consider rotating any secrets that were in the .env file since they
are now in the GitHub repository history.
