<p align="center"><img src="docs/delnderstudio.svg" width="100%" alt="DelnderStudio — Build animated models on Android and Windows. Export rigs and animation as FBX or GLB."></p>

<p align="center"><strong>Build animated models on Android and Windows. Export rigs and animation as FBX or GLB.</strong></p>

> **Fork status:** This repository contains the website, documentation, and release workflows only; it does not include the Android or Windows app source or build artifacts. Download links below still lead to the original RuForma Studio releases, not DelnderStudio builds.

<p align="center">
  <strong>DelnderStudio app packages are not available from this repository yet.</strong>
</p>

<p align="center"><a href="https://github.com/imnotnathan99-dev/RuForma-Studio/releases/download/v1.0.47/RuForma-Studio-Standalone.apk"><strong>Original upstream Android APK</strong></a> &nbsp; · &nbsp; <a href="https://github.com/imnotnathan99-dev/RuForma-Studio/releases/latest">Original upstream downloads</a> &nbsp; · &nbsp; <a href="https://github.com/imnotnathan99-dev/IMO-Studio">IMO Studio ↗</a></p>

<p align="center">
  <a href="https://github.com/imnotnathan99-dev/RuForma-Studio/releases/tag/v1.0.47">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/imnotnathan99-dev/RuForma-Studio/releases/download/v1.0.47/SHA256SUMS.txt">Checksums</a> &nbsp; · &nbsp;
  <a href="#pair-the-editors">Pair the editors</a> &nbsp; · &nbsp;
  <a href="#connect-an-ai">Connect an AI</a> &nbsp; · &nbsp;
  <a href="docs/DONATE.md">Donate</a> &nbsp; · &nbsp;
  <a href="https://discord.gg/RjJZKQFVKd">Discord</a>
</p>

**Original upstream v1.0.47 features** · Build arrays, align and space parts, apply six finishes, stagger keyframes and repeat animation sequences.

