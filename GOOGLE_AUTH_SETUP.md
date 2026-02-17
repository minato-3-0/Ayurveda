# Google Authentication Setup Guide

## Overview
The Ayurvedic Health Advisor application now supports Google Sign-In/Sign-Up using Supabase SSO (Single Sign-On).

## Features Added
- ✅ Google Sign-In button on Login page
- ✅ Google Sign-Up button on Signup page
- ✅ Automatic profile creation for Google users
- ✅ Seamless authentication flow

## Configuration Required

### Step 1: Enable Google SSO in Supabase Dashboard

1. Go to your Supabase Dashboard: https://supabase.com/dashboard
2. Select your project: `mdpzmmvsonjershziahr`
3. Navigate to **Authentication** → **Providers**
4. Find **Google** in the list of providers
5. Toggle **Enable Sign in with Google**

### Step 2: Configure Google OAuth Credentials

You have two options:

#### Option A: Use Supabase's Default Google OAuth (Easiest)
- Simply enable Google provider in Supabase
- No additional configuration needed
- Uses Supabase's shared OAuth credentials

#### Option B: Use Your Own Google OAuth Credentials (Recommended for Production)

1. **Create Google Cloud Project**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select existing one

2. **Enable Google+ API**
   - In the Google Cloud Console, go to **APIs & Services** → **Library**
   - Search for "Google+ API"
   - Click **Enable**

3. **Create OAuth 2.0 Credentials**
   - Go to **APIs & Services** → **Credentials**
   - Click **Create Credentials** → **OAuth client ID**
   - Choose **Web application**
   - Add authorized redirect URIs:
     ```
     https://mdpzmmvsonjershziahr.supabase.co/auth/v1/callback
     ```

4. **Configure in Supabase**
   - Copy the **Client ID** and **Client Secret**
   - In Supabase Dashboard → Authentication → Providers → Google
   - Paste the credentials
   - Save changes

### Step 3: Configure Redirect URLs

In Supabase Dashboard → Authentication → URL Configuration:
- Add your application URL to **Site URL**: `https://your-app-domain.com`
- Add to **Redirect URLs**:
  - `http://localhost:5173` (for local development)
  - `https://your-app-domain.com` (for production)

## How It Works

### User Flow
1. User clicks "Continue with Google" button
2. Redirected to Google login page
3. User authenticates with Google
4. Google redirects back to application
5. Supabase creates/updates user account
6. User profile automatically created in database
7. User redirected to dashboard or onboarding

### Technical Implementation
- Uses Supabase SSO with domain `miaoda-gg.com`
- Automatic profile sync via database trigger
- First user becomes admin automatically
- Seamless integration with existing email/phone auth

## Testing

### Local Development
1. Start the development server: `npm run dev`
2. Navigate to login or signup page
3. Click "Continue with Google"
4. Complete Google authentication
5. Verify redirect back to application

### Production
1. Ensure production URL is configured in Supabase
2. Test Google login flow
3. Verify profile creation in database
4. Check role assignment (first user = admin)

## Troubleshooting

### "Invalid redirect URL" Error
- Verify redirect URL is added in Supabase Dashboard
- Check that URL matches exactly (including protocol)

### "OAuth configuration error"
- Ensure Google provider is enabled in Supabase
- Verify OAuth credentials are correct
- Check Google Cloud Console for API enablement

### User Not Redirected After Login
- Check browser console for errors
- Verify `redirectTo` URL is correct
- Ensure Site URL is configured in Supabase

### Profile Not Created
- Check database trigger is active: `on_auth_user_confirmed`
- Verify RLS policies allow profile creation
- Check Supabase logs for errors

## Security Notes

- Google SSO uses secure OAuth 2.0 flow
- User data is encrypted in transit
- Supabase handles token management
- No passwords stored for Google users
- Email verification handled by Google

## Additional Resources

- [Supabase Auth Documentation](https://supabase.com/docs/guides/auth)
- [Google OAuth 2.0 Documentation](https://developers.google.com/identity/protocols/oauth2)
- [Supabase SSO Guide](https://supabase.com/docs/guides/auth/sso)

## Support

If you encounter issues:
1. Check Supabase Dashboard logs
2. Review browser console errors
3. Verify all configuration steps completed
4. Test with different Google accounts
