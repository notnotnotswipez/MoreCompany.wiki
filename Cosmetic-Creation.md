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
![image](https://github-production-user-asset-6210df.s3.amazonaws.com/13337586/287877757-8f9ecfd5-81ed-40f7-98fb-7f6ce8c9dd66.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231207%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231207T023329Z&X-Amz-Expires=300&X-Amz-Signature=b51c8ad4e3bf6587a696f67069090c583435626def58bb08826973eff7f8bf25&X-Amz-SignedHeaders=host&actor_id=13337586&key_id=0&repo_id=719411492)
#
Looking inside of the hierarchy of the prefab, it should look something like this:
#
![image](https://github-production-user-asset-6210df.s3.amazonaws.com/13337586/287877088-dcd9fa57-2790-4bb2-a505-4b6ff0010eac.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231207%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231207T023340Z&X-Amz-Expires=300&X-Amz-Signature=e32a90fe116b4e9a43e8936c927f3687912256589ff3b5e15d2d6a81843fbf91&X-Amz-SignedHeaders=host&actor_id=13337586&key_id=0&repo_id=719411492)
#
In the future, the unitypackage may update to include new cosmetic pin-points. For this example, we're going to be making a new hat.
Drag your model or whatever children you'd like under the correct cosmetic pin-point, and move and scale them around as you like. Make sure not to move the gameobjects labeled (DO NOT MOVE).

Heres an example of a traffic cone hat.
#
![image](https://github-production-user-asset-6210df.s3.amazonaws.com/13337586/287877550-5db5f3f1-9f4f-4332-963a-f1f65be9dbfb.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231207%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231207T023353Z&X-Amz-Expires=300&X-Amz-Signature=9d3865a1c44a937d964780f8e4f8b3cc12c0821dc2bbb8d61c9012428f176f18&X-Amz-SignedHeaders=host&actor_id=13337586&key_id=0&repo_id=719411492)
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

![image](https://github-production-user-asset-6210df.s3.amazonaws.com/13337586/287880530-28f37085-b4e4-4468-b19d-07437881bd1d.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231207%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231207T023411Z&X-Amz-Expires=300&X-Amz-Signature=a6b3121bcbce3c0666df8aaec35b5682af42b50b824b90dd7b3d5cac35daf580&X-Amz-SignedHeaders=host&actor_id=13337586&key_id=0&repo_id=719411492)
#
After you've done all that, drag the gameobject into your file inspector to save it as a prefab. Select the prefab (Left click) and then Right Click to open the tool menu, you should see a button labeled "Build Selected Cosmetics Into Bundle", click it.

![image](https://github-production-user-asset-6210df.s3.amazonaws.com/13337586/287881354-c709a008-9d90-4a82-8e7f-0da41eacd19f.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231207%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231207T023425Z&X-Amz-Expires=300&X-Amz-Signature=19ada88540aaa51824ef9477aa8b6208a520d4d3e2621a5bc5f340cacf59c97d&X-Amz-SignedHeaders=host&actor_id=13337586&key_id=0&repo_id=719411492)

It should open the finished bundle path when its done, it will be called "default.cosmetics". Rename it to whatever you like but make sure you keep the ".cosmetics" extension.

You're done! Just drop the .cosmetics file into the MoreCompanyCosmetics folder in your game root and voila! New hat!

![image](https://github-production-user-asset-6210df.s3.amazonaws.com/13337586/287882819-4d087865-8d3c-45de-9aa5-fbfe315b8f67.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231207%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231207T023439Z&X-Amz-Expires=300&X-Amz-Signature=46982ccc67709e5c0fcca03e581e0ccd91887a9e32ca030bf6a681689226d8ef&X-Amz-SignedHeaders=host&actor_id=13337586&key_id=0&repo_id=719411492)




