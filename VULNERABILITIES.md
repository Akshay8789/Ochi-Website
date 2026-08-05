# Vulnerability & Code Security Assessment Report

**Project Name**: Ochi Website (`ochi-website`)  
**Assessment Date**: August 5, 2026  
**Target Root**: `/home/akshayrajput8789/Ochi-Website-main`

---

## Executive Summary

An audit of the codebase was conducted to identify security vulnerabilities, memory leaks, performance bottlenecks, and code quality issues. 

The analysis revealed **6 primary vulnerabilities and code issues**, ranging from critical browser-freezing memory leaks to reverse tabnabbing vulnerabilities and React state reconciliation flaws.

---

## Findings Overview

| ID | Vulnerability / Issue Title | Severity | Location | Description |
|---|---|---|---|---|
| **VULN-01** | Missing Dependency Array in `useEffect` (Event Listener Accumulation / DoS) | **CRITICAL** | `src/components/Eyes.jsx` (Lines 7–24) | Re-subscribes `mousemove` listener on every render without cleanup, leading to exponential listener growth and browser crash. |
| **VULN-02** | Uncleaned Third-Party Class Instantiation | **HIGH** | `src/App.jsx` (Line 20) | Instantiates `LocomotiveScroll` in component body scope, creating uncleaned scroll listeners on every re-render. |
| **VULN-03** | Reverse Tabnabbing / Missing `rel="noopener noreferrer"` | **MEDIUM** | `src/components/About.jsx`, `Footer.jsx`, `Navbar.jsx` | `<a>` tags targeting external destinations lack proper security attributes (`target="_blank" rel="noopener noreferrer"`), risking phishing attacks via `window.opener`. |
| **VULN-04** | Missing `key` Props in Array Iterations | **MEDIUM** | `src/components/FeaturedProjects.jsx`, `ThreeCards.jsx`, `FeatureCard.jsx` | Iterating elements using `.map()` without `key` attributes degrades virtual DOM diffing performance and risks state corruption. |
| **VULN-05** | Dead Anchor Tags & State-Clearing Navigation (`href=""`) | **LOW** | `src/components/Navbar.jsx`, `Footer.jsx`, `About.jsx` | Hyperlinks with empty `href=""` trigger full page reloads, causing loss of client state and poor UX. |
| **VULN-06** | Invalid CSS Utility Classes | **LOW** | Multiple Components | Non-standard Tailwind classes (`border-b-1`, `text-14px`, `z-99`) cause rendering inconsistencies across browsers. |

---

## Detailed Vulnerability Analysis

