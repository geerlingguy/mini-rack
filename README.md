[![GitHub Issues or Pull Requests](https://img.shields.io/github/issues/geerlingguy/mini-rack?link=https%3A%2F%2Fgithub.com%2Fgeerlingguy%2Fmini-rack%2Fissues)](https://github.com/geerlingguy/mini-rack/issues)
 [![GitHub Repo stars](https://img.shields.io/github/stars/geerlingguy/mini-rack?link=https%3A%2F%2Fgithub.com%2Fgeerlingguy%2Fmini-rack%2Fstargazers)](https://github.com/geerlingguy/mini-rack/stargazers)

<p align="center"><img alt="Jeff Geerling's first MINI RACK" src="/assets/images/jeff-geerling-mini-racks-001-002-1200.jpg" height="auto" width="600"></p>

**Project MINI RACK** is a guide for miniature rack builds, for compact Homelabs, RF battlestations, and portable network racks. Watch the video announcing this project by clicking the image below:

<p align="center"><a href="https://www.youtube.com/watch?v=y1GCIwLm3is"><img src="/assets/images/jeff-mini-rack-play.jpeg" width="600" height="auto" alt="Jeff Geerling - Project Mini Rack - click to play"></a></p>

This site is maintained by [Jeff Geerling](https://www.jeffgeerling.com), who lives in the US. Sadly, mini rack gear is often only available in specific regions. For example, [many vendors sell only in the UK or parts of Europe](https://www.reddit.com/r/minilab/comments/1g1nto6/offtheshelf_10_gear_guide/). So this site is mainly focused on gear _I'm_ able to acquire, living in the US. That doesn't mean its scope can't broaden over time, though.

> Some links on this site are affiliate links—I earn for qualifying purchases. These links help fund the ongoing maintenance of this project :)

## Table of Contents

  - [Community](#community)
  - [The 10" Mini Rack Standard](#standard)
  - [Hardware](#hardware)
    - [10" Mini Racks](#racks)
    - [PDUs](#pdus)
    - [UPSes](#upses)
    - [Patch Panels](#patch-panels)
    - [Network Gear](#network-gear)
    - [Other Gear](#other-gear)
    - [3D Printable mini rack systems](#3d-printable-systems)
    - [Mini PC/Server Shelves](#mini-pc-server-shelves)
    - [SBC Shelves](#sbc-shelves)
    - [Disk Shelves](#disk-shelves)
    - [Shelves and Blanking Panels](#shelves-and-blanking-panels)
  - [Cable Management](#cable-management)
  - [Build Showcase](#build-showcase)
  - [Software](#software)
  - [License](#license)

## <a name="standard"></a>The 10" Mini Rack Standard

There is no worldwide 'standard' published for what constitutes a "mini rack". However, most of the industry has settled on the same '1U' height standard as typical 19" racks (44.45mm, or 1.75"), but with the width being 236.525mm (9.312") between screw holes. This equates to an _absolute maximum_ of around 220mm (8.75") of horizontal clearance.

<p align="center"><a href="https://commons.wikimedia.org/wiki/File:19_inch_vs_10_inch_correct_rack_dimensions.svg"><img alt="Mini Rack size standard" src="/assets/images/mini-rack-size-wikipedia.png" height="auto" width="600"></a><br>
Image source: <a href="https://commons.wikimedia.org/wiki/File:19_inch_vs_10_inch_correct_rack_dimensions.svg">Wikipedia</a>.</p>

Allowing for extra tolerance, mini rack gear should fit within around 210mm (8.45") of horizontal space, and mounting holes should be able to accomodate a few mm of width to either side.

For screws, some manufacturers forego threads and use square holes for cage nuts, while others use standard 10/32 or 12/24 screws. Screw or square holes must follow the same vertical spacing as the 19" rack specification.

[See issue #29](https://github.com/geerlingguy/mini-rack/issues/29) for more discussion around mini rack dimensions.

## <a name="community"></a>Community

Visit [Project MINI RACK Issues](https://github.com/geerlingguy/mini-rack/issues) to discuss your own mini rack builds, ask for help finding a particular piece of equipment, or to share your experience.

Issues are categorized:

  - [help me find](https://github.com/geerlingguy/mini-rack/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+me+find%22): for help finding a particular piece of equipment
  - [build showcase](https://github.com/geerlingguy/mini-rack/issues?q=is%3Aopen+is%3Aissue+label%3A%22build+showcase%22): for complete or nearly-complete builds, to show off your stuff to the world!
  - [website issues](https://github.com/geerlingguy/mini-rack/issues?q=is%3Aopen+is%3Aissue+label%3A%22website+issues%22): for problems with this website

Besides this site, check out [Reddit's r/minilab](https://www.reddit.com/r/minilab) for discussion about about mini racks and the broader topic of mini _homelabs_ (which may or may not incorporate a rack).

## <a name="hardware"></a>Hardware

<p align="center"><img alt="Jeff Geerling's MINI RACK 003" src="/assets/images/jeff-geerling-8u-003-1200.jpg" height="auto" width="600"></p>

### <a name="racks"></a>10" Mini Racks

At the center of every mini rack is a 10" or 'half-width' rack. A typical rack is 19" wide, but half-racks fit in more places. There are only a few manufacturers of mini racks, currently, and availability varies by country.

| Model (incl. Link)    | Unit Height | Additional information | 
| :-------- | :------- | :------- |
| [Delock 10" Network Cabinet](https://www.delock.com/produkt/43379/merkmale.html) | 4U, 6U, 8U | enclosed, locking, glass door |
| [Delock 10″ Wallmount Rack](https://www.delock.com/produkt/43303/merkmale.html) | 1U | wall-mountable |
| [Digitus Network Cabinet](https://amzn.to/3ZIjjBP) | 6U, 9U, 12U | wall-mountable |
| [DIY Laser Cut Mini Rack](https://github.com/ssilverm/lasercut-mini-rack)|6U||
| [DSIT Rack](https://www.redcorp.com/en/product/servers-racks-options/dsit/server-rack-15u-glass-door-black-312x310x752mm-wxdxh--ds10-3315/y3872053#) | 15U | glass door |
| [Flyht Pro Stage Rack Double Door](https://www.thomann.de/intl/flyht_pro_stage_rack_95_6u_double_door.htm) | 6U | flight case, similar models also available down to 2U, requires [slight modification](https://github.com/geerlingguy/mini-rack/issues/99) |
| [Four Layers Cube](https://four-layers.com/products/the-four-layers-cube-5u-10-inch-rack) | 5U | 3D printed in black PETG, square cage nut holes, stacks two high for 10U, ships to UK only |
| [GeeekPi / DeskPi RackMate TT](https://deskpi.com/products/pre-sale-deskpi-rackmate-tt-rackmount-mini-server-cabinet-for-network-servers-audio-and-video-equipment) | 3U | open design, rotate for 4U 5" rack |
| [GeeekPi / DeskPi RackMate T0](https://amzn.to/4iIBsZ6) | 4U | open design |
| [GeeekPi / DeskPi RackMate T1](https://amzn.to/3DjLhfI) | 8U | open design |
| [GeeekPi / DeskPi RackMate T2](https://amzn.to/3Dcx6cD) | 12U | open design |
| [GeeekPi / DeskPi RackMate TL1](https://amzn.to/4j1Pbuo) | 10U | open design |
| [Intellinet Network Cabinet](https://amzn.to/3VHYJAc) | 6U | enclosed, locking, wall-mountable, glass door |
| [KENUCO SOHO Mini Rack](https://amzn.to/3OZvLIi) | 4U, 6U, 9U | enclosed, locking, wall-mountable |
| [L-com Half Rack Frame Rack](https://www.l-com.com/patch-panel-server-rack-8-space-14-half-rack-frame-rack-10-panel-width-14-deep-passive-top-open-bottom) | 8U | open design |
| [Middle Atlantic HRF-1214 Half Rack Frame](https://amzn.to/4fr2dy2) | 12U | open design |
| [MikroTik SolidRACK 5 mini](https://mikrotik.com/product/sr_5u_mini) | 5U | open design, under-desk mountable
| [NavePoint Server Cabinet I](https://amzn.to/3P3uWOS) | 6U | enclosed, locking, wall-mountable, glass door |
| [NavePoint Server Cabinet II](https://amzn.to/3BzPc7y) | 6U | enclosed, locking, wall-mountable, perforated door |
| [NavePoint Server Cabinet III](https://amzn.to/4iFBznY) | 9U | enclosed, locking, wall-mountable, perforated door | 
| [Penn Elcom Rack Rail with Full Holes](https://www.penn-elcom.com/us/4u-rack-rail-with-full-holes-0-08in-thick-r0863-2mm-04) | 4U | you can tie two of these together with some 10" gear |
| [Rack Magic Cabinet](https://www.rack-magic.com/en/p/10-wall-or-desktop-cabinet-5u-250mm-depth-network-server-studio-laboratory) | 5U | wall-mountable, black or grey |
| [Rack Magic Mini Rack](https://www.rack-magic.com/en/p/10-rack-3he-6he-9he-12he-tiefe-290-mm-wand-o-boden-montage-rack-magic) | 3U, 6U, 9U, 12U | wall-mountable, open design, black or grey |
| [Rack Magic Rack Stand](https://www.rack-magic.com/en/p/mini-rack-254mm-10-rack-stand-3u-6u-10-inch) | 3U, 6U | open design, black or grey |
| [Stalflex Wall Mount Network Rack](https://www.amazon.co.uk/dp/B0D9RT6MQ1) | 1U, 2U, 3U, 4U | open design, wall-mountable |
| [Triton RKA 10/19 Rack](https://triton-racks.com/products/data-cabinets/wall-mounted-cabinets/rka-10-19) | 10U | only 10 inch rack available with a depth > 30cm |
| [Waveshare HomeRack 8U](https://www.waveshare.com/homerack-8u-basic-kit.htm) | 8U | Aluminum alloy with Mac Pro-style feet and polished handles |

### <a name="pdus"></a>PDUs (Power Distribution Units)

Every device in a rack needs power. If it's not provided by a PoE switch, it has to come from somewhere! A PDU, or Power Distribution Unit, takes one power source (usually AC wall power) and lets you plug multiple devices into it—whether through DC 12V adapters, USB-C, or AC outlets.

Some PDUs can be remotely managed, other PDUs are basically rack-mountable surge protectors. And yet others distribute power with more _panache_.

| Model (incl. Link)    | Unit Height | Additional information | 
| :-------- | :------- | :------- |
| [AliExpress US Power Strip](https://www.aliexpress.us/item/3256805777681738.html) | 1U | 3x NEMA 5-15R (type B) outlet |
| [APC AP6015A](https://www.apc.com/us/en/product/AP6015A/rack-pdu-basic-0u-1u-120240v-15a-220240v-10a-8-c13) | 1U | 8x C13 (type S) outlet |
| [Atlas Power AP-S15HR 15A Half-rack Power Conditioner](https://amzn.to/4iG8oBv) | 1U | 6x NEMA 5-15R (type B) outlet; slightly too wide, may need modified mounting |
| [DIGITUS 10" Aluminium Outlet Strip](https://amzn.eu/d/4CE9nbv) | 1U | 3x Schuko (type F) outlet |
| [DIGITUS 10" Socket Strip with Aluminum Profile](https://amzn.eu/d/9gsqlp5) | 1U | 4x Schuko (type F) outlet |
| [ElecVoztile 10 inch Rack PDU](https://amzn.to/4x6T4nw) | 1U | 8x NEMA 5-15 pigtail outlets |
| [ENERGIS - Managed PDU for 10-Inch Racks](https://github.com/DvidMakesThings/HW_10-In-Rack_PDU) | 1U | 8x C13 - GPLv3 Open Source Design ]
| [GeeekPi DC PDU Lite](https://amzn.to/3DliKGG) | 0.5U | 7x 5.5mm outlet (0V to 24V)|
| [MaxLax 140W 6-port USB-C PD Charging Station with LCD](https://amzn.to/4kzLADy) | 1U | 6x USB-C PD, use [3D printed rackmount](https://www.printables.com/model/1301563-asometech-140w-pd-psu-10-rack-mount) |
| [MiniBoot Smart PDU](https://amzn.to/4axNdhm) | 1U | 4x NEMA 5-15R (type B) outlet |
| [netBooter NP-02B Remote Switched PDU](https://amzn.to/40lpnjZ) | 1U | 2x NEMA 5-15R (type B) outlet |
| [NETIO PowerPDU 4KB](https://www.netio-products.com/en/device/powerpdu-4kb) | 1U | 4x NEMA 5-15R (type B) outlet, [NETIO RM2 2x4C rack mounts](https://www.netio-products.com/en/accessory/netio-rm2-2x4c) |
| [NETIO PowerPDU 4KS](https://www.netio-products.com/en/device/powerpdu-4ks) | 1U | 4x C13 (type S) outlet, [NETIO RM2 2x4C rack mounts](https://www.netio-products.com/en/accessory/netio-rm2-2x4c) |
| [PDUOnline (UK) 10" Rack PDUs](https://pduonline.co.uk/product-category/rack-pdus/10-horizontal-pdus/) | 1.25U | 4x UK (type G) outlet / 2x UK (type G), 1x C13 (type S), 1x C19 (type T) outlet / 2x UK (type G), 4x C13 (type S) outlet / 8x C13 (type S) outlet |
| [Tripp Lite PDU15NETLX Single Phase Switched Mini PDU](https://amzn.to/3Dmy0mw) | 1U | 2x NEMA 5-15R (type B) outlet |
| [the t.racks Power 3 Power Strip](https://www.thomann.de/intl/the_t.racks_power_3.htm) | 1U | 3x Schuko (type F) outlet  |
| [Tupavco TP1713 Mini Rack PDU with Protection](https://amzn.to/41JChus) | 1U | 4x NEMA 5-15R (type B) outlet |

> **Note**: Some small PoE switches also have PoE+ or PoE++ power input, such as the [Ubiquiti USW-Ultra](https://store.ui.com/us/en/category/switching-utility/collections/pro-ultra/products/usw-ultra). Assuming you are in a location with another PoE++ switch, and everything is PoE-powered, you could power everything off one Ethernet cable, and bypass the need for a PDU or UPS in the mini rack!

Ongoing discussions:

  - [Find the perfect 1U 10" Mini Rack PDU](https://github.com/geerlingguy/mini-rack/issues/5)

### <a name="upses"></a>UPSes (Uninterruptible Power Supplies)

UPSes, or Uninterruptable Power Supplies, offer protection against brownouts or power loss, and usually have better power protection circuits as well.

#### Mini Rack UPSes

  - [APC Slim BV400XU](https://amzn.to/3ZO1QbV) (requires 2U of height, may be too wide for some racks)
  - [Goal Zero Sherpa 100 AC](https://amzn.to/40tUb3r) (requires USB-C PD 60W+ input and rack shelf)
  - [Tripp Lite 600VA 300W UPS - BC600R](https://amzn.to/3WnvQdg) (fits within the bottom of a RackMate, see [this issue](https://github.com/geerlingguy/mini-rack/issues/1#issuecomment-2599063696))
  - [Vertiv Liebert PowerUPS 100 Lithium Ion UPS](https://amzn.to/4vN9wsz) (rated for 350VA/210W, fits in bottom of some mini racks, see [this comment](https://github.com/geerlingguy/mini-rack/issues/1#issuecomment-4704017121))
  - [Xtreme Power Conversion J60/J60i LiFePO4 for 10" racks](https://xpcc.com/10-inch-rack-ups/) (350 or 600 VA, for 120V or 230V)

Ongoing discussions:

  - [Find the perfect 1U 10" Mini Rack UPS](https://github.com/geerlingguy/mini-rack/issues/1)

#### Device-specific UPSes

  - [PiSugar 3 Plus 5000 mAh Pi model B UPS](https://amzn.to/4alpT6k) (rack mounting can be tricky, requires one per Raspberry Pi, only supplies 3A at 5V)
  - [Geekworm X1200 5V UPS HAT for Pi 5](https://www.amazon.com/Geekworm-X1200-Raspberry-Shutdown-Detection/dp/B0CRYVC8C5?ref_=ast_sto_dp) (rack mounting can be tricky)
  - [Waveshare UPS Module 3S for SBCs](https://amzn.to/3WgNajM) (rack mounting can be tricky)

### <a name="patch-panels"></a>Patch Panels

Patch panels help organize a mess of RJ45 network cables, USB, HDMI, Coax, or whatever other signals you'd like to pass through from the back to the front. Often mounted just above or below a switch for a tidy install.

| Model (incl. Link)    | Unit Height | Additional information | 
| :-------- | :------- | :------- |
| [Delock 10" Fiber Optic Patch Panel 12 Port LC Duplex](https://www.delock.com/produkt/66769/merkmale.html) | 1U | Different models available: Different colors,  SC simplex, LC duplex, LC quad, empty panels. Check website for different model numbers |
| [GeeekPi / DeskPi 12 Port CAT6 Network Patch Panel](https://amzn.to/3ZZ1os4) | 0.5U | Can also be used as a 0.5U Keystone patch panel |
| [GeeekPi / DeskPi D-type Patch Panel](https://deskpi.com/products/deskpi-rackmate-accessories-10-inch-1u-d-type-patch-panel-rack-mount-7d-rackmate-xlr-hdmi-av-rj45) | 1U | 7x D-type |
| [INTELLINET 10 Port Keystone Patch Panel](https://amzn.to/3P1PHKF) | 1U |  |
| [INTELLINET 12 Port CAT6 Network Patch Panel](https://amzn.to/3P2ni7g) | 1U |  |
| [Kenable Cat6 RJ45 Pass Through Keystone Patch Panel 12 Port ](https://www.kenable.co.uk/en/networking/network-cabinets/patch-panels/11732-cat6-rj45-10-inch-pass-through-patch-panel-12-port-rack-mountable-mini-soho-1u-5054338117324.html) | 1U | Cat6a version available |
| [Rapink Patch Panel Mini 12 Port Cat6A Shielded Patch Panel](https://amzn.to/3PelLuR) | 1U |  |

### <a name="network-gear"></a>Network Gear

The heart of every homelab is a network switch or router. There aren't a lot of switches that can natively mount in a 10" rack, but every year a couple new 'half rack' models are introduced.

In this section, gear will be split between devices which natively mount in a 10" rack (e.g. with hard-mounted rack ears), and devices which can _fit_ in a 10" rack but require a shelf or 3D printed mounting adapter.

#### Rack-mountable Network Gear

| Model (incl. Link)    | Unit Height | Additional information | 
| :-------- | :------- | :------- |
| [Digitus DN-80115](https://de.assmann.shop/en/Active-Network-Components/Network-Switches/10-Network-Switches/16-Port-Gigabit-Switch-10-inch-Unmanaged.html) | 1U | Switch Unmanaged, 16x 1G RJ45 |
| [Digitus DN-80117](https://de.assmann.shop/en/Active-Network-Components/Network-Switches/10-Network-Switches/8-Port-Gigabit-Switch-10-Inch-Managed.html) | 1U | Switch Managed, 8x 1G RJ45 |
| [FS.COM S3240C-24P](https://www.fs.com/de/products/331201.html) | 1U | Switch Managed, 24x 1G RJ45 (PoE+) / 4x 10G SFP+, 215mm wide, tight fit in some racks |
| [FS.COM S3240C-24T](https://www.fs.com/de/products/331177.html) | 1U | Switch Managed, 24x 1G RJ45 / 4x 10G SFP+, 215mm wide, tight fit in some racks |
| [FS.COM S3400C-24MG4S](https://www.fs.com/de/products/240833.html) | 1U | Switch Managed, 24x 2.5G RJ45 / 4x 10G SFP+, 215mm wide, tight fit in some racks |
| [FS.COM S3400C-24MG4S-P](https://www.fs.com/de/products/240835.html) | 1U | Switch Managed, 24x 2.5G RJ45 (PoE+) / 4x 10G SFP+, 215mm wide, tight fit in some racks |
| [GiGaPlus GP-S25-0802P](https://amzn.to/4iGMxJR) | 1U | Switch Unmanaged, 8x 2.5G RJ45 (PoE, PoE+) / 2x 10G SFP+, [3D printed rack ears](https://github.com/geerlingguy/mini-rack/issues/76) |
| [Intellinet 16-Port Gigabit Ethernet Switch](https://amzn.to/43Akp5Z) | 1U | Switch Unmanaged, 16x 1G RJ45 (comes w/10" and 19" rack ears) |
| [MikroTik CRS112-8P-4S-IN](https://amzn.to/4fivRpi) | 1U | Switch Managed, 8x 1G RJ45 (PoE, PoE+) / 4x 1G SFP |
| [MikroTik CRS310-1G-5S-4S+IN](https://amzn.to/3VJKYBe) | 1U | Switch Managed, 1x 1G RJ45 / 5x 1G SFP / 4x 10G SFP+ |
| [MikroTik CRS310-8G+2S+IN](https://amzn.to/3Dx4smb) | 1U | Switch Managed, 8x 2.5G RJ45 / 2x 10G SFP+ |
| [MikroTik CRS804-DDQ](https://mikrotik.com/product/crs804_ddq) | 1U | Switch Managed, 2x 1G/10G RJ45 / 4x 400G QSFP-DD, 218mm wide, tight fit in some racks |
| [MikroTik CSS318-16G-2S+IN](https://mikrotik.com/product/css318_16g_2s_in) | 1U | Switch Managed, 16x 1G RJ45 / 2x 10G SFP+ |
| [MikroTik CSS610-8G-2S+IN](https://amzn.to/3OYAjyV) | 1U | Switch Managed, 8x 1G RJ45 / 2x 10G SFP+ |
| [MikroTik L009UiGS-RM](https://mikrotik.com/product/l009uigs_rm) | 0.5U | Router, 8x 1G RJ45 / 1 x 2.5G SFP |
| [MikroTik RB5009UG+S+IN](https://mikrotik.com/product/rb5009ug_s_in) | 0.5U | Router, 7x 1G RJ45 / 1x 2.5G RJ45 / 1x 10G SFP+ |
| [MikroTik RB5009UPr+S+IN](https://mikrotik.com/product/rb5009upr_s_in) | 0.5U | Router, 7x 1G RJ45 (PoE, PoE+) / 1x 2.5G RJ45 (PoE, PoE+) / 1x 10G SFP+ |
| [QNAP QSW-3216R-8S8T](https://amzn.to/3DtQ1zt) | 1U | Switch Unmanaged, 8x 10G RJ45 / 8x 10G SFP+ |
| [QNAP QSW-M2106R-2S2T](https://amzn.to/3VLfwCH) | 1U | Switch Managed, 6x 2.5G RJ45 / 2x 10G RJ45 / 2x 10G SFP+ |
| [QNAP QSW-M2106PR-2S2T](https://amzn.to/4iF3Lrj) | 1U | Switch Managed, 6x 2.5G RJ45 (PoE, PoE+, PoE++) / 2x 10G RJ45 (PoE, PoE+, PoE++) / 2x 10G SFP+ |
| [QNAP QSW-M2108R-2C](https://amzn.to/4gNoaJ4) | 1U | Switch Managed, 8x 2.5G RJ45 / 2x 10G RJ45/SFP+ |
| [QNAP QSW-M3212R-8S4T](https://amzn.to/4fBPOaY) | 1U | Switch Managed, 4x 10G RJ45 / 8x 10G SFP+ |
| [QNAP QSW-M3216R-8S8T](https://amzn.to/3VOc1eP) | 1U | Switch Managed, 8x 10G RJ45 / 8x 10G SFP+ |
| [QNAP QSW-M7308R-4X](https://amzn.to/3ZO0e0X) | 1U | Switch Managed, 4x 100G QSFP28 / 8x 25G SFP28 |
| [TRENDnet TL2-F7120](https://amzn.to/3FH9ZrG) | 1U | Switch Managed, 12x 10G SFP+ / 1x Console (OOB) |
| [YuanLey YS2083GS-P](https://amzn.to/41Y3qKv) | 1U | Switch Unmanaged, 8x 1G RJ45 (PoE, PoE+) / 2x 1G RJ45 / 1x 1G SFP |
| [YuanLey YS25-0402P](https://amzn.to/4utEepA) | 1U | Switch Unmanaged, 4x 2.5G RJ45 (PoE, PoE+) / 2x 10G SFP+ |

Note: Some switches intended for full-width rack mount ears _may_ work in a 10" rack with 'universal' rack ears, like the [Pelopy Adjustable Universal Rack Mount Ear Kit](https://amzn.to/4gJ7BxT).

Some manufacturers require special kits for 10" rack compatibility:

  - Mikrotik offers the [RMK-2/10 kit](https://amzn.to/3Pmm5rT) for full 10" compatibility
  - QNAP offers the [SP-EAR-QSWHALFRACK-01](https://store.qnap.com/sp-ear-qswhalfrack-01.html), though you may need to buy two kits to get a short ear for each side!
    - There's also a set of [3D Printable rack ears for QNAP 10" devices](https://www.printables.com/model/1023123-qnap-switch-10-rack-mount)
  - Pelopy offers a [Universal Rack Mount Ear Kit](https://amzn.to/4gJ7BxT) for many vendors—however fitment can be tricky...

See [Issue #2: Find a perfect way to mount small switches into mini racks](https://github.com/geerlingguy/mini-rack/issues/2) for more discussion around this topic.

#### Network Gear that fits on a 10" shelf

  - [D-Link DGS-108 8x 1 Gbps Unmanaged Switch](https://amzn.to/4ftNW3N)
  - [GiGaPlus GP-S100-0500T 5x 10G Unmanaged Switch](https://amzn.to/3ZGUia0)
  - [Netgear 8-port Unmanaged Gigabit Switch GS308](https://amzn.to/4gilDq9)
  - [Netgear GS110EMX 8x 1 Gbps 2x 10G Managed Switch](https://amzn.to/4fyKWDj)
  - [Real HD 8-port 2.5G Unmanaged Switch with 10G SFP+ Uplink SW8-25G](https://amzn.to/3VJuDwy)
  - [TRENDnet TEG-S762 4x 2.5G 2x 2.5/5/10G Unmanaged Switch](https://amzn.to/4gEau2S)
  - [Ubiquiti EdgeSwitch 10X 10-port Managed Switch](https://amzn.to/49Hobf2)
  - [Ubiquiti USW-Flex-XG 4+1 10GbE Managed Switch](https://uk.store.ui.com/uk/en/category/all-switching/products/usw-flex-xg)
  - [Ubiquiti USW-Ultra 42W 8-port Managed PoE Switch](https://store.ui.com/us/en/collections/pro-ultra/products/usw-ultra)
  - [Zyxel GS1100-16 1 Gbps Unmanaged Switch](https://amzn.to/41GicFw)
  - Many 4, 5, 6, or 8 port cheap PoE/1 Gbps switches (too many to list...)
  
Note: Many of these switches have 3D printable ears on Printables, Thingiverse, etc.

### <a name="other-gear"></a>Other Gear

Sometimes there are interesting things that don't fit into any other category.

| Model (incl. Link)    | Unit Height | Additional information | 
| :-------- | :------- | :------- |
| [DeskPi 7.84" Touch Screen](https://deskpi.com/products/deskpi-7-84-inch-touch-screen-1280x400-tft-lcd-display-for-10-inch-2u-rack-rackmate-supports-installation-of-t0-t1-t2) | 2U | 1280x400 TFT LCD, USB-C power/data and HDMI in |
| [DeskPi RackMate 2U Locking Rackmount Drawer](https://deskpi.com/products/deskpi-rackmate-10-inch-2u-rackmount-drawer-with-locks-and-keys-for-t0-t1-server-cabinets) | 2U | Includes lock and rear cable grommets |
| [DSIT 12V design LED lighting system - white](https://www.serverrack24.com/10-inch-design-led-lighting-system-white.html) | 1U | Colour of light: white |
| [DSIT 12V design LED lighting system - multicolor](https://www.serverrack24.com/10-inch-design-led-lighting-system-multicolor.html) | 1U | Colour of light: white, red, green, blue |

### <a name="3d-printable-systems"></a>3D Printable mini rack systems

Some makers have created entire mini rack 'systems', where you 3D print a faceplate (or cut it out of metal, like with [SendCutSend](https://sendcutsend.com)), and insert different types of gear, like SBCs, SSDs, mini network switches, etc.

This section is for _systems_, not individual 3D printable parts. For parts like cable modem or mini switch mounts, please see the respective sections elsewhere.

  - [JaredC01's LabStack mini](https://github.com/JaredC01/LabStack)
  - [monkizzle's MiniRax system](https://makerworld.com/en/collections/4692516)
  - [bwees' 3D Printable Mini Rack](https://www.printables.com/model/1170708-modular-10-rack)
  - [The Open Node Project - 3U 10" 3D Printable Rack](https://github.com/garrettekinsman/OpenNode/)
  - [Kev's Robots - 10" 3D Printable Mini Rack](https://www.kevsrobots.com/projects/mini-rack/)
  - [MandicReally's Mod10 3D 10" mini rack system](https://www.printables.com/model/1225275-modular-10-server-rack-mod10)
  - [Michael Klements' Lab Rax 10" mini rack system](https://makerworld.com/en/models/1294480-lab-rax-10-server-rack-5u#profileId-1325352)
  - [DeskPi 3D Print Models for Rackmate System](https://github.com/DeskPi-Team/3DPrint-Models)
  - [Uptime Lab - Raspberry Pi Server Mark III](https://uplab.pro/2020/12/raspberry-pi-server-mark-iii/)
  - [Mauker's 10-inch rack mounts](https://makerworld.com/en/collections/2928697)
  - [dalovering's fully 3D printable half-width server rack and trays](https://www.printables.com/model/358304-fully-printable-half-width-server-rack-and-trays)
  - [jazwa's rackstack - modular 3D printable mini rack system](https://github.com/jazwa/rackstack)
  - [Paul Grove's 3D Cube Rack](https://www.printables.com/model/688952-cube-rack-10-inch-network-cabinet-server-rack)
  - [axiopaladin's ButterflyRack - modular, 3D printed frame for metal rails](https://github.com/axiopaladin/ButterflyRack)
  - [Mauker1's Tiny-Rack 6" and 10" 3D Printable Rack Mount System](https://github.com/geerlingguy/mini-rack/issues/105)
  - [MRP's 3D Printable 10" Mini Rack](https://www.printables.com/model/1173672-10-mini-rack-all-3d-printable)
  - [kellervater's HomeRacker System](https://github.com/kellervater/homeracker)
  - [ilanKushnir's KWS Rack](https://makerworld.com/en/collections/17479078-kws-rack-system)

### <a name="mini-pc-server-shelves"></a>Mini PC / Server Shelves

There are a variety of commercial options to mount Mini ITX motherboards (or SBC clusterboards, like the Turing Pi 2, or DeskPi Super6C!), or to mount Tiny/Mini/Micro PCs like a Lenovo M series computer.

  - [GeeekPi / DeskPi RackMate Mini ITX 1U shelf](https://amzn.to/3ZKq5qV)
  - [MyElectronics 10" 2U Mini ITX Short-Depth PC enclosure](https://amzn.to/41H6wCe)
  - [DeskPi RackMate 10" 2U Mini ITX shelf](https://frame.work/products/deskpi-rackmate-10-inch-2u-mini-itx-shelf)
  - [Parametric 10 inch Server Rack Mount (3D Printable)](https://www.printables.com/model/1188439-parametric-10-inch-server-rack-mount)
  - [Rackify 10" 1U mounts for Lenovo Tiny, HP Mini and Dell Micro](https://rackify.net/collections/10-inch-rack-mounts) (with optional keystone slots next to the PC, 3D printed in Nashville)
  - [Rack Mount Plates 10" CNC Aluminum Mounts](https://www.rackmountplates.com/mounts/10-inch-mini-rack-1u-metal-mount-deskpi-rackmate) (laser-cut and press-brake formed 5052-H32 aluminum 1U–2U mounts for 1L Mini-PCs, Mac mini M4, NVIDIA DGX Spark / GB10, and UniFi gateways; ships to US only)
  - [Raw Hardware R-CASE mITX 10"](https://rawhardware.com/r-case-7-mitx-10)
  - [RunAHomeLab Mac mini M4 10" 2U Rack Mount (3D Printable)](https://www.printables.com/model/1956585-mac-mini-m4-10-inch-2u-rack-mount-deskpi-rackmate)

### <a name="sbc-shelves"></a>SBC Shelves

SBCs, or Single Board Computers, are ideal for mini racks, due to their low power, thermal, and space requirements. You can often fit multiple SBCs per U of rack space, and there are many mini rack setups centered around an SBC cluster, or SBC routers or storage devices.

| Model (incl. Link)    | Unit Height | Additional information | 
| :-------- | :------- | :------- |
| [GeeekPi / DeskPi RackMate SBC Shelf](https://amzn.to/49H76C6) | 1U | 2x Raspberry Pi 4B/5, 2x NVidia Jetson Nano (Super), 2x 2.5" HDD/SSD |
| [GeeekPi / DeskPi RackMate Rack Mount](https://amzn.to/4glDzjL) | 2U | 4x Raspberry Pi 4B/5 with M.2 NVMe |
| [Makerworld Arduino Uno Rack Mount](https://makerworld.com/en/models/1011789) | 2U | 3x Arduino Uno, 3D printable |
| [Makerworld Raspberry Pi Zero Rack Mount](https://makerworld.com/en/models/982725) | 1U | 1x/3x Raspberry Pi Zero/Zero W/Zero 2 W, 3D printable |
| [Racknex UM-SBC-30x Shelf](https://racknex.com/shop/raspberry-pi/?filter_rack=10-inch) | 1U, 2U | Raspberry Pi 2B/3B/3B+/4B/5 |
| [Pi Slice Rack](https://github.com/Coole-Guus/pi-slice-rack) | 2U | 10x Raspberry Pi 3B/4B/5 without hats |

### <a name="disk-shelves"></a>Disk Shelves

It can be difficult to adapt storage devices (especially full 3.5" hard drives!) into a mini rack, but there are always solutions—sometimes as simple as placing a 2-bay NAS on its side, or putting an entire 4-bay NAS on a shelf!

  - [GeeekPi / DeskPi RackMate SBC Shelf](https://amzn.to/49H76C6) (can hard-mount two 2.5" HDDs side by side)
  - [10" Rack Hard Drive Mount](https://www.printables.com/model/142325-10-rack-harddrive-mount) (can hard-mount two 3.5" drives)
  - [Rack Mount Plates 10" 3U 8-Bay 3.5" HDD SAS/SATA Enclosure](https://www.rackmountplates.com/mounts/10-inch-3u-8-bay-hdd-sas-rack-enclosure) (CNC-bent 5052-H32 aluminum enclosure for eight bare 3.5" drives; ships to US only)
  - [Raw Hardware 6 x HDD Holder](https://rawhardware.com/r-case-6-x-hdd-holder-1r-10)

### <a name="shelves-and-blanking-panels"></a>Shelves and Blanking Panels

Not all gear can be mounted on rack rails. And not every U of space needs to be filled. Often, a device needs extra room above or below for cooling or for an accessory that sticks out. In these cases, you can employ a rack shelf or blanking panels.

| Model (incl. Link)    | Unit Height | Additional information | 
| :-------- | :------- | :------- |
| All Metal Parts Half-Rack Blank Panel | [0.33U](http://www.allmetalparts.co.uk/768-1-3u-95-inch-half-rack-blank-panel-5055726299479.html), [0.5U](http://www.allmetalparts.co.uk/852-1-2u-95-inch-half-rack-blank-panel.html), [1U](http://www.allmetalparts.co.uk/half-rack-panels/355-1u-half-rack-blank-panel-5055726200017.html), [2U](http://www.allmetalparts.co.uk/half-rack-panels/356-2u-95-inch-half-rack-blank-panel-5055726200024.html), [3U](http://www.allmetalparts.co.uk/half-rack-panels/357-3u-half-rack-blank-panel-5055726200031.html) |  |
| All Metal Parts Half-Rack Perforated Vented Blank Panel | [0.5U](http://www.allmetalparts.co.uk/790-1-2u-95-inch-half-rack-perforated-vented-blank-panel.html), [1U](http://www.allmetalparts.co.uk/half-rack-panels/361-1u-half-rack-perforated-vented-blank-panel-5055726200079.html), [2U](http://www.allmetalparts.co.uk/half-rack-panels/374-2u-half-rack-perforated-vented-blank-panel-5055726203728.html), [3U](http://www.allmetalparts.co.uk/half-rack-panels/363-3u-half-rack-perforated-vented-blank-panel-5055726203735.html) |  |
| All Metal Parts Half-Rack Slot Vented Blank Panel | [0.5U](http://www.allmetalparts.co.uk/637-1-2u-95-inch-half-rack-slot-vented-blank-panel-5055726299486.html), [1U](http://www.allmetalparts.co.uk/half-rack-panels/358-1u-half-rack-vented-slotted-panel-5055726200048.html), [2U](http://www.allmetalparts.co.uk/half-rack-panels/359-2u-half-rack-vented-slotted-panel-5055726200055.html), [3U](http://www.allmetalparts.co.uk/half-rack-panels/360-3u-half-rack-vented-slotted-panel-5055726200062.html) |  |
| Delock Network Cabinet Blind Cover | [1U](https://www.delock.com/produkt/66576/merkmale.html), [2U](https://www.delock.com/produkt/66578/merkmale.html) | Tool free |
| Delock Network Cabinet Panel with Opening | [1U](https://www.delock.com/produkt/66672/merkmale.html), [2U](https://www.delock.com/produkt/66673/merkmale.html) |  |
| Delock Network Cabinet Panel with Ventilation Slots I | [1U](https://www.delock.com/produkt/66839/merkmale.html), [2U](https://www.delock.com/produkt/66840/merkmale.html), [3U](https://www.delock.com/produkt/66841/merkmale.html), [4U](https://www.delock.com/produkt/66842/merkmale.html) |  |
| Delock Network Cabinet Panel with Ventilation Slots II | [1U](https://www.delock.com/produkt/66984/merkmale.html), [2U](https://www.delock.com/produkt/66986/merkmale.html) | Tool free |
| [Digitus Shelf Perforated Steel Shelf](https://amzn.to/4014ATT) | 1U |  |
| [Four Layers Blanking Panel](https://four-layers.com/products/1u-blanking-panel-4mm-for-10-inch-racks) | 1U | 3D printed in 4mm black PETG, middle hole of the U left free, packs of 3 and 5 available, ships to UK only |
| GeeekPi / DeskPi Rackmate Rack Shelf with Supports | [0.5U](https://amzn.to/4fjuuGY), [1U](https://amzn.to/3ZZJq8T) |   |
| GeeekPi / DeskPi Solid Blanking Panel | [1U](https://amzn.to/3BLnox3), [2U](https://deskpi.com/products/deskpi-rackmate-accessories-2u-blank-panel-for-10-inch-server-rack-network-cabinet) |  |
| GeeekPi / DeskPi Vented Blanking Panel | [1U](https://amzn.to/49KQPMf), [2U](https://deskpi.com/products/deskpi-rackmate-accessories-2u-venting-blank-panel) | 1U variant can hold 2x 40mm fan, 2U variant can hold 2x 70mm/80mm fan |
| [INTELLINET 10" Blank Panel](https://amzn.to/3ZGa6tN) | 1U |  |
| [INTELLINET 10" Vented Cantilever Shelf](https://amzn.to/3BM80jY) | 1U |  |
| [L-com Half Rack Blank Panel](https://www.l-com.com/patch-panel-server-rack-1-space-half-rack-blank-panel-175) | 1U |  |
| [L-com Half Rack Quiet Blower Panel](https://www.l-com.com/patch-panel-server-rack-half-rack-quiet-blower-panel-50-cfm) | 1U | 50 CFM |
| [L-com Half Rack Universal Multi Shelf](https://www.l-com.com/patch-panel-server-rack-half-rack-1-space-universal-multi-shelf-55-deep-black) | 1U | 5.5" deep |
| L-com Half Rack Vent Panel | [1U](https://www.l-com.com/patch-panel-server-rack-1-space-half-rack-vent-panel-175), [2U](https://www.l-com.com/patch-panel-server-rack-2-space-half-rack-vent-panel-350) |  |
| [RunAHomeLab 10" 1U Vented Cantilever Shelf (3D Printable)](https://www.printables.com/model/1956617-10-inch-1u-vented-cantilever-rack-shelf-254-x-200) | 1U | Open-source Build123d STL/STEP, 212mm clear deck, M6 obround slots |
| [Stalflex Server Rack Shelf Eco 10 inch 1U 150mm, vented](https://www.amazon.co.uk/dp/B087T9MXZF) | 1U | 150mm depth, does not flex |

## <a name="cable-management"></a>Cable Management

Mini racks can quickly turn from beauty into beast, once you start plugging things into each other! Larger racks usually have areas where cables can be routed for a tidy finish and easy maintenance, but mini racks often don't have room. So you can add on accessories to tidy up unsightly cable messes.

| Model (incl. Link)    | Unit Height | Additional information | 
| :-------- | :------- | :------- |
| [Ad-Tek / Network-Cabs Cable Management Panel with Hooks](https://www.network-cabs.co.uk/product/ad-tek-network-cabs-1u-10-inch-mini-recessed-cable-management-panel-370) | 1U | Recessed, 2x vertical hook |
| Delock Cable Management Brush Strip I | [1U](https://www.delock.com/produkt/66287/merkmale.html), [2U](https://www.delock.com/produkt/66481/merkmale.html) |  |
| Delock Cable Management Brush Strip II | [1U](https://www.delock.com/produkt/66343/merkmale.html), [2U](https://www.delock.com/produkt/66345/merkmale.html) | Tool free |
| [Delock Cable Management Brush Strip with Cable Fixing](https://www.delock.com/produkt/66845/merkmale.html) | 1U |  |
| [Delock Cable Management Brush Strip with Cable Support Plate](https://www.delock.com/produkt/66483/merkmale.html) | 1U |  |
| [Delock Cable Management Brush Strip with Hooks](https://www.delock.com/produkt/66487/merkmale.html) | 1U | 2x brush, 3 x vertical hook |
| [Delock Cable Management Brush Strip with Rings](https://www.delock.com/produkt/66485/merkmale.html) | 1U | 1x brush, 2 x vertical D-Ring hook |
| [Delock Cable Management Routing Panel with Hooks](https://www.delock.com/produkt/66847/merkmale.html) | 1U |  2 x horizontal and 1 x vertical hook |
| [Delock Cable Management Routing Panel with Rings I](https://www.delock.com/produkt/43342/merkmale.html) | 1U | 3x D-Ring hook |
| [Delock Cable Management Routing Panel with Rings II](https://www.delock.com/produkt/66666/merkmale.html) | 1U | Angled, 2 x vertical D-Ring hook |
| Delock Cable Management Routing Panel with Opening | [1U](https://www.delock.com/produkt/66843/merkmale.html), [2U](https://www.delock.com/produkt/66844/merkmale.html) | Covered, 2U variant has 2 openings |
| [Delock Cable Support Rail I](https://www.delock.com/produkt/66677/merkmale.html) | 1U |  |
| [Delock Cable Support Rail II](https://www.delock.com/produkt/66678/merkmale.html) | 1U | Recessed |
| [Digitus Cable Management Brush Strip](https://www.amazon.com/Digitus-Cable-Entry-Panel-Brush/dp/B08T19L6LR) | 0.5U |  |
| [Digitus Cable Management Routing Panel with Hooks](https://www.amazon.com/Digitus-Cable-Jumper-Panel-Brackets/dp/B08T1JJQD2) | 1U | 3x vertical hook |
| [GeeekPi / DeskPi Cable Entry Brush Panel](https://amzn.to/3DvacwM) | 0.5U |  |
| [GeeekPi / DeskPi Horizontal Cable Manager with Hooks](https://amzn.to/4gwE6PE) | 0.5U | 3x D-Ring hook |
| [INTELLINET Cable Management Panel with Rings](https://amzn.to/3ZY8BZa) | 1U | 3x retaining ring  |
| [INTELLINET Cable Management Routing Panel with Opening](https://amzn.to/4fr239U) | 1U | Covered |


## <a name="build-showcase"></a>Build showcase

I'm not the first person to build a mini rack. In fact, the mini-homelab community's been thriving for years! Check out [Reddit r/minilab](https://www.reddit.com/r/minilab/) for some extra inspiration, or click through some of the builds below! Pictured below is an AREDN (Amateur Radio Emergency Data Network) deployable half-rack [built by @cameronzucker](https://github.com/geerlingguy/mini-rack/issues/169)!

<p align="center"><img alt="AREDN Deployable Half Rack" src="/assets/images/cameronzucker-aredn-deployable-half-rack.jpg" height="auto" width="600"></p>

If you would like your mini rack added to this list, please open a [new issue](https://github.com/geerlingguy/mini-rack/issues/new), add the `build showcase` label, and document your build! Once it is complete(ish), we can add it to this list:

| User | Year | Description |
| :--- | :--- | :---------- |
| geerlingguy | 2025 | [Mini Rack 001: 4U PoE, Solar, and UPS K3s cluster](https://github.com/geerlingguy/mini-rack/issues/3) |
| geerlingguy | 2025 | [Mini Rack 002: Simple USB-C powered Pi K3s Cluster](https://github.com/geerlingguy/mini-rack/issues/4) |
| geerlingguy | 2025 | [Mini Rack 003: ITX Dense Compute with external UPS](https://github.com/geerlingguy/mini-rack/issues/6) |
| timothystewart6 | 2025 | [Mini Rack 004: Complete HomeLab - Proxmox, TrueNAS, Firewall, KVM, and of course RGB](https://github.com/geerlingguy/mini-rack/issues/11) |
| sefs93 | 2025 | [Custom 3D-printable rack](https://github.com/geerlingguy/mini-rack/issues/21) |
| stirkage | 2025 | [IKEDA Eket DIY 10" rack](https://github.com/geerlingguy/mini-rack/issues/22) |
| alatnet | 2025 | [Custom 8U Homelab rack](https://github.com/geerlingguy/mini-rack/issues/23) |
| RasPiBuilder | 2025 | [Mini Rack 005: Home automation, Docker Swarm, AI Agents, NAS](https://github.com/geerlingguy/mini-rack/issues/39) |
| jeofo | 2025 | [Deskpi 8U Showcase](https://github.com/geerlingguy/mini-rack/issues/38) |
| jccherry | 2025 | [Mini Rack --> Rackception](https://github.com/geerlingguy/mini-rack/issues/37) |
| loganmarchione | 2021 | [Custom 4U mini-rack](https://github.com/geerlingguy/mini-rack/issues/33) |
| mrp-yt | 2025 | [GALAXY 10" 3D Printable Homelab Server Rack](https://github.com/geerlingguy/mini-rack/issues/55) |
| Mauker1 | 2023 | [3D printable rack](https://github.com/geerlingguy/mini-rack/issues/64) |
| paulgrove | 2023 | [3D Printed "Cube" Mini rack](https://github.com/geerlingguy/mini-rack/issues/51) |
| RustyBrakes | 2025 | [Mini Rack: with Xeon ITX NAS](https://github.com/geerlingguy/mini-rack/issues/46) |
| DJSdev | 2025 | [RackMate T1 - Side mount for laptop, Tripp Lite UPS, 10Gbe, RPis, Mac Minis](https://github.com/geerlingguy/mini-rack/issues/44) |
| symbiiote | 2025 | [Cheap DIY 10" mini rack](https://github.com/geerlingguy/mini-rack/issues/67) |
| BlackChar | 2021 | [KALLAX Custom 10" 6U rack (EU)](https://github.com/geerlingguy/mini-rack/issues/70) |
| lukehoersten | 2025 | [Unifi 2.5Gbps Homelab 9U Mini Rack](https://github.com/geerlingguy/mini-rack/issues/79) |
| derek-tattersall | 2025 | [Homemade mini-rack](https://github.com/geerlingguy/mini-rack/issues/81) |
| ben-parker | 2025 | [The "network pile to network rack" mini rack](https://github.com/geerlingguy/mini-rack/issues/89) |
| aej-comp | 2025 | [DIY 10" Server Rack \| Open Frame](https://github.com/geerlingguy/mini-rack/issues/94) |
| monkizzle | 2025 | [MiniRax Pi 5 5G Router Ecoflow Showcase](https://github.com/geerlingguy/mini-rack/issues/97) |
| avrono | 2025 | [Cheap Wooden DIY Mini Rack](https://github.com/geerlingguy/mini-rack/issues/98) |
| bwees | 2025 | [Another 3D Printed Rack Design](https://github.com/geerlingguy/mini-rack/issues/100) |
| Chris Borge | 2025 | [Modular 3D-Printed CNC Controller - Rackfinity V1](https://github.com/geerlingguy/mini-rack/issues/103) |
| wildegnux | 2025 | [Sideways IKIEA PAX rack](https://github.com/geerlingguy/mini-rack/issues/110) |
| hcschmitt | 2025 | [RackMate T0 to Organize my Mess](https://github.com/geerlingguy/mini-rack/issues/116) |
| jcmarinn | 2025 | [8U Extended-depth Custom 10" Rack](https://github.com/geerlingguy/mini-rack/issues/123) |
| sylvaintremblay666 | 2025 | [NationTech Nano Data Center OKD rack](https://github.com/geerlingguy/mini-rack/issues/126) |
| hamiller | 2025 | [10" Rack, Home Central (12HE)](https://github.com/geerlingguy/mini-rack/issues/130) |
| adamhl8 | 2025 | [Homelab in a T1 - Mini-ITX, Proxmox, KVM, OPNsense, NAS](https://github.com/geerlingguy/mini-rack/issues/128) |
| kevinmcaleer | 2025 | [Kev's 10" Mini Rack Build](https://github.com/geerlingguy/mini-rack/issues/134) |
| beatles1 | 2025 | [Digitus 12U Rack Build](https://github.com/geerlingguy/mini-rack/issues/137) |
| oggreeb | 2025 | [6U NavePoint Proxmox homelab](https://github.com/geerlingguy/mini-rack/issues/138) |
| helmarw | 2025 | [10" Rack SDR Station with built-in NanoVNA](https://github.com/geerlingguy/mini-rack/issues/140) |
| DunarDolorgiet | 2025 | [10" 9U Extrusion-based NUC rack](https://github.com/geerlingguy/mini-rack/issues/142) |
| jjuttej | 2025 | [10" 8U Proxmox rack](https://github.com/geerlingguy/mini-rack/issues/146) |
| Stewjw-jsi | 2025 | [RackMate T1+T2 20U mini rack](https://github.com/geerlingguy/mini-rack/issues/148) |
| ReillyBex | 2025 | [Stealthy Mini Rack for embedded development](https://github.com/geerlingguy/mini-rack/issues/149) |
| aioue | 2025 | [4U UK Stalflex Mini Network Rack](https://github.com/geerlingguy/mini-rack/issues/153) |
| jashngooyen | 2025 | [A Freelancer's Dream - 4U Audio Networking Rack with Dante](https://github.com/geerlingguy/mini-rack/issues/152) |
| sirphobos88 | 2025 | [Newbie 3D Printed build](https://github.com/geerlingguy/mini-rack/issues/155) |
| andy53757 | 2025 | [RackMate T1 8HE Server Playground](https://github.com/geerlingguy/mini-rack/issues/156) |
| btb2k | 2025 | [Pi RAID 10" DeskPi Rack with Penta SATA HAT](https://github.com/geerlingguy/mini-rack/issues/158) |
| drosner | 2025 | [Mini rack for home audio and automation](https://github.com/geerlingguy/mini-rack/issues/161) |
| maizyy | 2025 | [PRINTARACK - 3D Printed 10' rack](https://github.com/geerlingguy/mini-rack/issues/162) |
| cameronzucker | 2025 | [AREDN Deployable Half Rack](https://github.com/geerlingguy/mini-rack/issues/169) |
| Privatecoder | 2025 | [Mini ITX server rack](https://github.com/geerlingguy/mini-rack/issues/165) |
| levi-rogers | 2025 | [BlazerTech Project MiniRack](https://github.com/geerlingguy/mini-rack/issues/163) |
| thejevans | 2025 | [9U Mini Rack Network Cabinet with Cooling](https://github.com/geerlingguy/mini-rack/issues/174) |
| geerlingguy | 2025 | [The Lamp Stack](https://github.com/geerlingguy/mini-rack/issues/177) |
| Fywqdk | 2025 | [Newbie 3D Printed mini rack with GaN PDU](https://github.com/geerlingguy/mini-rack/issues/179) |
| geerlingguy | 2025 | [Radio Broadcaster's Dream Mini Rack](https://github.com/geerlingguy/mini-rack/issues/181) |
| curtisspendlove | 2025 | [DevLab Mini Software Development Lab](https://github.com/geerlingguy/mini-rack/issues/180) |
| Kyrd0x | 2025 | [Rack and White](https://github.com/geerlingguy/mini-rack/issues/188) |
| rskntroot | 2025 | [Mini Ceph Cluster](https://github.com/geerlingguy/mini-rack/issues/189) |
| Leafeon_TheGrassType | 2024 | [Ikea EKET storage cube rack](https://github.com/geerlingguy/mini-rack/issues/195) |
| diogoazevedo15 | 2025 | [MiniRack 002.5 - K3s Homelab](https://github.com/geerlingguy/mini-rack/issues/194) |
| aafuni | 2025 | [20mm Alum Extrusion Rack](https://github.com/geerlingguy/mini-rack/issues/197) |
| bobfairbairn | 2025 | [mini-shack — Ham Radio Shack in a mini-rack](https://github.com/geerlingguy/mini-rack/issues/199) |
| deosrc | 2025 | [The Pi Rack - 4U with PoE](https://github.com/geerlingguy/mini-rack/issues/206) |
| wiretap-retro | 2025 | [wiretap's Ikea Eket](https://github.com/geerlingguy/mini-rack/issues/209) |
| etrigan63 | 2025 | [ProxMoxBox Mini ITX rack](https://github.com/geerlingguy/mini-rack/issues/216) |
| Darkrym | 2025 | [DIY Budget 2020 Extrusion rack](https://github.com/geerlingguy/mini-rack/issues/219) |
| mmiller1br | 2025 | [Yet another 3D printed mini-rack](https://github.com/geerlingguy/mini-rack/issues/222) |
| imrein | 2025 | [Lanberg 9U Homelab Learning Rack](https://github.com/geerlingguy/mini-rack/issues/224) |
| sddcinfo | 2025 | [OnlyFans4U minirack](https://github.com/geerlingguy/mini-rack/issues/225) |
| ocpistol-bec | 2025 | [Stainless steel wall mount mini rack](https://github.com/geerlingguy/mini-rack/issues/230) |
| MaxCarritt | 2025 | [Unifi Network and Home Server Rack (8U)](https://github.com/geerlingguy/mini-rack/issues/232) |
| geerlingguy | 2025 | [Framework Desktop AI Cluster mini-rack](https://github.com/geerlingguy/mini-rack/issues/234) |
| mint-dulip | 2025 | [Offsite backup rack with UPS](https://github.com/geerlingguy/mini-rack/issues/247) |
| oxnan | 2025 | [10" 8U Portable Malware Analysis and CTF rack](https://github.com/geerlingguy/mini-rack/issues/248) |
| r3f4ctor | 2025 | [4U 10" Radio Lab](https://github.com/geerlingguy/mini-rack/issues/251) |
| timchopard | 2025 | [10" 10U wood homelab](https://github.com/geerlingguy/mini-rack/issues/252) |
| loganmarchione | 2025 | [4U 20x20mm extruded aluminum rack](https://github.com/geerlingguy/mini-rack/issues/253) |
| riccardo-rizzi | 2025 | [10" Home Lab](https://github.com/geerlingguy/mini-rack/issues/256) |
| KellyNyanbinary | 2025 | [Hard Mount HDD NAS "Cat Nest"](https://github.com/geerlingguy/mini-rack/issues/258) |
| 2700kelvin | 2025 | [Solar powered 12V Audio 8U mini rack](https://github.com/geerlingguy/mini-rack/issues/260) |
| sylvaintremblay666 | 2025 | [2U Power Bricks / The YaMR Project](https://github.com/geerlingguy/mini-rack/issues/263) |
| cpierce | 2025 | [2 Mini Racks mounted under the desk](https://github.com/geerlingguy/mini-rack/issues/269) |
| mike126 | 2025 | [DIY 8U 3D Printed Network and Server Rack](https://github.com/geerlingguy/mini-rack/issues/277) |
| MartinLenord | 2026 | [Loft + Office Mini Racks for network and compute](https://github.com/geerlingguy/mini-rack/issues/289) |
| asquelt | 2026 | [RUMBURack - Really Useful Mobile Broadcasting Unit Rack](https://github.com/geerlingguy/mini-rack/issues/291) |
| Hornochs | 2026 | [Welcome 2 the Jungle LAN-Party Serverstack 3.0](https://github.com/geerlingguy/mini-rack/issues/274) |
| especially-relative | 2026 | [Mini Talos Cluster 1.0](https://github.com/geerlingguy/mini-rack/issues/297) |
| ianleckie | 2026 | [DIY Wood Mini Rack: Homelab/Personal Cloud](https://github.com/geerlingguy/mini-rack/issues/299) |
| ezramorris | 2026 | [Budget 6U Kallax-compatible homelab cluster](https://github.com/geerlingguy/mini-rack/issues/300) |
| addep | 2026 | [Lanberg 10" 9U mini rack](https://github.com/geerlingguy/mini-rack/issues/301) |
| thzinc | 2026 | [Home lab mini rack in a flight case](https://github.com/geerlingguy/mini-rack/issues/305) |
| CavAdventureCo | 2026 | [The Micro Rack](https://github.com/geerlingguy/mini-rack/issues/306) |
| mzellho | 2026 | [KUB62: DIY Wooden Rack](https://github.com/geerlingguy/mini-rack/issues/307) |
| MarkUnlocked | 2026 | [Frankensteined Mini-Rack](https://github.com/geerlingguy/mini-rack/issues/308) |
| delaware | 2026 | [Oak Mini Rack 8HE](https://github.com/geerlingguy/mini-rack/issues/311) |
| martinhauke | 2026 | [4U Print in Place Rack](https://github.com/geerlingguy/mini-rack/issues/266) |
| geerlingguy | 2026 | [DIY Atomic Clock mini rack](https://github.com/geerlingguy/mini-rack/issues/315) |
| RawBoomer | 2026 | [8U deskpi ITX board/GPU](https://github.com/geerlingguy/mini-rack/issues/320) |
| njjerrysmith | 2026 | [Redundant PowerPoint Rig](https://github.com/geerlingguy/mini-rack/issues/325) |
| ReFil | 2026 | [EMF Village Mini Rack](https://github.com/geerlingguy/mini-rack/issues/326) |
| ezabitov | 2026 | [Endgame minirack cluster](https://github.com/geerlingguy/mini-rack/issues/329) |
| geerlingguy | 2026 | [Mobile homelab that fits in my carry-on](https://github.com/geerlingguy/mini-rack/issues/330) |
| SkalaNetworks | 2026 | [12 U 10" Rack with 4 ThinkCenters](https://github.com/geerlingguy/mini-rack/issues/342) |
| alanb128 | 2026 | [Standard Def TV Station Mini Rack for Broadcasting to Old TVs](https://github.com/geerlingguy/mini-rack/issues/343) |
| AHumanFromEarth | 2026 | [Extruded Aluminum Rack](https://github.com/geerlingguy/mini-rack/issues/347) |
| FabioTavernini | 2026 | [Lab Rax 12U Build](https://github.com/geerlingguy/mini-rack/issues/351) |

[Browse all issues tagged 'build showcase'](https://github.com/geerlingguy/mini-rack/labels/build%20showcase) (includes in-progress builds).

## <a name="software"></a>Software

There's a ton of things you can do in a Homelab—and many of them run perfectly fine on mini PCs or SBCs in a mini rack!

Here's a collection of cluster-related projects that may be a good test or starting point for your own rack, if you need the inspiration:

  - [Pi Cluster](https://github.com/geerlingguy/pi-cluster) - Build a K3s cluster with 3 or more SBCs
  - [Pi Hosted](https://pi-hosted.com) - Docker and Portainer-based Pi hosting
  - [RunAHomeLab 3D Rack Builder](https://runahomelab.com/rack-builder-3d/) - Free browser-based 3D 10" rack planner (DeskPi RackMate 4U–12U, Explode view, U-scale blueprint, and cable clearance checks)
  - [Top500 Benchmark](https://github.com/geerlingguy/top500-benchmark) - Benchmark your cluster with HPL (High Performance Linpack)

## <a name="license"></a>License

GPLv3 or later

## <a name="open-source-repository"></a>Open Source Repository

This website is generated from the [`geerlingguy/mini-rack`](https://github.com/geerlingguy/mini-rack) GitHub repository.

## <a name="author"></a>Author

[Jeff Geerling](https://www.jeffgeerling.com)
