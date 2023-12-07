# Project Setup
- Make a new HDRP project on Unity version 2022.3.9f1.
- Download the cosmetic creation unitypackage in the [releases](https://github.com/notnotnotswipez/MoreCompany/releases) section of the repo.

# Cosmetic Package
After downloading and installing the package, you should see a MoreCompanyCosmetics folder in your assets folder. Inside, theres a prefab labeled "_**CosmeticPersonExample**_".
#
![image](https://github-production-user-asset-6210df.s3.amazonaws.com/13337586/287876843-1728909f-a686-4f09-bbfc-16ac3d80f113.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231207%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231207T011801Z&X-Amz-Expires=300&X-Amz-Signature=789206f179159c15603c6315c2156a29ffb155bfbef30a8b888581c36fd66184&X-Amz-SignedHeaders=host&actor_id=13337586&key_id=0&repo_id=719411492)
#
Drag this prefab into your scene, you should see the default scavenger model with his hand on his hips.
Right click the prefab in your hierarchy, then select: 
***Prefab > Unpack Completely***
#
![image](https://github.com/notnotnotswipez/MoreCompany/assets/13337586/8f9ecfd5-81ed-40f7-98fb-7f6ce8c9dd66)
#
Looking inside of the hierarchy of the prefab, it should look something like this:
#
![image](https://github.com/notnotnotswipez/MoreCompany/assets/13337586/dcd9fa57-2790-4bb2-a505-4b6ff0010eac)
#
In the future, the unitypackage may update to include new cosmetic pin-points. For this example, we're going to be making a new hat.
Drag your model or whatever children you'd like under the correct cosmetic pin-point, and move and scale them around as you like. Make sure not to move the gameobjects labeled (DO NOT MOVE).

Heres an example of a traffic cone hat.
#
![image](https://github.com/notnotnotswipez/MoreCompany/assets/13337586/5db5f3f1-9f4f-4332-963a-f1f65be9dbfb)
#

After you've completed the visuals of your cosmetic, rename the parent to whatever you'd like. In this case I'm just going to call it "_**TrafficConeCosmetic**_".

After you've renamed it, its now time to set the properties of the actual cosmetic so MoreCompany knows how to deal with it. On the gameobject you just renamed, there should be a CosmeticInstance behavior with 3 fields.

- Cosmetic Type
- Cosmetic Id
- Icon

Fill out all of these. The Cosmetic Type should already be the type of cosmetic that you want to use. The Cosmetic Id should be a unique identifier, its good practice to give an id similar to "author.cosmeticname" to prevent conflicting ids. The Cosmetic Icon is what shows up in the cosmetic selection menu in MoreCompany. 

**Make sure to set the import settings on the icon to Sprite (2D and UI)!**

#
Heres an example of everything filled out:

![image](https://github.com/notnotnotswipez/MoreCompany/assets/13337586/28f37085-b4e4-4468-b19d-07437881bd1d)
#
After you've done all that, drag the gameobject into your file inspector to save it as a prefab. Select the prefab (Left click) and then Right Click to open the tool menu, you should see a button labeled "Build Selected Cosmetics Into Bundle", click it.

![image](https://github.com/notnotnotswipez/MoreCompany/assets/13337586/c709a008-9d90-4a82-8e7f-0da41eacd19f)

It should open the finished bundle path when its done, it will be called "default.cosmetics". Rename it to whatever you like but make sure you keep the ".cosmetics" extension.

You're done! Just drop the .cosmetics file into the MoreCompanyCosmetics folder in your game root and viola! New hat!

![image](https://github.com/notnotnotswipez/MoreCompany/assets/13337586/4d087865-8d3c-45de-9aa5-fbfe315b8f67)




