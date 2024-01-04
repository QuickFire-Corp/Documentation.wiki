# Features
## Purchase sync
- Plugin will pull purchases from site and put in database, keeping track of whether purchase was redeemed or not.
- Custom field dropdown can be added to products, and server will only allow redemption of items if the server dropdown matches the value listed in the config or is missing.
- Available reward types:
  - Items
    - Items are described in `items.yml` and then referred to in `config.yml` by ID
    - Items are stored in XItemStack format (see [here](https://github.com/CryptoMorin/XSeries/wiki/XItemStack))
  - Commands (PAPI support)
  - Sounds
  - UltraCosmetics keys and rewards
  - BattlePass level upgrade and pass upgrade
## Ranks synced from site to server
- Only groups specified in the config section `groups-to-sync` will be synced.
  - For each line, the key is the group ID from the site. The group ID can be determined by going into the "edit group" page in the site admin panel and looking at the end of the URL.
- Ranks are synced on join and on a configurable interval after that.
## Account credit is synced from site to server and back when changed.
- In the config, an existing PEconomy currency (e.g. "dollars") and a site currency (e.g. "RUB") must be specified.
- Balance is synced on join and on a configurable interval after that.
- Before a transaction, QuickShop checks to ensure the site balance hasn't changed since it synced last. If it has, the transaction is cancelled to prevent issues, the wallet is re-synced immediately, and the wallet owner is notified.
  - Offline users can be given money, but a second attempt may be required in order to sync the offline user's wallet.
- After each transaction, the new balance is immediately written to the site database, without affecting other site currencies.
- Users can use `/pay` to send site currency with the permission `quickshop.pay`
  - Only the sender needs this permission.
  - Note that if the QuickShop currency is accessible through Vault, Essentials and other plugins that use the Vault API may bypass this restriction.
