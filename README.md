# Welcome to Your Miaoda Project
Miaoda Application Link URL
    URL:https://medo.dev/projects/app-9nyarvfv57gh

# Ayurvedic Health Advisor - Quick Start

## 🚀 Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Start Development Server
```bash
npm run dev
```

The application will be available at: `http://localhost:5173`

## ⚙️ Required Configuration

### 🚨 CRITICAL: Google Authentication Setup (REQUIRED)

**You are seeing this error:**
```
Error 400: "Unsupported provider: provider is not enabled"
```

**This means Google provider is NOT enabled in Supabase.**

### ✅ Fix This Error (5 Minutes):

1. **Open Supabase Dashboard**: https://supabase.com/dashboard
2. **Select project**: `mdpzmmvsonjershziahr`
3. **Go to**: Authentication → Providers
4. **Find Google** in the list
5. **Toggle Google to ON** (turn it green)
6. **Click Save**
7. **Wait 1 minute**
8. **Test again**: http://localhost:5173/login

📖 **Detailed instructions**: [ENABLE_GOOGLE_PROVIDER.md](./ENABLE_GOOGLE_PROVIDER.md)

**Without this step, Google login will NOT work!**

---

### OpenAI API Key (For AI Chatbot)

The AI chatbot requires an OpenAI API key:

1. Go to [Supabase Dashboard](https://supabase.com/dashboard)
2. Select project: `mdpzmmvsonjershziahr`
3. Navigate to: **Settings** → **Edge Functions** → **Secrets**
4. Add secret:
   - Name: `OPENAI_API_KEY`
   - Value: Your OpenAI API key from https://platform.openai.com/api-keys
5. Click **Save**

## 🧪 Testing

### Test Google Login
```bash
npm run dev
```

1. Open `http://localhost:5173/login`
2. Click "Continue with Google"
3. Select your Google account
4. You should be automatically logged in and redirected to dashboard

📖 For detailed testing instructions, see: [GOOGLE_AUTH_TESTING.md](./GOOGLE_AUTH_TESTING.md)

### Run Linter
```bash
npm run lint
```

## 📁 Project Structure

```
src/
├── components/       # Reusable UI components
│   ├── ui/          # shadcn/ui components
│   ├── layouts/     # Layout components (AppLayout)
│   └── common/      # Common components (RouteGuard)
├── contexts/        # React contexts (AuthContext)
├── db/              # Database utilities
│   ├── api.ts       # API functions for database operations
│   └── supabase.ts  # Supabase client
├── pages/           # Application pages
│   ├── admin/       # Admin pages
│   └── doctor/      # Doctor pages
├── types/           # TypeScript type definitions
└── routes.tsx       # Route configuration

supabase/
├── functions/       # Edge Functions
│   └── ayurvedic-chatbot/  # AI chatbot function
└── migrations/      # Database migrations
```

## 🔑 Key Features

- ✅ **Google Authentication** - One-click login with Gmail
- ✅ **Email/Password Auth** - Traditional authentication
- ✅ **Phone OTP Auth** - SMS-based authentication
- ✅ **Health Assessment** - Dosha analysis and health evaluation
- ✅ **Personalized Diet Plans** - Based on dosha type
- ✅ **Exercise & Dinacharya** - Daily wellness routines
- ✅ **AI Chatbot** - OpenAI-powered Ayurvedic assistant
- ✅ **Doctor Dashboard** - Patient management and prescriptions
- ✅ **Admin Panel** - Doctor verification and user management
- ✅ **Role-Based Access** - User, Doctor, and Admin roles

## 👥 User Roles

### User (Default)
- Complete health assessments
- View personalized diet and exercise plans
- Chat with AI assistant
- Track habits and progress

### Doctor (Requires Admin Approval)
- View patient assessments
- Create prescriptions
- Manage diet and exercise plans
- Respond to patient queries

### Admin (First User)
- Approve/reject doctor registrations
- Manage user roles
- Access all system features

## 🔐 Authentication Methods

1. **Email/Password** - Standard authentication
2. **Phone OTP** - SMS verification code
3. **Google OAuth** - One-click with Gmail (MUST be enabled in Supabase)

## 🎨 Design System

- **Primary Color**: Healing Green (HSL 145 65% 35%)
- **Secondary Color**: Vitality Orange (HSL 25 85% 55%)
- **Background**: Earth Tones (HSL 35 25% 97%)
- **Components**: shadcn/ui with Tailwind CSS
- **Theme**: Ayurvedic-inspired with natural elements

## 📚 Documentation

- [Google Auth Setup Guide](./GOOGLE_AUTH_SETUP.md) - Detailed configuration instructions
- [Google Auth Testing](./GOOGLE_AUTH_TESTING.md) - Testing procedures and troubleshooting
- [TODO](./TODO.md) - Development progress and notes

## 🐛 Troubleshooting

### Google Login Not Working

**Problem**: Clicking "Continue with Google" shows error or doesn't work

**Solution**:
1. Check that Google provider is enabled in Supabase Dashboard
2. Verify redirect URLs are configured correctly
3. Clear browser cache and try in incognito mode
4. See [GOOGLE_AUTH_SETUP.md](./GOOGLE_AUTH_SETUP.md) for detailed steps

### AI Chatbot Not Responding

**Problem**: Chatbot shows error or no response

**Solution**:
1. Check that OPENAI_API_KEY is configured in Supabase Edge Functions
2. Verify the API key is valid and has credits
3. Check Supabase logs for errors

### Profile Not Created After Login

**Problem**: User logged in but profile missing

**Solution**:
1. Check Supabase Table Editor → profiles table
2. Verify database trigger `handle_new_user` is active
3. Check RLS policies allow profile creation
4. Try logging out and logging in again

## 🚀 Deployment

### Prerequisites
- Supabase project configured
- Google OAuth enabled
- OpenAI API key configured
- Production domain set up

### Steps
1. Update Supabase redirect URLs with production domain
2. Update Site URL in Supabase to production domain
3. Build the application: `npm run build`
4. Deploy the `dist` folder to your hosting service
5. Test all features in production environment

## 📞 Support

For issues or questions:
1. Check the documentation files in this repository
2. Review Supabase Dashboard logs
3. Check browser console for errors
4. Verify all configuration steps completed

## 📄 License

© 2026 Ayurvedic Health Advisor. All rights reserved.
# Ayurveda
