## Quick Start Guide

<b>Backup your project before running these operations in case it doesn't work properly and causes difficult to fix, or impossible to fix, changes in your project.

Really do it. Close Unity, and make a full clean copy of your entire Unity Project folder. A small percentage of avatars did have odd things in their mesh that just wouldn't work, or could cause errors, and the script could leave some assets in the project in a rather messed up state.</b>

#### Install Kanna Protecc and a supported shader

1. Ensure you are using latest VRC SDK, using the [Creator Companion](https://vcc.docs.vrchat.com/). 
2. Download the supported shader of your choice from [Supported Shaders](#supported-shaders), and import it into your Unity project.
3. Click ([Download](https://github.com/PlagueVRC/AntiRip/archive/refs/heads/main.zip)). Once downloaded, extract it. Once you have the folder, put that into your assets folder of your unity project.

#### Prep Your FBX's.

Be sure all of this is set correctly on your FBX's. (Legacy blend shape normals and read/write on too!) 

![Step 0](https://github.com/BlizzyFox/AntiRip/assets/105831522/d5e13baa-8631-4f70-b0e2-89aec138408c)

#### Setup VRC Components.

1. Add the `KannaProteccRoot` component onto the root GameObject of your avatar, next to the `VRCAvatarDescriptor` component.

![Step 1](https://github.com/BlizzyFox/AntiRip/assets/105831522/b3e910a3-be69-4764-82d1-ccd923d8e1e9)

2. Ensure your `VRCAvatarDescriptor` has an AnimatorController specified in the 'FX Playable Layer' slot. Ensure there is also an `Animator` component on this root GameObject, and that its 'Controller' slot points to the same AnimatorController in the 'FX Playable Layer' slot on the `VRCAvatarDescriptor`. 

![Step 2](https://github.com/BlizzyFox/AntiRip/assets/105831522/8c901eec-dec9-4776-8e3a-baef58b799f4)

<b>The AnimatorController you specify should not be shared between multiple avatars, Kanna Protecc is going to write states into the controller which will need to be different for different avatars.</b>

3. In the 'Parameters' slot of your `VRCAvatarDescriptor` ensure you have an 'Expression Parameters' object.

![DocSteps4](https://github.com/BlizzyFox/AntiRip/assets/105831522/c7c03b23-91ea-4d56-8f30-e1067bbdff2d)

#### Delete your old Un-Encrypted Avatar from VRC Backend!

<b>VRC API stores old uploads of your avatar! So if you start uploading an encrypted avatar with an ID that you previously uploaded non-encrypted, it may entirely negate any benefit this provides as rippers can just download an older version that was not encrypted.</b>

1. Go into the VRChat SDK Inspector in the Unity Editor, then under 'Content Manager' find the avatar you wish to protect and delete it entirely from the VRC backend.
2. Go to your current avatar's `Pipeline Manager` component and click the `Detach (Optional)` button so it will generate a new avatar id on upload.

#### Encrypting and Uploading

1. Ensure any meshes you wish to have encrypted are using a compatible shader, such as Poiyomi.
2. On the `KannaProteccRoot` component click the 'Protecc Avatar' button. This will produce a garbled version of your avatar with '_Encrypted_Obfuscated' appened to the name. 
![Scrambled avi](https://github.com/BlizzyFox/AntiRip/assets/105831522/0824ba8a-a992-444b-80b8-b2973b5e8e66)
<b>The mesh appearing scrambled is intended behavior.</b>
3. Go to the VRChat SDK Menu then 'Build and Publish' your avatar which has '_Encrypted_Obfuscated' appended to the name.

*I found some Poi 8/8.1 materials get into a weird state with Lock/Unlock and Kanna Protecc can't lock them. If you get errors that say something like 'Trying to Inject not-locked shader?!' go to the Poi 8/8.1 material it is complaining about and manually click the Lock/Unlock button to get it out of its weird state.*

#### Writing Keys

<b>Ensure VRChat is closed! Otherwise when you write keys VRChat may prevent writing!</b>

1. <b>This is important.</b> After upload completes, go to the GameObject of your encrypted avatar. Find the `Pipeline Manager` component and copy it's blueprint ID. Then paste the blueprint ID into the `Pipeline Manager` on the un-encrypted avatar and click 'Attach'.
2. Now on the KannaProteccRoot component click the 'Write Keys' button. This will actually read in and alter the saved 3.0 parameters from your VRChat folder to include the new key so you don't have to enter them in-game. 
3. <b>Ensure no errors came up!. It should popup a success dialogue if it did it correctly. If there were issues make sure the 'Vrc Saved Params Path' actually points to your LocalAvatarData folder.</b>

You only need to run 'Write Keys' once on first setup, or when you change keys. 

<i>If you "Reset Avatar" in game through the 3.0 menu, it will reset your keys and you will need to re-export them with the 'Write Keys' button!</i>

#### Un-Encrypting, Editing and Re-uploading Your Avatar

If you wish to see your avatar again as normal and not encrypted, or make changes to your avatar: 

1. Delete the copies with '_Ecrypted' and '_Encrypted_Obfusticated' appended to the name.
2. Click on your original non-encrypted avatar, enable it, and click 'Un-Protecc Avatar'.

You should now be able to edit your avatar as normal.

<b>Do not upload the avatar without encrypting it!</b>

3. Click 'Protecc Avatar' again. Follow the steps in [Encrypting and uploading](#encrypting-and-uploading)
4. Writing keys should not be necessary unless you genereated new keys.