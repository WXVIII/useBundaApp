# Supabase Configuration Guide

This document explains how to configure Supabase secrets needed for edge functions to work with InstantDB.

## Required Secrets

### 1. OPENAI_API_KEY (Required)

Your OpenAI API key is used by the following edge functions for AI-powered features:
- `generate-workout` - Generate personalized workouts
- `generate-weekly-program` - Create weekly fitness programs
- `nutrition-recommendations` - Generate nutrition plans
- `smart-exercise-recommendations` - AI-powered exercise suggestions
- `daily-workout-recommendations` - Daily workout suggestions
- `ai-fitness-coach` - Interactive fitness coach
- `progress-analysis` - Analyze fitness progress

### 2. INSTANTDB_ADMIN_TOKEN (Required)

Your InstantDB admin token for server-side database operations.
- Default App ID: `589bb168-e8d5-47a5-888e-d1c412575e7c`

## Setup Instructions

### Step 1: Get Your OpenAI API Key

1. Go to [OpenAI API Keys](https://platform.openai.com/api-keys)
2. Create a new secret key (or use an existing one)
3. Copy the full key

### Step 2: Get Your InstantDB Admin Token

1. Go to [InstantDB Dashboard](https://instantdb.dev)
2. Select your app (`589bb168-e8d5-47a5-888e-d1c412575e7c`)
3. Navigate to **Admin Tokens** or **Settings**
4. Create or copy your admin token

### Step 3: Add Secrets to Supabase

1. Go to [Supabase Dashboard](https://app.supabase.com)
2. Select your project `xowiftcacpmnborsfaax`
3. Navigate to **Settings** → **Secrets and Vault**
4. Click **Add Secret**
5. Add the following secrets:
   - **Name:** `OPENAI_API_KEY`
   - **Value:** `<your-openai-api-key>`
   - Click **Save**
6. Repeat for `INSTANTDB_ADMIN_TOKEN` if not already set

### Step 4: Verify Secrets are Active

Run the following to test:
```bash
npx supabase secrets list
```

All secrets should show as "active".

### Step 5: Redeploy Functions (if needed)

If you made changes to environment variable usage or auth logic:
```bash
supabase functions deploy check-subscription
supabase functions deploy check-paystack-subscription
supabase functions deploy generate-workout
supabase functions deploy generate-weekly-program
supabase functions deploy nutrition-recommendations
supabase functions deploy smart-exercise-recommendations
supabase functions deploy daily-workout-recommendations
supabase functions deploy ai-fitness-coach
supabase functions deploy progress-analysis
```

Or deploy all functions at once:
```bash
supabase functions deploy
```

## Architecture Notes

- **Supabase Edge Functions** - Run server-side with secure secret access
- **InstantDB** - Primary database for all data storage
- **OpenAI API** - Called from edge functions only (never from client)
- **Client** - Uses InstantDB directly for authentication and data (InstantDB magic code auth)

## Troubleshooting

### "OPENAI_API_KEY is not set" Error

- Verify the secret was added correctly to Supabase
- Check the secret name exactly matches `OPENAI_API_KEY` (case-sensitive)
- Ensure the secret is marked as "active"
- Redeploy the affected function

### "INSTANTDB_ADMIN_TOKEN is not set" Error

- Verify the token is set in Supabase secrets
- Check it matches your InstantDB admin token exactly
- Ensure you're using the correct App ID

### 500 Errors from Edge Functions

- Check Supabase function logs in Dashboard → Functions
- Verify all required secrets are set
- Check OpenAI API key has sufficient credits
