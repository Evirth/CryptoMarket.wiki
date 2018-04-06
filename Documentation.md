# Config file
### Price
Price is the value of one Diamond in USD. By default 1 Diamond is the equivalent of $100.
### Lang
The language of messages.
You can create Your own by editing 'messages_en.yml' in Resources directory and saving it with name i.e. 'messages_pl.yml' then set `lang: pl`.
### Fee
The Transaction Fee for transfers and exchanges as a percentage. Default value is `0.1`.

# Permissions
### cryptomarket.player
Gives access to commands:
* help
* balance
* withdraw
* deposit
* transfer
* exchange
* price
* global
* stats
* history
* top
### cryptomarket.admin
Gives access to commands:
* add
* remove
* balance [player]
* stats [player]
* history [player]
### cryptomarket.*
Gives access to all commands.

### Additionally (cryptomarket.admin contains them):
* cryptomarket.balance.others
* cryptomarket.history.others
* cryptomarket.stats.others

# Commands
The alias for `/cryptomarket` is `/cm`.
* Command parameters inside `[...]` are **optional**
* Command parameters inside `<...>` are **required**

**!!! For cryptocurrencies whose name contains spaces, use '-' instead of it. (i.e. `bitcoin-gold`) !!!**


## Help
Displays a list of commands and explains their use.

### Command
`/cm` or `/cm help [page/command]`

### Example
`/cm help 2` - Displays the second page of help book.

`/cm help withdraw` - Shows how to use the command _withdraw_.


## Balance
Shows current balance.

### Command
`/cm balance [player]`

### Example
`/cm balance` - Shows Your balance.

`/cm balance Evirth` - Shows Evirth's balance. Requires `cryptomarket.admin` permission.


## Withdraw
Exchanges cryptocurrencies for Diamonds.

### Command
`/cm withdraw <amount> <crypto>`

`<amount>` is always the amount of Diamonds to withdraw.

`<crypto>` is the cryptocurrency from Your balance You want to withdraw.

### Example
`/cm witdraw 1 bitcoin` - Withdraws Bitcoins of worth equivalent to 1 Diamond.

`/cm withdraw all iota` - Withdraws all Diamonds that come from IOTA from Your balance.


## Deposit
Exchanges Diamonds for cryptocurrencies.

### Command
`/cm deposit <amount> <crypto>`

`<amount>` is always the amount of Diamonds to deposit.

`<crypto>` is the cryptocurrency You want to get.

### Example
`/cm deposit 1 ethereum-classic` - Exchanges 1 Diamond for Ethereum Classic.


## Transfer
Transfers Your cryptocurrency to another Player's account.

### Command
`/cm transfer <crypto> <amount>[d] <toPlayer>`

`<crypto>` is the cryptocurrency You want to transfer.

`<amount>[d]` is the amount of cryptocurrency to transfer. If comes with letter 'd' at the end, then amount means amount of Diamonds in specified cryptocurrency.

`<toPlayer>` is the player's name You want to transfer the crypto.

### Example
`/cm transfer bitcoin 0.023 Evirth` - Transfers 0.023 Bitcoin to player Evirth.

`/cm transfer bitcoin 2d Evirth` - Transfers amount of Bitcoins equivalent to worth of 2 Diamonds to player Evirth.

`/cm transfer lisk all Evirth` - Transfers all Lisk coins You have, to player Evirth.


## Exchange
Exchanges cryptocurrency for another one.

### Command
`/cm exchange <fromCrypto> <amount>[d] <toCrypto>`

`<fromCrypto>` is the cryptocurrency You want to exchange.

`<amount>[d]` is the amount of cryptocurrency to exchange. If comes with letter 'd' at the end, then amount means amount of Diamonds in specified cryptocurrency.

`<toCrypto>` is the cryptocurrency You want to get.

### Example
`/cm exchange bitcoin 0.023 iota` - Exchanges 0.023 Bitcoin for IOTA.

`/cm exchange tether 2d bitcoin-cash` - Exchanges amount of Theter equivalent to worth of 2 Diamonds for Bitcoin Cash.

`/cm exchange lisk all iota` - Exchanges all Lisk coins You have, for IOTA.


## Price
Shows the current price of cryptocurrency.

### Command
`/cm price [crypto]`

`[crypto]` is the cryptocurrency.

### Example
`/cm price` - Shows the top 10 cryptocurrencies prices.

`/cm price ripple` - Shows the Ripple coin price.


## Global
Shows the global data like market cap, 24h volume, BTC dominance.

### Command
`/cm global`


## Stats
Shows the statistics (how many Diamonds You've deposited and withdrawn so far).

### Command
`/cm stats [player]`

### Example
`/cm stats` - Shows Your statistics.

`/cm stats Evirth` - Shows Evirth's statistics. Requires `cryptomarket.admin` permission.


## History
Shows the transaction history.

### Command
`/cm history [page/player]`

### Example
`/cm history 2` - Displays the second page of Your transaction history.

`/cm history Evirth` - Displays the first page of Evirth's transaction history. Requires `cryptomarket.admin` permission.

`/cm history Evirth 3` - Displays the third page of Evirth's transaction history. Requires `cryptomarket.admin` permission.


## Top
Shows a list of the best investors on the server.

### Command
`/cm top`


## Add
Adds the balance to a specific player.

### Command
`/cm add <player> <amount>[d] <crypto>`

`<player>` is the player's name You want to give some cryptocurrency.

`<amount>[d]` is the amount of cryptocurrency to give. If comes with letter 'd' at the end, then amount means amount of Diamonds in specified cryptocurrency.

`<crypto>` is the cryptocurrency You want to give.

### Example
`/cm add Evirth 2 bitcoin` - Gives Evirth 2 Bitcoins.

`/cm add Evirth 2d bitcoin` - Gives Evirth the amount of Bitcoin coins equivalent to worth of 2 Diamonds.


## Remove
Removes the balance of a specific player.

### Command
`/cm remove <player> <amount>[d] <crypto>`

`<player>` is the player's name You want to remove some cryptocurrency.

`<amount>[d]` is the amount of cryptocurrency to remove. If comes with letter 'd' at the end, then amount means amount of Diamonds in specified cryptocurrency.

`<crypto>` is the cryptocurrency You want to remove.

### Example
`/cm remove Evirth 2 bitcoin` - Removes Evirth's 2 Bitcoins.

`/cm remove Evirth 2d bitcoin` - Removes Evirth the amount of Bitcoin coins equivalent to worth of 2 Diamonds.

`/cm remove Evirth all bitcoin` - Removes all Evirth's Bitcoins.