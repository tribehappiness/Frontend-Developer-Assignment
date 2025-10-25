# Frontend Developer Assignment - Tribe Happiness

## Overview

Build a simple **Product Listing with Shopping Cart** feature to demonstrate your proficiency with our tech stack.

**Estimated time:** 1.5-2 hours

## Tech Stack Requirements

- **Next.js 15** (App Router)
- **TypeScript 5**
- **TanStack Query 5** (for data fetching)
- **Tailwind CSS**

## Setup

```bash
npx create-next-app@latest product-cart --typescript --tailwind --app
cd product-cart
npm install @tanstack/react-query axios
```

## Assignment

Build a single-page app that displays products and manages a shopping cart.

### Features Required

1. **Product Grid** - Display 6-8 products in a responsive grid
2. **Add to Cart** - Button to add products to cart
3. **Cart Sidebar** - Shows cart items and total
4. **Update Cart** - Change quantities or remove items
5. **Optimistic Updates** - Cart updates immediately (before API response)

### File Structure

```
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── api/
│       ├── products/route.ts
│       └── cart/route.ts
├── components/
│   ├── ProductCard.tsx
│   └── Cart.tsx
├── hooks/
│   ├── useProducts.ts
│   └── useCart.ts
└── types/
    └── index.ts
```

## Requirements Checklist

- [ ] TypeScript with proper types (no `any`)
- [ ] Products display in responsive grid
- [ ] Add to cart works
- [ ] Cart shows items, quantities, total
- [ ] Can update quantities in cart
- [ ] Can remove items from cart
- [ ] **Optimistic updates implemented** (UI updates immediately)
- [ ] Loading states shown
- [ ] Error states handled
- [ ] Clean, organized code
- [ ] Tailwind CSS styling (should look good, not just functional)

## What We're Looking For

✅ **Correct TanStack Query patterns** (caching, optimistic updates)
✅ **Clean TypeScript** (proper typing, type inference)
✅ **Code organization** (clean file structure, good naming)
✅ **Attention to detail** (loading states, error handling, edge cases)
✅ **UI/UX** (responsive, polished, good user experience)

## Bonus Points (Optional)

- Toast notifications when adding to cart
- Persist cart to localStorage
- Animations/transitions
- Search/filter products
- Skeleton loading states

## Submission

1. **Push code to GitHub** 
   - If private repo, add @BjornFrancke
2. **Include README** with:
   - How to run the project
   - Any decisions you made
   - Time spent
3. **Share the repository link** with us

## Evaluation

We'll look at:
1. Does it work? (functionality)
2. Code quality and organization
3. TypeScript usage
4. TanStack Query implementation (especially optimistic updates)
5. UI polish and responsiveness

---

**Time Budget:**
- Setup: 15 min
- Mock API: 15 min
- Hooks: 30 min
- Components: 45 min
- Styling & Polish: 15 min

**Total: ~2 hours**

Good luck! 🚀
