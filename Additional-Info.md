## Additional Info

- Webhook URL lat/lon Format: `https://www.yourMapUrl.com/@/:lat/:lon/:zoom`
- Webhook URL ID Format: `https://www.yourMapUrl.com/id/:category/:id/:zoom`

ID format works for Pokemon, Gyms, Raids, Pokestops, Quests, Invasions, Lures, and Nests. ID Format also opens the popup of the item with the matching ID, assuming that it matches the users' current filters.

`:` indicates a variable and is not part of the final url. The category must be plural.

### Adding New Locales

- Add/Edit your locales JSON in the `/public/base-locales` folder
- Then generate them with `yarn create-locales`

### Glow Options

You can add any number of rules in the glow array in the config. **Be sure to add all of the keys or it will not work properly and may even cause issues.** Glow can have a drastic impact on performance, use sparingly. The name field is not translated client side, set it to whatever your locale is. The `Multiple` field is what will be displayed if a Pokemon satisfies more than one rule, modifying or removing this rule could cause issues.

```json
"glow": [
  {"name": "Hundo", "perm": "iv", "num": 100, "value": "#ff1744", "op": "=" },
  {"name": "Nundo", "perm": "iv", "num": 0, "value": "#000000", "op": "=" },
  {"name": "Top Ranks", "perm": "pvp", "num": 3, "value": "#0000ff", "op": "<=" },
  {"name": "Multiple", "perm": "pvp", "value": "#800080" }
]
```

### Multiple Database Support

- ReactMap supports any number of databases you wish to use. Simply add a new object using the same structure as the existing ones into the schema tree.
- A note on the `useFor` fields for each schema. These fields represent model names, not table names. They can be moved between schemas to accommodate any number of databases you wish to use, but they cannot be duplicated and must be spelled exactly the way they are in the config example.

### PVP Tracking

**Regardless of the backend you're using you must add which leagues you want to parse to the `leagues` array, shown below.**

```js
  "database": {
    "settings": {
      "reactMapHandlesPvp": false,
      "leagues": [
        { "name": "great", "cp": 1500 },
        { "name": "ultra", "cp": 2500 },
        { "name": "little", "cp": 500 } //<--not natively supported by RDM, must either use Chuck or set 'reactMapHandlesPvp' to true
      ],
      "pvpLevels": [50, 51] //<--only necessary when 'reactMapHandlesPvp' is set to true
    },
  }
```

- If you're using Chuck as a parser you can add any number of leagues, CP caps, and PVP level caps to the respective arrays, just be sure to add the same keys to your Chuck config.
- If you're using RDM and want more than just Great/Ultra League, you can set `reactMapHandlesPvp` to `true` and add and number of leagues, CP caps, and PVP level caps to the respective arrays.
- If you're using MAD and want PVP results you must set `reactMapHandlesPvp` to `true` and add any number of leagues, CP caps, and PVP level caps to the respective arrays

### Multi Domain Support

ReactMap supports multiple domain config options. Under the "multiDomain" object in the config, set each child object key to the domains you want to customize. (See example below for the format) Any of the properties of the "map" object in the config can be set in these custom domain objects. The rest of the values you set in the "map" object will be used as the default values.

```js
{
  "map": {
    headerTitle: "ReactMap",
    title: "ReactMap",
    startLat: 32.05,
    startLon: -20.00,
    startZoom: 5,
    enableFeedback: false
  },
  "multiDomains": {
    // Requests from Domain 1 will start at 0, 0, zoom of 20, and the custom titles
    "www.domain1.net": {
      headerTitle: "My Cool Map",
      title: "Cool Map",
      startLat: 0,
      startLon: 0,
      startZoom: 20
    },
    // Requests from Domain 2 will start at 11, 11, zoom of 10, and the default titles, "ReactMap"
    "www.domain2.net": {
      startLat: 11,
      startLon: 11,
      startZoom: 10
    },
    // Requests from Domain 3 will start at the default 32.05, -20.00 and have the custom title "The Coolest Map"
    "www.domain3.net": {
      title: "The Coolest Map"
    }
  }
}
```
