In no particular order, based on my notes trying to solve the sleep issue. When appropriate, headings correspond to the OC config.plist.

BIOS
- CSM should be enabled
- CFG-Lock and XHCI should be modified using modgrubShell

ACPI/SSDT-PTS.aml
- this is based on a note by (the very knowledgable) [deeveedee](https://www.insanelymac.com/forum/topic/352500-solved-debugging-intermittent-sleep-problems-when-using-weg-boot-arg-igfxfw2-with-hp-elitedesk-800-g4g5-mini/#comment-2788145)
- it is paired with an ACPI patch ("change _PTS to XPTS") 

ACPI/SSDT-GPRW.aml
- explained in Dortania's [GPRW/UPRW/LANC Instant Wake Patch](https://dortania.github.io/OpenCore-Post-Install/usb/misc/instant-wake.html)
- this, too, is paired with an ACPI patch ("change Method(GPRW,2,N) to XPRW, pair with SSDT-GPRW.aml")
