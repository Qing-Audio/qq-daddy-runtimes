# qq-daddy-runtimes

Persistent asset repository skeleton for **optional GPU runtime packs, CI Python base tarballs, and native SDK references** split out of `Qing-Audio/QQ-Daddy`.

- **Cadence:** Persistent (updated only on CUDA/cuDNN, Python base, or SDK bumps).
- **Consumer:** [`qq-daddy-slim`](../qq-daddy-slim) pins optional GPU packs in `manifest/components.json`; CI workflows cache SDKs/Python tarballs here instead of re-attaching them to every draft app release.
- **Policy:** Never commit binary archives, DLLs, SDK zips, or wheels to git.

## Contents (Planned Release Assets & CI Refs)

| Component ID | Category | Archive / Name | Size | SHA-256 Known |
| --- | --- | --- | ---: | --- |
| `cuda-win-x64` | Optional GPU (Win) | `qqd-cuda-a4cb2b642ca8323dbd53.zip` | 1,106.34 MiB | Yes |
| `cuda-dnn-win-x64` | Optional GPU (Win) | `qqd-cuda-dnn-f7c50aae2293e79623cd.zip` | 1,092.62 MiB | Yes |
| `python-runtime-arm64` | CI Python base | `python-runtime-arm64-f8df308b918750a4.tgz` | 17.18 MiB | Pending |
| `python-runtime-x86_64` | CI Python base | `python-runtime-x86_64-7b7b393c53c83715.tgz` | 17.49 MiB | Pending |
| `steinberg-vst3sdk` | CI SDK input | `Steinberg-vst3sdk-3cdf9ca5d1f5b1b21e0a86832aa4abe55607bd96.zip` | 13.55 MiB | Pending |
| `juce` | CI SDK input | `JUCE-91ad83ae34a81e0833b1a2b0866f54846370ae53.zip` | 25.83 MiB | Yes |
| `ara-library` | CI SDK input | `ARA_Library-d18a6a5e489816316be84a9de0eaf7307bc1abe4.zip` | 2.29 MiB | Yes |
| `ara-api` | CI SDK input | `ARA_API-65ec5c43b943a48cb5446f448a0492db6af8534b.zip` | 1.82 MiB | Yes |
| `ara-sdk` | CI SDK input | `ARA_SDK-0005c532bb03eb210e7bb490329fc6d7ba1792c7.zip` | 0.01 MiB | Yes |

### Optional Prebuilt Wheel Note

`diffq==0.2.4` requires `--no-build-isolation` (`setuptools<81`, `wheel`, `Cython<4`, and a C compiler) when installed from source. Prebuilt `cp311` wheels for `arm64`/`x86_64` can optionally be hosted as release assets in this repo to avoid requiring Xcode CLT on end-user machines.

## Verify Local Assets

```bash
python3 scripts/verify_manifest.py --dir /path/to/downloaded/runtimes
```
