# Spec map: subject → source

All specs come from the local library `~/CloudStation/Document/` only; never search or fetch specs online. If a spec is missing (`UPDATE-SPEC:` from `spec_lookup.sh`, or **not in library** below) or may be outdated (the diff cites a newer revision than the newest local copy), mark the claim **unverified** and ask the user to add/update the document there, then rerun the lookup.

ACPI: the newest `ACPI_Spec_*` PDF in `Document/ACPI/` (currently 6.6; check with `list ACPI`).
Always cross-check table layouts with `spec_lookup.sh actbl <SIG>` (ACPICA `actbl*.h`).

| Subject (how to spot it in the diff) | Source | Lookup |
|---|---|---|
| ACPI tables defined in the ACPI spec: FADT, MADT, DSDT/SSDT, FACS, RSDP/XSDT, BERT, BGRT, CPEP, ECDT, EINJ, ERST, FPDT, GTDT, HEST, MSCT, MPST, NFIT, PCCT, PDTT, PHAT, PMTT, PPTT, RASF, RAS2, RHCT, SBST, SDEV, SLIT, SRAT, SVKL, MISC, CCEL (`src/acpi/<sig>/`, `fwts_acpi_table_<sig>`) | `Document/ACPI/ACPI_Spec_6.6.pdf` | `pdf ACPI '<sig>' '*ACPI_Spec_6.6*'`, then read the page with `pdftotext -layout -f N -l N` |
| ACPI objects and methods: `_BST`, `_PSS`, `_CST`, `_OSC`, `_DSM` … (`src/acpi/method/`) | `Document/ACPI/ACPI_Spec_6.6.pdf` | `pdf ACPI '_bst' '*ACPI_Spec_6.6*'` |
| ACPI opcodes, operation regions, PCC/FFH/GPIO/SMBus address spaces (`src/libfwtsacpica/`) | `Document/ACPI/ACPI_Spec_6.6.pdf` (chapters 5, 14 (PCC), 19 (ASL), 20 (AML encoding)) | `pdf ACPI 'pcc.*operation region' '*ACPI_Spec_6.6*'` |
| ASPT (AMD) | `Document/ACPI/AMD/`, `Document/ACPI/` (ASPT2) | `pdf ACPI/AMD '<term>' '*ASPT*'`; `pdf ACPI '<term>' '*ASPT2*'` |
| CEDT (CXL) | `Document/ACPI/` CXL spec | `pdf ACPI '<term>' '*CEDT*'` |
| CDAT | `Document/ACPI/` (newest 1.04) | `pdf ACPI '<term>' '*Coherent*Device*1.04*'` |
| IORT (Arm) | `Document/ACPI/IORT/` (DEN0049, newest rev E.f) | `pdf ACPI/IORT '<term>' '*E.f*'` |
| MPAM (Arm) | `Document/ACPI/` DEN0065 | `pdf ACPI '<term>' '*MPAM*2.0*'` |
| AEST (Arm RAS) | `Document/ACPI/` DEN0085 1.1; `Document/ARM/` DEN0085 2.0 beta | `pdf ACPI '<term>' '*AEST*'`; `pdf ARM '<term>' '*AEST*'` (v2) |
| APMT, PSCI, SBBR/BBR, SMCCC (Arm) | `Document/ARM/` | APMT `pdf ARM '<term>' '*APMT*'`; PSCI `'*DEN0022*'`; BBR `'*DEN0044I*'` (2.2, includes SBBR); SMCCC `'*DEN0028*'` |
| SDEI, BSA (Arm) | **not in library** | ask the user to add DEN0054 / DEN0094 to `Document/ARM/` |
| SPCR, DBG2, DBGP, WSMT, SLIC, WDAT (Microsoft) | `Document/Microsoft/` (SPCR rev 4) and `Document/ACPI/` (`.docx`/`.odt`) | SPCR `pdf Microsoft '<term>' '*SPCR*'` (the ACPI/ copies are old v1.00/v1.02); others `pdf ACPI '<term>' '*<SIG>*'` |
| TPM2, TCPA (TCG ACPI) | `Document/TPM/` (newest v1.50; ACPI/ copy is obsolete 1.10) | `pdf TPM '<term>' '*ACPI-General*v1.50*'` |
| TPM event log, PCRs, `tpmevlog` | `Document/TPM/` (TCG PC Client Platform Firmware Profile) | `pdf TPM '<term>' '*Firmware*Profile*'` |
| DMAR (Intel VT-d) | `Document/ACPI/vt-directed-io-spec(DMAR).pdf` | `pdf ACPI '<term>' '*DMAR*'` |
| IVRS (AMD IOMMU) | `Document/ACPI/IVRS.pdf.pdf` | `pdf ACPI '<term>' '*IVRS*'` |
| HPET | `Document/ACPI/software-developers-hpet-spec-1-0a.pdf` | `pdf ACPI '<term>' '*hpet*'` |
| MCFG (PCI firmware) | PCI Firmware Spec **not in library**; only an ECN in `Document/ACPI/MCFG/` | `pdf ACPI/MCFG '<term>'`, then `actbl MCFG`; ask the user to add the PCI Firmware Spec to `Document/PCIE/` |
| iBFT, BDAT, BOOT | `Document/ACPI/` | iBFT `'*iBFT*'`; BDAT `'*BDAT*'`; BOOT `SBF21(Boot Table).doc` is `.doc` (unsupported: `libreoffice --headless --convert-to docx`) |
| SMBIOS types, `dmicheck`, `src/dmi/` | `Document/SMBIOS/` (newest DSP0134) | `pdf SMBIOS '<term>' '*DSP0134_3.9*'` (newest; `list SMBIOS` for older) |
| UEFI variables, runtime services, `src/uefi/`, `uefirt*`, `esrt`, `securebootcert` | `Document/UEFI/` | `pdf UEFI '<term>' '*Final_2.11*'` (newest; `list UEFI` for older) |
| RISC-V boot (BRS) | `Document/RISC-V/` (RHCT is in the ACPI spec PDF) | `pdf RISC-V '<term>' '*brs*'` |
| PCIe (AER, ASPM, `src/pci/`) | `Document/PCIE/`, `Document/PCIE3.0.pdf` | `list PCIE`, then `pdf PCIE '<term>' '<newest glob>'` (always pass a glob: no glob converts every file) |
| Intel-specific (`msr`, `mtrr`, `microcode`) | `Document/Intel/` | `list Intel`, then `pdf Intel '<term>' '<glob>'` |
| AMD-specific | `Document/AMD/` | `list AMD`, then `pdf AMD '<term>' '<glob>'` |