**Installing on Android?** The Android button downloads the standalone APK for 32-bit and 64-bit ARM phones. If you use the original RuForma package, [download the original package update](https://github.com/imnotnathan99-dev/RuForma-Studio/releases/download/v1.0.47/RuForma-Studio.apk) to keep using the same project folder. Back up local projects before changing packages.

**Windows** users can extract the ZIP and run `RuForma-Studio.exe`.

**iPhone and iPad** · [Download the 1.0.47 developer IPA](https://github.com/imnotnathan99-dev/RuForma-Studio/releases/download/v1.0.47/RuForma-Studio.ipa) · [Checksum](https://github.com/imnotnathan99-dev/RuForma-Studio/releases/download/v1.0.47/SHA256SUMS.txt). Apple signing and provisioning are required. Check [the latest release](https://github.com/imnotnathan99-dev/RuForma-Studio/releases/latest) for newer developer IPAs.

## Export a rig as FBX

1. Select the model or one of its joints. Open **Download model → FBX**.
2. Turn on **Selected objects only** to exclude other models. Meshes sharing the selected skeleton travel together.
3. Save the file and import it through your target editor’s 3D importer. Check the armature and preview the timeline.

FBX includes the mesh, UVs, material colors, bind pose, bone hierarchy, skin weights and object or joint animation. For embedded textures or bringing the rig back into DelnderStudio, choose **GLB**. Keep the original **.real** project for editing.

## Export a scene as MP4

1. Open **Animate → Scenes → Export scene as MP4**. Choose **Scene** to match the timeline or set a duration of up to four hours.
2. Choose Wide, Tall or Square. Leave **Circle around the scene** off to follow your camera keys.
3. Tap **Render MP4**. Keep DelnderStudio open and leave room for the temporary video and the final copy. A long render can take hours. **Finish at current frame** ends it early.
4. When the preview appears, tap **Save MP4**. On Android, choose **Downloads** in the system picker. Save before closing or rendering another video.

## Choose a workspace

**MCP sandbox** keeps the viewport clear for AI builds. **Manual** opens the full ribbon and inspector panels when the screen has enough room. Open **More → Studio** in the compact layout to switch workspaces, write scripts or start a showcase.

| Task | How to do it |
| --- | --- |
| Manage saved projects | Open **•••** beside a recent project to rename it or permanently delete its file after confirmation. |
| Keep a character rig | Export as **FBX** or **GLB**. RBXM and RBXMX turn custom surfaces into parts and cannot carry a skinned mesh. |
| Rig a model | Select its parts and choose **More → Auto-rig**. Choose Humanoid, Four legs, Rigid parts or Flexible. For mechanical joints, use separate pieces. |
| Organize a build | Select parts in Explorer, then choose **+ Model** or **+ Folder**. Select a model to select its members. Ungroup keeps the parts. |
| Write a script | Choose **Script editor** and **Insert starter**. Save the project to keep the source. Python, Rhai and the C++ modeling subset run inside the editor. |
| Showcase a build | Select the entire model, then choose **Showcase 360°**. A 12-second orbit hides the editor. Tap or press Escape to return early. |

## Model, animate and film

![Compact editor showing a 3D dummy on a gridded stage, the left tool strip and the two right panels](docs/screenshots/editor.png)


1. Choose **New project**, a rig template or **Import model**. Select **Auto** to work across languages.
2. Use the left toolbar to select, add, duplicate or delete. **More → Workspace** opens Explorer, Properties and the full ribbon. The same menu has lighting and music controls.
3. Tap **Animate** to edit keys. Tap **Scenes** in the same spot to capture camera angles, move shots to the playhead, adjust easing or switch between straight moves and orbits.
4. Choose **Export** to save your work. GLB carries meshes, materials, bones, skin weights and motion. If a GLB has multiple clips, DelnderStudio imports the first. Use **Save Keyframes** for a Roblox animation.

<details>
<summary>Phone layouts</summary>

![Project menu on a landscape phone](docs/screenshots/dawn.webp)
![Editor on a landscape phone](docs/screenshots/phone.png)

</details>

## Pair the editors

1. Sign in to Roblox in [IMO Studio](https://github.com/imnotnathan99-dev/IMO-Studio). Tap **Pair DelnderStudio** on mobile or open **MCP → DelnderStudio**, then **Create & copy IMO code**.
2. In DelnderStudio, open **More → IMO Studio**. Choose **Paste IMO code** and **Send to IMO**.
3. Return to the DelnderStudio tab in IMO. Review the mesh, bone and animation counts, then choose **Insert into Workspace**.

Each private code accepts one visible scene up to 16 MiB and expires in 15 minutes. No pairing password or donation is required. [Transfer details](https://github.com/imnotnathan99-dev/IMO-Studio/tree/main/tools/ruforma-link)

## Connect an AI

Open **Connect AI** on the home screen or **More → AI connections** in a project and choose **Copy link**. Add the private URL to the MCP settings of a compatible assistant, then approve the connection in DelnderStudio. Choose **New link** if the URL is ever shared. To let an assistant send a model, first enter the IMO code and enable **Allow AI to send once**.

### Build with an assistant

Try **“Build a brass diving helmet.”** Your connected assistant can choose proportions, finishes and details from that single line. Refresh the connection if `design_model` is missing. The assistant supplies the design and DelnderStudio turns it into editable meshes.

<img src="docs/screenshots/helmet.webp" width="380" alt="Brass helmet with a barred blue faceplate, port guards and a flared collar">

[Download the sample helmet](docs/BrassHelmet.glb) · 58 editable meshes · 7,480 triangles. Rendered from the output of `design_model` in a separate preview viewer.

Choose **Outdoor** for a clouded sky, distance haze and a matte baseplate. Change the time of day to check the model in different light.

![Daylight preview rendered with the Outdoor viewport shaders](docs/screenshots/outdoor.webp)

| Tool | What to ask for |
| --- | --- |
| `rig_model` | Fit a skeleton to one model by listing its mesh names. |
| `design_model` | Shape custom profiles, mirror details and apply materials without launching Python. Each batch supports up to 96 parts and 19,800 triangles. |
| `cpp` | Repeat shapes with typed variables, loops and math. Generate custom meshes from vertices and faces. |
| `python` | Shape surfaces with `real` helpers or the supported subset of `bpy`, `bmesh` and `mathutils`. |
| `build` | Set `merge: true` on an animate step to keep keys on other frames. |
| `scenes` | Preview, merge, move or remove shots. Frame 60 is one second. |
| `record_video` | Film a camera sequence as MP4 with sound. Use orbit 0 and leave the camera and chase options unset. |

<details>
<summary>Try a small C++ or Python model</summary>

The C++ modeling subset runs inside DelnderStudio. It accepts a `void build()` block, simple typed variables, math and increasing integer loops. Native compilation, headers and external libraries are unavailable.

```cpp
void build() {
    const int count = 12;
    for (int i = 0; i < count; ++i) {
        double a = 2.0 * M_PI * i / count;
        cylinder("Column", 3*cos(a), 3*sin(a), 1, 0.4, 0.4, 2, "#a8b9ce");
    }
}
```

For lightweight Python modeling, begin with the import below. This mode skips loading the existing scene and Blender helpers. Undo removes the whole batch.

```python
import ruforma as rf
rf.box("Base", (4, 4, 0.4), at=(0, 0, 0.2), color="#505865")
rf.sphere("Orb", radius=1, at=(0, 0, 1.4), color="#86b2ff")
```

If a build is still processing, check `get_scene.last_build` before resubmitting. If the interpreter stops during startup, switch to `design_model` or `build`. For a script error, use `edit` to replace the exact failing line. Split large scripts into smaller steps if a phone hits the time limit.

</details>

### If the built-in relay is offline

Keep the built-in IMO server selected during normal use. If it goes offline, open Connect AI → MCP Server → My Cloudflare Worker. Paste one of these backup addresses and choose **Switch and connect**.

- `https://ruforma-mcp.freefirebooyah82818.workers.dev`
- `https://ruforma-mcp.forma-studio-68e629.workers.dev`

Switching stops pending builds and clears approvals. Copy the newly generated private link into your AI client and approve the connection in DelnderStudio. Keep private links out of screenshots and reports.

[Host your own MCP relay](https://github.com/imnotnathan99-dev/RuForma-Studio/tree/v1.0.47/mcp) · [Original GPL source for 1.0.47](https://github.com/imnotnathan99-dev/RuForma-Studio/tree/v1.0.47) · [Report a bug](https://github.com/yhoffical/DelnderStudio/issues)

## Support DelnderStudio

Scroll down to **Donate** on Home or open **More → Workspace → Donate** and choose **Generate QRIS**. A pixel heart appears on the device that created the QR when KiPay confirms payment. Donations to IMO Productions are optional.

[How donations work](docs/DONATE.md) · [Open KiPay checkout](https://api.kipay.biz.id/pay/qpg_pub_FEyxlND6S9qE_OUKuUDnWAzjoNwi0cfI) · [Get IMO Studio](https://github.com/imnotnathan99-dev/IMO-Studio)

## Source for earlier releases

For the original GPL release, open [RuForma Studio Releases](https://github.com/imnotnathan99-dev/RuForma-Studio/releases), select your installed version and download its source archive under **Assets**. This repository does not include that app source.

## Credits

[GNU GPL v3](LICENSE) · [Model credits and licenses](https://github.com/imnotnathan99-dev/RuForma-Studio/blob/v1.0.47/assets/rigs/CREDITS.md) · [Sound credits](https://github.com/imnotnathan99-dev/RuForma-Studio/blob/v1.0.47/assets/SOUNDS.md)
