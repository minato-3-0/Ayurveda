# Google Authentication Setup Guide

## Overview
The Ayurvedic Health Advisor application now supports Google Sign-In/Sign-Up using Supabase OAuth.

## Features Added
- ✅ Google Sign-In button on Login page
- ✅ Google Sign-Up button on Signup page
- ✅ Automatic profile creation for Google users
- ✅ Seamless authentication flow with immediate login

## IMPORTANT: Configuration Required in Supabase

### Step 1: Enable Google OAuth in Supabase Dashboard

**YOU MUST COMPLETE THIS STEP FOR GOOGLE LOGIN TO WORK:**

1. Go to your Supabase Dashboard: https://supabase.com/dashboard
2. Select your project: `mdpzmmvsonjershziahr`
3. Navigate to **Authentication** → **Providers**
4. Find **Google** in the list of providers
5. Toggle **Enable Sign in with Google**

### Step 2: Configure Google OAuth Credentials

#### Option A: Use Supabase's Default Google OAuth (Quickest - Recommended for Testing)
1. In Supabase Dashboard → Authentication → Providers → Google
2. Simply toggle **Enable Sign in with Google** to ON
3. Click **Save**
4. That's it! Google login will work immediately with Supabase's shared credentials

#### Option B: Use Your Own Google OAuth Credentials (Recommended for Production)

1. **Create Google Cloud Project**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select existing one
   - Note your project name

2. **Enable Google+ API**
   - In the Google Cloud Console, go to **APIs & Services** → **Library**
   - Search for "Google+ API" or "Google Identity"
   - Click **Enable**

3. **Create OAuth 2.0 Credentials**
   - Go to **APIs & Services** → **Credentials**
   - Click **Create Credentials** → **OAuth client ID**
   - If prompted, configure OAuth consent screen first:
     * Choose **External** user type
     * Fill in app name: "Ayurvedic Health Advisor"
     * Add your email as developer contact
     * Save and continue
   - Choose **Web application** as application type
   - Name it: "Ayurvedic Health Advisor Web"
   - Add **Authorized JavaScript origins**:
     ```
     https://mdpzmmvsonjershziahr.supabase.co
     ```
   - Add **Authorized redirect URIs**:
     ```
     https://mdpzmmvsonjershziahr.supabase.co/auth/v1/callback
     ```
   - Click **Create**
   - Copy the **Client ID** and **Client Secret**

4. **Configure in Supabase**
   - In Supabase Dashboard → Authentication → Providers → Google
   - Toggle **Enable Sign in with Google** to ON
   - Paste your **Client ID** in the "Client ID" field
   - Paste your **Client Secret** in the "Client Secret" field
   - Click **Save**

### Step 3: Configure Redirect URLs (Important!)

In Supabase Dashboard → Authentication → URL Configuration:

1. **Site URL**: Set to your application URL
   - For development: `http://localhost:5173`
   - For production: `https://your-app-domain.com`

2. **Redirect URLs**: Add these URLs (one per line):
   ```
   http://localhost:5173/**
   https://your-app-domain.com/**
   ```

3. Click **Save**

## How It Works

### User Flow
1. User clicks "Continue with Google" button
2. Redirected to Google login page (opens in same window)
3. User selects Google account and grants permissions
4. Google redirects back to application
5. Supabase creates/updates user account automatically
6. User profile created in database via trigger
7. User automatically logged in and redirected to dashboard

### Technical Implementation
- Uses Supabase OAuth with Google provider
- Automatic profile sync via database trigger `handle_new_user`
- Handles both new signups and existing user logins
- First user becomes admin automatically
- Extracts user's name from Google profile
- Seamless integration with existing email/phone auth

## Testing

### Quick Test (After Enabling Google in Supabase)
1. Make sure Google provider is enabled in Supabase Dashboard
2. Start the development server: `npm run dev`
3. Navigate to login page: `http://localhost:5173/login`
4. Click "Continue with Google"
5. Select your Google account
6. Grant permissions
7. You should be redirected to dashboard automatically
8. Check that your profile was created in the database

### Verify Profile Creation
1. Go to Supabase Dashboard → Table Editor → profiles
2. You should see a new row with:
   - Your Google email
   - Your name from Google profile
   - Role: 'admin' (if first user) or 'user'
   - ID matching your auth.users ID

## Troubleshooting

### "OAuth configuration error" or "Invalid client"
**Solution:**
- Go to Supabase Dashboard → Authentication → Providers
- Make sure Google provider is **enabled** (toggle is ON)
- If using custom credentials, verify Client ID and Secret are correct
- Click Save after making changes

### "Invalid redirect URL" Error
**Solution:**
- Go to Supabase Dashboard → Authentication → URL Configuration
- Add your application URL to Redirect URLs
- Format: `http://localhost:5173/**` (with /** at the end)
- Click Save

### User Redirected to Login After Google Auth
**Solution:**
- Check browser console for errors
- Verify Google provider is enabled in Supabase
- Check that redirect URL matches exactly
- Clear browser cache and cookies
- Try in incognito/private window

### Profile Not Created After Google Login
**Solution:**
- Check Supabase Dashboard → Table Editor → profiles
- If profile exists, user should be logged in
- If not, check Supabase logs for trigger errors
- Verify database trigger `handle_new_user` is active
- Check RLS policies allow profile creation

### "Access Denied" from Google
**Solution:**
- User may have denied permissions
- Try again and click "Allow" when Google asks for permissions
- Check OAuth consent screen configuration in Google Cloud Console

### Still Seeing Sign-In Option After Google Auth
**Solution:**
- This was the original issue - now fixed!
- Make sure you've pulled the latest code
- Verify the trigger handles OAuth users (confirmed_at is set immediately)
- Check that auth state change listener is working
- Clear application cache and reload

## Important Notes

### For Development
- Use `http://localhost:5173` as redirect URL
- Google OAuth works in development mode
- No HTTPS required for localhost

### For Production
- Use your production domain as redirect URL
- HTTPS is required for production OAuth
- Update redirect URLs in both Supabase and Google Cloud Console
- Test thoroughly before going live

### Security
- Google OAuth uses secure OAuth 2.0 flow
- User data is encrypted in transit
- Supabase handles token management securely
- No passwords stored for Google users
- Email verification handled by Google
- Tokens automatically refreshed

## Additional Resources

- [Supabase Auth Documentation](https://supabase.com/docs/guides/auth)
- [Supabase Google OAuth Guide](https://supabase.com/docs/guides/auth/social-login/auth-google)
- [Google OAuth 2.0 Documentation](https://developers.google.com/identity/protocols/oauth2)
- [Google Cloud Console](https://console.cloud.google.com/)

## Quick Checklist

Before testing Google login, verify:
- [ ] Google provider enabled in Supabase Dashboard
- [ ] Redirect URLs configured in Supabase
- [ ] Site URL set correctly
- [ ] Database trigger `handle_new_user` is active
- [ ] RLS policies allow profile creation
- [ ] Application is running on correct URL

## Support

If you still encounter issues after following this guide:
1. Check Supabase Dashboard → Logs for errors
2. Review browser console for JavaScript errors
3. Verify all configuration steps completed
4. Test with different Google accounts
5. Try in incognito/private browsing mode
6. Check that your Supabase project is active and not paused
