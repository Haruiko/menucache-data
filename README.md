# menucache-data

Public, read-only restaurant menu catalog for MenuCache.

`catalog.json` contains schema version 1, update date, restaurants, dish options, estimated prices (null when unlisted), and source photo URLs. Restaurant and dish IDs must remain stable across updates. Prices are estimates, not confirmed dine-in prices. Check source and branch availability with your server.

Only published menu facts and source URLs belong here. Images are not hosted here; their rights remain with their respective owners. No app source, personal prices, orders, account details or credentials. MenuCache does not send orders or accept payment.

The app downloads the catalog from the main branch on startup or manual refresh, retaining an offline copy. GitHub may cache the file.
