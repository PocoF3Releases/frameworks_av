# frameworks/av for the POCO F3

Android's camera, sound and video services from Evolution X, with five changes on top. We use it for the POCO F3, Redmi K40 and Mi 11X (alioth, Snapdragon 870), where Xiaomi's sound effects and camera driver expect more than plain Android gives them.

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates) · [Project notes](https://github.com/PocoF3Releases/Agents.md)

## What is different here

- **Your MiSound setting stays.** Android briefly stops a sound effect when it moves to another audio output. MiSound then forgot the "Music" tuning and went back to "Auto" after normal playback. It now stays on during the move.
- **Dolby follows volume and output changes.** The audio server keeps one Dolby effect (DAP) open, tells it the current volume and updates it when sound goes to another output. If a command fails, it retries a few times and then waits for the next change.
- **The camera driver gets the right app name.** Each open camera keeps the name of the app that opened it. Before, all cameras shared one name, so a second app could change it, even if its request was refused.
- **More videos play with sound.** Some valid MP4 files with Dolby Digital Plus (E-AC-3) lost that audio track, because the reader asked for eight bytes too many.
- **Bad replies from sound effects are caught.** Android checks the size and content of an effect's answer before copying it, and returns an error if it is wrong.

The last two are always active. The others need the settings below.

## Use it

Checkout path `frameworks/av`, branch `aosp-17`. In a synced Evolution X tree:

```sh
cd frameworks/av
git fetch https://github.com/PocoF3Releases/frameworks_av aosp-17
git checkout FETCH_HEAD
```

The [organization page](https://github.com/PocoF3Releases) has the full steps.

## Take a single fix

For another device, run the `git fetch` above, then `git cherry-pick` the commit.

| Change | Commit | Set in the device tree |
| --- | --- | --- |
| Effect replies | [`b7adad04c6cd`](https://github.com/PocoF3Releases/frameworks_av/commit/b7adad04c6cd3cf4611d9c7ae81afaadea84916a) | Nothing |
| Dolby volume and output | [`522d1d9b7d6e`](https://github.com/PocoF3Releases/frameworks_av/commit/522d1d9b7d6ebd4133c63e317bec41c286cbce0c) | `audio.legacy_dap_integration` and three properties |
| MiSound setting | [`8e13c84786f4`](https://github.com/PocoF3Releases/frameworks_av/commit/8e13c84786f41ae7ead5cbf6f7060ef6480c7c29) | `ro.vendor.audio.misound.preserve_on_move=true` |
| Camera app name | [`24ad32553e57`](https://github.com/PocoF3Releases/frameworks_av/commit/24ad32553e57ed49af707531b2264e0643746eae) | `camera.package_name` and `camera.xiaomi_session_client_name` |
| E-AC-3 in MP4 | [`e474e2fff873`](https://github.com/PocoF3Releases/frameworks_av/commit/e474e2fff87364f6cd891170be96af66ddf155ac) | Nothing |

The MiSound commit uses code from the Dolby commit, so pick both, Dolby first.

Build flags, in `BoardConfig.mk`:

```make
$(call soong_config_set_bool,audio,legacy_dap_integration,true)
$(call soong_config_set_bool,camera,xiaomi_session_client_name,true)
$(call soong_config_set,camera,package_name,com.android.camera)
```

- **Dolby** also needs `ro.vendor.audio.dolby.dax.support=true`, `ro.vendor.audio.dolby.dap.control=qdsp` and a `ro.vendor.audio.dolby.dax.version` that starts with `DAX3_3.6`. It is written for that version and one exact effect, so leave it off for any other Dolby.
- **Camera:** `xiaomi_session_client_name` does nothing unless `package_name` is set too.
- **E-AC-3:** the MP4 reader is part of the `com.android.media` module. A ROM with a prebuilt module does not get this fix.

Our own values are in [BoardConfigCommon.mk](https://github.com/PocoF3Releases/device_xiaomi_sm8250-common/blob/aosp-17/BoardConfigCommon.mk), [kona.mk](https://github.com/PocoF3Releases/device_xiaomi_sm8250-common/blob/aosp-17/kona.mk) and [vendor.prop](https://github.com/PocoF3Releases/device_xiaomi_alioth/blob/aosp-17/vendor.prop).

## Credits

Based on [Evolution X frameworks_av](https://github.com/Evolution-X/frameworks_av), branch `cnb-q2`. License: Apache 2.0, see [NOTICE](../NOTICE). The Dolby and MiSound effects themselves are not in this repository.
