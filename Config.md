The configuration files for GTS can be located as follows:

| Specifications | File Location |
|----------------|---------------|
|  Base Settings | [/config/gts/gts.conf](https://github.com/NickImpact/GTS/blob/master/src/main/resources/gts.conf)   |
|  Lang Settings | [/config/gts/messages.conf](https://github.com/NickImpact/GTS/blob/master/src/main/resources/messages.conf) |

GTS will attempt to add new configuration options if they are missing from the file, but do note that this can have side effects, causing your once beautiful file to lose its comments and organization.

## Index
### Auctions
*  [`default-time`](#auctions-default-time)
*  [`max-time`](#auctions-max-time)

### Blacklist
*  [`pokemon`](#blacklist-pokemon)
*  [`items`](#blacklist-items)

### Listings
*  [`listing-time`](#listings-time)
*  [`listing-max-time`](#listings-max-time)
*  [`listings-max`](#listings-max)

### Taxes
*  [`enabled`](#tax-enabled)
*  [`money.tax`](#tax-money-tax)

### Entries
*  [`items.enabled`](#entries-items-enabled)
*  [`items.custom-names-allowed`](#entries-items-custom-names)
*  [`pokemon.enabled`](#entries-pokemon-enabled)

### Storage
*  [`storage-method`](#storage-method)
*  [`data`](#storage-data)
*  [`pool-settings`](#storage-pool-settings)

***

### Descriptions

---
#### ``