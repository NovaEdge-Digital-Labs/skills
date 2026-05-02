---
name: frontend-design-animation-master
description: >
  Use this skill when building world-class, production-grade frontend interfaces.
  Covers premium UI aesthetics (glassmorphism, dark mode, micro-interactions),
  Framer Motion v12, GSAP/ScrollTrigger scroll storytelling, Three.js 3D graphics,
  Next.js App Router (Server/Client components), TypeScript strict patterns,
  asset & runtime optimization, and SEO/AEO/GEO readiness with JSON-LD.
  Trigger when user asks to build web components, pages, dashboards, animations,
  scroll experiences, 3D web graphics, or needs frontend architecture guidance.
---

# Frontend Design & Animation Master Skill

This document consolidates the most critical principles for building world-class,
production-grade frontend interfaces. It combines expertise in aesthetics, motion,
performance, and visibility.

## 1. Core Aesthetics & Visual Excellence
**Goal:** Create premium, "wow" factor designs that avoid generic AI aesthetics.

- **Harmonious Color Palettes:** Avoid default primary colors. Use HSL-tailored palettes, sleek dark modes, and subtle gradients.
- **Modern Typography:** Use premium fonts (e.g., Inter, Outfit, Roboto) with a clear hierarchy.
- **Glassmorphism & Depth:** Incorporate subtle shadows, blurs, and glass surfaces for a state-of-the-art feel.
- **No Placeholders:** Always generate high-quality assets (images/icons) using AI tools; never use generic placeholders.
- **Interactive Micro-interactions:** Every interaction (hover, tap, scroll) should feel responsive and alive.

## 2. Advanced Animation Systems

### 2.1 Framer Motion (Motion v12)
- **Declarative Animation:** Prefer `variants` for complex or staggered sequences.
- **Spring Physics:** Use spring-based transitions for natural, fluid UI movement.
- **Exit Animations:** Always wrap conditional components in `<AnimatePresence>` for smooth unmounting.
- **Layout Transformations:** Use `layout` and `layoutId` for automatic shared-element transitions and layout corrections.
- **Reduced Motion:** Always respect user accessibility preferences using `useReducedMotion`.

### 2.2 GSAP & ScrollTrigger
- **Timeline Orchestration:** Use `gsap.timeline()` for precise, complex sequences.
- **Scroll Storytelling:** Implement `ScrollTrigger` with `scrub` and `pin` for immersive scroll experiences. Use `ease: 'none'` for scrubbed animations.
- **Cleanup:** **CRITICAL.** Always kill GSAP instances on component unmount to prevent memory leaks.
- **HUD/Glass Effects:** Use GSAP for high-performance HUD transitions and glassmorphic panel animations.

## 3. 3D Web & Interactive Graphics (Three.js)
**Goal:** Implement immersive 3D experiences with high performance.

- **Modern Setup:** Use `WebGPURenderer` for state-of-the-art performance (r183+). Prefer `THREE.Timer` over `THREE.Clock`.
- **Scene Lifecycle:** Always dispose of geometries, materials, and textures when removing objects.
- **GPU Efficiency:** Use `InstancedMesh` for large numbers of identical objects and `LOD` for distant geometry.
- **Interaction:** Throttle raycasting in hover handlers. Use simple invisible geometries for collision detection.

## 4. Next.js Framework Mastery
- **App Router Architecture:** Leverage Server Components by default. Use `"use client"` only for interactivity or browser APIs.
- **Data Fetching:** Fetch data server-side in Server Components. Use `async` components and Server Actions for mutations.
- **Special Files:** Use `layout.tsx` for shared UI, `loading.tsx` for Suspense states, `error.tsx` for error handling.
- **Advanced Routing:** Implement Modals using Parallel Routes (`@slot`) and Intercepting Routes for seamless UX.
- **Caching:** Understand the four caching layers (Request Memoization, Data Cache, Full Route Cache, Router Cache).

## 5. Asset & Runtime Optimization
- **Image Optimization:** Always use `next/image` with `sizes` attribute and `priority` for LCP images.
- **Font Optimization:** Use `next/font` for zero-CLS font loading.
- **GPU Acceleration:** Animate ONLY `transform` and `opacity`. Avoid layout-triggering properties.
- **Layer Promotion:** Use `will-change` on frequently animating elements; remove after animation completes.
- **Batching:** Use `ScrollTrigger.batch()` for lists to minimize reflows.
- **QuickTo:** Use `gsap.quickTo()` for high-frequency updates like mouse followers.

## 6. Technical Reliability (TypeScript)
- **Type Safety:** Use advanced generics and conditional types. Avoid `any`; prefer `unknown` with type guards.
- **Compilation Speed:** Export functions with explicit return types; use interfaces over intersections.
- **Advanced Operators:** Use `satisfies` for type validation. Implement Branded Types for type-safe IDs.
- **Async Patterns:** Parallelize independent I/O operations using `Promise.all`.

## 7. Visibility & AI Readiness (SEO/AEO/GEO)
- **Technical SEO:** Proper heading hierarchy (one H1), semantic HTML, correct meta tags.
- **AI Citation Optimization (GEO):** Include quotable definitions (25-50 words), cite authoritative sources with dates.
- **Structured Data:** Implement JSON-LD (Schema.org). Verify with browser tools (static scrapers may miss JS-injected schema).
- **International SEO:** Use `hreflang` with reciprocal links, self-referencing tags, and `x-default` for fallback.

## 8. Internationalization & Natural Language
- **Reciprocal Logic:** If page A points to locale B via hreflang, B MUST point back to A.
- **Natural Language:** Avoid AI-typical overused phrases; follow humanizer patterns.
- **Localization Signals:** Use appropriate currency, phone formats, and address styles per locale.

## 9. Architectural Integrity (NestJS/Fullstack)
- **Dependency Injection:** Use for decoupled, testable logic. Favor constructor injection.
- **Validation:** Use `class-validator` and `class-transformer` for robust edge-case handling.
- **Security:** Implement CORS, Helmet, and Rate Limiting at architecture level.
- **Module Design:** Keep feature modules self-contained to minimize side effects during scaling.

## 10. Pre-Implementation Checklist
- [ ] **Aesthetics:** Is the color palette premium and harmonious?
- [ ] **Next.js:** Are Server/Client component boundaries correctly defined?
- [ ] **Motion:** Are all animations GPU-accelerated and accessible (Reduced Motion)?
- [ ] **Cleanup:** Is there a strategy to kill timelines/listeners on unmount?
- [ ] **SEO:** Does the page have a clear hierarchy, meta tags, and structured data?
- [ ] **Performance:** Have I used `next/image` and `next/font` optimization?
- [ ] **TypeScript:** Are all types strict and optimized for compilation?