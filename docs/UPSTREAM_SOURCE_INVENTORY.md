# Upstream Source Inventory

**Target:** `magenta/magenta-realtime`  
**Pinned commit:** `adac8156e32696298a608349cbe8e8232fcef6c1`  
**Git tree SHA:** `adac8156e32696298a608349cbe8e8232fcef6c1`  
**Inventory date:** 2026-12-10  
**Method:** GitHub Git Trees API, recursive tree at the pinned commit  
**Tree response truncated:** NO  
**Local checkout:** BLOCKED — this execution environment could not resolve github.com for `git clone`.  
**Source import:** NOT PERFORMED. This document is an inventory, not a source mirror.

## Inventory totals

- Tree entries: 547
- Tracked file blobs: 478
- Directories: 69
- Total tracked blob bytes: 19,137,786
- Largest individual source/assets are listed in the readiness assessment; audio demo assets are present upstream.
- Blob identifiers below are Git object SHA-1 IDs, **not SHA-256 content attestations**.

## Files by top-level path

| Top-level path | Files |
|---|---:|
| `.agents/` | 2 |
| `.github/` | 4 |
| `.gitignore/` | 1 |
| `.pre-commit-config.yaml/` | 1 |
| `CHANGELOG.md/` | 1 |
| `CMakeLists.txt/` | 1 |
| `core/` | 18 |
| `docs/` | 21 |
| `examples/` | 366 |
| `LICENSE/` | 1 |
| `LICENSE_HEADER_SH.txt/` | 1 |
| `LICENSE_HEADER.txt/` | 1 |
| `magenta_rt/` | 32 |
| `MODEL-MRT2.md/` | 1 |
| `MODEL-MRT3.md/` | 1 |
| `MODEL.md/` | 1 |
| `notebooks/` | 2 |
| `pyproject.toml/` | 1 |
| `README.md/` | 1 |
| `scripts/` | 12 |
| `tests/` | 9 |

## Files by extension

| Extension | Files |
|---|---:|
| `tsx` | 76 |
| `css` | 61 |
| `py` | 54 |
| `m4a` | 47 |
| `ts` | 37 |
| `md` | 35 |
| `h` | 32 |
| `mm` | 27 |
| `json` | 16 |
| `txt` | 15 |
| `cpp` | 11 |
| `sh` | 10 |
| `in` | 8 |
| `gitignore` | 7 |
| `js` | 6 |
| `cc` | 6 |
| `plist` | 5 |
| `html` | 4 |
| `png` | 4 |
| `yml` | 3 |
| `icns` | 2 |
| `ipynb` | 2 |
| `yaml` | 1 |
| `[none]` | 1 |
| `gitkeep` | 1 |
| `npmrc` | 1 |
| `maxhelp` | 1 |
| `pd` | 1 |
| `sc` | 1 |
| `scd` | 1 |
| `csv` | 1 |
| `toml` | 1 |

## Complete tracked-file manifest

