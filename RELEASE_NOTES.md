# Tang FPGA Studio Installer v3.6.1

This one-file Windows installer was generated automatically from the verified
[v3.6.1 Studio release](https://github.com/atmarachchige0081/Tang-FPGA-Studio/releases/tag/v3.6.1). It includes the IDE, learning projects,
the welcome workflow, netlist viewer, and the dependency setup workflow.

Download `TangPrimerFPGAStudio-Setup-3.6.1.exe` and verify the adjacent
SHA-256 file or GitHub build-provenance attestation before installation.

## Studio release notes

# Tang FPGA Studio 3.6.1 — Windows first-run hotfix

The native Windows app-only installer in 3.6.0 could open to a workspace error
on a computer without the source repository. It now includes the starter
workspace and copies missing files into the user's local application data on
first launch. Existing files are not overwritten. The package test installs,
runs and uninstalls the application using an isolated profile, with no source
checkout or `FPGA_STUDIO_WORKSPACE` override.

The separate guided one-file installer again presents the OSS CAD Suite and
Zadig download task as selected by default, including on repeat installs. The
downloads are verified before use. JTAG driver replacement remains a manual,
guided action.

For a first Windows installation, choose the matching
[guided installer](https://github.com/atmarachchige0081/Tang-FPGA-Studio-Installer/releases/latest)
(`TangPrimerFPGAStudio-Setup-3.6.1.exe`). The Windows package in the
[Studio release](https://github.com/atmarachchige0081/Tang-FPGA-Studio/releases/tag/v3.6.1)
is app-only; it does not download FPGA tools. Existing projects and toolchain
installations remain in place when upgrading.

The installed-package and toolchain checks cover Windows clean-profile startup
and installer behavior. Board-specific drivers and hardware programming still
depend on the customer's board, USB interface and Windows driver state.
