# Prebuilt Mbed TLS vcpkg artifacts

Build x64 static Mbed TLS libraries with vcpkg and download the resulting installation from GitHub Actions.

| Workflow | vcpkg triplet | Artifact |
| --- | --- | --- |
| Build Mbed TLS (Windows static) | `x64-windows-static` | `mbedtls-x64-windows-static` |
| Build Mbed TLS (Linux static) | `x64-linux` | `mbedtls-x64-linux` |

## Package contents

- `include/` contains the public headers.
- `lib/` and `debug/lib/` contain the Release and Debug libraries, respectively. Windows uses `.lib` and Linux uses `.a`.
- `share/mbedtls/` contains the vcpkg package metadata and license.
- `vcpkg-versions.txt` records the vcpkg commit and installed package versions.

## Build and download

1. Put this README and the `.github/` directory at the root of the GitHub repository.
2. Open **Actions**, select a workflow, then select **Run workflow**.
3. Leave `vcpkg_ref` at `master` to use the current vcpkg port, or supply a tag or commit to select a specific vcpkg revision.
4. Open the completed run and download the ZIP under **Artifacts**.

The workflows bootstrap vcpkg, install `mbedtls:x64-windows-static` or `mbedtls:x64-linux`, and upload the corresponding installed triplet directory.

## Using the Windows package with `mcp_opcua`

The existing OPC UA builds use Mbed TLS `3.6.5` and link `mbedtls.lib`, `mbedx509.lib`, `mbedcrypto.lib`, `everest.lib`, and `p256m.lib`. Before replacing those libraries, check that the artifact contains all five for the corresponding configuration and that its headers, port version, and build settings match the ones used by your open62541 build. When changing Mbed TLS versions, rebuild open62541 with `libs/opcua/build_opcua_libs.ps1` so the headers and libraries come from the same vcpkg build.

## License

See `share/mbedtls/copyright` in the artifact for the packaged license. [Mbed TLS upstream](https://github.com/Mbed-TLS/mbedtls) · [vcpkg port](https://github.com/microsoft/vcpkg/tree/master/ports/mbedtls)