| Path | Bytes | Git blob SHA-1 | Mode |
|---|---:|---|---|
| `.agents/rules/python-dev.md` | 3962 | `346a0ba04b13a8e855bbaf506e6d22f9c08a5202` | 100644 |
| `.agents/skills/macos-examples-dev/SKILL.md` | 5840 | `3c08237bec8721ee9dcd3d9739160a3edc4bd639` | 100644 |
| `.github/pull_request_template.md` | 1105 | `6c6e6d3f95e530ee00e651fc467da8944eb29499` | 100644 |
| `.github/workflows/cli_tests.yml` | 3708 | `d4c402336a27b0b3a52d4045d0c15d9436693fda` | 100644 |
| `.github/workflows/docs.yml` | 1400 | `a77583a988df10d4b44564f763b8f9c07d985c1b` | 100644 |
| `.github/workflows/pypi_publish.yml` | 1764 | `641893ea23f2fb8632ecb05b8912392726f14efa` | 100644 |
| `.gitignore` | 363 | `fb7d2c20edadb9d52dcabf16bd4e7d0780d8c4fb` | 100644 |
| `.pre-commit-config.yaml` | 1345 | `3a54fc7f297d6880b16ea487ba309217f6b13459` | 100644 |
| `CHANGELOG.md` | 2727 | `7daa80fbe1eb95613aa62d72d9225524ec7169b6` | 100644 |
| `CMakeLists.txt` | 10889 | `718b611a87c9ccca1e1fd8d1ef25b078ddf64374` | 100644 |
| `core/CMakeLists.txt` | 2454 | `5eccdce9d41c91f5776e6dd62d16b38148be754f` | 100644 |
| `core/include/magentart/detail/autorelease_pool.h` | 1664 | `1bf4fec0c829cb6b3d53bad6fcbeced8b1215b68` | 100644 |
| `core/include/magentart/mlx_engine.h` | 18629 | `874430ddc82ddf75b9ff25fae1d70046f0182a5b` | 100644 |
| `core/include/magentart/realtime_runner.h` | 19264 | `e1a6558ecca8c8e0ed2bce0a536ef432864e5c0d` | 100644 |
| `core/include/magentart/ring_buffer.h` | 4426 | `78605a31c3042bc0d60ed73555b482d63c06c756` | 100644 |
| `core/README.md` | 4336 | `ccb0e1d78369fd059a27b0d9b0e770ab657c0716` | 100644 |
| `core/src/autorelease_pool.cpp` | 1691 | `bdb4b842b6a6e6422559bab2b65c4d7c24eafa51` | 100644 |
| `core/src/benchmark/benchmark_mlxfn_a2a.cpp` | 31027 | `86b46a8d60fb4e000edf9c204f536f4c29fc0550` | 100644 |
| `core/src/benchmark/benchmark_mlxfn.cpp` | 19769 | `b36992bc6488186a2247f0785c8b74a680f7c21b` | 100644 |
| `core/src/benchmark/benchmark_musiccoca.cpp` | 5996 | `894a5a1821dd4f4653ebc36203d013dd23568fbe` | 100644 |
| `core/src/benchmark/CMakeLists.txt` | 3088 | `948d4f188d7c93bc98f96b9090e23b1b93d71fac` | 100644 |
| `core/src/midi_note_tracker.cpp` | 3427 | `ac5e5dd11e94b48c18751490d19036fbff2bb39b` | 100644 |
| `core/src/midi_note_tracker.h` | 1793 | `e2258dc36c7342580658407be571f59bd26e5ad0` | 100644 |
| `core/src/mlx_engine.cpp` | 115440 | `0490157cb49c588c268fef81cdbe16559b78f0d4` | 100644 |
| `core/src/musiccoca_codebook_test.cpp` | 3677 | `4a153a340b76c2cbdf983aed46eb2c306952650c` | 100644 |
| `core/src/numpy_random_state_test.cpp` | 3132 | `54fac932e77a979952ba7a5e4d4dc6466e7f509a` | 100644 |
| `core/src/numpy_random_state.h` | 3316 | `380a943b37064787ba274efafbdce0384efc3213` | 100644 |
| `core/src/realtime_runner.cpp` | 21087 | `3476e651d99197742486f33bcb7c2df25417d7f8` | 100644 |
| `docs/_static/.gitkeep` | 0 | `e69de29bb2d1d6434b8b29ae775ad8c2e48c5391` | 100644 |
| `docs/apps/audio_unit_plugin.md` | 1360 | `4968ba794680d861e8d6b363b53019e4a936218d` | 100644 |
| `docs/apps/collider.md` | 1415 | `84ea6a1addcf6b418e5dccdc3c1c115515448e6b` | 100644 |
| `docs/apps/developer.md` | 5218 | `464fcc4a55a32968af23eb30c87915ecc23e8995` | 100644 |
| `docs/apps/distributing.md` | 4029 | `35bf651b9d68cd8076ec27c57438844e8b346d1a` | 100644 |
| `docs/apps/hello_a2a.md` | 1288 | `d373c5b1f8a9286f61acbe5dc91564cbe3bce4b0` | 100644 |
| `docs/apps/index.md` | 2765 | `3cb6ad9436f8948c358d4193922187821264dd2f` | 100644 |
| `docs/apps/jam_app.md` | 529 | `fceb7956e8661e08ec6f05e70617469ffbbbf68c` | 100644 |
| `docs/apps/standalone_app.md` | 1090 | `794d18bf6b6367393e4775c164e87e9b9b4d4ee9` | 100644 |
| `docs/audio_to_audio.md` | 3613 | `64c0695389f98634b77194889c7301660f24471b` | 100644 |
| `docs/benchmark.md` | 434 | `48f7c2666d72c54ec9d7833b79d022db925f1d89` | 100644 |
| `docs/changelog.md` | 61 | `667ccf085bbe32b9310c8f48e2a4fdadafd034fc` | 100644 |
| `docs/conf.py` | 2227 | `d470b595902ccaadf5f359c95692a3c16c7acdb3` | 100644 |
| `docs/exporting.md` | 1501 | `5ba0217469d083d3562873f85be6cb921ffcedf2` | 100644 |
| `docs/index.md` | 1908 | `ef7ba0c3b3ae2f919058ca243eb4ac922cbe9d92` | 100644 |
| `docs/inference.md` | 730 | `83a16abb1b3b6ea0c4804152c47370b29f72e780` | 100644 |
| `docs/installation.md` | 3457 | `dfe3378975d2ef25b72fef6362303b6bccb8ab8b` | 100644 |
| `docs/models.md` | 2798 | `8602b12fe915fc533b44bfca1c165791c7e5adb9` | 100644 |
| `docs/README.md` | 576 | `d5c3de65f157773fec0f54513d58f303c51354f2` | 100644 |
| `docs/requirements.txt` | 243 | `c6a7b069c899272775877415377f7701e8aa42fe` | 100644 |
| `docs/testing.md` | 453 | `498417c077eb024b000fa26193baa432c2fb627a` | 100644 |
| `examples/.gitignore` | 5 | `1521c8b7652b1eec8ed4fe50877aae880c758ee3` | 100644 |
| `examples/.npmrc` | 37 | `214c29d1395919ce175f26d140526368127981ba` | 100644 |
| `examples/collider/.gitignore` | 8 | `d639912e80e6ec237f444c7854597a57fd84ed3a` | 100644 |
| `examples/collider/CMakeLists.txt` | 4975 | `4df138ad58f6791c38a3a5b78b68c751f3d79a85` | 100644 |
| `examples/collider/ColliderApp.mm` | 14296 | `97a364224705600b9bdad812585b10d99bccb8cf` | 100644 |
| `examples/collider/ColliderAppController.h` | 1819 | `71c5e695c153c7b775d699677b67db4f2bf48729` | 100644 |
| `examples/collider/ColliderAppController.mm` | 4738 | `990af5eba88f5a155e62fd0c16f50993283cc04a` | 100644 |
| `examples/collider/ColliderEntitlements.plist` | 247 | `4efe1ce508f85dfff5294b2862cb58e9c9abf8c3` | 100644 |
| `examples/collider/ColliderInfo.plist.in` | 971 | `7c011942a66ae92645ec81aa588acafc07ac2d16` | 100644 |
| `examples/collider/ui/eslint.config.js` | 344 | `b695a127ebcdaeaa2fa408c053c0ad3ae63a3c98` | 100644 |
| `examples/collider/ui/index.html` | 295 | `b92a1b7649e2cbe61141f0c226972f7241627879` | 100644 |
| `examples/collider/ui/package.json` | 692 | `71792730e6d259d0c46b963e4fcc073bb6a015df` | 100644 |
| `examples/collider/ui/src/App.module.css` | 788 | `e1636e727c113f20bab402719b3ab4d9e3b43f1c` | 100644 |
| `examples/collider/ui/src/App.tsx` | 21497 | `5747604226b6459c0f4d8ab1ad1b023b03edc079` | 100644 |
| `examples/collider/ui/src/components/BottomBar.module.css` | 667 | `cc45fd019cff9ccf85306780ba17f9ada2344cce` | 100644 |
| `examples/collider/ui/src/components/BottomBar.tsx` | 2271 | `067f7f8c2e9e3f92864ec5713d23402b880183e5` | 100644 |
| `examples/collider/ui/src/components/SpeedSlider.module.css` | 1700 | `51fb139d42ac668558639951ecad57c493a99a50` | 100644 |
| `examples/collider/ui/src/components/SpeedSlider.tsx` | 2240 | `2085e61875cd98ce7162a2538bda043102830331` | 100644 |
| `examples/collider/ui/src/components/TopBar.module.css` | 434 | `5a0bac157d8fb40ff458b69a19cae100b3e3629e` | 100644 |
| `examples/collider/ui/src/components/TopBar.tsx` | 2162 | `c5cac3550c258c9dbdfc18b5f8cde5a27695ae6e` | 100644 |
| `examples/collider/ui/src/index.css` | 472 | `2cfc199ea7e98c1430c2f85e19c21b9c1c0c97ba` | 100644 |
| `examples/collider/ui/src/ipc.ts` | 1251 | `a4b69782592bb6a2e032c3334debcf86274099c1` | 100644 |
| `examples/collider/ui/src/main.tsx` | 993 | `a23c1b0e7eadc2e6eb3398ecfaf5fdcd0a491f8e` | 100644 |
| `examples/collider/ui/src/vite-env.d.ts` | 38 | `11f02fe2a0061d6e6e1f271b21da95423b448b32` | 100644 |
| `examples/collider/ui/tsconfig.json` | 179 | `19070d706c80289257bb6db8a6913461426d7f07` | 100644 |
| `examples/collider/ui/vite.config.ts` | 223 | `ec5cbd9b0521b7caced290b0bb3c7530921ceb42` | 100644 |
| `examples/common/assets/AppIcon.icns` | 367273 | `2ef0d9ec044306ca2ce95a288442a83cebeb6601` | 100644 |
| `examples/common/cpp/audio_level_processor.h` | 2310 | `f3da269e30f8298a9092c269c95889c80222df7d` | 100644 |
| `examples/common/cpp/magenta_paths.cpp` | 4257 | `f13689d7c92422bc27e9a09f056a73f1ceb50deb` | 100644 |
| `examples/common/cpp/magenta_paths.h` | 3411 | `444495c080a60e30ad533a6f72b8514d225ecf06` | 100644 |
| `examples/common/objc/MagentaAudioFile.h` | 781 | `4f51b4b9817ad9c4530d773d06a17309ca8928e0` | 100644 |
| `examples/common/objc/MagentaAudioFile.mm` | 3384 | `03f069e8576ca4e99e96bf7043d985282973abfd` | 100644 |
| `examples/common/objc/MagentaBaseAppController.h` | 3923 | `0578d3443fcddad15510caa5f48aeafda3d375cc` | 100644 |
| `examples/common/objc/MagentaBaseAppController.mm` | 26741 | `555317c191f37f303b2ffcb90f1f6bd1b02addec` | 100644 |
| `examples/common/objc/MagentaBaseWebView.h` | 790 | `2e37028d9c1f7dcede41273dc29554e1184e8a98` | 100644 |
| `examples/common/objc/MagentaBaseWebView.mm` | 1781 | `d117880ccb1e8a965fb5cec29ca02923c30d92f7` | 100644 |
| `examples/common/objc/MagentaDevServerProbe.h` | 843 | `e4fcc807e1b004ff536f984e3d835d75e4e51f91` | 100644 |
| `examples/common/objc/MagentaDevServerProbe.mm` | 1203 | `bcb8a404669ca53b3800d7d890793c2b1f9ba05b` | 100644 |
| `examples/common/objc/MagentaModelDownloader.h` | 2721 | `44d020cdde0c9a64a9bbe5db02a8613905953ba1` | 100644 |
| `examples/common/objc/MagentaModelDownloader.mm` | 34167 | `51e5d4811526734c8719c164ef2d9cca93e05fc2` | 100644 |
| `examples/common/objc/MagentaModelManager.h` | 1167 | `db4d815cdee5ac1f1ba1994755bfcd5ee067425e` | 100644 |
| `examples/common/objc/MagentaModelManager.mm` | 5493 | `e38ea032d43b98493beb3f38ea5d2a6ab3e1dff1` | 100644 |
| `examples/common/objc/MagentaOnboarding.h` | 2104 | `eb4b6a8966a387afb310cce3fff2d8fd46d9274e` | 100644 |
| `examples/common/objc/MagentaOnboarding.mm` | 16553 | `b6d60933596848cd0423a9779a4837258ef6b3e5` | 100644 |
| `examples/common/objc/MagentaSettings.h` | 4044 | `4018bc4a5792f00a185d1185f0787341a954f40d` | 100644 |
| `examples/common/objc/MagentaSettings.mm` | 11680 | `2be947beeb9d8f830925439d2dd9b1912dfa4df2` | 100644 |
| `examples/common/objc/MagentaUpdateChecker.h` | 849 | `76295805a006af92d59ca948366e9566c27dc24f` | 100644 |
| `examples/common/objc/MagentaUpdateChecker.mm` | 5294 | `10f017146542f3f5c1e26cbc44fa91bd5a59f545` | 100644 |
| `examples/common/objc/MagentaWebHostController.h` | 2165 | `89b24049cdfb3d3f9ad796524181ea26df8ff936` | 100644 |
| `examples/common/objc/MagentaWebHostController.mm` | 8325 | `4ddaab55f7f0e3ac03c8ae5a760ebd91294f7f48` | 100644 |
| `examples/common/react_ui/bridge/ipc.ts` | 5798 | `de57da19e212db4504971c18de962798359c8a45` | 100644 |
| `examples/common/react_ui/bridge/useNativeBridge.ts` | 6044 | `6628e7e5b6e20b49b9e9804f6beccce507c45134` | 100644 |
| `examples/common/react_ui/components/AudioMeter.module.css` | 561 | `f787e4fc9b428f7d98979d3d35ac794d0bc4fa7f` | 100644 |
| `examples/common/react_ui/components/AudioMeter.tsx` | 4664 | `b8e004f3f7971f284bea06eb9900d810e515f954` | 100644 |
| `examples/common/react_ui/components/Knob.module.css` | 811 | `4a36d6e0a604c0a7b53471ebfd87619eb77ee634` | 100644 |
| `examples/common/react_ui/components/Knob.tsx` | 4468 | `b919c019f4d64d4df08fb0797e94e5b6f9a6318d` | 100644 |
| `examples/common/react_ui/components/knobUtils.ts` | 826 | `9c3683d1a10b7083dcc4b4f2c57c688a93570734` | 100644 |
| `examples/common/react_ui/components/MagentaDropdown.module.css` | 2862 | `2f24bc8893ee1dc1666e166e73740099ecd475a3` | 100644 |
| `examples/common/react_ui/components/MagentaDropdown.tsx` | 5579 | `5fadb5c6cb9b141b98d469123932407589b27b18` | 100644 |
| `examples/common/react_ui/components/MagentaToggle.module.css` | 1435 | `f315762082407f2fa0b71a2a5caeebb3ec45eebc` | 100644 |
| `examples/common/react_ui/components/MagentaToggle.tsx` | 1997 | `a000522ad527802a09f657ea0c7f61a595ed1e13` | 100644 |
| `examples/common/react_ui/components/MidiSelector.module.css` | 261 | `fb8e6ea78143513cd8a7d64887edb8a777087929` | 100644 |
| `examples/common/react_ui/components/MidiSelector.tsx` | 3229 | `b1ac818e19f154b3a020b0d380519270203e59f7` | 100644 |
| `examples/common/react_ui/components/ModelSelector.module.css` | 2745 | `ecd6dfbb62a646b174c2f468e2ea96e6add04cb0` | 100644 |
| `examples/common/react_ui/components/ModelSelector.tsx` | 8220 | `c88ad25a3afe3b711abc6032f7659156f2bc3e65` | 100644 |
| `examples/common/react_ui/components/PianoKeyboard.module.css` | 1436 | `9209217969edb2c2b2f6c849872621ff25e46acb` | 100644 |
| `examples/common/react_ui/components/PianoKeyboard.tsx` | 7715 | `6cec45754922d5410c9fe0fff8040f44690f7c6a` | 100644 |
| `examples/common/react_ui/components/ResourceOnboardingModal.module.css` | 4913 | `9e205b7fb9b33e69d0f5f894754b7a930a691819` | 100644 |
| `examples/common/react_ui/components/ResourceOnboardingModal.tsx` | 10893 | `adab9040477c6c6d17afbbe6b4bd05ad72a9c56e` | 100644 |
| `examples/common/react_ui/components/Settings.module.css` | 1313 | `525bec61945b13cb933f70d5efffa93f9fd4779e` | 100644 |
| `examples/common/react_ui/components/Settings.tsx` | 9539 | `4f7f9181aa8e7565b1fe41e904ef7c9ebc225057` | 100644 |
| `examples/common/react_ui/components/SettingsPanel.module.css` | 1536 | `0a3021a8bd83ff5fc3e64c8cd64ed6746ca367a3` | 100644 |
| `examples/common/react_ui/components/SettingsPanel.tsx` | 2290 | `fdba7b63d093a7a55936a115cd8bba0eec61ba4c` | 100644 |
| `examples/common/react_ui/components/TimingIndicator.module.css` | 1906 | `49de397da0c5dee80641ffd6238750d1db0120dd` | 100644 |
| `examples/common/react_ui/components/TimingIndicator.tsx` | 7901 | `e26ec4a682bdcbdb21ea9809934c0fb213773f33` | 100644 |
| `examples/common/react_ui/components/TransportControls.module.css` | 596 | `38bc35c261850fe8fff48369f940d2656a6825b9` | 100644 |
| `examples/common/react_ui/components/TransportControls.tsx` | 2959 | `2337691487fe46529f0f8d174f8876743aea0d38` | 100644 |
| `examples/common/react_ui/components/UpdateDialog.module.css` | 2499 | `6a33f4cad3c6902d6b1a85ac2977ef57e8fb6a51` | 100644 |
| `examples/common/react_ui/components/UpdateDialog.tsx` | 2721 | `725f3480279ab1ca35f4a3a86cfc10b8c5f5f711` | 100644 |
| `examples/common/react_ui/components/VolumeControl.module.css` | 1333 | `0c3108508a38676d519f28c9cd6a296ad18b7571` | 100644 |
| `examples/common/react_ui/components/VolumeControl.tsx` | 4089 | `ced5bfaa3635da2504be609c2faf36c772d6eb92` | 100644 |
| `examples/common/react_ui/constants.ts` | 4141 | `69878b91bc9c9ae0d9a834cc58d4335a3cf781e6` | 100644 |
| `examples/common/react_ui/env.d.ts` | 723 | `4555f3c2944f98f2c210d0daa602d9b139aa39ca` | 100644 |
| `examples/common/react_ui/eslint.config.js` | 349 | `f001e4550c014920c9643538134ed21b723aec26` | 100644 |
| `examples/common/react_ui/hooks/useKnobDrag.ts` | 2071 | `cba7aed5057d715cb15b07e419f252ea1fa6ded5` | 100644 |
| `examples/common/react_ui/hooks/useQwertyMidi.ts` | 3993 | `deaf05acc406f23d5a767f0c4cd830b5eb80824d` | 100644 |
| `examples/common/react_ui/index.ts` | 2237 | `730b15aabb4afb1006a651a015dc140fb47ce905` | 100644 |
| `examples/common/react_ui/package.json` | 672 | `28426d341a26f22346b3f56a202cb8b082d3259b` | 100644 |
| `examples/common/react_ui/postbuild.js` | 1154 | `dbe75df5551b784f53351ed3492848d6ce951baf` | 100644 |
| `examples/common/react_ui/styles/colors.ts` | 424 | `88c86ed5ff2dfdc0e3026d61991f28d59b3cbb78` | 100644 |
| `examples/common/react_ui/styles/shared.css` | 3418 | `30cdf6eaac855c10e66d8e667230565ffb2ba881` | 100644 |
| `examples/common/react_ui/styles/theme.ts` | 4047 | `4820ee80bdd60cf26da67f2dddf4eca8e47485e9` | 100644 |
| `examples/common/react_ui/surface/promptSuggestion.ts` | 2285 | `edea0d6625c2055d2237275966e3cb505e8d4dc2` | 100644 |
| `examples/common/react_ui/surface/PromptSurface.module.css` | 3376 | `3d56746565ab0109480b10f09d468b0f7faee2e8` | 100644 |
| `examples/common/react_ui/surface/PromptSurface.tsx` | 41594 | `8409b4e9012c17d8682a6db443305ab220fe8bb3` | 100644 |
| `examples/common/react_ui/tsconfig.base.json` | 1072 | `70dbc71b848478e319c2240b55eec585d7d0d4fb` | 100644 |
| `examples/common/react_ui/tsconfig.json` | 75 | `c4a509ac930f533bef22f72f4db8293a233631ba` | 100644 |
| `examples/common/react_ui/vite.base.ts` | 1207 | `2633b01bcc8f6cfbbd096cafc2eb85ea0c2bdbf0` | 100644 |
| `examples/hello_a2a/calibration/calibration_engine.cc` | 17144 | `e5612751d5aac0fd973d5a5eed91280d5cba65f0` | 100644 |
| `examples/hello_a2a/calibration/calibration_engine.h` | 6612 | `4e4512c970d28d72da14c875e17daff87e35a139` | 100644 |
| `examples/hello_a2a/calibration/calibration_test.cc` | 5733 | `e4b645f342a3009086da2e9f792317f5b74e2ed2` | 100644 |
| `examples/hello_a2a/calibration/matched_filter.cc` | 13324 | `97d407b3ddfbb63906e825bfcdb6a07db4cf9b9f` | 100644 |
| `examples/hello_a2a/calibration/matched_filter.h` | 3022 | `94bc7681a508ea04d51c237f4ba2d858b76d10be` | 100644 |
| `examples/hello_a2a/calibration/sweep_generator.cc` | 3942 | `c0b38838a5ea35b463f737f2e295e427433d7bec` | 100644 |
| `examples/hello_a2a/calibration/sweep_generator.h` | 1785 | `c980bfef70b464de4c80d3d1cfbe797a1f85a74c` | 100644 |
| `examples/hello_a2a/CMakeLists.txt` | 6822 | `4a0a765ab4d057886c2164d81059850e7db97b04` | 100644 |
| `examples/hello_a2a/demo/demo1.m4a` | 5109194 | `23e50ac4b5c45b8a6d1f050c05d9fecec11dc829` | 100644 |
| `examples/hello_a2a/demo/demo2.m4a` | 739002 | `1bc36f255fd0214381ae7d1e8c5efc259df34e73` | 100644 |
| `examples/hello_a2a/demo/demo3.m4a` | 4675536 | `2b6358b830ff7bf6c4217f1050efaa43526075b8` | 100644 |
| `examples/hello_a2a/HelloA2a.mm` | 7134 | `1e8278b71c47b52f1b68bdda6ff44c1a66726d12` | 100644 |
| `examples/hello_a2a/HelloA2aAudioIO.h` | 3134 | `d94bea790f9adbda020cbb96bf7879093a7afa1a` | 100644 |
| `examples/hello_a2a/HelloA2aAudioIO.mm` | 47492 | `7fb507c8cc093fd567fd7cad3ac018874a34990c` | 100644 |
| `examples/hello_a2a/HelloA2aCalibration.h` | 1549 | `5c9afd8223aa906fde362a56708c3144cd8cf98e` | 100644 |
| `examples/hello_a2a/HelloA2aCalibration.mm` | 15088 | `9dc458590cc1c6806839ebdf1781ebd0b18fd32e` | 100644 |
| `examples/hello_a2a/HelloA2aController.h` | 1440 | `2255dbc2cef334811ad80d16594d61e7fe447180` | 100644 |
| `examples/hello_a2a/HelloA2aController.mm` | 84233 | `c6c1233c014cb761306e635c9079c7403587d9cb` | 100644 |
| `examples/hello_a2a/HelloA2aEntitlements.plist` | 312 | `cb9a9891fa54c63b714343ff0b0bcbde7143f258` | 100644 |
| `examples/hello_a2a/HelloA2aExport.h` | 535 | `1580d852d081b19bdc76a69375d10c92b1dcd905` | 100644 |
| `examples/hello_a2a/HelloA2aExport.mm` | 3989 | `ee8f167747630aa9f5ebeb93bbbd72ca6c3e5b89` | 100644 |
| `examples/hello_a2a/HelloA2aInfo.plist.in` | 1103 | `d0698663fa94eb95cc0ae8f7136a3991d7f11de4` | 100644 |
| `examples/hello_a2a/HelloA2aLiveStyle.cc` | 15140 | `3a37d6096784e6ac3f7a76894fcbb8be3f9a7f2c` | 100644 |
| `examples/hello_a2a/HelloA2aLiveStyle.h` | 10298 | `a60dbaa9fa2177d819231c7512b22c2f2664bc6d` | 100644 |
| `examples/hello_a2a/HelloA2aParams.h` | 1893 | `1b309a6d8d4d480c150b00443a9faadeafeff326` | 100644 |
| `examples/hello_a2a/HelloA2aProcessor.h` | 27022 | `fbb00b0f7c36a5c3a7438f348ba62cbaf66f7849` | 100644 |
| `examples/hello_a2a/HelloA2aProcessor.mm` | 88004 | `2f5dc1b9769c714f884ee658a7b43ee54b5c63d6` | 100644 |
| `examples/hello_a2a/live_style_test.cc` | 9098 | `936ee5a891d0235899e299f1c4479d443c80f4f8` | 100644 |
| `examples/hello_a2a/presets/2wice_1.m4a` | 98196 | `db6ea5f58073bdac184d982aa4b3e475019c0070` | 100644 |
| `examples/hello_a2a/presets/Acoustic_Guitar_avg.m4a` | 100213 | `baf62691c6b16bd45ab1043e82766597b9cee77f` | 100644 |
| `examples/hello_a2a/presets/angelus.m4a` | 97584 | `7d9d8f47e67af692edfc2b1f5a7a9c39e9cd371b` | 100644 |
| `examples/hello_a2a/presets/bass_002.m4a` | 99658 | `d6146eb92244e5b0002bd8afa46aba15a3a755a8` | 100644 |
| `examples/hello_a2a/presets/bass_01_chicago_acid_303_squelch.m4a` | 99638 | `bdb393125ee587beca6af10caed292e26ae8eeaf` | 100644 |
| `examples/hello_a2a/presets/bass_02_fretless_fusion_singing_bass.m4a` | 99413 | `32042cc4b8ccfebff9ca1b82875f3d7f5af2f22b` | 100644 |
| `examples/hello_a2a/presets/bass_058.m4a` | 98780 | `dc36acda04dc465475c2fc6df3ce0ba0f883ee55` | 100644 |
| `examples/hello_a2a/presets/bass_15_melodic_techno_moog_arp.m4a` | 99196 | `22ff3b9b0f2cbccfdc9f652acdb17836e884e1d2` | 100644 |
| `examples/hello_a2a/presets/bass_27_son_cubano_upright_tumbao.m4a` | 99835 | `5db0b55bee99f48215e9a6611d169092412c864c` | 100644 |
| `examples/hello_a2a/presets/bass_drums_010.m4a` | 97629 | `956bfa143be9d75aa716c2928cf114b1f1eafb8b` | 100644 |
| `examples/hello_a2a/presets/bass_drums_023.m4a` | 97537 | `b24bc469783ff63f27f7d752821d55de36b77fe4` | 100644 |
| `examples/hello_a2a/presets/bass_drums_029.m4a` | 98083 | `6dfa3105900570f5bbb9026ccf0cb13017a91148` | 100644 |
| `examples/hello_a2a/presets/bass_drums_046.m4a` | 96276 | `44d94c2b42485f32685b3f2cfffc7a2105aa63eb` | 100644 |
| `examples/hello_a2a/presets/bass_drums_052.m4a` | 98852 | `3514a9aef4da812ce8aef090dce6b9b27ca8d061` | 100644 |
| `examples/hello_a2a/presets/bass_drums_055.m4a` | 98892 | `2fa18bedb081f2b4a7e720249766ea2bc835d65b` | 100644 |
| `examples/hello_a2a/presets/bass_drums_21_zouk_kompa_bass_drums.m4a` | 105237 | `50311d3f1b013d83001706bb26eec3231f840241` | 100644 |
| `examples/hello_a2a/presets/bass_drums_other_001.m4a` | 98504 | `c6015e26954dc8ca656534bb77778c97c8f1b3fb` | 100644 |
| `examples/hello_a2a/presets/bass_drums_other_009.m4a` | 99310 | `ba832986df9920b567ec33e37a58400c84432233` | 100644 |
| `examples/hello_a2a/presets/bass_drums_other_015.m4a` | 100879 | `466222e2b71ba2194b359f2b38014f8dfe709196` | 100644 |
| `examples/hello_a2a/presets/bass_drums_other_027.m4a` | 99068 | `8deea388debf58a7bef68e207e1225bd96617e22` | 100644 |
| `examples/hello_a2a/presets/bass_drums_other_043.m4a` | 95716 | `74b60fc515e4a3b890bf6d2ad5fb9a7c4656d705` | 100644 |
| `examples/hello_a2a/presets/bass_drums_other_044.m4a` | 100361 | `cda248090dbbda5618f4f51265ded21767ce249d` | 100644 |
| `examples/hello_a2a/presets/bass_drums_other_076.m4a` | 101061 | `e46aeb17c956236d7eaa70a7ad45cf7c1cb4f16d` | 100644 |
| `examples/hello_a2a/presets/bass_other_096.m4a` | 99938 | `4c9b986586666b351e83134df2e07e24a14f3824` | 100644 |
| `examples/hello_a2a/presets/bass_other_epic_orchestra.m4a` | 99290 | `001a1a23a2f68e62531856b1208b946d5576a55b` | 100644 |
| `examples/hello_a2a/presets/dawning.m4a` | 67385 | `193a4ba2aab14a46996d46b02d62e197cb18d097` | 100644 |
| `examples/hello_a2a/presets/drums_018.m4a` | 98956 | `e2164979c8ace72a59740515f8fedd52a7ded0a4` | 100644 |
| `examples/hello_a2a/presets/drums_035.m4a` | 101811 | `e87e5fa6f07d716b966e3af0321aa51cb038f96e` | 100644 |
| `examples/hello_a2a/presets/drums_12_drums_peruvian_lando.m4a` | 101166 | `044d1daddd2aab32a35279cb2eb3893b3160867d` | 100644 |
| `examples/hello_a2a/presets/drums_13_drums_djembe_dunun.m4a` | 97632 | `52550659b9dba6a0413b838f91a66a44fe89a36f` | 100644 |
| `examples/hello_a2a/presets/Drums_avg.m4a` | 97912 | `97268ae827654b450c0892e6a081ffa9b98b7651` | 100644 |
| `examples/hello_a2a/presets/drums_other_010.m4a` | 98615 | `e99c9e3b26aca650154f943686566ca63f151e47` | 100644 |
| `examples/hello_a2a/presets/drums_other_022.m4a` | 102584 | `6abfa2497ec1119b4af4410f47e46579899276cf` | 100644 |
| `examples/hello_a2a/presets/drums_other_04_irish_bodhran_fiddle.m4a` | 100591 | `3d97d072d6cc6b470b598e9184b589e20b0b5e5d` | 100644 |
| `examples/hello_a2a/presets/Electric_Guitar_avg.m4a` | 101389 | `5a782e5291d566a3a0dd4f082df7bb63760b1abc` | 100644 |
| `examples/hello_a2a/presets/essence.m4a` | 86129 | `442b63f172ec8adf747bc8ba0580118d4b9ee866` | 100644 |
| `examples/hello_a2a/presets/everett.m4a` | 80430 | `3c310bd70a18283dcda8e103470880ea878fb818` | 100644 |
| `examples/hello_a2a/presets/expanded.m4a` | 97992 | `0906bfc76c08417150a5f0f9757ea2cbc16aaa22` | 100644 |
| `examples/hello_a2a/presets/future.m4a` | 98341 | `c30217f38543c66c81be4791a3744754c2169be8` | 100644 |
| `examples/hello_a2a/presets/gliding.m4a` | 90522 | `466b6f67e128524c4481138a62caaadc3137101e` | 100644 |
| `examples/hello_a2a/presets/hypernormality.m4a` | 93225 | `4d9006d6cbb2a557ab2c494f191d73a3657c00c6` | 100644 |
| `examples/hello_a2a/presets/other_064.m4a` | 98746 | `57bcc25cbeb983f6555466fec9f84a8d64894c97` | 100644 |
| `examples/hello_a2a/presets/presets.json` | 6758 | `d612fffdfa725404388a8cf61680b8f68b66548a` | 100644 |
| `examples/hello_a2a/presets/transcendence.m4a` | 88575 | `5d4abf8517e63daf4dc7256c82d2b6b974334462` | 100644 |
| `examples/hello_a2a/presets/waaa.m4a` | 97894 | `a423d69a58f5c40a85349efe70ee67fc3852c84a` | 100644 |
| `examples/hello_a2a/README.md` | 3316 | `cc8907c297b006724a46ac8cde7507c32f9c33a2` | 100644 |
| `examples/hello_a2a/ui/.gitignore` | 20 | `b9470778764f72c5257a3361590d2994547f90e1` | 100644 |
| `examples/hello_a2a/ui/eslint.config.js` | 344 | `b695a127ebcdaeaa2fa408c053c0ad3ae63a3c98` | 100644 |
| `examples/hello_a2a/ui/index.html` | 296 | `af5b5f3f35514896ce06385276d8ea4c5d28ca81` | 100644 |
| `examples/hello_a2a/ui/package.json` | 685 | `23c0ee3890bb6499a29c6563ea3bf300c2d3bfc6` | 100644 |
| `examples/hello_a2a/ui/src/App.module.css` | 3515 | `459341bb3fc6d0a7fffe5ba110b6a9880468d167` | 100644 |
| `examples/hello_a2a/ui/src/App.tsx` | 13475 | `c5c17af5ec164df9997cf929d62daa5de4314147` | 100644 |
| `examples/hello_a2a/ui/src/assets/calibration/analyzing.png` | 37490 | `cd01abc6fb85af6313328cb9e634964285fb4e0d` | 100644 |
| `examples/hello_a2a/ui/src/assets/calibration/mic-setup.png` | 361771 | `ce4974438f7e53ff591f9b47ea1382a7a4823415` | 100644 |
| `examples/hello_a2a/ui/src/assets/calibration/option-acoustic.png` | 129567 | `905781ed51cf485c75d251f117c38d6194c512cb` | 100644 |
| `examples/hello_a2a/ui/src/assets/calibration/option-di.png` | 77634 | `bee9021287e152ff91a26950bb5c591842128183` | 100644 |
| `examples/hello_a2a/ui/src/components/A2aButton.module.css` | 2257 | `093275e02a9fc00a6c28af34dd23cefb67e22df9` | 100644 |
| `examples/hello_a2a/ui/src/components/A2aButton.tsx` | 923 | `db0384c272b02381c969bfd16c8961d784b5c2fb` | 100644 |
| `examples/hello_a2a/ui/src/components/CalibrationCallout.module.css` | 926 | `af5ec46aa3fc7275cccf78b4415eda3b9d657b12` | 100644 |
| `examples/hello_a2a/ui/src/components/CalibrationCallout.tsx` | 1516 | `43f022be1002c7bffc9069296c0b61dcf726582e` | 100644 |
| `examples/hello_a2a/ui/src/components/CalibrationFlow.module.css` | 5706 | `7ae82d904d78b3e1c9aad18f70f17b9184da3986` | 100644 |
| `examples/hello_a2a/ui/src/components/CalibrationFlow.tsx` | 9636 | `f540ce516a67fa24c347ece71e51f524d1103821` | 100644 |
| `examples/hello_a2a/ui/src/components/DiscoverTuneIcon.tsx` | 431 | `f16707d03be7fe588258bee06f1bb66416871dca` | 100644 |
| `examples/hello_a2a/ui/src/components/ErrorAnchor.tsx` | 2133 | `97769e77bb22dda5cc310f7d3de7b837bd9af233` | 100644 |
| `examples/hello_a2a/ui/src/components/ErrorTooltip.module.css` | 820 | `13deb4a859c9fd3df44b2fccf1dd2d133d642119` | 100644 |
| `examples/hello_a2a/ui/src/components/ErrorTooltip.tsx` | 1180 | `a902b305ef573a1cb260d7858e0c038246750661` | 100644 |
| `examples/hello_a2a/ui/src/components/KnobDial.module.css` | 593 | `34f57dbeff46ef74031879eac77d20a8c1ad4c65` | 100644 |
| `examples/hello_a2a/ui/src/components/KnobDial.tsx` | 11989 | `6ede94d19a1cd9308bb3a4187320a34de95f98e7` | 100644 |
| `examples/hello_a2a/ui/src/components/MidiIcon.tsx` | 756 | `24116a4746234f841d27f7224456f5ec4afcb271` | 100644 |
| `examples/hello_a2a/ui/src/components/MirrorKnob.module.css` | 942 | `4b8bb4b2d1fa2ab31a11f2cd8ee9977ae95b3bb6` | 100644 |
| `examples/hello_a2a/ui/src/components/MirrorKnob.tsx` | 2070 | `3e850be5b711f9dd7fb590141ee8a9f90c9021d8` | 100644 |
| `examples/hello_a2a/ui/src/components/Onboarding.tsx` | 886 | `8ced0a73aad13017a28ed5d5111dce9c4e70f588` | 100644 |
| `examples/hello_a2a/ui/src/components/ParamControls.tsx` | 2612 | `f4032d88ace62b41c3cf911efd5312f27bbbd9a5` | 100644 |
| `examples/hello_a2a/ui/src/components/ParamKnob.module.css` | 678 | `1aa112cd8601a18807aa88f07ae63e222389ec9c` | 100644 |
| `examples/hello_a2a/ui/src/components/ParamKnob.tsx` | 2057 | `812ddce5d61c29fe55cc17ddc386d2ede0a5fa6f` | 100644 |
| `examples/hello_a2a/ui/src/components/RoleIcon.tsx` | 10038 | `5fc0416c2aaeed4650f37c63c6147dc725676413` | 100644 |
| `examples/hello_a2a/ui/src/components/ScrollFade.module.css` | 681 | `e9a31a23c8780df4456c8c730bdd94c2022fd9c1` | 100644 |
| `examples/hello_a2a/ui/src/components/ScrollFade.tsx` | 1129 | `cf9f1d7eb82bf39cb721aba207fd4f3d28c488a3` | 100644 |
| `examples/hello_a2a/ui/src/components/SearchField.module.css` | 1611 | `8e0883cee9b7431ed33b01c3def9b9d1efe16986` | 100644 |
| `examples/hello_a2a/ui/src/components/SearchField.tsx` | 2223 | `a6becb45a1224f49b2bc0ea876a83376d819c9df` | 100644 |
| `examples/hello_a2a/ui/src/components/VolumeButton.module.css` | 896 | `3fba423dddacadb72aefcdad6ace41e40f7c13e5` | 100644 |
| `examples/hello_a2a/ui/src/components/VolumeButton.tsx` | 1835 | `43d032f5d9f8b52d5d7964fa0b01c595834dd2f6` | 100644 |
| `examples/hello_a2a/ui/src/constants.ts` | 1292 | `1e954eebfafc9c274cefdf15b135d7467854cd85` | 100644 |
| `examples/hello_a2a/ui/src/display/DeviceBar.module.css` | 395 | `3a76022c41023d769065440f6272d641fbc56209` | 100644 |
| `examples/hello_a2a/ui/src/display/DeviceBar.tsx` | 4110 | `3b9a22f4906d7cada518855e22949e4a2e0af860` | 100644 |
| `examples/hello_a2a/ui/src/display/Display.module.css` | 608 | `60208076adcd4f175f0ed184b5e65a2346b8f69d` | 100644 |
| `examples/hello_a2a/ui/src/display/Display.tsx` | 1497 | `14ab41957ba2696fde7ecbc6f0e47c698bffd135` | 100644 |
| `examples/hello_a2a/ui/src/display/GainKnob.module.css` | 1686 | `675f6f0e0f26a9103033e8716fb5297f4b0ac2de` | 100644 |
| `examples/hello_a2a/ui/src/display/GainKnob.tsx` | 2330 | `f49541171efe940c98bc8f26ecae098735b4db4f` | 100644 |
| `examples/hello_a2a/ui/src/display/OffsetStepper.module.css` | 1113 | `45d4033e8470577ebb89482511f7b2e29f3146d8` | 100644 |
| `examples/hello_a2a/ui/src/display/OffsetStepper.tsx` | 4353 | `d7720097a04cbdfa9f7e2e2438fddebcbc54588b` | 100644 |
| `examples/hello_a2a/ui/src/display/PlaceholderMode.module.css` | 143 | `1dab8d11df0ee74d688834a0dbf87b213d7455d3` | 100644 |
| `examples/hello_a2a/ui/src/display/PlaceholderMode.tsx` | 164 | `008f0a0af47d54684d75fe53d4c094bffdb3dd79` | 100644 |
| `examples/hello_a2a/ui/src/display/timeline.ts` | 4339 | `aa8aa19c482d8c9a91860fe19e797220c6ccc5ef` | 100644 |
| `examples/hello_a2a/ui/src/display/WaveformMode.module.css` | 3700 | `33e2e936348147aa9d1faa21d52997c4c828df1b` | 100644 |
| `examples/hello_a2a/ui/src/display/WaveformMode.tsx` | 7970 | `71394d91099a0078c28f435758414b73decc8f78` | 100644 |
| `examples/hello_a2a/ui/src/display/WaveformView.module.css` | 218 | `1ad021279308363a927895e13b8fa2b6dce84662` | 100644 |
| `examples/hello_a2a/ui/src/display/WaveformView.tsx` | 6022 | `a2fc7334cd09ff312f67c202ba08c53599fde0f0` | 100644 |
| `examples/hello_a2a/ui/src/hooks/useA2aState.ts` | 4091 | `84a865aa3f00c664c4c219c303f730f7a031d9d9` | 100644 |
| `examples/hello_a2a/ui/src/hooks/useAltHeld.ts` | 712 | `451dcc8a11e608128af073b6f4d4fc33037cb3c9` | 100644 |
| `examples/hello_a2a/ui/src/hooks/useFalseStereo.ts` | 2049 | `e1a3f1a5f79a54fc097f37a84d92702957a52cb0` | 100644 |
| `examples/hello_a2a/ui/src/hooks/usePresets.ts` | 2414 | `e3217ac575db552c1211cc8913395accb97ed414` | 100644 |
| `examples/hello_a2a/ui/src/hooks/useRowDrag.ts` | 4192 | `0114254367864f6291bd98c477508e32c6f42f30` | 100644 |
| `examples/hello_a2a/ui/src/hooks/useScrollEdges.ts` | 1392 | `58a6b7b0c519815a9292916d155e2324f61e8096` | 100644 |
| `examples/hello_a2a/ui/src/index.css` | 4612 | `be97e15b613daefc80da1e14855ee5f518058586` | 100644 |
| `examples/hello_a2a/ui/src/ipc.ts` | 13629 | `05f35c41baa7c041e0338f01b459fe53134e146d` | 100644 |
| `examples/hello_a2a/ui/src/main.tsx` | 378 | `67178f1ef535a76467849533a619a674584d1f50` | 100644 |
| `examples/hello_a2a/ui/src/midi/MidiLearnable.module.css` | 1532 | `4f493019f4c2937daae345f666f23c34b3c217f4` | 100644 |
| `examples/hello_a2a/ui/src/midi/MidiLearnable.tsx` | 1545 | `aed6d979df0ded846e9ef7e2e29e7c09a0f6f593` | 100644 |
| `examples/hello_a2a/ui/src/midi/midiTargets.ts` | 3692 | `b8ec24806ffe57e4a970e8307c68bd83ab36bc9a` | 100644 |
| `examples/hello_a2a/ui/src/midi/useMidiLearn.ts` | 4114 | `b65a24da293946c31706565bfb7cf50facc01902` | 100644 |
| `examples/hello_a2a/ui/src/sections/AudioDevicesSection.tsx` | 666 | `b084199bbcdd90809785b9d14344b46a72ad0c49` | 100644 |
| `examples/hello_a2a/ui/src/sections/CalibrationSection.tsx` | 413 | `7855028fc9cf00e0f76af5385e0966a8967f7211` | 100644 |
| `examples/hello_a2a/ui/src/sections/CurrentPromptSection.module.css` | 1315 | `a4e7f5d0e7d4622be8bb20eea4f5fabcd064b1e1` | 100644 |
| `examples/hello_a2a/ui/src/sections/CurrentPromptSection.tsx` | 2657 | `180df11e1ae084237469f1d9dbdccdc929cac9c3` | 100644 |
| `examples/hello_a2a/ui/src/sections/EngineSettingsSection.tsx` | 2072 | `cb524c1fde429809d40911b020537fd979a487c2` | 100644 |
| `examples/hello_a2a/ui/src/sections/GenerationSection.module.css` | 1162 | `680ba80d2d3f3bc7ed4eed24390838e9b0cab3d6` | 100644 |
| `examples/hello_a2a/ui/src/sections/GenerationSection.tsx` | 8033 | `c0dae26ca35e8e64bc912072b4c5674182aa006e` | 100644 |
| `examples/hello_a2a/ui/src/sections/LoopbackSection.tsx` | 1236 | `31d4ee896653ff4d7943df292c6804c496cadc15` | 100644 |
| `examples/hello_a2a/ui/src/sections/MicCalibrationSection.tsx` | 2256 | `0cad46e9fc22fb735181f1a5ca55747606a85758` | 100644 |
| `examples/hello_a2a/ui/src/sections/MirrorSection.tsx` | 1663 | `18f7237b81e74a575ccd56e72091abcb215a6e0e` | 100644 |
| `examples/hello_a2a/ui/src/sections/PresetSection.module.css` | 3404 | `aff4741d6711f4284346ba6df69c7ae437479db9` | 100644 |
| `examples/hello_a2a/ui/src/sections/PresetSection.tsx` | 7682 | `bcc0390aa3cb9bc1a6bdfbb8267a97d02ad1742f` | 100644 |
| `examples/hello_a2a/ui/src/sections/PromptSection.module.css` | 1840 | `b1d29e5455837695698ccb7590a39bc492836eb7` | 100644 |
| `examples/hello_a2a/ui/src/sections/PromptSection.tsx` | 3615 | `ca83b828178ef862d52de9bb34a3b1af71361aab` | 100644 |
| `examples/hello_a2a/ui/src/sections/RoleSection.module.css` | 1279 | `eefe69c55677574eb19672d76b7ffd4e3b2b30fe` | 100644 |
| `examples/hello_a2a/ui/src/sections/RoleSection.tsx` | 1928 | `79153a7b6935afd7c4a8bf1e2442d8f0ccc1eb0a` | 100644 |
| `examples/hello_a2a/ui/src/sections/StatsSection.tsx` | 1222 | `e00cb4a21d9c5771380cdea6217517adbcaf8c4d` | 100644 |
| `examples/hello_a2a/ui/src/sections/StyleTweaksSection.module.css` | 2109 | `030822ce0bde581c5fe50f359b19b03e5c5c6ed5` | 100644 |
| `examples/hello_a2a/ui/src/sections/StyleTweaksSection.tsx` | 3087 | `1e81d28866fde2ac88a82372a0a0bc1eceeac4a0` | 100644 |
| `examples/hello_a2a/ui/src/theme.ts` | 883 | `fe7b3999768ccf5e8d7a067e327a3ce6b34232a2` | 100644 |
| `examples/hello_a2a/ui/src/userPresets.test.ts` | 3902 | `9a528b1fd04dab6c30fea75a57e4fc73ed1b705f` | 100644 |
| `examples/hello_a2a/ui/src/userPresets.ts` | 1456 | `c319018af8fabc56b8c96b19d753e9da0a7b17af` | 100644 |
| `examples/hello_a2a/ui/src/vite-env.d.ts` | 38 | `11f02fe2a0061d6e6e1f271b21da95423b448b32` | 100644 |
| `examples/hello_a2a/ui/tsconfig.json` | 179 | `19070d706c80289257bb6db8a6913461426d7f07` | 100644 |
| `examples/hello_a2a/ui/vite.config.ts` | 223 | `501428ecda172df4f89239c54903ff96d7e40b0f` | 100644 |
| `examples/hello_mrt2/CMakeLists.txt` | 1032 | `a91d1b76b06e33d04ae6d621f335c99974335edc` | 100644 |
| `examples/hello_mrt2/main.cpp` | 12499 | `42e39bcb459b744f663328ef838fedded6d552d3` | 100644 |
| `examples/hello_mrt2/README.md` | 3402 | `d237b3f02d70ce3b26a25fc726daca9e34570523` | 100644 |
| `examples/jam/CMakeLists.txt` | 4824 | `d32cf7fc2af70ca566b80c80e0d191b0d41bb106` | 100644 |
| `examples/jam/JamApp.mm` | 19108 | `fb327e7f38aab3adc90def704f0201af2808d3ac` | 100644 |
| `examples/jam/JamAppController.h` | 2437 | `34fe1ef948ddbe12aabda3741c130af3e3b11bfb` | 100644 |
| `examples/jam/JamAppController.mm` | 11860 | `d5e4bd52fd0b2e7e3bb72aa0f449e44240a830b9` | 100644 |
| `examples/jam/JamEntitlements.plist` | 247 | `4efe1ce508f85dfff5294b2862cb58e9c9abf8c3` | 100644 |
| `examples/jam/JamInfo.plist.in` | 961 | `06c072744807b68c1546dbfa65adf8c19131d92b` | 100644 |
| `examples/jam/ui/.gitignore` | 20 | `b9470778764f72c5257a3361590d2994547f90e1` | 100644 |
| `examples/jam/ui/eslint.config.js` | 344 | `b695a127ebcdaeaa2fa408c053c0ad3ae63a3c98` | 100644 |
| `examples/jam/ui/index.html` | 290 | `f3ed663c75cd68e7d3832b8e2bc6bd562bb26fa9` | 100644 |
| `examples/jam/ui/package-lock.json` | 85798 | `5c2a7c0455f884e44de4da3e0ddb9d6bdaaa96c1` | 100644 |
| `examples/jam/ui/package.json` | 629 | `4888bd3b959026dfaf8c5c9ae89972b83e0a67f8` | 100644 |
| `examples/jam/ui/src/App.module.css` | 1887 | `9199c49a659feb720d2a45cb4cfa48aa42d8838f` | 100644 |
| `examples/jam/ui/src/App.tsx` | 23695 | `91d2489daebe39d1ef037fae604bb393d4c3486e` | 100644 |
| `examples/jam/ui/src/components/JamSlider.tsx` | 6226 | `230af1d512dc73085d4e6eb8c217126a7e46041f` | 100644 |
| `examples/jam/ui/src/components/JamSliderElastic.tsx` | 8844 | `695aa764e07e3c33023dbda79f08f30d4140a245` | 100644 |
| `examples/jam/ui/src/components/LeftControls.module.css` | 911 | `0726898ad932bce580b7b9249997a1f90ff4b589` | 100644 |
| `examples/jam/ui/src/components/LeftControls.tsx` | 1942 | `64c34a0363e4d100afe96b23a305a39dc63d072e` | 100644 |
| `examples/jam/ui/src/components/PromptBox.module.css` | 1455 | `9a50a0fb9f5b0699e41e519662db126815483543` | 100644 |
| `examples/jam/ui/src/components/PromptBox.tsx` | 5355 | `a4402bf5b8d56ef6001827a9de34b610b100ae60` | 100644 |
| `examples/jam/ui/src/components/RightControls.module.css` | 1281 | `e1403eb5d441efc6aa6004696a85d88098df0b98` | 100644 |
| `examples/jam/ui/src/components/RightControls.tsx` | 2785 | `df293b109e66dcb3b4960060267535de5ccd5e75` | 100644 |
| `examples/jam/ui/src/index.css` | 920 | `4144c41a6a1ec6ee167b9ff31d4e5a546046857a` | 100644 |
| `examples/jam/ui/src/ipc.ts` | 1213 | `ecc741ca5975f0e5c017e631683b7c633a4d49ce` | 100644 |
| `examples/jam/ui/src/main.tsx` | 993 | `a23c1b0e7eadc2e6eb3398ecfaf5fdcd0a491f8e` | 100644 |
| `examples/jam/ui/src/vite-env.d.ts` | 38 | `11f02fe2a0061d6e6e1f271b21da95423b448b32` | 100644 |
| `examples/jam/ui/tsconfig.json` | 179 | `19070d706c80289257bb6db8a6913461426d7f07` | 100644 |
| `examples/jam/ui/vite.config.ts` | 223 | `4023541c427e69c7f11bfbd3df829da91fc8c040` | 100644 |
| `examples/max/CMakeLists.txt` | 6827 | `64e6dcdc5cf694659cc3e593fc3e3ba23b7d2eee` | 100644 |
| `examples/max/Info.plist.in` | 899 | `50109f546bc44ff0d913bc44782ad9f085061788` | 100644 |
| `examples/max/INSTALL.md` | 1587 | `506028f465a18ee29b4e2d666094f9f5402a9823` | 100644 |
| `examples/max/mrt_tilde.mm` | 17427 | `0519580ca700109c49bf3aa3f60a6ac5b99cb172` | 100644 |
| `examples/max/mrt2~.maxhelp` | 82834 | `3330316d9af2f740b9fe2fc9ea67a9f70830654c` | 100644 |
| `examples/max/README.md` | 3784 | `31debc0701a1ff4d879f717908e2f9de05807d07` | 100644 |
| `examples/mrt2/auv3/.gitignore` | 270 | `11c2cb53df18a8840a06656f6d8d362447f7aec7` | 100644 |
| `examples/mrt2/auv3/assets/AppIcon.icns` | 367273 | `2ef0d9ec044306ca2ce95a288442a83cebeb6601` | 100644 |
| `examples/mrt2/auv3/CMakeLists.txt` | 6996 | `c672d35a59952f50d6124bfcfffb9fb238fc06a9` | 100644 |
| `examples/mrt2/auv3/Entitlements.plist` | 664 | `95bf80ef2e44888edbf4047b44101db44ab86c66` | 100644 |
| `examples/mrt2/auv3/FrameworkInfo.plist.in` | 853 | `0abe90b4a94b5a0cc5073ed6b985abb772e7b866` | 100644 |
| `examples/mrt2/auv3/HostInfo.plist.in` | 965 | `275f2ab2ee1b7a4bf76466405c1ed2308f0758b9` | 100644 |
| `examples/mrt2/auv3/Info.plist.in` | 2170 | `1ed96aff205232ae7121e0ac8bcfcbbcfdd7821b` | 100644 |
| `examples/mrt2/auv3/MagentaRT_AudioUnit.h` | 1650 | `152cca36a3964d339eb61fbcb2a5d10d6f12a3a9` | 100644 |
| `examples/mrt2/auv3/MagentaRT_AudioUnit.mm` | 50933 | `039f6ed662a6ffaa0121ec5c5a33db8af8f07a5a` | 100644 |
| `examples/mrt2/auv3/MagentaRT_AUHostApp.mm` | 1611 | `752c12e4769778ddfe4481f57304a265042581f6` | 100644 |
| `examples/mrt2/standalone/CMakeLists.txt` | 4590 | `84f8b39f200cbda58b46d64505850576a4286767` | 100644 |
| `examples/mrt2/standalone/MagentaRTAppController.h` | 2851 | `a96f1d948aa20f2ab2775b3028a6105966f527ab` | 100644 |
| `examples/mrt2/standalone/MagentaRTAppController.mm` | 25508 | `bdba0ec9f9ba16d481768047a371e35e16278e38` | 100644 |
| `examples/mrt2/standalone/MagentaRTStandaloneApp.mm` | 19582 | `a17274aea3ea128a44696affbde8eea2cf3fc5f1` | 100644 |
| `examples/mrt2/standalone/StandaloneEntitlements.plist` | 247 | `4efe1ce508f85dfff5294b2862cb58e9c9abf8c3` | 100644 |
| `examples/mrt2/standalone/StandaloneInfo.plist.in` | 962 | `3eeef0a59dcbe1aa361e2cc6f584569cbe7b66cc` | 100644 |
| `examples/mrt2/ui/.gitignore` | 20 | `1eae0cf6700cebfee743504d0bdeaf642a11f012` | 100644 |
| `examples/mrt2/ui/eslint.config.js` | 344 | `b695a127ebcdaeaa2fa408c053c0ad3ae63a3c98` | 100644 |
| `examples/mrt2/ui/index.html` | 893 | `5f3abb76886447635b0af4a04f3c56d1b6b09060` | 100644 |
| `examples/mrt2/ui/package.json` | 704 | `79216bbe2b192a7d353159a3003f48037f4f1cce` | 100644 |
| `examples/mrt2/ui/src/App.module.css` | 2521 | `0224d98520ecd0cf74ee5a9a0e264566cfbff5c9` | 100644 |
| `examples/mrt2/ui/src/App.tsx` | 24459 | `eaede75ac051e76b6142ddd11c7941dd5cf6592c` | 100644 |
| `examples/mrt2/ui/src/components/GlobalControls.module.css` | 479 | `8d66eac111933557e6d1db7648eae7ba7784ade0` | 100644 |
| `examples/mrt2/ui/src/components/GlobalControls.tsx` | 2413 | `c5a595d4a41c84edeb328fb94a65fbd91e3f49b4` | 100644 |
| `examples/mrt2/ui/src/components/MagentaSlider.css` | 814 | `f4ed3860adc6467d14d2cbfc61686d1f9ebcc993` | 100644 |
| `examples/mrt2/ui/src/components/MagentaSlider.tsx` | 2804 | `773cc7f80298dda68171cc90c73ed9a49c8ea129` | 100644 |
| `examples/mrt2/ui/src/components/MemoryBanks.module.css` | 2369 | `fa2ab65cf8f4a5e9c07807fa921f5a764890bc4e` | 100644 |
| `examples/mrt2/ui/src/components/MemoryBanks.tsx` | 7168 | `19b491976ddeaa61d67caaca225702e1baca27c2` | 100644 |
| `examples/mrt2/ui/src/components/NoteControls.module.css` | 807 | `12a690e07dd49e7d12a530d63f5b196c5f1efde4` | 100644 |
| `examples/mrt2/ui/src/components/NoteControls.tsx` | 2299 | `547bf704eac609b0c59654b5ec57ebe34677d880` | 100644 |
| `examples/mrt2/ui/src/components/PromptInput.module.css` | 1321 | `69cdfc76427af6ee34cf10997d939587841d0a5b` | 100644 |
| `examples/mrt2/ui/src/components/PromptInput.tsx` | 3157 | `4e6184c92763ac19fbeb0679d1c6a19736e385e5` | 100644 |
| `examples/mrt2/ui/src/components/PromptPanel.module.css` | 1442 | `f77dbb25a516ba1ec9278428cfa91eafc365e6db` | 100644 |
| `examples/mrt2/ui/src/components/PromptPanel.tsx` | 5227 | `4c66721fdeca10ef27b5f38b43463684824bf7c1` | 100644 |
| `examples/mrt2/ui/src/components/PromptRow.module.css` | 1876 | `f718edf5ffab229c8581a225cf35e993e6786d1b` | 100644 |
| `examples/mrt2/ui/src/components/PromptRow.tsx` | 4729 | `cd25bedfc9d3976a0282f754989c245a25bd7b14` | 100644 |
| `examples/mrt2/ui/src/components/PromptSurfaceView.tsx` | 6042 | `729317807ef4112c8c4f27020c587a39a8462b03` | 100644 |
| `examples/mrt2/ui/src/index.css` | 1460 | `6047d5a897440a07844740481d9adc56a3ced322` | 100644 |
| `examples/mrt2/ui/src/ipc.ts` | 1432 | `e47a570a4faa026e4132bfe6537407d1a0ccdf41` | 100644 |
| `examples/mrt2/ui/src/main.tsx` | 1831 | `9a5558d3d62fbcdeaa459bdefe0ea4fe7bafd9ec` | 100644 |
| `examples/mrt2/ui/src/vite-env.d.ts` | 38 | `11f02fe2a0061d6e6e1f271b21da95423b448b32` | 100644 |
| `examples/mrt2/ui/tsconfig.json` | 286 | `fc55fce6ebde8516711c0ee20412f6c6a0cf32a2` | 100644 |
| `examples/mrt2/ui/vite.config.ts` | 622 | `2016c289ad9b9bbcaeaeac8fb16faf2396a2e2dd` | 100644 |
| `examples/package-lock.json` | 193606 | `4dbe5de96881af027c87d64826782ffc7bbc976b` | 100644 |
| `examples/package.json` | 402 | `8a256cd642984e8b653089492cb292f9fb9418dd` | 100644 |
| `examples/pd/CMakeLists.txt` | 5872 | `8f911137baa9ea2ceb5a3de9165cb91d84613797` | 100644 |
| `examples/pd/mrt_tilde.mm` | 18231 | `7e5263b9904b5fbcb2f646933945f488ad0909eb` | 100644 |
| `examples/pd/mrt2~-help.pd` | 4547 | `0bcb8a8b8e42d41c635f6976f439401ea269ba8b` | 100644 |
| `examples/pd/README.md` | 4918 | `e9d59680c5d4342134641c5a3bf3cb2724387835` | 100644 |
| `examples/python/a2a_file_to_file.py` | 1528 | `975b04994db7a0b64b070d9df2c22016db066ac0` | 100644 |
| `examples/python/a2a_live.py` | 4753 | `e641936f87ee4229d1599615a8e47c3eeb3a6b41` | 100644 |
| `examples/README.md` | 970 | `5ac4871ea0cdaa034c01e8e1da9a2df3964fd250` | 100644 |
| `examples/releases.json` | 181 | `fa2bad8ea725e7075efd26bd8200a3acacf0140a` | 100644 |
| `examples/sc/CMakeLists.txt` | 6560 | `30aa8661bc3f1a621db710262090104fd3bfc4e1` | 100644 |
| `examples/sc/example.scd` | 3496 | `e4c881eec5f66a5d6a7bd86036711766bf7df0b1` | 100644 |
| `examples/sc/MRT2.mm` | 14722 | `8e4bf0563a46d05491e31da446ab5c2ccea8416f` | 100644 |
| `examples/sc/MRT2.sc` | 5158 | `2fddcb39aee83a97a555e7feec2b4289866bbde4` | 100644 |
| `examples/sc/README.md` | 5858 | `40d24a5cda3583b88c755af744b4bd785fe45e42` | 100644 |
| `examples/scripts/build-all.sh` | 2492 | `e4027cce6e28bc4130ad3ef7a51e397ec0cdba2b` | 100755 |
| `examples/scripts/build-release.sh` | 8864 | `d85cff386eed56fa898a02da2a8d5ba0b6a6f4fa` | 100644 |
| `examples/scripts/clear-defaults.sh` | 465 | `1001f66c5704904122df2cff38d65ef1e78db3e7` | 100755 |
| `examples/scripts/dev-all.sh` | 3715 | `a6e98b797fb392ece629d1ba5db6ea2661ef0ef3` | 100755 |
| `examples/scripts/fresh-run.sh` | 1243 | `b574186e85213ca9b87201988f1ccdf2ed544951` | 100755 |
| `examples/scripts/notarize-all.sh` | 4337 | `c993502a2b78e8ded0b321e975bfb12661484e61` | 100755 |
| `examples/scripts/README.md` | 2529 | `2c8fda311fc01d7c66dcae29f4df4ebb2890b4c0` | 100644 |
| `examples/scripts/stamp-version.sh` | 519 | `d792d69fade67aa2b0904baab792256f1769782a` | 100644 |
| `examples/scripts/test-update-check.sh` | 3828 | `299c352d2dc90eafe5ae7a9c5bd1b4a3d14407ac` | 100755 |
| `examples/scripts/zip-all.sh` | 1643 | `4d4089570254b25af7779600661b5640468fb742` | 100755 |
| `LICENSE` | 11358 | `d645695673349e3947e8e5ae42332d0ac3164cd7` | 100644 |
| `LICENSE_HEADER_SH.txt` | 26 | `d5e3041add2a8dff79dab1a923696c78bd1ef03a` | 100644 |
| `LICENSE_HEADER.txt` | 551 | `ef5fa7af01326b125c322934f158e96802d5c4fa` | 100644 |
| `magenta_rt/__init__.py` | 2106 | `5c3dd62b5af2ed4a671e82902fc666273597e3cd` | 100644 |
| `magenta_rt/audio.py` | 7384 | `150be7d3c7f585e228920988c92f5c6d5d45bb37` | 100644 |
| `magenta_rt/cli/__init__.py` | 879 | `0796c4dcd8b7e553d18070df45dcd45cb2b6e091` | 100644 |
| `magenta_rt/cli/jax_commands.py` | 2118 | `d0e17a83b688e4e2cb0a02463f0965662b9c9491` | 100644 |
| `magenta_rt/cli/mlx_commands.py` | 10723 | `9281c45320eadb533ea6bbf6e6e34fc7a3dcf818` | 100644 |
| `magenta_rt/cli/models_commands.py` | 20257 | `6630e7d78c6268ac2a7fefc2ddeb1972d1cc28ba` | 100644 |
| `magenta_rt/config.py` | 10420 | `e5b58cbe8e97fadabb5ee37a7ed3f0455a908b35` | 100644 |
| `magenta_rt/data/example_prompt_set.csv` | 1403 | `3efce59bc893e8affc00cbca75547b64c2b28936` | 100644 |
| `magenta_rt/jax/__init__.py` | 574 | `58d482ea3866250ed5f1eb02fdf1da14377214c6` | 100644 |
| `magenta_rt/jax/depthformer.py` | 37672 | `30fb5432a50ab924ef4a6d2ffca454f7ec1ce136` | 100644 |
| `magenta_rt/jax/generate.py` | 3765 | `aff06e94fa2243668dfe1b564de015540af7d52b` | 100644 |
| `magenta_rt/jax/model.py` | 34840 | `eaa967077a957113479c6e87d93ca6be4de48007` | 100644 |
| `magenta_rt/jax/spectrostream.py` | 48005 | `752f9ab837d2de12a2fa004b82d3a5f9c4bde080` | 100644 |
| `magenta_rt/jax/system.py` | 16675 | `2b773dae66c0ea922426aacfd706a2f0050b2248` | 100644 |
| `magenta_rt/jax/transformer.py` | 54272 | `7a025cc385db17d5def451cc98468b046d77e7ad` | 100644 |
| `magenta_rt/mlx/__init__.py` | 574 | `58d482ea3866250ed5f1eb02fdf1da14377214c6` | 100644 |
| `magenta_rt/mlx/depthformer.py` | 47854 | `90f561e5d3bce1ecf5f3a6fc2832db9e2c384e06` | 100644 |
| `magenta_rt/mlx/export_sinusoids.py` | 10060 | `05fcfbeb5a72243eb5724bb1fc7dd9525c921f6a` | 100644 |
| `magenta_rt/mlx/export.py` | 29924 | `6085d7f742b7595b5c1c4c82e683ddce1d34cccc` | 100644 |
| `magenta_rt/mlx/generate.py` | 6454 | `5ca23740f87b5db9459c414390fc3c63d57e850e` | 100644 |
| `magenta_rt/mlx/gptq.py` | 21129 | `b4f28aff25d67f39540a9d5c57e85ce110786a57` | 100644 |
| `magenta_rt/mlx/load_weights.py` | 21232 | `28e7ab506364263f03ebf49ac1c255870f6ffd3e` | 100644 |
| `magenta_rt/mlx/model.py` | 36113 | `4115b22db8da82d4d19462cb2fc8fbcccdea1597` | 100644 |
| `magenta_rt/mlx/quantize.py` | 12678 | `066426b349d5e6cb3f84fcfc7e62887b1578713c` | 100644 |
| `magenta_rt/mlx/spectrostream/__init__.py` | 702 | `18cf75383876e9076e6349ccded6bbb15456cacc` | 100644 |
| `magenta_rt/mlx/spectrostream/encode.py` | 6434 | `83ded1ae4eec0c1208666f46e4994723858f9680` | 100644 |
| `magenta_rt/mlx/spectrostream/load_weights.py` | 16541 | `39f309ee1fe36901cd7754a777b7fd1b11f10614` | 100644 |
| `magenta_rt/mlx/spectrostream/modeling.py` | 43255 | `9d1ee4c676e5cf808ca761a364c88e8df98e9e36` | 100644 |
| `magenta_rt/mlx/system.py` | 37324 | `71d49df38346e25783a60eba0c3fd25fdc31b45f` | 100644 |
| `magenta_rt/mlx/transformer.py` | 46636 | `101486727ee33c8767d08b5b355adcb8cf25039a` | 100644 |
| `magenta_rt/musiccoca.py` | 21738 | `13cb0cdbe11fa3abb914063b85201cc54e155a0c` | 100644 |
| `magenta_rt/paths.py` | 4234 | `df406199b9c62966e1deddc706f79b77e6bbd257` | 100644 |
| `MODEL-MRT2.md` | 9817 | `d8ab2d42b67beee061884eb97baa17eda4c09b34` | 100644 |
| `MODEL-MRT3.md` | 9892 | `d32e57501e7c363c80b131140dc5a66ae077d7ce` | 100644 |
| `MODEL.md` | 686 | `8c3d5b50342d5ac6844041e93e46a9b2fd28498a` | 100644 |
| `notebooks/mrt2_inference_demo.ipynb` | 3457 | `77a6e3345c122a4dffb7b5acb8c635132bb71f9e` | 100644 |
| `notebooks/mrt3_inference_demo.ipynb` | 4821 | `f5a991e5d8094071d43daa8e3254e2ece4feb979` | 100644 |
| `pyproject.toml` | 2143 | `6ea5d5a40d2edeb0a69be37a1c9c6137f9aca2f7` | 100644 |
| `README.md` | 7012 | `f8710e0194dc429c1ba264ebce2e192fede8cd9d` | 100644 |
| `scripts/bench_show.py` | 4560 | `859df7997db62081dddbfa0d1dc45269507355bf` | 100755 |
| `scripts/bench_track_a2a.py` | 9609 | `cccaaf820b9a9984eaf6d4e42fc437cc8b9519be` | 100644 |
| `scripts/bench_track.py` | 9799 | `25c919b4d46dca3f393f8bce10581f73aa6af36e` | 100755 |
| `scripts/bulk_generate.py` | 5442 | `4c7ea460171918524635c8471c08d75c323b09a4` | 100644 |
| `scripts/bulk_generate.sh` | 501 | `b5dcf2db810259d18bb897795f6f128ca3699f98` | 100644 |
| `scripts/encode_input_audio.py` | 3174 | `ef44c1c34a1382359cb3f96f597d8ef270cfd28d` | 100644 |
| `scripts/encode_musiccoca_audio.py` | 3270 | `d10c802b514faeb349a6aad66113f4afb11725d2` | 100644 |
| `scripts/generate_test_reference_a2a.py` | 9644 | `b8d3b01f915f1cb165feb8cff06dd3f5883db34a` | 100644 |
| `scripts/generate_test_reference.py` | 7452 | `c9ef44f62899bd4a8247a16a9ed93621b54e3fbf` | 100644 |
| `scripts/get_musiccoca_tokens.py` | 3685 | `843e30f5bc4f22783a2e148f9387dab0bdfda4a3` | 100644 |
| `scripts/inject_model_metadata.py` | 5241 | `195d32cc573308055774b56cb5131d3c56f31806` | 100644 |
| `scripts/measure_alignment.py` | 4037 | `d3044b75c9bcc9eb698c53b30cd8721a1caec734` | 100644 |
| `tests/test_bitlevel_parity_a2a.py` | 25906 | `c7c850db6e58b6c2cffb53b818e9394660500c57` | 100644 |
| `tests/test_bitlevel_parity.py` | 17664 | `9cb0ee428a676653b161e7ed76312f15ca8b4a90` | 100644 |
| `tests/test_export_roundtrip.py` | 4048 | `9bb7ed78dcfdb7adf2fb7b07dd40324b32ac54b9` | 100644 |
| `tests/test_fp32_layer_norm.py` | 4124 | `f4b09b34ae4826427dc1bc0306187e301e2bbbab` | 100644 |
| `tests/test_gptq.py` | 14396 | `dd22fac885ffdf21d6db39985411a8f27e397596` | 100644 |
| `tests/test_logit_guidance.py` | 22120 | `06694c30b1eb6bb9d5eb35ef5930f8dc138b8633` | 100644 |
| `tests/test_musiccoca.py` | 15051 | `058f843058b5526cdcf7639bd2240df2d6777727` | 100644 |
| `tests/test_prefill_correctness.py` | 6459 | `b2564c60bf55958c284b3c14eb5ea37e2393f37e` | 100644 |
| `tests/test_spectrostream_truncation.py` | 5771 | `886743f2352f38a4abeb12a18506529f3bd81464` | 100644 |

## Baseline integrity requirements

A complete local baseline still requires:
1. A successful clean clone/fetch of the pinned commit.
2. Verification that `HEAD` equals the pinned commit and `git status --porcelain` is empty.
3. `git submodule status --recursive` and LFS pointer/object checks, if applicable.
4. SHA-256 hashes of all checked-out files and any external test fixtures/model assets.
5. A dependency and entry-point inventory generated from the checkout, not inferred solely from filenames.
6. The upstream-supported macOS/Apple Silicon environment for model parity, exported-runtime, C++ and audio benchmarks.

## Current execution record

- Recursive Git tree enumeration: **PASS** (478 file blobs; untruncated).
- Local clone: **NOT RUN TO COMPLETION** (network DNS failure resolving github.com).
- Working-tree cleanliness: **NOT VERIFIED**.
- Submodule/LFS state: **NOT VERIFIED**.
- SHA-256 source manifest: **NOT GENERATED**.
- Python, MRT2, MRT3, export, C++ and audio tests: **NOT RUN**.
- Nanolize: **NOT RUN**.

No upstream source code, weights, checkpoints, audio assets, or binaries were copied into this repository by this inventory operation.
