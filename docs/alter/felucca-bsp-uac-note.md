# Draft issue for hugelton/felucca-bsp (not sent yet)

**Title:** usb.c: FELUCCA_UAC_CH 4..10 without FELUCCA_UAC_CAPTURE — wChannelConfig says L R, and no room for bit stuffing

Hi, ALTER (an FM-1 firmware built on Felucca) uses `FELUCCA_UAC_CH` > 2 without `FELUCCA_UAC_CAPTURE` (the `UA_MC` path)
to send stems. Two things we found in `chip/usb.c` (2bd9dbe):

1. `UA_CHCFG` is `FELUCCA_UAC_CAPTURE && FELUCCA_UAC_CH != 2 ? 0 : 0x0003`, so with `UA_MC` the input terminal announces
   N channels with wChannelConfig L R (0x0003). On Windows 11 the device then shows "2 channels" in Sound settings and a
   DAW sees one stereo input. The comment above it says any count but 2 should be non-spatial: `FELUCCA_UAC_CH != 2 ? 0 : 0x0003`.
2. The input endpoint's wMaxPacketSize is exactly the largest packet (`UA_MAXF * UA_CH * 2`: 920 bytes at 10 channels).
   USB bit stuffing can make a packet up to 7/6 longer on the wire; ChoralRoot FM-1 found that an exact reservation
   overran its slot (docs/USB-AUDIO.md, "What went wrong and why"). Reserving `UAC_MAXP16 * 7 / 6` (rounded up) fixes it,
   which caps 16-bit at 8 channels (736 → 859 bytes); 10 channels (1073) no longer fit full speed.

ALTER carries a copy of usb.c with both changes (`firmware/alter_bsp/usb.c`, marked "ALTER", bcdDevice +20.00 with
`UA_MC` so hosts learn the new descriptors). Not yet confirmed on hardware.
