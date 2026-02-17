# ⚠️ GOOGLE LOGIN ERROR FIX

## You're Seeing This Error:
```
Error 400: "Unsupported provider: provider is not enabled"
```

## What It Means:
❌ Google authentication is NOT enabled in your Supabase project

## How to Fix (5 Steps):

### Step 1: Open Supabase
🌐 Go to: https://supabase.com/dashboard

### Step 2: Select Project
📁 Click on project: **mdpzmmvsonjershziahr**

### Step 3: Go to Authentication
🛡️ Left sidebar → Click **Authentication** → Click **Providers** tab

### Step 4: Enable Google
🔘 Find **Google** in the list → Toggle to **ON** (green)

### Step 5: Save
💾 Click **Save** button → Wait 1 minute

---

## Test It Works:

1. Go to: http://localhost:5173/login
2. Click: **"Continue with Google"**
3. Expected: Redirect to Google login (NOT error page)

---

## Still Not Working?

### Check These:
- [ ] Is Google toggle ON (green) in Supabase?
- [ ] Did you click Save?
- [ ] Did you wait 1 minute?
- [ ] Did you refresh your browser?

### Try These:
1. Clear browser cache (Ctrl+Shift+Delete)
2. Try incognito/private window
3. Disable and re-enable Google provider
4. Check Supabase project is not paused

---

## Need More Help?

📖 Read: **ENABLE_GOOGLE_PROVIDER.md** (detailed guide with screenshots)

📖 Read: **GOOGLE_AUTH_SETUP.md** (complete setup instructions)

---

## Quick Visual Guide:

**What to Look For in Supabase:**

```
Authentication → Providers

┌─────────────────────────────────────┐
│ Google                    [OFF] ⚪  │  ← Should be ON
│ Sign in with Google                 │
└─────────────────────────────────────┘

After enabling:

┌─────────────────────────────────────┐
│ Google                    [ON] 🟢   │  ← Like this!
│ Sign in with Google                 │
│ ✅ Enabled                          │
│                                     │
│ Client ID: (optional)               │
│ Client Secret: (optional)           │
│                                     │
│ [Save]                              │
└─────────────────────────────────────┘
```

---

## Success = No More Error!

✅ Before: Error "provider is not enabled"
✅ After: Redirect to Google login page

✅ Before: Can't login with Google
✅ After: One-click login works!

---

**This is a ONE-TIME setup. Once done, Google login works forever!**
