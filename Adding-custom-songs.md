You can now create custom songs for PataNext!

## Step by step
### 1. Song Description File
* A song need a description file, they can be located inside `PataNext_Data/StreamingAssets/songs/*` or inside `C:/Users/[USER]/AppData/LocalLow/ST/P4Experiments/songs/*`
* The file should be a valid JSON file, here is a very simple template to get started:
```json
{
    "name": "Custom Song",
    "description": "My Custom Song!",
    "identifier": "<author>:custom_song",
    "path": "file://[PersistentDataPath]/songs/custom_song",
    "bgmAudioFull": null,
    "bgmAudioSliced": {
        "normal_entrance": [
            "{p}b0.ogg"
        ],
        "normal_0": [
            "{p}b1.ogg"
        ],
        "normal_1": [
            "{p}b2.ogg"
        ],
        "normal_2": [
            "{p}b3.ogg"
        ],
        "normal_3": [
            "{p}b4.ogg"
        ],
        "normal_4": [
            "{p}b5.ogg"
        ],
        "normal_5": [
            "{p}b6.ogg"
        ],
        "normal_6": [
            "{p}b7.ogg"
        ],
        "normal_7": [
            "{p}b8.ogg"
        ],
        "normal_8": [
            "{p}b9.ogg"
        ],
        "normal_9": [
            "{p}b10.ogg"
        ],
        "fever_entrance": [
            "{p}fever_entrance.ogg"
        ],
        "fever": [
            "{p}f0.ogg",
            "{p}f1.ogg",
            "{p}f2.ogg",
            "{p}f3.ogg",
            "{p}f4.ogg",
            "{p}f5.ogg",
            "{p}f6.ogg",
            "{p}f7.ogg",
            "{p}f8.ogg",
            "{p}f9.ogg",
            "{p}f10.ogg",
            "{p}f11.ogg",
            "{p}f12.ogg",
            "{p}f13.ogg",
            "{p}f14.ogg",
            "{p}f15.ogg"
        ]
    },
    "commandsAudio": {
        "march": {
            "normal": [
                "{p}normal_0.wav"
            ],
            "prefever": [
                "{p}prefever_0.wav"
            ],
            "fever": [
                "{p}fever_0.wav",
                "{p}fever_1.wav"
            ]
        },
        "backward": {
            "normal": [
                "{p}normal_0.wav"
            ],
            "prefever": [
                "{p}prefever_0.wav"
            ],
            "fever": [
                "{p}fever_0.wav",
                "{p}fever_1.wav"
            ]
        },
        "attack": {
            "normal": [
                "{p}normal_0.wav"
            ],
            "prefever": [
                "{p}prefever_0.wav"
            ],
            "fever": [
                "{p}fever_0.wav",
                "{p}fever_1.wav"
            ]
        },
        "defend": {
            "normal": [
                "{p}normal_0.wav"
            ],
            "prefever": [
                "{p}prefever_0.wav"
            ],
            "fever": [
                "{p}fever_0.wav",
                "{p}fever_1.wav"
            ]
        },
        "skip": {
            "normal": [
                "{p}normal_0.wav"
            ],
            "prefever": [
                "{p}prefever_0.wav"
            ],
            "fever": [
                "{p}fever_0.wav",
                "{p}fever_1.wav"
            ]
        },
        "charge": {
            "normal": [
                "{p}normal_0.wav"
            ],
            "prefever": [
                "{p}prefever_0.wav"
            ],
            "fever": [
                "{p}fever_0.wav"
            ]
        },
        "retreat": {
            "normal": [
                "{p}normal_0.wav"
            ],
            "prefever": [
                "{p}prefever_0.wav"
            ],
            "fever": [
                "{p}fever_0.wav"
            ]
        },
        "jump": {
            "normal": [
                "{p}normal_0.wav"
            ],
            "prefever": [
                "{p}prefever_0.wav"
            ],
            "fever": [
                "{p}fever_0.wav"
            ]
        },
        "party": {
            "normal": [
                "{p}normal_0.wav"
            ],
            "prefever": [
                "{p}prefever_0.wav"
            ],
            "fever": [
                "{p}fever_0.wav"
            ]
        }
    }
}
```

**Properties**
- `name` Used for display
- `description` Used for display
- `identifier` Used for loading the song, it's very important to set an unique ID, custom songs should always include an author name before the song ID: 
  - Like `guerro:custom_song`. 
  - If you intend this song to only be used for you, then adding an author name behind the ID is kinda useless
- `path` The path to the song, an empty path will use internal data, and a path starting with `file://` will use local disk data.
- `bgmAudioFull` Not working yet, but it is used for using a full song instead of having multiple song slices.
- `bgmAudioSliced` A hashmap of song slices:
  - `normal_entrance` Used for when the song is starting
  - `normal_0-9` The first part is used when the song is in 'idle' mode.
  - `fever_entrance` Used for when the rhythm engine is entering fever mode.
  - `fever` Used when in fever mode.
- `commandsAudio` A hashmap of shouts commands:
  - The primary key `march/backward/..` need to respect the identifier of internal commands.
  - Inside there is an of sounds:
     - `normal` Sounds used for when the rhythm engine is not in fever or prefever yet.
     - `prefever` Sounds used for when the rhythm engine is near of being in fever mode.
     - `fever` Sounds used for when the rhythm engine is in fever mode.

### 2. Add the sounds!
- Adding BGM
  - BGM slices should be put inside the directory `{path}/bgm/<file>`.
- For now the game only support loading .ogg, .wav, .mp3/4.

- Adding Commands sounds
  - Sounds should be put inside the directory `{path}/commands/{key}/<file>`
  - Where `{key}` is the command identifier (`attack/defend/...`)

### 3. Make it play!
* As for now there is no simple way to change the song directly through the game, so you need to modify a file.
- Inside `C:/Users/[USER]/AppData/LocalLow/ST/P4Experiments/rules/` there is a rule called `P4ForcedSongRuleSystem.json`.
  - The property `SongId` should be modified based on the song identifier you chose. 