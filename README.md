# GoDash Build Toolchain (GABE-Compatible)

This repository hosts the precompiled, standalone native compilation toolchain utilized by **GoDash** to compile Play Store-ready `.aab` (Android App Bundles) and `.apk` binaries entirely on-device.

By hosting these compilation dependencies inside this repository, we guarantee uptime and prevent application crash states caused by external upstream repository modifications (link rot).

## Toolchain Assets

The toolchain consists of two primary assets:

1. **`proot-arm64` (v5.3.0):** Statically linked ARM64 Android translation binary. It allows executing an Alpine Linux root filesystem within the GoDash application sandbox without requiring system root access.
2. **`rootfs-arm64.tar.xz` (v0.1.0):** Headless Alpine Linux virtual environment containing:
   * **Java OpenJDK 17** (required for Gradle builds).
   * **Android SDK Platform-Tools & Build-Tools (API Level 35)**.
   * Minimal developer tool utilities.

---

## Direct Download URLs for GoDash

GoDash downloads these assets programmatically during its native on-device compilation cycle. If you fork or host this repository, replace the domain paths in GoDash's `ExportManager.java` with your updated release asset endpoints:

* **PRoot Engine Binary:**  
  `https://github.com/YOUR_GITHUB_USERNAME/godash-build-toolchain/releases/download/v1.0.0/proot-arm64`
* **Alpine SDK RootFS Container:**  
  `https://github.com/YOUR_GITHUB_USERNAME/godash-build-toolchain/releases/download/v1.0.0/rootfs-arm64.tar.xz`

*(Note: Replace `YOUR_GITHUB_USERNAME` with your actual GitHub account handle).*

---

## Technical Maintenance & Assembly

If you need to update the toolchain packages manually in the future, follow these specifications:

### Compiling or Retrieving PRoot
PRoot is sourced from the official GPL-licensed `proot-me` project.
* The static binary is compiled statically against `libtalloc` to prevent runtime dynamic-link errors inside Android's sandboxed filesystem.

### Modifying the RootFS
The RootFS is constructed from an Alpine ARM64 Docker container containing the Android SDK. To add packages:
1. Extract the `rootfs-arm64.tar.xz` container on a Linux machine.
2. `chroot` or `proot` into the directory.
3. Use Alpine's package manager (`apk add <package_name>`) to modify tools.
4. Re-compress the folder using:
   ```bash
   tar -cJf rootfs-arm64.tar.xz -C /path/to/extracted_rootfs .
