# Your own skill icons

Give the skills of Tempest Jobs your own pictures, from an asset pack your server sends to every player.

Each skill in a Jobs skill tree has an icon. It can be any game item, one of the pictures that come with Jobs, or a
picture of your own. Your own pictures go in an **asset pack**: a folder of files that your server sends to each player
when they join. Nobody installs anything.

This needs **Tempest Jobs Pro**.

## Make the pictures

- PNG, **128 x 128 pixels**, square.
- Names with letters, digits, `_` and `-` only, no spaces: `fire_axe`, `deep-vein`.
- One bold object in the middle reads best when the icon is small.

## Make the asset pack

1. In your server's `mods` folder, make a folder for the pack, for example `MyServerIcons`.
2. In that folder, make a file named `manifest.json` with this text. Change the group and the name to yours:

   ```json
   {
     "Group": "MyServer",
     "Name": "SkillIcons",
     "Version": "1.0.0",
     "Description": "Skill icons for Tempest Jobs",
     "Authors": [{ "Name": "MyServer" }],
     "ServerVersion": "*",
     "Dependencies": {},
     "OptionalDependencies": {},
     "DisabledByDefault": false
   }
   ```

3. Put your pictures in `MyServerIcons/Common/UI/Custom/JobsIcons/`:

   ```text
   mods/
     MyServerIcons/
       manifest.json
       Common/
         UI/
           Custom/
             JobsIcons/
               fire_axe@2x.png
               deep_vein@2x.png
   ```

4. Restart the server.

## Use them

Type `/jobs`, open a job, select **SKILLS**, then **Edit skills**. Click a skill, then click your picture at
**Icon**. Jobs finds every picture in a `JobsIcons` folder by itself: nothing to type. Players see it at once.

## Good to know

- The file's name is the icon's name. A name the pictures of Jobs use already is skipped.
- At most 100 of your own pictures.
- New pictures show after a restart of the server.
- Pictures in another folder of your pack can be listed in `/tempest`, Jobs skill effects, **Pictures in other
  folders**: their paths from `UI/Custom`, like `UI/Custom/MyIcons/fire_axe.png`.
- When a picture cannot be found (a typo in the folder or the line), the skill shows the game's "missing" picture.
  Check the folder names and the line.
- To change a picture, replace the file and restart the server. Players get the new one when they join.