URLs cited in fwts source or the commit (`git -C ~/work/fwts grep -nE 'https?://' -- src/<area>`) only identify which document and revision is meant. Don't fetch them; if that document/revision isn't in the library, ask the user to add it.

## Linux cross-reference

Use the Linux tree `${LINUX_REPO:-~/work/linux}` (read-only; `~/work/linux-next` for newer code) as secondary evidence: how the OS parses and uses the same table, field, method or interface. The spec stays authoritative; when Linux and the spec disagree, say so and cite both. Record the tree version (`git -C "$L" log -1 --format=%h`) and cite `linux:<path>:<line>`.

| Subject | Where to look (`git -C "$L" grep -n '<term>' -- <paths>`) |
|---|---|
| ACPI table layouts, ACPICA structs | `include/acpi/actbl*.h`, `drivers/acpi/tables.c` |
| Arm tables (IORT, GTDT, APMT, AGDI, MPAM, AEST) | `drivers/acpi/arm64/`, `drivers/clocksource/arm_arch_timer.c` |
| PPTT, SRAT/SLIT/HMAT, NFIT | `drivers/acpi/pptt.c`, `drivers/acpi/numa/`, `drivers/acpi/nfit/` |
| APEI: HEST, BERT, ERST, EINJ, GHES | `drivers/acpi/apei/` |
| PCCT, CPPC (`_CPC`), `_PSS`/`_PCT`/`_PSD`, `_CST`/`_LPI` | `drivers/acpi/acpi_pcc.c`, `drivers/mailbox/pcc.c`, `drivers/acpi/cppc_acpi.c`, `drivers/acpi/processor_perflib.c`, `drivers/acpi/processor_idle.c` |
| Device methods: `_BIF`/`_BIX`/`_BST`, `_PSR`, thermal `_TMP`/`_CRT`, `_LID`, `_OSI`/`_OSC` | `drivers/acpi/battery.c`, `ac.c`, `thermal.c`, `button.c`, `osi.c`, `bus.c` |
| SPCR, FPDT, BGRT, LPIT, PRMT, VIOT, WDAT | `drivers/acpi/spcr.c`, `acpi_fpdt.c`, `bgrt.c`, `acpi_lpit.c`, `prmt.c`, `viot.c`, `acpi_watchdog.c`, `drivers/watchdog/wdat_wdt.c` |
| DMAR, IVRS | `drivers/iommu/intel/dmar.c`, `drivers/iommu/amd/init.c` |
| MCFG, PCIe AER/ASPM, `_OSC` for PCI | `arch/x86/pci/mmconfig-shared.c`, `drivers/pci/pci-acpi.c`, `drivers/pci/pcie/` |
| CEDT (CXL) | `drivers/cxl/acpi.c` |
| RHCT and RISC-V ACPI | `drivers/acpi/riscv/` |
| UEFI runtime services, variables, ESRT | `drivers/firmware/efi/`, `fs/efivarfs/` |
| SMBIOS / DMI | `drivers/firmware/dmi_scan.c`, `drivers/firmware/dmi-sysfs.c` |
| TPM2/TCPA tables, event log | `drivers/char/tpm/` (`eventlog/`, `tpm_crb.c`, `tpm_tis.c`) |
| PSCI, SDEI | `drivers/firmware/psci/`, `drivers/firmware/arm_sdei.c` |
| sysfs/procfs/debugfs/ioctl interfaces fwts reads | `Documentation/ABI/`, then the driver that creates the file |
