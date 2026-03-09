# Lessons Learned — The Hard Way

Real lessons from real trades. Read these before you start.

## The Big Ones

### 1. Take Profits — Don't Get Greedy
Had a put that was up +74% midday. Didn't sell. It crashed to -29% by close. The tier system exists for a reason: +30% sell 1/3, +50% sell 1/3, trail the rest. **If you're up big on a weekly, take something off the table.**

### 2. Cash Is a Position
There's no rule that says you have to trade every day. The best weeks sometimes have only 1-2 trades. Forcing a trade in a choppy market is how you bleed out slowly.

### 3. Lotto Tickets Don't Work
Bought deep OTM puts on a momentum stock because they were "cheap." They expired worthless. If the only reason you're buying is "it's cheap," you don't have a thesis. **Cheap options are cheap for a reason.**

### 4. Always Check the Calendar
Bought puts right before a Supreme Court ruling we didn't know about. The ruling flipped our thesis. Lost money on what should have been a good trade. **5 minutes checking the economic/legal calendar saves hundreds.**

### 5. "Sell at Open" Doesn't Mean 9:30:00
We used to fire market orders the instant the bell rang. Bad idea. Now we watch 1-5 minutes of price action first. If it's running our way, we let it run. If it's flat, we sell quickly. If it's against us, we sell immediately. **Read the open, don't race it.**

### 6. Overnight Holds Need Time
Holding a 0DTE or 1DTE option overnight is gambling, not trading. Theta will eat you alive. Minimum 3-5 DTE for overnight holds. 1DTE = day trade only.

### 7. PDT Rules Will Trap You
On a margin account under $25K, you get 3 day trades per 5 business days. This WILL force you to hold positions overnight that you wanted to close. Plan for it. Use a cash account or PDT-free broker if possible.

### 8. Duplicate Orders Are Real
If you have automated systems AND manual execution, make sure only ONE fires. We accidentally doubled a position because both a cron job and a manual order executed. **Build in safeguards.**

### 9. API Outages Happen at the Worst Time
Your broker's API will go down during the most volatile market moments. Have a backup plan — a phone app, a web interface, something. Don't rely on a single execution path.

### 10. Hedges Don't Have to Lose Money
We bought a put spread as a hedge before FOMC. The market went UP (good for our calls) but the put spread still made a small profit because of the vol spike. **Defined-risk hedges can win both ways.**

### 11. Ride the Wave
In a real selloff or rally, the tiered exit system is too conservative. When the market is moving 2%+ in your direction, LET IT RUN. The tier system is for normal, choppy days. **Momentum days = ride it.**

### 12. Size Down After Losses
After 2 consecutive losses, cut your position size in half. After 3, stop trading for the day. Revenge trading after losses is the fastest way to blow an account. **The market will be there tomorrow.**

## Quick Rules
- Don't buy weeklies on Thursday or Friday
- Don't hold through FOMC/CPI without a hedge
- Don't average down on losing weeklies
- Don't chase a move that already happened
- Don't trade on emotion after a loss
- Don't risk more than 5% on any single trade
- DO keep a journal — write down every trade and why
- DO review weekly — patterns emerge over time
