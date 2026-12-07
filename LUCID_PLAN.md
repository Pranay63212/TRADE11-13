# Lucid 25K plan, from the beginning

Items marked [Unverified] come from third-party guides or my own reasoning, not from Lucid. If Lucid's email says something different, follow the email.

---

## PART 1: Tonight. Update the strategy and test it on Sim101 (free)

### 1. Install the updated strategy
1. Open the **AmdIfvgHalfR.cs** file Claude sent in Notepad. Press **Ctrl+A**, then **Ctrl+C**.
2. In NinjaTrader, go to **New → NinjaScript Editor** and open **Strategies → AmdIfvgHalfR**.
3. Click in the code. Press **Ctrl+A**, **Delete**, then **Ctrl+V**.
4. Press **F5** to compile. You should see **no errors** at the bottom. Close the editor.

### 2. Put it on the chart
1. Open an **MNQ DEC26**, **5-minute** chart with **ETH** trading hours.
2. Right-click → **Strategies**. If an old AmdIfvgHalfR is under Configured, **Remove** it.
3. Double-click **AmdIfvgHalfR** and set:
   - Account: **Sim101**
   - Risk **200**, Max contracts **20**, Target **0.5**
   - ntfy topic **amdbot-7f3k9q2x81**
   - Check **Enabled**, then click **OK**.

### 3. Check it
- Within a minute you should get **"NinjaTrader bot running"** with the Asian range.
- At **midnight** you should get **"Asian range done."**
- Overnight you may get a trade or "skipped" alert. Not every night has a trade.

### 4. Computer setup (do once)
- Settings → System → Power: sleep **Never** when plugged in.
- Laptop: Control Panel → Power Options → "When I close the lid" → **Do nothing**.
- Settings → Windows Update → **Pause updates**.
- Keep it plugged in and NinjaTrader open.

### 5. Morning
Send Claude screenshots of the phone alerts and **NinjaScript Output** (New → NinjaScript Output).

---

## PART 2: Tomorrow (or once Sim101 looks OK). Buy Lucid

### 6. Buy
- Read the checkout agreement first. Press Ctrl+F for "approval" and "automated". The Terms already say automation is permitted.
- Pick **LucidPro 25K**, **DLL ON**, platform **Tradovate / NinjaTrader (CQG)**, not Rithmic.
- Use a discount code. The total should be about $76–$95. Don't add anything else.
- Put your own legal name and address on the account. Put your dad's name and billing address in the card fields, and make sure he knows about the charge.
- Screenshot the receipt.

### 7. Tradovate first sign-in
1. Copy the **Tradovate username and password** from the Lucid dashboard or email. Paste it; don't retype it.
2. Log in at **trader.tradovate.com**. Choose **Non-Professional** on the CME form, and the **Prop Simulation** environment.

### 8. Connect NinjaTrader
1. Tools → Settings → General: tick **Multi-provider**, click OK, then **restart NinjaTrader**.
2. Connections → **Configure**: double-click **NinjaTrader**, paste the Tradovate login, set **Account Type: Simulation**, name it **Lucid**, and click OK.
3. Connections → **Lucid**. It should turn green.
4. Send Claude a screenshot of the **Accounts** tab showing the Lucid account at $25,000. Cover the login details.

Keep the strategy on **Sim101** until Thursday.

---

## PART 3: Thursday Dec 10, evening. Go live on Lucid

### 9. Switch over
1. On the chart, right-click → Strategies → **Remove** the Sim101 copy.
2. Change the chart to **MNQ MAR27** (5-minute, ETH).
3. Add **AmdIfvgHalfR** with:
   - Account: **Lucid**
   - Risk **200**, Max **20**, Target **0.5**
   - ntfy topic
   - Check **Enabled**
4. Check that you get the "bot running" alert.

### 10. First trade check
- In **trader.tradovate.com** → **Orders**, both the stop and the target should be there, ideally linked as OCO or a bracket.
- The quantity should match the `ENTER ...` line in NinjaScript Output.
- If anything is wrong, disable the strategy and send Claude a screenshot.

---

## Every day after that
1. Check the alerts: "running", "Asian range done", then trades.
2. Open the Lucid dashboard. Check the balance and the **max loss line**, because NinjaTrader doesn't show the drawdown.
3. If the computer was off overnight:
   - Check Tradovate **Positions** and **Orders**, and **cancel leftover orders** if there's no open position.
   - Restart NinjaTrader, connect, and re-enable the strategy.

## Never do
- Never change risk, target or times after a few bad days.
- Never trade NQ minis. Use MNQ only.
- Never run the strategy on two computers or two accounts at once.
- Never share your Tradovate, Alpaca or ntfy details.

## Dates
- **Dec 10:** switch to **MAR27**.
- [Unverified] **Dec 24 and Dec 31:** early closes. **Dec 25 and Jan 1:** closed. Consider turning the bot off those days.
- [Inference] **About Mar 11, 2027:** switch to **JUN27**.
- Lucid deletes the account after **30 days without a trade**. The bot normally trades weekly.

## Milestones
- **Pass:** balance reaches **$26,250**. There's no time limit and no consistency rule in the eval. The simulations put the median at about 3 months.
- **Funded:** keep $200 risk. Before you can request a payout:
  - your balance must be at least **$26,600**;
  - you need at least $250 profit since the last payout;
  - your largest day must be at most 40% of that profit.
- **First payout:** $500 to $1,000, 90/10 split.
- [Unverified] **ID check at the first payout:** photo ID, proof of address and a selfie.

## Odds
- Realistic chance of passing: **40–60%**. Nothing is guaranteed.
- About 5 losing trades in a row ($1,000) fails the account.
