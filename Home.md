# PTA-Next Features

## Custom Macros
- Chat macros inserts the command into PoE chat. For example, set a macro to the PoE command `/hideout` to quickly go to your hideout using the macro.
- [Macro Variables](https://github.com/r52/pta-next/wiki/Macro-Variables) are supported for defining macros that invites or sends a trade request to the most recent whisperer.
- URL macros open up the URL in your browser.

### Sample
![Custom Macros](https://i.imgur.com/Yla2t1T.png)

## Trade UI
![](https://i.imgur.com/JUPfIXd.png)
- [MercuryTrade](https://github.com/Exslims/MercuryTrade) style trade notification UI
  - `Disabled` by default
- `Client.txt` path must be set under the `Client` tab in the settings in order for the Trade UI to work
- Change the `Enable Trade UI` option under the `Trade UI` tab to enable/disable the  feature.

### Trade Bar

***

![](https://i.imgur.com/QGAJC31.png)
- Quick access hideout button to go to your hideout

***

![](https://i.imgur.com/vmIwems.png)
- Brings up a test trade notification
- Reposition the notification to your liking. Its position will be saved.
- Multiple notifications will either stack on top or below each other. Use the setting `Trade Notification Stack Direction` to set the preferred direction.

***

![](https://i.imgur.com/fnHg4kJ.png)
- Brings up Stash Highlight setup
- Enable the `Stash highlighting` option in the settings under the `Trade UI` tab to enable stash highlighting
- Resize and align the grid with your stash tab
- Click `Setup Stash Highlighting` again to dismiss
![](https://i.imgur.com/xRAodon.png)

***

![](https://i.imgur.com/5nnVRh0.png)
- Brings up a popup showing you the recent trade notification history
- Historical trade notifications can be deleted or restored

***

![](https://i.imgur.com/ERoRRZk.png)
- Shortcut to open the settings window

### Trade Notification

***

![](https://i.imgur.com/kloGp2R.png)
- Window is resizable
- ![#fff200](https://placehold.it/15/fff200/000000?text=+) Name of the item
- ![#ff7f27](https://placehold.it/15/ff7f27/000000?text=+) Player name of the trade request
- ![#0ed145](https://placehold.it/15/0ed145/000000?text=+) (For incoming trades only) Name of the tab and location of the item in the tab
  - Mouse over this area to highlight the stash cell
  - `Stash highlighting` option in the settings under the `Trade UI` tab must be enabled for this to work
  - Use the `Setup Stash Highlighting` button on the Trade Bar to setup your stash alignment
- ![#b83dba](https://placehold.it/15/b83dba/000000?text=+) Elapsed time since the trade message
- ![#00a8f3](https://placehold.it/15/00a8f3/000000?text=+) Preset replies
  - Change these in the settings under the `Trade UI` tab
  - Certain message customization variables are supported in these replies. See [Macro Variables](https://github.com/r52/pta-next/wiki/Macro-Variables) for more details.
  ![](https://i.imgur.com/CUK90hF.png)
- ![#fdeca6](https://placehold.it/15/fdeca6/000000?text=+) Incoming/Outgoing trade, price, and currency of the trade
  - Green left arrow = incoming trade
  - Red right arrow = outgoing trade
- ![#ec1c24](https://placehold.it/15/ec1c24/000000?text=+) Party commands
  - Incoming: Invite/Trade/Kick
  - Outgoing: Hideout/Trade/Leave Party