## Installation
1. Install toybin!
    1. Copy this repository and move the `toybin` folder from `addons` to the `addons` folder of your project.
2. Enable toybin!
    1. `Project -> Project Settings -> Plugins`
    2. Check the box beside `toybin!`
    3. Accept or decline prompts regarding additional modification of your project.

## Setup
### Setting up Web Export
1. Create a web export
    1. If you accepted the prompts during installation this should have been done for you. Regardless please follow these steps to check if a web export was created properly.
    2. Go to `Project -> Export`
        1. If there is no 'Web' preset click `Add...` and select 'Web'
    3. Select your 'Web' preset and scroll down to `HTML -> Head Include`
    4. Paste the following into the text box:
```js
<script src="https://unpkg.com/playroomkit/multiplayer.full.umd.js" crossorigin="anonymous"></script>
```

You can close the export window now.

---
### Setting up toybin!
While not necessary on the [Hobby plan](https://joinplayroom.com/pricing), you can obtain an API key from Playroom to use with your project. toybin! does not require your Game API Key and **you are responsible** for feeding the API key to Playroom should you need to. 

Playroom also uses a Game ID system. You can feed your Game ID to toybin! to have it automatically feed it to Playroom.

If you would like toybin to do this for you please follow these steps.
1. Obtain an Game ID
    1. Go to https://dev.joinplayroom.com/
    2. Create an account or log in
    3. Click `+ New Project`
    4. Copy the Game ID

2. Give the Game ID to toybin!

**[OPTION 1]** Paste in project settings

Paste the Game ID in the field found at `Project -> Project Settings -> Toybin -> General -> Game ID`

**[OPTION 2]** Provide a path to an `.env` file in project settings
1. Create and `.env` file somewhere in your project
2. Paste or add this to your `.env` file 
```cpp
[playroom/enviroment_variables]

game_id="<YourGameID>"
```

3. Add `.env` to the non-resource export include filter
    1. Go to your Web Preset. `Project -> Export -> Web`
    2. Select `Resources` and type `*.env` in the first field
4. Add the `res://...` path to your `.env` file to the field found at `Project -> Project Settings -> Toybin -> General -> Game ID Env Path`

> [!TIP]
> You can bypass this feature by checking the box found at `Project -> Project Settings -> Toybin -> General -> Ignore Missing Game ID`. You can feed a Game ID into Playroom on your own using `initOptions.override_game_id`.
---

## Validating
You can check if everything is working properly by running your project. Since Playroom is only available on the web select `Run in Browser` or press `Shift+F5` to run a debug build in your default browser.

if you get the following messages in your output, then toybin! should be setup perfectly.
```swift
[toybin!] Playroom <Ply.rm> is available.
[toybin!] is running? : true
```

> [!NOTE]
> toybin! still can still mostly function as long as Playroom is available. `_status()` just does additional checks for your Game ID.