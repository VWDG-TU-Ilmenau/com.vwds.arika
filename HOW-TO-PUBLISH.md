# How to publish the README and wiki

## 1. README

Replace `README.md` in the root of `com.vwds.arika` with the `README.md` from this folder, then commit and push:

```bash
cp /path/to/arika-docs/README.md /path/to/com.vwds.arika/README.md
cd /path/to/com.vwds.arika
git add README.md
git commit -m "Rewrite README with installation, usage and wiki links"
git push
```

The full publication list (with all BibTeX entries) moved to the wiki's Publications page. The README keeps the ARIKA and DPIK citations.

## 2. GitHub wiki

`package.json` already points `documentationUrl` at the repo wiki, so the Package Manager's "Documentation" link will work once it exists.

1. On GitHub open the repo → **Settings → General → Features** and make sure **Wikis** is ticked.
2. Open the **Wiki** tab and click **Create the first page**. Type anything and save. (GitHub only creates the wiki's git repository after the first page.)
3. Clone the wiki repository and copy the pages in:

```bash
git clone https://github.com/VWDG-TU-Ilmenau/com.vwds.arika.wiki.git
cp /path/to/arika-docs/wiki/*.md com.vwds.arika.wiki/
cd com.vwds.arika.wiki
git add .
git commit -m "Add ARIKA and DPIK documentation"
git push
```

File names become page titles (`Using-DPIK.md` → "Using DPIK"). `Home.md` is the landing page and `_Sidebar.md` is the navigation shown on every page. Do not rename files, because the pages link to each other by name.

## 3. Suggested small fixes in the repo (optional)

Found while reading the code. Not required for the docs, but the Troubleshooting page mentions some of them:

| File | Issue | Suggested fix |
|---|---|---|
| `Runtime/Scripts/arika-face/MoveFace.cs`, `FaceTrackingToAvatar.cs`, `Samples~/ReadyPlayerArika/.../ArikaRpmAvatarLoader.cs` | `#if UNITY_IOS && UNITY_EDITOR` removes DPIK from iPhone builds | Use `#if UNITY_IOS` |
| `package.json` | `licensesUrl` points to `LICENSE`, but the file is `LICENSE.md` | `.../blob/main/LICENSE.md` |
| Old `README.md` | TVC 2025 link starts with `hhttps://` | Fixed in the new Publications page |
| `ARIKA-Face` sample | No `ARWorldBehavior` in the scene; `MoveFace` needs one | Add an object with `ARWorldBehavior` at floor level |
| `DisplayFaceInfo.cs` | `m_DistanceText.text` is set without a null check; the sample leaves it empty | Add `if (m_DistanceText)` |
| `IKControl.cs` | When IK is turned off, only the right hand weight is reset | Also reset `AvatarIKGoal.LeftHand` |
| `Samples~/ReadyPlayerArika` | Default avatar URL uses the Ready Player Me service, which has shut down | Ship a local `.glb` or document another provider |
| `CHANGELOG.md` | Empty | Add entries for 2.0.x |
| Scripts | `FindObjectOfType` is obsolete in Unity 6 | `FindAnyObjectByType` |
