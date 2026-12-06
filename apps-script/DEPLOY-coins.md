# Deploy sheet script v10 "coins" (TEST backend first)
Account: mrjohnson808@gmail.com
TEST web app: https://script.google.com/macros/s/AKfycbz2XyYeAkx55bjxd7owyqvByPX4tNU91qA5FtRJz4HR5hS6JcbdLOOnn6B1CPFWsm0W/exec
TEST sheet: https://docs.google.com/spreadsheets/d/1_x-dVyYlQ6SbKfaFvnZoY6KtXGpLuiGDBkdzwEFvNp8 (Extensions > Apps Script, or the script.google.com project that owns the exec URL above)
Do NOT touch the live project (AKfycbwWw6Nk...) or live sheet 1F0-6YmYz... until the live client is ready.

1. Open the TEST Apps Script project. In Code.gs select all and replace with /workspace/coins-work/Code.gs
   (= table-rush-test/apps-script/Code.v10-coins.gs; it is the deployed "locks" script plus the coins section at the bottom). Save.
2. Optional: function menu > setupCoins > Run once (makes the Coins tab; it is also made on first use).
   Coins tab: Name | Coins | Updated | Recent ops (game use; do not edit). You may change a kid's Coins number by hand.
3. Deploy > Manage deployments > pencil (edit) on the EXISTING web app > Version: New version > Deploy.
   Same deployment = same /exec URL. Do not create a new deployment.
4. Check: <exec>?action=version shows "version":10 ... "coins":true
5. Try it: sign in on the test site, answer a few, wait ~6 s: a Coins row appears. Sign in as the same kid on another device: same total.

LIVE later (only after the live client is built and pushed): same steps with /workspace/coins-work/Code.live.gs in the LIVE project
(AKfycbwWw6Nk.../exec, sheet 1F0-6YmYz...). It is the current live script (q/locks-live/Code.gs) plus the same coins section.
