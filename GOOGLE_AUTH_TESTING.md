# Google Authentication Testing Instructions

## CRITICAL: You Must Enable Google Provider First!

**Before testing Google login, you MUST complete this configuration:**

### Step 1: Enable Google in Supabase (REQUIRED)

1. Open Supabase Dashboard: https://supabase.com/dashboard
2. Select project: `mdpzmmvsonjershziahr`
3. Go to: **Authentication** → **Providers**
4. Find **Google** in the list
5. Toggle the switch to **ON** (Enable Sign in with Google)
6. Click **Save**

**Without this step, Google login will NOT work!**

### Step 2: Configure Redirect URLs (REQUIRED)

1. In Supabase Dashboard, go to: **Authentication** → **URL Configuration**
2. Set **Site URL** to: `http://localhost:5173`
3. Add to **Redirect URLs**:
   ```
   http://localhost:5173/**
   ```
4. Click **Save**

## Testing the Google Login Flow

### Test 1: New User Signup with Google

1. Start the application: `npm run dev`
2. Open browser: `http://localhost:5173`
3. Click **Get Started** or navigate to `/signup`
4. Click **Continue with Google** button
5. **Expected**: Browser redirects to Google login page
6. Select your Google account
7. Grant permissions when asked
8. **Expected**: Redirected back to application
9. **Expected**: Automatically logged in
10. **Expected**: Redirected to `/dashboard`
11. **Expected**: See welcome message with your name

### Test 2: Existing User Login with Google

1. Navigate to `/login`
2. Click **Continue with Google** button
3. Select the same Google account used before
4. **Expected**: Immediately redirected back
5. **Expected**: Automatically logged in
6. **Expected**: Redirected to `/dashboard`
7. **Expected**: See your existing profile data

### Test 3: Profile Creation Verification

After logging in with Google:

1. Go to Supabase Dashboard
2. Navigate to: **Table Editor** → **profiles**
3. **Expected**: See a new row with:
   - `id`: Matches your auth user ID
   - `email`: Your Google email
   - `full_name`: Your name from Google profile
   - `role`: 'admin' (if first user) or 'user'
   - `created_at`: Timestamp of first login

### Test 4: Admin Role Assignment

1. Use a fresh database or clear profiles table
2. Sign up with Google (first user)
3. Check profiles table
4. **Expected**: Your role should be 'admin'
5. Sign up with another Google account
6. **Expected**: Second user's role should be 'user'

### Test 5: Navigation After Login

1. Login with Google
2. **Expected**: Redirected to `/dashboard`
3. Check sidebar navigation
4. **Expected**: See all menu items (Dashboard, Assessment, Diet, Exercise, Chat)
5. If admin: **Expected**: See "Admin" menu item
6. Click each menu item
7. **Expected**: All pages load correctly

### Test 6: Logout and Re-login

1. After logging in with Google
2. Click user menu → Logout
3. **Expected**: Redirected to landing page
4. Navigate to `/login`
5. Click **Continue with Google**
6. **Expected**: Quick re-authentication (may not ask for account selection)
7. **Expected**: Logged in and redirected to dashboard

## Troubleshooting

### Issue: "OAuth configuration error"

**Solution:**
1. Go to Supabase Dashboard → Authentication → Providers
2. Make sure Google toggle is **ON**
3. Click **Save**
4. Clear browser cache
5. Try again

### Issue: Redirected back to login page after Google auth

**Solution:**
1. Check browser console for errors
2. Verify redirect URL is configured: `http://localhost:5173/**`
3. Check Site URL is set to: `http://localhost:5173`
4. Clear cookies and try in incognito mode
5. Check Supabase logs for errors

### Issue: Profile not created

**Solution:**
1. Check Supabase Dashboard → Table Editor → profiles
2. If no profile exists, check Supabase logs
3. Verify trigger `handle_new_user` is active
4. Check RLS policies allow INSERT on profiles
5. Try logging out and logging in again

### Issue: "Invalid redirect URL"

**Solution:**
1. Supabase Dashboard → Authentication → URL Configuration
2. Add: `http://localhost:5173/**` to Redirect URLs
3. Make sure to include `/**` at the end
4. Click Save
5. Wait 1 minute for changes to propagate
6. Try again

## Expected Behavior Summary

✅ **Correct Flow:**
1. Click "Continue with Google"
2. Redirect to Google login
3. Select account
4. Grant permissions
5. Redirect back to app
6. Automatically logged in
7. Profile created in database
8. Redirected to dashboard
9. Can access all features

❌ **Incorrect Flow (Old Issue - Now Fixed):**
1. Click "Continue with Google"
2. Redirect to Google login
3. Select account
4. Redirect back to app
5. ❌ Still see login page
6. ❌ Not logged in
7. ❌ Have to login again

## Verification Checklist

After testing, verify:
- [ ] Google login button appears on login page
- [ ] Google signup button appears on signup page
- [ ] Clicking button redirects to Google
- [ ] Can select Google account
- [ ] Redirected back to application
- [ ] Automatically logged in (no additional login needed)
- [ ] Profile created in database
- [ ] Name extracted from Google profile
- [ ] First user gets admin role
- [ ] Can access dashboard and all features
- [ ] Can logout and login again
- [ ] Works in both login and signup flows

## Database Verification

Check these tables after Google login:

### auth.users table
```sql
SELECT id, email, confirmed_at, created_at, raw_user_meta_data
FROM auth.users
WHERE email = 'your-google-email@gmail.com';
```

**Expected:**
- `confirmed_at` is NOT NULL (set immediately for OAuth)
- `raw_user_meta_data` contains name and avatar_url from Google

### profiles table
```sql
SELECT id, email, full_name, role, created_at
FROM profiles
WHERE email = 'your-google-email@gmail.com';
```

**Expected:**
- Profile exists
- `full_name` matches your Google name
- `role` is 'admin' or 'user'
- `id` matches auth.users.id

## Performance Notes

- Google OAuth is fast (usually < 2 seconds)
- Profile creation is automatic via trigger
- No additional API calls needed
- Session persists across page reloads
- Tokens automatically refreshed

## Security Notes

- OAuth tokens stored securely by Supabase
- No passwords stored for Google users
- Email verified by Google
- Permissions requested: email, profile
- Can revoke access in Google account settings

## Next Steps After Successful Testing

1. Test all application features while logged in
2. Verify assessment creation works
3. Check diet and exercise plan access
4. Test AI chatbot functionality
5. Verify admin panel access (if admin)
6. Test doctor features (if applicable)

## Production Deployment Notes

When deploying to production:
1. Update Site URL to production domain
2. Update Redirect URLs to production domain
3. Consider using custom Google OAuth credentials
4. Test thoroughly in production environment
5. Monitor Supabase logs for any issues
