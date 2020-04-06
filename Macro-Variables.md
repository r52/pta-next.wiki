## Custom Macros
Currently supported variables in Custom Macros:
- `!last_whisper!` - Character name of the most recent whisper received or sent. For example:
  - `/invite !last_whisper!` - Invites the most recent whisperer.
  - `/tradewith !last_whisper!` - Send trade request to the most recent whisperer.
  - `/hideout !last_whisper!` - Goes to the hideout of the most recent whisperer.

## Trade Nofitication
Currently supported variables in Trade Commands:
- `!item!` - The item name
- `!price!` - Numeric price of the item
- `!currency!` - Currency of the price

Example command:
`Your !item! for !price! !currency! is ready to be picked up!`