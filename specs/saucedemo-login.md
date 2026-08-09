# Test Plan: SauceDemo Login

**Target:** https://www.saucedemo.com
**Seed:** tests/seed.spec.ts
**Date:** 2026-07-28

## Overview
A focused login validation plan for SauceDemo covering successful authentication and the main error states for the built-in user accounts.

## Preconditions
- Browser is on https://www.saucedemo.com
- The login form is visible with Username, Password, and Login button
- All tests use `secret_sauce` as the password value when applicable

## Scenarios

### Scenario 1.1 — Standard user logs in successfully
- **Priority:** P0
- **Tags:** @smoke @regression
- **Preconditions:** Login page is displayed
- **Steps:**
  1. Enter `standard_user` in Username
  2. Enter `secret_sauce` in Password
  3. Click Login
- **Assertions:**
  - The inventory/home page loads
  - A page element confirming login is visible (for example, inventory list or page title)
- **Edge cases considered:**
  - Correct credentials but page load delay

### Scenario 1.2 — Locked out user shows locked error
- **Priority:** P0
- **Tags:** @regression
- **Preconditions:** Login page is displayed
- **Steps:**
  1. Enter `locked_out_user` in Username
  2. Enter `secret_sauce` in Password
  3. Click Login
- **Assertions:**
  - A visible error message explains the user has been locked out
  - The user remains on the login page
- **Edge cases considered:**
  - Error message persists after failed submission

### Scenario 1.3 — Empty username submission shows required error
- **Priority:** P1
- **Tags:** @regression
- **Preconditions:** Login page is displayed
- **Steps:**
  1. Leave Username blank
  2. Enter `secret_sauce` in Password
  3. Click Login
- **Assertions:**
  - A visible validation error appears for missing username
  - The user stays on the login page
- **Edge cases considered:**
  - Error text is specific to missing username rather than generic invalid credentials

### Scenario 1.4 — Empty password submission shows required error
- **Priority:** P1
- **Tags:** @regression
- **Preconditions:** Login page is displayed
- **Steps:**
  1. Enter `standard_user` in Username
  2. Leave Password blank
  3. Click Login
- **Assertions:**
  - A visible validation error appears for missing password
  - The user stays on the login page
- **Edge cases considered:**
  - Blank password is treated separately from invalid credentials

### Scenario 1.5 — Invalid credentials show login error
- **Priority:** P1
- **Tags:** @regression
- **Preconditions:** Login page is displayed
- **Steps:**
  1. Enter `invalid_user` in Username
  2. Enter `wrong_password` in Password
  3. Click Login
- **Assertions:**
  - A visible error message indicates username or password is incorrect
  - The user remains on the login page
- **Edge cases considered:**
  - Invalid username with valid password vs invalid password with valid username

## Not covered (and why)
- Password reveal toggles or clipboard behavior — not part of login validation flow
- Logged-in inventory interactions — covered by post-login tests elsewhere
- Performance or load testing for the login endpoint
