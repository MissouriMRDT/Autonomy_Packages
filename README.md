# Autonomy Packages

`Autonomy_Packages` stores prebuilt `.deb` archives for third-party C and C++ dependencies used by [MissouriMRDT/Autonomy_Software](https://github.com/MissouriMRDT/Autonomy_Software). Compiling libraries like OpenCV, PyTorch, and PCL from source on every container build takes hours. Storing the compiled `.deb` files here lets Docker builds download and install them with `wget` and `dpkg -i` in a few minutes.

All `.deb` files in this repository are tracked with Git LFS (`*.deb` in `.gitattributes`).

## How it relates to `tools/package-builders`

This repository holds the compiled binary packages, while the source build scripts live in `tools/package-builders/` inside `Autonomy_Software`. The two repositories connect through GitHub Actions in `Autonomy_Software`:

1. A contributor edits a `*-pkg.sh` script in `Autonomy_Software/tools/package-builders/` and opens a pull request targeting `development`.
2. `.github/workflows/deploy_docker.yml` detects which package script changed and runs it on a self-hosted `amd64` or `arm64` runner.
3. The script checks whether the target `.deb` URL already exists in `Autonomy_Packages`. If it does not (or if `--force` is passed), the script clones the upstream source, builds it, and writes a `.deb` into `/tmp/pkg/deb/`.
4. The workflow clones this repository over SSH, copies the `.deb` into `<package>/<arch>/`, and pushes to `main` via Git LFS.
5. `.devcontainer/Jammy/Jammy.dockerfile` (`amd64`) and `.devcontainer/JetPack/JetPack.dockerfile` (`arm64`) in `Autonomy_Software` download the pinned `.deb` versions from `https://github.com/MissouriMRDT/Autonomy_Packages/raw/main/<package>/<arch>/<package>_<version>_<arch>.deb` and install them.

## Repository layout

Packages are grouped by library name, then by CPU architecture (`amd64` for x86_64 desktops/servers, `arm64` for NVIDIA Jetson):

```text
<package>/
├── amd64/
│   └── <package>_<version>_amd64.deb
└── arm64/
    └── <package>_<version>_arm64.deb
```

### Included packages

| Directory | Library | Architectures | Built by `deploy_docker.yml` |
| :--- | :--- | :--- | :--- |
| `abseil/` | Abseil C++ | `amd64`, `arm64` | No (manual) |
| `ffmpeg/` | FFmpeg | `amd64`, `arm64` | Yes |
| `geolib/` | GeographicLib | `amd64`, `arm64` | Yes |
| `gtest/` | GoogleTest | `amd64`, `arm64` | Yes |
| `libdatachannel/` | libdatachannel | `amd64`, `arm64` | Yes |
| `matplotplusplus/` | Matplot++ | `amd64`, `arm64` | No (manual) |
| `opencv/` | OpenCV | `amd64`, `arm64` | Yes |
| `openms/` | OpenMS | `amd64`, `arm64` | No (manual) |
| `pcl/` | Point Cloud Library | `amd64`, `arm64` | Yes |
| `pytorch/` | LibTorch (PyTorch C++) | `amd64`, `arm64` | Yes |
| `qt6/` | Qt 6 | `amd64`, `arm64` | No (manual) |
| `quill/` | Quill | `amd64`, `arm64` | Yes |
| `tensorflow/` | TensorFlow C++ | `amd64`, `arm64` | No (manual) |
| `vtk/` | VTK | `amd64`, `arm64` | No (manual) |

## Using packages from this repository

### Cloning locally

Install Git LFS before cloning so you get the actual `.deb` archives instead of text pointer files:

```bash
git lfs install
git clone https://github.com/MissouriMRDT/Autonomy_Packages.git
```

If you already cloned without Git LFS, pull the binaries inside the repo:

```bash
git lfs pull
```

### Installing a package

Download the `.deb` for your architecture and install it with `dpkg`:

```bash
wget https://github.com/MissouriMRDT/Autonomy_Packages/raw/main/quill/amd64/quill_12.2.2_amd64.deb
sudo dpkg -i quill_12.2.2_amd64.deb
```

In `Autonomy_Software`, the Dockerfiles pin versions via `ARG` variables (for example `ARG OPENCV_VERSION="4.12.0"`) and install them during the image build.

## Adding or updating a package

### Packages wired into CI

For `ffmpeg`, `geolib`, `gtest`, `libdatachannel`, `opencv`, `pcl`, `pytorch`, and `quill`:

1. Update the version or build flags in `tools/package-builders/<pkg>/<pkg>-amd64-pkg.sh` and `<pkg>-arm64-pkg.sh` inside `Autonomy_Software`.
2. Update the matching `ARG <PKG>_VERSION` in `.devcontainer/Jammy/Jammy.dockerfile` and `.devcontainer/JetPack/JetPack.dockerfile`.
3. Open a pull request against `development`. `deploy_docker.yml` will build the new `.deb` files and push them here.

### Manual packages

For `abseil`, `matplotplusplus`, `openms`, `qt6`, `tensorflow`, and `vtk` (which are not in `deploy_docker.yml`):

1. Run the matching script in `Autonomy_Software/tools/package-builders/<pkg>/` inside the target `amd64` or `arm64` container.
2. Copy the output `.deb` from `/tmp/pkg/deb/` into `<pkg>/<arch>/` in a local clone of `Autonomy_Packages`.
3. Commit and push to `main` (Git LFS handles the `.deb` upload).
4. Update the version `ARG` in the `Autonomy_Software` Dockerfiles to match the new filename.

## Things to keep in mind

Keep older `.deb` files in `<pkg>/<arch>/` when adding a new version if older branches or Dockerfiles still pin them.

Do not force-push or rewrite Git LFS history unless the team agrees to re-clone, since LFS objects are shared across developer machines and CI runners.