### VULN-01: Critical Memory Leak & Denial of Service via `useEffect` Event Listener Accumulation
* **Severity**: **CRITICAL**
* **File**: [`src/components/Eyes.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/Eyes.jsx#L7-L24)
* **Description**:
  In `Eyes.jsx`, `useEffect` is declared without a dependency array (`[]`) and without a cleanup function (`return () => window.removeEventListener(...)`):
  ```javascript
  useEffect(() => {
      window.addEventListener("mousemove", (e) => {
          // calculate angle & set rotate state
          setrotate(value - 180);
      });
  });
  ```
* **Impact**:
  1. On initial mount, `useEffect` runs and adds a `mousemove` listener.
  2. When the mouse moves, `setrotate` updates state.
  3. Updating state triggers a re-render of `Eyes`.
  4. Because `useEffect` lacks `[]`, it runs **again** after re-render and attaches **another** `mousemove` listener.
  5. Within a few seconds of moving the cursor, thousands of duplicate event listeners accumulate on the `window` object, consuming memory exponentially until the browser tab freezes or crashes (Client-Side Denial of Service).
* **Remediation**:
  Add an empty dependency array `[]` and return a cleanup function:
  ```javascript
  useEffect(() => {
      const handleMouseMove = (e) => {
          let mouseX = e.clientX;
          let mouseY = e.clientY;
          let deltaX = mouseX - window.innerWidth / 2;
          let deltaY = mouseY - window.innerHeight / 2;
          var angle = Math.atan2(deltaY, deltaX);
          var value = angle * (180 / Math.PI);
          setrotate(value - 180);
      };

      window.addEventListener("mousemove", handleMouseMove);
      return () => window.removeEventListener("mousemove", handleMouseMove);
  }, []);
  ```

---

### VULN-02: Unbounded Lifecycle Memory Leak via Uncleaned LocomotiveScroll Instance
* **Severity**: **HIGH**
* **File**: [`src/App.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/App.jsx#L20)
* **Description**:
  In `App.jsx`, `LocomotiveScroll` is instantiated directly inside the functional component body:
  ```javascript
  const App = () => {
    const locomotiveScroll = new LocomotiveScroll();
    ...
  }
  ```
* **Impact**:
  Every time `App` re-renders, a new instance of `LocomotiveScroll` is initialized. Older instances remain active in memory with attached scroll event listeners, leading to heavy memory leaks, scroll jittering, and CPU degradation.
* **Remediation**:
  Move initialization into a `useEffect` hook and destroy the instance on unmount:
  ```javascript
  useEffect(() => {
    const locomotiveScroll = new LocomotiveScroll();
    return () => {
      locomotiveScroll.destroy();
    };
  }, []);
  ```

---

### VULN-03: Reverse Tabnabbing Vulnerability in External Links
* **Severity**: **MEDIUM**
* **Files**: 
  - [`src/components/About.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/About.jsx#L37-L40)
  - [`src/components/Footer.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/Footer.jsx#L22-L25)
  - [`src/components/Navbar.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/Navbar.jsx#L17)
* **Description**:
  Social media and external links (Instagram, Behance, Facebook, LinkedIn) lack security attributes (`target="_blank"` and `rel="noopener noreferrer"`).
* **Impact**:
  Target pages opened in a new window/tab can access `window.opener` and navigate the user's original site to a malicious URL (phishing / credential harvesting attack).
* **Remediation**:
  Always add `target="_blank" rel="noopener noreferrer"` for external links:
  ```html
  <a href="https://instagram.com" target="_blank" rel="noopener noreferrer">Instagram</a>
  ```

---

### VULN-04: Missing `key` Props in Array Iterations
* **Severity**: **MEDIUM**
* **Files**:
  - [`src/components/FeaturedProjects.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/FeaturedProjects.jsx#L125)
  - [`src/components/ThreeCards.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/ThreeCards.jsx#L33)
  - [`src/components/FeatureCard.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/FeatureCard.jsx#L25)
* **Description**:
  Components map over data arrays without providing unique `key` props to top-level rendered elements.
* **Impact**:
  React cannot track item identity across re-renders, causing DOM element recreation, loss of internal component state, flickering animations, and potential runtime errors.
* **Remediation**:
  Pass a unique `key` prop (e.g. `key={items.id}`) to mapped components.

---

### VULN-05: Dead Anchor Tags & State-Clearing Navigation (`href=""`)
* **Severity**: **LOW**
* **Files**: [`src/components/Navbar.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/Navbar.jsx), [`src/components/Footer.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/Footer.jsx)
* **Description**:
  Navigation links utilize empty `href=""` attributes.
* **Impact**:
  Clicking a link reloads the window to `/`, resetting application state and triggering unwanted page refreshes.
* **Remediation**:
  Use React Router `<Link to="...">` or prevent default action on click.

---

### VULN-06: Invalid CSS Utility Classes
* **Severity**: **LOW**
* **Files**: [`src/components/About.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/About.jsx), [`src/components/Footer.jsx`](file:///home/akshayrajput8789/Ochi-Website-main/src/components/Footer.jsx)
* **Description**:
  The codebase uses non-existent Tailwind utility classes like `border-b-1`, `border-t-1`, `text-14px`, and `z-99`.
* **Impact**:
  Fails silent CSS generation, leading to missing borders and layout styling inconsistencies.
* **Remediation**:
  Replace with valid Tailwind v4 classes: `border-b`, `border-t`, `text-sm` / `text-[14px]`, `z-50` / `z-[99]`.

---

## Conclusion & Recommended Action Plan

1. **Immediate Patch**: Apply fix to `src/components/Eyes.jsx` to prevent client browser crashes caused by event listener accumulation.
2. **Lifecycle Cleanup**: Wrap `LocomotiveScroll` in `useEffect` within `src/App.jsx`.
3. **Security Hardening**: Secure all external links with `target="_blank" rel="noopener noreferrer"`.
4. **Code Quality**: Add missing `key` props to all `.map()` iterators and clean up invalid CSS classes.
