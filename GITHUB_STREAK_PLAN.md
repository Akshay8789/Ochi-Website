# GitHub Streak & Vulnerability Remediation Plan

**Project Name**: Ochi Website (`ochi-website`)  
**Start Date**: Day 1 — August 5, 2026  
**Goal**: Resolve 1 issue per day with dedicated commits and GitHub pushes to maintain active contribution streak.

---

## Daily Schedule Overview

| Day | Date | Target Vulnerability / Issue | Target File(s) | Commit Message |
|---|---|---|---|---|
| **Day 1** | Aug 5, 2026 | **VULN-01**: Fix `useEffect` mousemove event listener leak & DoS | `src/components/Eyes.jsx` | `fix(security): clean up mousemove event listener in Eyes component` |
| **Day 2** | Aug 6, 2026 | **VULN-02**: Fix `LocomotiveScroll` uncleaned instantiation memory leak | `src/App.jsx` | `fix(perf): manage LocomotiveScroll lifecycle with useEffect cleanup` |
| **Day 3** | Aug 7, 2026 | **VULN-03**: Fix Reverse Tabnabbing in external links | `src/components/About.jsx`<br>`src/components/Footer.jsx` | `fix(security): add target=_blank and rel=noopener noreferrer to external links` |
| **Day 4** | Aug 8, 2026 | **VULN-04**: Fix missing React `key` props in map functions | `src/components/FeaturedProjects.jsx`<br>`src/components/ThreeCards.jsx`<br>`src/components/FeatureCard.jsx` | `fix(react): add unique key props to mapped list items` |
| **Day 5** | Aug 9, 2026 | **VULN-05**: Fix dead anchor tags and state-clearing navigation (`href=""`) | `src/components/Navbar.jsx`<br>`src/components/Footer.jsx` | `fix(ux): prevent page reload on placeholder navigation links` |
| **Day 6** | Aug 10, 2026 | **VULN-06**: Fix invalid Tailwind CSS utility classes | `src/components/About.jsx`<br>`src/components/Footer.jsx`<br>`src/components/Landing.jsx` | `style: fix non-standard Tailwind CSS class names` |

---

## Detailed Day-by-Day Implementation & Git Commands

### 📅 Day 1: Aug 05, 2026 — Fix Event Listener Leak (VULN-01)
* **Objective**: Fix missing dependency array and missing cleanup function in `Eyes.jsx`.
* **File to Modify**: `src/components/Eyes.jsx`
* **Changes**:
  - Add named handler function `handleMouseMove`.
  - Pass dependency array `[]` to `useEffect`.
  - Add return cleanup function `return () => window.removeEventListener("mousemove", handleMouseMove)`.
* **Git Commands**:
  ```bash
  git add src/components/Eyes.jsx
  git commit -m "fix(security): clean up mousemove event listener in Eyes component"
  git push origin main
  ```

---

### 📅 Day 2: Aug 06, 2026 — Fix LocomotiveScroll Memory Leak (VULN-02)
* **Objective**: Wrap `LocomotiveScroll` initialization inside `useEffect` with cleanup on unmount.
* **File to Modify**: `src/App.jsx`
* **Changes**:
  - Move `new LocomotiveScroll()` inside `useEffect`.
  - Return `() => locomotiveScroll.destroy()` on unmount.
* **Git Commands**:
  ```bash
  git add src/App.jsx
  git commit -m "fix(perf): manage LocomotiveScroll lifecycle with useEffect cleanup"
  git push origin main
  ```

---

### 📅 Day 3: Aug 07, 2026 — Fix Reverse Tabnabbing (VULN-03)
* **Objective**: Secure external links against window opener manipulation.
* **Files to Modify**: `src/components/About.jsx`, `src/components/Footer.jsx`
* **Changes**:
  - Update all external social media anchor tags (Instagram, Behance, Facebook, LinkedIn) to include `target="_blank"` and `rel="noopener noreferrer"`.
* **Git Commands**:
  ```bash
  git add src/components/About.jsx src/components/Footer.jsx
  git commit -m "fix(security): add target=_blank and rel=noopener noreferrer to external links"
  git push origin main
  ```

---

### 📅 Day 4: Aug 08, 2026 — Fix Missing React `key` Props (VULN-04)
* **Objective**: Eliminate virtual DOM reconciliation errors and state corruption during list renders.
* **Files to Modify**:
  - `src/components/FeaturedProjects.jsx`
  - `src/components/ThreeCards.jsx`
  - `src/components/FeatureCard.jsx`
* **Changes**:
  - Add `key={items.id}` to `data.map()` iterations in `FeaturedProjects.jsx` and `ThreeCards.jsx`.
  - Add `key={index}` to letter span iterations in `FeatureCard.jsx`.
* **Git Commands**:
  ```bash
  git add src/components/FeaturedProjects.jsx src/components/ThreeCards.jsx src/components/FeatureCard.jsx
  git commit -m "fix(react): add unique key props to mapped list items"
  git push origin main
  ```

---

### 📅 Day 5: Aug 09, 2026 — Fix Dead Anchor Navigation (`href=""`) (VULN-05)
* **Objective**: Prevent client state resetting caused by clicking empty `href=""` links.
* **Files to Modify**: `src/components/Navbar.jsx`, `src/components/Footer.jsx`
* **Changes**:
  - Replace `href=""` with `href="#"` or `onClick={(e) => e.preventDefault()}` on placeholder navigation items.
* **Git Commands**:
  ```bash
  git add src/components/Navbar.jsx src/components/Footer.jsx
  git commit -m "fix(ux): prevent page reload on placeholder navigation links"
  git push origin main
  ```

---

### 📅 Day 6: Aug 10, 2026 — Fix Invalid Tailwind CSS Classes (VULN-06)
* **Objective**: Fix invalid CSS utilities to ensure layout consistency.
* **Files to Modify**: `src/components/About.jsx`, `src/components/Footer.jsx`, `src/components/Landing.jsx`
* **Changes**:
  - Replace `border-b-1` with `border-b`.
  - Replace `border-t-1` with `border-t`.
  - Replace `text-14px` with `text-[14px]`.
  - Replace `z-99` with `z-[99]`.
* **Git Commands**:
  ```bash
  git add src/components/About.jsx src/components/Footer.jsx src/components/Landing.jsx
  git commit -m "style: fix non-standard Tailwind CSS class names"
  git push origin main
  ```
