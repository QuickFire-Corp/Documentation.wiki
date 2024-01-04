There are several items to configure in QuickShop before it will run correctly.

## `server.yml`

This file contains one property, `server-id`, that will help QuickShop determine which server a product can be redeemed on.

## `config.yml`

`server-selector-fields` is a list of numbers that correspond to custom field IDs on the products in the store. The values entered in these fields correspond to the value in `server-id`, and the product will be redeemable on servers where the values match. If more than one custom field with a matching ID is present on the product, only the first will be used. It's recommended that these fields are drop-downs rather than text boxes, since a typo can mean the product will not be redeemable on any server. If the field is left blank or not present, it will be redeemable anywhere.

`poll-interval` is the frequency at which QuickShop will check for new purchases, in ticks. Default is 200 (10 seconds.)

`groups-to-sync` is the map of site groups to LuckPerms groups that should be synced. The key is the group ID from the site, which can be determined by going to the "edit group" page on the site and looking at the end of the URL.

`rank-sync-interval` is the frequency at which QuickShop will check for updates to a user's groups, in ticks. Default is 1200 (1 minute.) Groups will be synced immedately on user join and then at this frequency afterward.

The `mysql` block contains standard MySQL connection details. The database must be the same database used by the Invision Community site so QuickShop can read users' account credit. (This information is not available through the API.) QuickShop will also create a table `purchases` to store purchases synced from the site. All instances of QuickShop should use the same purchases table.

Under `api`, the Invision Community API key and API URL are required. The API URL can be found by going to the Invision Community admin panel, going to System -> API -> REST API Reference, clicking `GET /core/hello`, and looking at the URL in the right pane. Copy and paste the part before `/core/hello` only. The API key needs two endpoints: `GET /core/members` for looking up a user by name, and `GET /nexus/purchases` for syncing purchases. It is **HIGHLY RECOMMENDED** to **UNCHECK** "Log", since by default QuickShop will use the API 7 times per minute at a minimum, more if users are actively joining.

For `currency-sync`, there's `site-currency`, which is the currency code for the account credit balance to sync, and `peconomy-currency`, which is the name of the PEconomy currency to sync to. `min-sync-interval` is the minimum time in milliseconds since the last balance sync before another scheduled balance sync will be performed. (Pre- and post-transaction balance syncs will always be performed regardless of this value.) `sync-check-interval` is the time in ticks between scheduled currency sync tasks.

`debug` controls whether SQL queries and other details will be printed to console.

Finally, `products`. Each type of reward is given in the example, so to create more products, you can simply copy and paste the example, change the ID and name, and remove any reward types you don't want. The best reference for this will be the configuration file itself.