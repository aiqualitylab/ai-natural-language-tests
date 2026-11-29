# Example natural language test

This is a starter example of generating an end-to-end test from natural language.

## Natural language requirement
"User logs in with valid credentials and sees the dashboard."

## Generated Playwright snippet (example)
```javascript
test('user can log in and see dashboard', async ({ page }) => {
  await page.goto('/login');
  await page.fill('#email', 'user@example.com');
  await page.fill('#password', 'password');
  await page.click('button[type=submit]');
  await expect(page).toHaveURL(/dashboard/);
});
```
