Below is the full `default.json` file and explanations for all of the values.
```js
{
  "interface": "0.0.0.0",
  "port": 8080,                                                    //port that ReactMap is being hosted on
  "localeSelection": ["en", "de", "pl", "es", "fr"],               //available languages on the client side
  "devOptions": {
    "enabled": false,                                              //enables extra logging for development
    "graphiql": false,                                             //enables 'http://interface:port/graphql' for debugging
    "queryDebug": false,                                           //enables query debug statements
    "clientPath": "../../dist"                                     //sets a custom client path
  },
  "api": {
    "sessionSecret": "98ki^e72~!@#(85o3kXLI*#c9wu5l!Z",            //session secret, changing this forces all of your users to logout
    "maxSessions": 5,                                              //# of active sessions your users can have at once
    "rateLimit": {
      "time": 60,                                                  //time in seconds that sets the rate limit period
      "requests": 1000                                             //# of requests allowed within that rate limit period
    },
    "pvpMinCp": {
      "great": 1400,                                               //min CP for RDM Great League PVP filtering
      "ultra": 2400                                                //min CP for RDM Ultra League PVP filtering
    },
    "queryAvailable": {                                            //setting quests, raids, or nests to false queries PogoInfo instead
      "pokemon": false,                                             //queries local database to find what Pokemon are currently active
      "quests": true,                                             //queries local database to find general Pokestop active info
      "raids": true,                                              //queries local database to find what Raids are currently active
      "nests": false                                               //queries local database to find what Nests are currently active
    },
    "weatherCellLimit": 3,                                         //# of days of weather cell history to display
    "searchResultsLimit": 15                                       //# of search results to return globally
  },
  "multiDomains": {},                                              //Keys are set to the full host of the domain you wish to customize, any properties from the below "map" obj can be added to this 
  "map": {
    "title": "ReactMap",                                           //page Title
    "headerTitle": "ReactMap",                                     
    "nestHemisphere": "north",                                     //sets nest hemisphere for querying Pogo Info
    "enableFeedbackLink": false,                                   //enables client side feedback link
    "feedbackLink": "https://forms.gle/wKqWRs9Z7XEAPB7AA",         //developer default feedback link (Can be set to whatever)
    "enableStats": false,                                          //enable 3rd party stats link
    "statsLink": "https://rdmopole2link.net",                      //3rd party stats link
    "startLat": 0,                                                 //start latitude for first time login
    "startLon": 0,                                                 //start longitude for first time login
    "startZoom": 12,                                               //start zoom for first time login
    "minZoom": 10,                                                 //min zoom users can zoom out to
    "maxZoom": 18,                                                 //max zoom users can zoom into 
    "noScanAreaOverlay": false,                                    //set to true if you are not using an areas.json file to display geofences
    "interactionRangeZoom": 15,                                    //zoom for the client to load interaction ranges
    "scanAreasZoom": 12,                                           //zoom level when users click on an area to navigate to
    "scanCellsZoom": 13,                                           //zoom for the client to load scan cells
    "submissionZoom": 15,                                          //zoom for the client to load submission cells
    "legacyPkmnFilter": true,                                      //enable MapJS string based filter
    "enableQuestRewardTypeFilters": false,                         //enables fallback filters for quest reward types, if individual filters are not available
    "fetchLatestInvasions": true,                                  //fetches latest invasions from remote repo
    "invasionCacheHrs": 1,                                         //number of hours to cache latest invasions
    "questMessage": "",                                            //custom message to indicate whether a quest requires holding an AR task or not
    "navigationControls": "react"                                  //navigation controls type, can be set to "react" or "leaflet"
    "theme": {
      "primary": "#ff5722",                                        //sets primary color, would recommend something brighter
      "secondary": "#00b0ff",                                      //sets secondary color, would recommend something darker
      "drawer": "temporary"                                        //sets default drawer style, "temporary" or "permanent"
    },
    "clusterZoomLevels": {                                         //zoom level to cluster respective categories
      "forcedClusterLimit: 2500                                    //# of items that are loaded before clustering is forced
      "gyms": 13,
      "pokestops": 14,
      "pokemon": 15,
      "portals": 14,
      "spawnpoints": 12
    },
    "messageOfTheDay": {                                           //message of the day options
      "index": 0,                                                  //set the index to check against your users local cache to make sure they view the latest message
      "messages": []                                               //set any number of messages here, either strings or objects with "header", "body", and "footer" properties
    }
  },
  "clientSideOptions": {                                           //these are the default values for client side options
    "admin": {                                                     //client side admin options
      "devicePathColor": "#ff1744"                                 //sets the device path color (RDM Only)
    },
    "gyms": {                                                      //client side gym options
      "clustering": true,                                          //clustering for gyms/raids
      "raidTimers": false,                                         //shows all raid timers
      "interactionRanges": false                                   //interaction range circles for gyms
      "showExBadge": false,                                        //Show EX Badge on eligible gyms on the map
      "showArBadge": false,                                        //Show AR badge on eligible gyms on the map
      "raidLevelBadges": false,                                    //Show raid level badge on gyms with raids
      "raidsOr": true                                              //Toggles And/OR raid filtering (by raid level and individual monsters)
    },
    "pokestops": {                                                 //client side pokestop options
      "clustering": true,                                          //clustering for pokestops
      "invasionTimers": false,                                     //shows all invasion timers
      "lureTimers": false,                                         //shows all lure timers
      "interactionRanges": false,                                  //interaction range circles for pokestops
      "madQuestText": false                                        //shows native quest text (MAD only)
      "hasQuestIndicator": true,                                   //Pokestop will be alternative color if uicons repo supports it
      "showArBadge": false                                         //Show AR badge on eligible Pokestops on the map
    },
    "pokemon": {                                                   //client side pokemon options
      "clustering": true,                                          //clustering for pokemon
      "prioritizePvpInfo": false,                                  //pvp info is always expanded in popups
      "legacyFilter": false,                                       //enables MapJS string based filter
      "ivCircles": false,                                          //shows IV badges on pokemon
      "minIvCircle": 90,                                           //min IV to show an IV badge
      "showDexNumInPopup": false,                                  //Dex # instead of pokemon image in popup
      "pvpMega": false,                                            //Mega PVP Stats
      "interactionRanges": false,                                  //interaction range circles for pokemon
      "linkGlobalAndAdvanced": false,                              //Links global and advanced pokemon menus
      "glow": [                                                    //Unlimited number of glow options can be added to this array
        {"name": "Hundo", "perm": "iv", "num": 100, "value": "#ff1744", "op": "=" },
        {"name": "Top 3 Ranks", "perm": "pvp", "num": 3, "value": "#0000ff", "op": "<=" },
        {"name": "Multiple", "perm": "pvp", "value": "#800080" }   //rule that applies if multiple glow rules are satisified
      ]
    },
    "wayfarer": {                                                  //client side wayfarer options
      "clustering": true,                                          //clustering for portals
      "oldPortals": "#0000ff",                                     //portals imported > 24 hours ago
      "newPortals": "#16b819"                                      //portals imported < 24 hours ago
    }
  },
  "defaultFilters": {                                              //default client side filters
    "devices": {                                                   //devices
      "enabled": false
    },
    "gyms": {                                                      //gyms
      "enabled": true,                                             //gyms globally enabled
      "allGyms": true,                                             //all teams enabled in advanced
      "exEligible": false,                                         //ex eligible enabled
      "inBattle": false,                                           //in battle enabled
      "raids": true,                                               //raids globally enabled
      "eggs": true,                                                //all eggs enabled
      "pokemon": true                                              //all raid bosses enabled
    },
    "nests": {                                                     //nests
      "enabled": false,
      "polygons": false,                                           //nest polygons
      "pokemon": false,                                            //nest pokemon markers
      "allPokemon": true                                           //all nest pokemon
    },
    "pokestops": {                                                 //pokestops
      "enabled": false,                                            //all pokestops
      "lures": true,                                               //all lures
      "quests": true,                                              //quests globally enabled
      "items": true,                                               //all quest items
      "megaEnergy": true,                                          //all quest mega energy
      "pokemon": true,                                             //all quest pokemon rewards
      "invasions": false,                                          //invasions globally enabled
      "allInvasions": true                                         //all invasions
    },
    "pokemon": {                                                   //pokemon
      "enabled": false,                                            //globally enabled
      "globalValues": {                                            //sets default global slider values
        "iv": [80, 100],
        "level": [1, 35],
        "atk_iv": [0, 15],
        "def_iv": [0, 15],
        "sta_iv": [0, 15]
      },
      "pvpValues": [1, 10]                                         //sets default global pvp slider values
    },
    "portals": {                                                   //portals
      "enabled": false                                             //globally enabled
    },
    "scanAreas": {                                                 //scan areas
      "enabled": false                                             //geojson overlay enabled
    },
    "scanCells": {                                                 //scan cells
      "enabled": false
    },
    "spawnpoints": {                                               //spawnpoints
      "enabled": false
    },
    "submissionCells": {                                           //submission cells
      "enabled": false
    },
    "weather": {                                                   //weather
      "enabled": true
    }
  },
  "database": {                                                    //all database settings
    "settings": {                                                  //general database settings
      "userTableName": "users",                                    //custom user table name
      "sessionTableName": "session",                               //custom session table name
      "leagues": []                                                //if using Chuck to parse data you can add any number of leagues here, see readme
      "migrationTableName": "knex_migrations",                     //custom migration table name
      "reactMapHandlesPvp": false,                                 //enables pvp via Ohbem if your scanner doesn't support it
      "pvpLevels": [],                                             //levels for pvp ([40, 50]) etc
      "hideOldQuests": true                                        //hides old quests from the previous day
    },
    "schemas": {                                                   //supports an unlimited number of databases added in this section
      "scanner": {                                                 //keys can be called whatever you want
        "type": "rdm",                                             //very important to set the proper type (rdm/mad/chuck/cdc/manual)
        "host": "127.0.0.1",
        "port": 3306,
        "username": "user",
        "password": "pass123!",
        "database": "rdmdb",
        "arScanColumn": false,                                     //if the database is being used for pokestops and has an ar column
        "useFor": []                                               //which categories this database is for
      },
      "manual": {                                                  //second database, doesn't have to be manual
        "type": "manual",                                          //important type selector
        "host": "127.0.0.1",
        "port": 3306,
        "username": "user",
        "password": "pass123!",
        "database": "manualdb",
        "arScanColumn": false,
        "useFor": []                                               //should not contain duplicates of other databases
      }
    }
  },
  "alwaysEnabledPerms": [],                                        //perms that don't require discord login (only if discord is enabled)
  "excludeFromTutorial": [],                                       //perm mentions to exclude from the tutorial and user profile page, ie. devices
  "discord": {
    "enabled": false,                                              //enables discord authentication
    "logChannelId": "",                                            //discord log channel for authentication records (string)
    "presence": "Map Status: Online",                              //sets bot presence in Discord
    "presenceType": 3,                                             //presence type (playing, watching, streaming)
    "botToken": "",                                                //bot token
    "clientId": "",                                                //bot client id
    "clientSecret": "",                                            //bot client secret
    "redirectUri": "http://localhost:8080/auth/discord/callback",  //bot redirect uri
    "allowedGuilds": [],                                           //allowed discord guilds
    "blockedGuilds": [],                                           //users in these guilds cannot access the map
    "allowedUsers": [],                                            //these users will have access to everything
    "areaRestrictions": [                           
       { areas: [], roles: [] }                                   // Areas and Discord Roles configurable for adding area restrictions to your map
    ]
    "perms": {                                                     //perms
      "map": {                                                     //view map, users won't be able to login without this
        "enabled": true,                                           //if set to false, this perm won't be available to anyone
        "roles": []                                                //roles that can view this perm
      },
      "pokemon": {                                                 //view basic pokemon (no stats)
        "enabled": true,
        "roles": []
      },
      "stats": {                                                   //view pokemon stats (cp, level)
        "enabled": true,
        "roles": []
      },
      "iv": {                                                      //view pokemon IVs
        "enabled": true,
        "roles": []
      },
      "pvp": {                                                     //view pokemon pvp stats
        "enabled": true,
        "roles": []
      },
      "gyms": {                                                    //view gyms (teams, in battle, ex, ar)
        "enabled": true,
        "roles": []
      },
      "raids": {                                                   //view raids and eggs
        "enabled": true,
        "roles": []
      },
      "pokestops": {                                               //view pokestop locations
        "enabled": true,
        "roles": []
      },
      "quests": {                                                  //view quest info and rewards
        "enabled": true,
        "roles": []
      },
      "lures": {                                                   //view lures
        "enabled": true,
        "roles": []
      },
      "portals": {                                                 //view portals
        "enabled": true,
        "roles": []
      },
      "submissionCells": {                                         //view submission cells
        "enabled": true,
        "roles": []
      },
      "invasions": {                                               //view invasions/team rocket info
        "enabled": true,
        "roles": []
      },
      "nests": {                                                   //view nests
        "enabled": true,
        "roles": []
      },
      "scanAreas": {                                               //view scan areas, both the selectable areas and the overlay
        "enabled": true,
        "roles": []
      },
      "weather": {                                                 //view weather
        "enabled": true,
        "roles": []
      },
      "spawnpoints": {                                             //view spawnpoints
        "enabled": true,
        "roles": []
      },
      "s2cells": {                                                 //s2cells (scan cells)
        "enabled": true,
        "roles": []
      },
      "devices": {                                                 //devices
        "enabled": true,
        "roles": []
      }
    }
  },
  "tileServers": {                                                 //available tileservers for users to choose
    "Default": {                                                   //the one that will show by default
      "attribution": "Map tiles by Carto, under CC BY 3.0. Data by  <a href='https://www.openstreetmap.org/'>OpenStreetMap</a>, under ODbL.",
      "url": "https://{s}.basemaps.cartocdn.com/rastertiles/voyager_labels_under/{z}/{x}/{y}{r}.png",
      "style": "light"                                             //determines the color of how some cells are drawn
    },
    "OSM": {
      "attribution": "Map data Â© <a href='https://www.openstreetmap.org'>OpenStreetMap</a> contributors",
      "url": "https://tile.openstreetmap.org/{z}/{x}/{y}.png",
      "style": "light"
    },
    "DarkMatter": {
      "attribution": "Â© <a href='https://www.openstreetmap.org/copyright'>OpenStreetMap</a> contributors Â© <a href='https://carto.com/attributions'>CARTO</a>",
      "url": "https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png",
      "style": "dark"
    },
    "Satellite": {
      "attribution": "&copy; Esri &mdash; Source: Esri, i-cubed, USDA, USGS, AEX, GeoEye, Getmapping, Aerogrid, IGN, IGP, UPR-EGP, and the GIS User Community",
      "url": "https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}",
      "style": "dark"
    }
  },
  "navigation": {                                                  //navigation options, first item will be default, you can add more
    "GoogleMaps": {
      "url": "https://www.google.com/maps/place/{x},{y}".          //{x} = lat, {y} = lon
    },
    "AppleMaps": {
      "url": "https://maps.apple.com/maps?daddr={x},{y}"
    },
    "Waze": {
      "url": "https://www.waze.com/ul?ll={x},{y}"
    },
    "Intel": {
      "url": "https://intel.ingress.com/intel?pll={x},{y}"
    }
  },
  "rarity": {                                                      //custom rarity tiers for masterfile generation
    "common": [],                                                  //if left empty, the defaultRarity.json is used
    "uncommon": [],
    "rare": [],
    "ultraRare": [],
    "regional": [],
    "event": []
  },
  "manualAreas": {}                                                //manual areas to display in the area selection
}
```