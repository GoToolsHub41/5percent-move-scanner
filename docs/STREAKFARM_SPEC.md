# StreakFarm — Complete Build Specification

## 🎮 Core App Structure
- **Frontend:** Telegram Mini App built with React + Vite + TypeScript + Tailwind CSS
- **Backend:** Lovable Cloud (Supabase) with Edge Functions
- **Blockchain:** TON Connect integration for wallet

## 🗄️ Database Tables
- `profiles` — User data, streak tracking, points, wallet info, referral codes
- `boxes` — Mystery boxes (common/rare/legendary), expiry, points
- `badges` — Achievement system with multipliers, NFT conversion ready
- `user_badges` — User-badge relationships
- `tasks` — Daily/social/referral/wallet tasks
- `task_completions` — Task completion tracking
- `leaderboards` — Rankings (weekly, all-time, referrals, badges)
- `referrals` — Referral tracking with bonuses
- `points_ledger` — Transaction history
- `events` — Analytics/anti-bot tracking
- `admin_config` — Dynamic configuration

## 🎁 Mystery Box System
- Hourly generation (24 boxes/day max)
- 3 rarities: Common (85%), Rare (14%), Legendary (1%)
- Points: 50-500 (common), 200-2000 (rare), 1000-10000 (legendary)
- 2-hour expiry window
- Badge multipliers apply to final points

## 🔥 Streak System
- Daily check-in (1 per calendar day)
- Streak counter with best streak tracking
- Streak badges at milestones (7, 30, 100 days)
- Visual fire trail animation for active streaks

## 🏆 Badge System
- Categories: streak, achievement, wallet, special
- Rarities: common, rare, epic, legendary, mythic
- Permanent multipliers (1.1x - 2.0x)
- NFT conversion ready (can_convert_to_nft flag)
- Supply limits and availability windows

## 📊 Leaderboard
- All-time points ranking
- Weekly points ranking
- Referral count ranking
- Badge count ranking

## 👥 Referral System
- Unique ref_code per user
- Deep link: `t.me/bot?start={ref_code}`
- Bonus points for referrer and referee
- Telegram share integration

## 👛 TON Wallet
- TON Connect UI integration
- Wallet badge on first connect
- Wallet-gated tasks
- Future NFT minting ready

## 📱 UI Components
- `SplashScreen` — Animated loading + Telegram prompt
- `AppLayout` — Main layout wrapper
- `TopHeader` — Points, streak, wallet display
- `BottomNav` — Navigation tabs
- `PageTransition` — Smooth route transitions
- `BoxCard/BoxOpenAnimation` — Box interactions
- `BadgeCard/BadgeDetail` — Badge displays
- `CheckinCard` — Daily streak UI
- `TaskList/AdWatchCard` — Task system
- `LeaderboardView` — Rankings display
- `ReferralCard` — Share referrals
- `WalletBanner/WalletConnectCard` — Wallet prompts

## ⚡ Edge Functions
- `telegram-auth` — Telegram WebApp authentication
- `daily-checkin` — Streak processing
- `generate-boxes` — Hourly box generation
- `expire-boxes` — Box expiry handling
- `open-box` — Box opening with multipliers
- `complete-task` — Task completion
- `award-wallet-badge` — Wallet badge award
- `send-telegram-notification` — Push notifications

## 🔐 Security
- RLS policies on all tables
- Telegram initData validation
- IP/fingerprint tracking (anti-bot)
- User ban/flag system

---

## 🏗️ Architecture Diagram

```mermaid
graph TD
    subgraph Client [Telegram Mini App]
        UI[React + Vite + Tailwind]
        TC[TON Connect]
    end

    subgraph Backend [Supabase / Lovable Cloud]
        subgraph DB [Database]
            Profiles[profiles]
            Boxes[boxes]
            Badges[badges]
            Tasks[tasks]
            Leaderboards[leaderboards]
            Referrals[referrals]
        end

        subgraph EF [Edge Functions]
            Auth[telegram-auth]
            CheckIn[daily-checkin]
            GenBoxes[generate-boxes]
            ExpBoxes[expire-boxes]
            OpenBox[open-box]
            CompTask[complete-task]
            WalletBadge[award-wallet-badge]
        end

        Auth --> Profiles
        CheckIn --> Profiles
        GenBoxes --> Boxes
        ExpBoxes --> Boxes
        OpenBox --> Boxes
        OpenBox --> Profiles
        CompTask --> Tasks
        CompTask --> Profiles
        WalletBadge --> Badges
        WalletBadge --> Profiles
    end

    subgraph Blockchain [TON Network]
        Wallet[User Wallet]
    end

    UI -- API Calls --> EF
    UI -- Read Data --> DB
    TC -- Connect --> Wallet
    TC -- Verify --> EF
```
