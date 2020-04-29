# Incremental-Wall Wiki
## Increments
**Gain Increment:** Increment gained per click.  

**Increment 1:** Adds to the Increment gained per click.  

**Increment 2:** Multiplies the Increment gained per click.  

**Increment 3:** Increases the exponent for the Increment gained per click.  
## Options
**Export:** Gives you the encrypted version of the game's data. Copy and paste this somewhere safe in case you lose your progress.  

**Import:** Paste the encrypted data obtained from exporting and paste it here to wipe the current save and load the imported data.  

**Reset:** By default, a confirmation dialog will appear asking if you want to reset. This completely wipes your save giving you a fresh start to the game with no way to undo.  

**Save:** Manually saves the game to localStorage. The game automatically saves every second.  

**Confirm Reset:** Toggles whether or not to open a confirmation window when you reset.  

**Confirm Challenge:** Toggles whether or not to open a confirmation window when you enter a challenge.  

**Toggle Stats:** Toggles stats on and off.  

**Toggle Unlocks:** Toggles unlocks on and off.  

**Auto Increment 1 buys at x%:** Switches between Auto Increment 1 buying at 10% your current Increment and 100% your current Increment.  

**Discord:** Opens a new tab inviting you to join the official discord server. If you want to tell the developers or the staff team anything, here is where you get direct access. Information and spoilers about the upcoming updates are posted on the discord.  

**Wiki:** Opens a new tab directing you to the wiki (this page). Find tons of information about how to play the game here.  

**Changelog:** Opens a new tab directing you to the changelog. See the whole history of the game's updates here.  

**Confirm Prestige:** Toggles whether or not to open a confirmation window when you Prestige.  

**Confirm Ascension:** Toggles whether or not to open a confirmation window when you Ascend.  
## Automation
**Auto Increment:** Toggles automation for the "Gain Increment" button, clicking the button at a rate that is displayed on the button. The hotkey to enable/disable each Automate is displayed on the button.  

**Auto Increment 1:** Toggles automation for the "Increment 1" button. This Automate buys Increment 1 when the cost is less than or equal to 10% of your current Increment.  

**Auto Increment 2:** Toggles automation for the "Increment 2" button.  

**Auto Increment 3:** Toggles automation for the "Increment 3" button.  

**Keep Auto Increment on Prestige:** When enabled, start each Prestige with "Auto Increment" enabled. The hotkey to enable/disable each Tier-2 Automate is displayed on each button.  

**Keep Auto Increment 1 on Prestige:** When enabled, start each Prestige with "Auto Increment 1" enabled.  

**Keep Auto Increment 2 on Prestige:** When enabled, start each Prestige with "Auto Increment 2" enabled.  

**Keep Auto Increment 3 on Prestige:** When enabled, start each Prestige with "Auto Increment 3" enabled.  
## Scaling
**Scale Increment 1:** Decreases the cost scaling of Increment 1 by the following formula (2^(x*log(8-n))/y) where n = Scale 1's level.  

**Scale Increment  2:** Decreases the cost scaling of Increment 2 by the following formula (10^((10-n)^x) where n = Scale 2's level.  

**Scale Increment  3:** Decreases the cost scaling of Increment 3 by the following formula ((10-(0.2*n))^x) where n = Scale 3's level.  
## Prestige
### Upgrades
**Upgrade 1:** Increases the effect of Increment 1 by +1.  

**Upgrade 2:** Increases the effect of Increment 2 by +1.  

**Upgrade 3:** Increases the effect of Increment 3 by +0.033.  
### P-Increments
**Note:** Prestige Points gained on Prestige is based on total Increment gained during this Prestige, plus the result of Pincrements.  

**Pincrement 1:** Adds to the PP gained on Prestige.  

**Pincrement 2:** Multiplies the PP gained on Prestige.  

**Pincrement 3:** Increases the exponent for the PP gained on Prestige.  
### P-Challenges
**Challenge 1:** Disables all Automation and prevents you from enabling them. Rewarding +15 clicks per second for every Automate.  

**Challenge 2:** Refunds all Upgrades and prevents you from buying them. Rewarding +1 max Upgrade level for all Upgrades.  

**Challenge 3:** All Increment's costs are multiplied by 10,000. Rewarded with a reduction in Increment cost, applied before cost scales.  

**Challenge 4:** After buying any Increment, increase the cost of all Increments by the following formula (1+(0.069^(n+1))) where n = number of Challenge 4 completions.  
## Ascension
### Boosts
_Increment Boosts_  
**Inc Boost 1:** Gain a percent boost to Increment gain over time.  

**Inc Boost 2:** Automation gains extra clicks per second over time.  

**Inc Boost 3:** Each Scaling upgrade receives a different flat bonus. 