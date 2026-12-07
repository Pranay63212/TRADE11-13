# Lucid 25K plan: what to do from now on

Items marked [Unverified] come from third-party guides or my own reasoning, not from Lucid. If Lucid's email says something different, follow the email.

## Step 1: Buy (today)
- Read the checkout agreement first. Press Ctrl+F and search "approval" and "automated". The Terms you checked say automation is permitted.
- Pick **LucidPro 25K**, **DLL ON**, platform **Tradovate / NinjaTrader (CQG)**, not Rithmic.
- Use a discount code. The total should be about $76–$95. Don't add anything else.
- Put your own legal name and address on the account. Put your dad's name and billing address in the card fields, and make sure he knows about the charge.
- Screenshot the receipt.

## Step 2: Connect (today)
1. Copy the **Tradovate username and password** from the Lucid dashboard or email. Paste it; don't retype it.
2. Log in at **trader.tradovate.com**. Choose **Non-Professional** on the CME form, and the **Prop Simulation** environment.
3. In NinjaTrader:
   - Tools → Settings → General: tick **Multi-provider**, click OK, then **restart**.
   - Connections → **Configure**: double-click **NinjaTrader**, paste the login, set **Account Type: Simulation**, name it **Lucid**, and click OK.
   - Connections → **Lucid**. It should turn green.
4. Send Claude a screenshot of the **Accounts** tab showing the Lucid account at $25,000. Cover the login details.

## Step 3: Get the computer ready (before Thursday)
- Settings → System → Power: sleep **Never** when plugged in.
- Laptop: Control Panel → Power Options → "When I close the lid" → **Do nothing**.
- Settings → Windows Update → **Pause updates**.
- Keep it plugged in. Use ethernet if you can.

## Step 4: Start the strategy (Thursday Dec 10, evening)
1. Open a **MNQ MAR27** 5-minute chart with **ETH** trading hours.
2. Right-click → Strategies → add **AmdIfvgHalfR**. Settings:
   - Account: **Lucid**
   - Risk **200**, Max contracts **20**, Target **0.5**
   - ntfy topic **amdbot-7f3k9q2x81**
   - Check **Enabled**
3. **Disable the Sim101 copy.**
4. Check that you get the "NinjaTrader bot running" phone alert.

## Step 5: First trade check
- In **trader.tradovate.com**, look at **Orders**. Both the stop and target should be there, ideally linked as OCO or a bracket.
- The quantity should match the `ENTER ...` line in NinjaScript Output.
- If either is wrong, disable the strategy and send Claude a screenshot.

## Every morning
1. Check the phone alerts: did you get "running", and any trades?
2. Open the Lucid dashboard. Check the balance and the **max loss line**, because NinjaTrader doesn't show the drawdown.
3. If the computer was off overnight:
   - Check Tradovate **Positions** and **Orders**, and **cancel any leftover orders** if there's no open position.
   - Restart NinjaTrader, connect to Lucid, and re-enable the strategy.

## Never do
- Never change risk, target or times because of a few bad days.
- Never trade NQ minis. Use MNQ only.
- Never run the strategy on two computers, or on two accounts in opposite directions (that counts as hedging).
- Never share your Tradovate, Alpaca or ntfy details.

## Dates
- **Dec 10:** roll DEC26 → **MAR27**. Disable the strategy, change the chart contract, then re-enable it.
- [Unverified] **Dec 24 and Dec 31:** early closes. **Dec 25 and Jan 1:** closed. Consider turning the bot off around holidays.
- [Inference] **About Mar 11, 2027:** roll MAR27 → **JUN27**. MAR27 expires Mar 19.
- **Every 30 days:** you must have at least one trade, or Lucid deletes the account. The bot normally trades every week.

## Milestones
- **Pass the eval:** balance reaches **$26,250** (+$1,250). There's no consistency rule and no time limit. The simulations put the median at about 3 months.
- **Funded:** same $200 risk. Before you can request a payout:
  - your balance must be at least **$26,600**;
  - you need at least $250 profit since the last payout;
  - your largest day must be at most 40% of profit since the last payout.
- **First payout:** $500 minimum, $1,000 maximum, 90/10 split.
- [Unverified] **ID check** at the first payout: photo ID, proof of address and a selfie. The payout company also has its own check and tax form.

## Odds
- Realistic chance of passing: **40–60%**. Nothing is guaranteed.
- 5 losing trades in a row (about $1,000) fails the account.
