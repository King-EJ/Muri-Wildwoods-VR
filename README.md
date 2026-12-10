MURI WILDWOODS VR - v0.1.2
==========================

Install
-
unzip to game folder, only tested with virtual desktop XR


VIEWS (RIGHT STICK CLICK)
  - Click            = FIRST PERSON (Muri's eyes, your head moves freely - 6DOF)  <->  THIRD PERSON
  - Hold 0.6 s       = third person style: GAME CAMERA (where the game's camera is, the right stick turns the game's
                       camera) <-> FOLLOW (behind her, the right stick turns you)
  - Cut-scenes use the game's camera.

CONTROLS (gameplay)
  Left stick ............. walk (relative to where you look)
  Left grip TAPPED = LB    Left grip HELD + left stick = d-pad
  First person: right stick left/right = turn (snap), right stick down = the game's R3
  Triggers = LT / RT       Right grip = RB
  OPTION "Swap right grip and LT" ([Controls] SwapRightGripAndLT, VR settings): right grip = LT, left trigger = RB
  A / B / X / Y = A / B / X / Y (option: swap X and B)
  X + Y = Start (pause)    left grip + Y = Back      Left stick click = L3
  Left grip HELD + right stick = move the play HUD up / down, bigger / smaller (saved)
  LEFT GRIP + RIGHT STICK CLICK = LIVE ADJUST (right hand + gun -> left hand -> done + saved):
     left stick + A/B = move the hand, right stick = where the gun points, X/Y = roll;
     or hold the OTHER hand's trigger = grab it and put it where you want.
  Both stick clicks = re-centre (hold 1.2 s = VR settings menu)
  Menus: both sticks + buttons work like an Xbox controller.

  - First person: Muri's arms follow your controllers, the water gun sits in her right hand on your right controller
    (6DOF) and sprays where it points; a laser shows where while you aim. Her head is hidden.
  - The game's fading of Muri near its camera and its see-through of things in front of its camera are off in first
    person (the game's camera is not where you are).

SETTINGS
  BepInEx\config\muriwildwoods.vr.cfg (changes apply live) or the VR settings menu in the headset.

LOG
  BepInEx\LogOutput.log - lines starting "[Info   :Muri Wildwoods VR]".

Disable: to disable Mod rename winhttp.dll to winhttp.dll.bak

[VR Mod Manager](https://github.com/King-EJ/VR-Mod-Manager/releases/tag/VRModManager)

LICENSES
-
Uses Astien's OpenXR bridge. Free, non-commercial.
