There are several configuration sections, some of which have several subsections.

## backend
The data storage backend we're using.

### Subsections
* `type` - The backend type. Currently only 'flatfile' is supported.

## currency
Information about the virtual currency we're using.

### Subsections
* `name` - Information about the currency's name.

    Subsections:
    - `singular` - Singular form of the name. Example: "dollar"
    - `plural` - Plural form of the name. Example: "dollars"
* `format` - Format of displayed amounts in the currency. The default is fine. For advanced users, see [here](https://docs.oracle.com/javase/7/docs/api/java/text/DecimalFormat.html).

## chat
Information about chat messages sent by the plugin.

### Subsections
* `prefix` - String that all chat messages from the plugin to players will be prefixed with. `&` is supported for color codes.

## economy
Information about the server's economy.

### Subsections
* `start-balance` - If this is present and greater than 0, this amount will be given to new players upon their first join.

## debug
There are no subsections for this value. Set it to true to enable debugging. This consists of more verbose logging and automatic restoring of the default config on every plugin reload.