# CGFS Rig-Anim Toolkit

Rigging and animation tools for Autodesk Maya 2024 and later, by CGFamily Studio.
Build the skeleton, rig it, skin it, animate it and ship it to Unreal, all from one dockable panel.

**Latest release: 1.4.3**
[Download the ZIP](https://github.com/cgfamilystudio/cgfs-rig-anim-toolkit/releases/latest) | [What's new](https://github.com/cgfamilystudio/cgfs-rig-anim-toolkit/releases/tag/v1.4.3)

## New in 1.4.0

- **Make Unreal Ready:** UE5 joint names, a root and Epic's joint axes on any skinned character, with the skin kept in place.
- **Gear Linker and Wheel Roll:** gear trains and tyres that animate themselves.
- **Clean Curves:** fixes spinning mocap curves in one click, and a Reduce that only ever removes keys.
- **Mirror Pose on any rig** (free), plus **Mirror Animation** and **Randomize Animation** (Pro).

## What's inside

| Tab | Tools |
|-----|-------|
| RIG | Skeleton Builder (Unreal / Epic joint axes or classic, Adopt Skeleton), Rig Builder (game / Maya profiles), Auto IK/FK chains, Gear Linker, Wheel Roll, Skinning (Smart Bind, Update Clothing, Polish, mirror, smooth, transfer) |
| ANIM | IK/FK match and switch, bake a range to IK or FK, Clean Curves (Fix Euler, flips, Reduce, Thin Keys), space switching, Mirror Animation, Randomize Animation, mocap cleanup |
| POSE | Reset, Tween Machine, Mirror Pose (any rig), hold, adjust and randomize |
| CLEAN | Quick Clean (delete static channels, remove pasted__, Remove Redundant Keys), Character Converter (rename to Unreal or HumanIK; Make Unreal Ready), Analyze |
| EXPORT | The skeletal mesh and named animation clips for Unreal, one FBX each |

**Lite** (free) is an animator's toolkit that works on any rig: mirror, tween, pose and curve clean-up tools.
**Pro** is the full pipeline: skeleton, rig, skin, animation tools and Unreal export (every button marked PRO).

## Install

1. Download `cgfs-rig-anim-toolkit-v1.4.3.zip` from [Releases](https://github.com/cgfamilystudio/cgfs-rig-anim-toolkit/releases) and unzip it anywhere. Keep the files together.
2. Open Maya, drag `installer.mel` into the viewport and press **Launch Now** in the box that opens. (No box and no shelf button? Drag `installer.py` instead.)
3. Any time later, click the **CGFS** tab in the row of shelf tabs, then the button on it.

Maya asks two questions the first time:

- **"Untrusted Plugin Loading"** for `cgfs_undo.py`, when a tool first needs the toolkit's undo plug-in: tick **Apply to all plugins in this location**, then press **Allow**. Without the tick, Maya asks again in every session.
- **"Secure UserSetup Checksum verification"** for `userSetup.py`, when you close Maya: press **Yes**.

## Update

About tab > **Check for Update** > **Install Free Update**, then restart Maya. Updates within 1.x are free.
Close any other open Maya windows first.

## Pro

Get Pro: https://cgfamilystudio.gumroad.com/l/cgfs-rig-anim-toolkit-pro
Buy once. Your license doesn't expire, and 1.x updates are free.
Then in Maya: About tab > paste your license key > **Activate**.

## Unreal

Make Unreal Ready gives a character UE5 joint names, a root and Unreal's (Epic's) joint axes.
To play Epic's own animations on your character, use Unreal's IK Retargeter.

## This repository

- **Releases** hold the toolkit ZIPs.
- `version.json` is read by the toolkit's update check.

## Support

- Website: https://cgfamilystudio.com
- Email: hello@cgfamilystudio.com
- YouTube: https://youtube.com/@CGFamilyStudio
- Patreon: https://patreon.com/c/cgfamilystudio

## License

The same text is `LICENSE.txt` in the ZIP and About tab > License terms in Maya.

```text
CGFS RIG-ANIM TOOLKIT -- LICENSE
Toolkit version 1.4, license text of December 2026

This is a plain-language license between you and CGFamily Studio ("we"),
the licensor.  By installing or using the CGFS Rig-Anim Toolkit ("the
toolkit") you agree to it.  Questions: hello@cgfamilystudio.com

1. PRO
   - One Pro license is for one person.  It is personal and cannot be
     transferred: you may not sell, give or lend it to anyone else.
   - You may activate it on up to 4 computers that you use yourself
     (for example a studio PC, a home PC and a laptop).  If you replace a
     computer, email us and we reset your activations.
   - Commercial and client work is allowed.

2. LITE
   - Free to use.  Please share the official download link rather than
     the file itself.

3. WHAT YOU MAKE IS YOURS
   - The rigs, skins, animation, scenes and exported files you make with
     the toolkit belong to you.  We claim no rights in them and no
     royalties.
   - You may deliver your scenes and files to clients.  They do not need
     the toolkit to open or use them: the scene opens with no missing
     plug-in, and FK and IK controls, the IK / FK switch and blend, space
     switches, skinning, gear trains and keys keep working (tested in
     Maya 2026 and 2027).  Without the toolkit, Wheel Roll's live update
     stops (the wheels keep the keys they have) and the toolkit's own
     panels and buttons are not there.

4. STUDIOS AND COMPANIES
   - A company buys one Pro license for each artist who uses Pro.  A
     Studio license is planned, not promised; until one is offered, this
     rule applies.

5. WHAT YOU MAY NOT DO
   - Share, sell, rent or redistribute Pro or any part of it.
   - Sell Lite or charge for it.
   - Share or publish your license key, or let someone else use it.
   - Remove or get around the license check.

6. UPDATES
   - Updates within version 1 (1.x) are free.  A version 2 may be a paid
     upgrade.

7. PRODUCT LIFETIME
   - Your license to use any version you have received is perpetual: it
     does not expire.  It can still end as section 11 says.
   - Downloads, updates, support and online activation are provided for
     as long as the product is offered.  They depend on third-party
     services (Gumroad, GitHub) and may change or end.
   - As far as the law allows, no update, support or availability period
     is promised.
   - If the product is discontinued, we will give reasonable notice where
     we can, and make a reasonable effort to release a final version that
     doesn't need online activation, so the version you have keeps
     working.

8. REFUNDS
   - Refunds are as stated on the Gumroad product page when you bought.

9. PRIVACY
   The toolkit goes online only when you press one of these buttons --
   never in the background, never when Maya starts:
   - Activate sends your license key and the product's ID to Gumroad,
     the shop that sold the license
     (https://api.gumroad.com/v2/licenses/verify), to check the key and
     count this computer.
   - Check for Update asks GitHub for one small file
     (https://raw.githubusercontent.com/cgfamilystudio/cgfs-rig-anim-toolkit/main/version.json)
     to see whether a newer version exists; Update then downloads it from
     GitHub.  Nothing about you or your license is sent.
   - Nothing else is sent: no analytics, no tracking.  Like any web
     request, these show Gumroad or GitHub your IP address and the
     program's name ("CGFS-Rig-Anim-Toolkit").
   Your license stays on your computer, in the file
   .cgfs_rig_anim_toolkit/license.dat in your home folder; Deactivate
   deletes it.
   Privacy policy:  https://cgfamilystudio.com/privacy/
   Data deletion:   https://cgfamilystudio.com/data-deletion/

10. NO WARRANTY
   The toolkit is provided "as is", without any warranty.  Save your
   work and keep backups.  As far as the law allows, our total liability
   for anything to do with the toolkit is limited to the price you paid
   for it.

11. WHEN THIS LICENSE ENDS
   - Your license ends if you break these terms, or if your purchase is
     refunded or charged back.  You must then stop using Pro.

12. LAW
   - These terms are governed by the laws of India, and the courts in
     Delhi decide any dispute about them.
   - This doesn't take away rights your local consumer law gives you.

13. OTHER PEOPLE'S WORK INSIDE
   - The fonts Bebas Neue, Open Sans and Roboto Mono are under the SIL
     Open Font License.  THIRD_PARTY_NOTICES.txt lists them with their
     copyright notices and license, as that license requires.

(c) 2024-2026 CGFamily Studio.  All rights reserved.
```
