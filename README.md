# GTA6 StatTracker

A community stat tracker for Grand Theft Auto 6: public player profiles, leaderboards, and historical snapshots with charts. Built solo with Claude Code.

## Status

Working MVP in active development (Oct-Nov 2026). The source code is being cleaned up for public release; this repository currently documents the project.

## What it does

- Public player lookup at /u/username with latest stats
- - Email magic-link sign-in
  - - Dashboard: overview, add a snapshot, history
    - - Global leaderboard sortable by money, KD, RP and earnings per hour
      - - Free and Pro tiers (Pro unlocks historical multi-axis charts)
        - - Seeded demo players so the app is usable on first run
         
          - Tracked per snapshot: total money earned, earnings per hour, rank/RP, player kills and deaths (KD computed automatically), missions and heists completed with success rates, and a timestamp.
         
          - ## Stack
         
          - - Next.js 15 (App Router) and React 19
            - - MongoDB (native driver)
              - - Tailwind CSS and shadcn/ui
                - - Recharts for historical charts
                  - - Stripe checkout and email delivery are currently mocked, ready to be wired to real credentials
                   
                    - ## How it was built
                   
                    - The project follows a phased roadmap (server-rendered landing and player profiles, brand Open Graph images, caching, input hardening), with a written plan, verification and security review for each phase. Development is driven with Claude Code, with small focused commits.
                   
                    - ## Roadmap
                   
                    - - Real Stripe billing and transactional email
                      - - API hardening and rate limiting
                        - - Public source release
                          - 
