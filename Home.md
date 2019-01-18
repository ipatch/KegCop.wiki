<a id="contents"></a>

## Contents

- [News](#news)
- [How it Works](#how-it-works)
  - [Hardware](#hardware)
    - [iOS device](#hardware-ios-device)
    - [Fittings for wiring a flow meter](#fittings-for-wiring-a-flow-meter)
- [Working with USB](#working-with-usb)
- [Useful Links](#useful-links)
  - [Commercial Solutions](#useful-links-commercial-solutions)
  - [Friends of KegCop](#friends-of-kegcop)
  - [Survey](#useful-links-survey)
  - [Gallery](#useful-links-gallery)
  - [Bluno](#useful-links-bluno)
- [TODOs](#todos)

<a id="news"></a>

## News

- KegCop works on iOS 9.3.5 when run on an [iPod Touch 5G](https://en.wikipedia.org/wiki/IPod_Touch_\(5th_generation\))
- ~~1JUN18 The Bluetooth features of KegCop are causing the app to crash on iOS 10.3.x.~~

<a id="building-from-a-cli"></a>

## Building from a CLI

<details>
<summary>Building 🔨 from a CLI ⌨️</summary>

1. Clean the project, ie. removing files associated with prior builds.

```shell
cd /path/to/KegCop
xcodebuild clean
rm -rf DerivedData
```

> Step **2** is not required

2. Build the app using the **release** configuration

```shell
xcodebuild -workspace KegCop.xcworkspace \
-scheme KegCop \
-destination generic/platform=iOS build
```

3. Build an archive of the project

```shell
cd /path/to/git/clone/of/KegCop
xcodebuild -workspace KegCop.xcworkspace \
-scheme KegCop \
-sdk iphoneos \
archive -archivePath $PWD/DerivedData/KegCop.xcarchive
```

4. Build an **ipa** from the **xcarchive**

```shell
xcodebuild -exportArchive \
-archivePath $PWD/DerivedData/KegCop.xcarchive \
-exportOptionsPlist $PWD/Resources/exportOptions.plist \
-exportPath $PWD/DerivedData
```

The **KegCop.ipa** will be located within the **DerivedData** directory of the project root.

> Mobile provisioning profiles are located in the below location

```shell
$HOME/Library/MobileDevice/Provisioning Profiles/
```

</details>

<a id="how-it-works"></a>

## How it works

An iPod Touch 5G communicates with a BLuno microcontroller via Bluetooth 4.0 Low Energy, which interfaces with a flowmeter and a solenoid cut off valve.<br />
[![Wilson demos KegCop](http://img.youtube.com/vi/1a6hxUb3zfU/0.jpg)](http://www.youtube.com/watch?v=1a6hxUb3zfU)

- KegCop demo video 👆
- [YouTube - KegCop _How it works_](https://www.youtube.com/watch?v=tNWhGGUwZjg)

<a id="hardware"></a>

### Hardware

<a id="hardware-ios-device"></a>

#### iOS device

Presently the current iOS device I have running KegCop is an **iPod Touch 5G A1421**

##### iOS device **troubleshooting**

If iOS device is stuck at Apple logo, more than likely the device will need to be restored from DFU mode.

Some useful tools for getting an iOS device into DFU mode

- [dr.fone](https://drfone.wondershare.com/ios-system-recovery.html)
- [reiboot](https://www.any-data-recovery.com/)

> Both of the above mentioned apps will not restore an iOS device unless purchased, but are still useful for getting the device into DFU mode.

- [Bluno](http://www.dfrobot.com/index.php?route=product/product&search=BLUNO&description=true&product_id=1044)
- [SF800](http://www.swissflow.com/sf800.html)
- [SF800 _kegboard coaster wiring_](https://lh5.googleusercontent.com/SfxhqiV3Ily-oVudYUQGZhOiZYXb8e5Ma9xdrprsTjZZ0p7UpAPrXiYv2U1lrrwLlJJjNthkhizFUPDUz1ovmNXUj9lN3SOe2e2nH3v6qwKODVxINtI)
- [Kegboard DIY Assembly Guide](https://www.kegbot.org/docs/kegboard-assembly/)
- [Kegboard Shield OSH Park](https://oshpark.com/shared_projects/0jp07k0y)

<a id="fittings-for-wiring-a-flow-meter"></a>

#### Fittings for wiring a flow meter

- [John Guest Male Connector BSPT - 3/8 x 1/4 BSPT](https://www.freshwatersystems.com/p-2341-john-guest-male-connector-bspt-38-x-14-bspt.aspx)
- [John Guest Female Adapter NPTF - 3/8 x 1/4 NPTF](https://www.freshwatersystems.com/p-2508-john-guest-female-adapter-nptf-38-x-14-nptf.aspx)
- McMaster-Carr. P/N 7876K14
- [solenoid cut off valve](https://www.mcmaster.com/#7876k28/)
- 12VDC and and it uses ~ 1A
- [Kegboard shield](https://oshpark.com/shared_projects/0jp07k0y)
- [Kegboard coaster](https://oshpark.com/shared_projects/pQYAw4Fq)

<a id="working-with-usb"></a>

## Working with USB

- A USB port provides ~ 5V _Volts_ and 500 mA milliAmps to a port, regardless of whether the port is USB 1.1 or USB 2.0

<a id="useful-links"></a>

## Useful Links

- [**paletton.com**](http://paletton.com/#uid=11q0u0klIw0bVNVO5rIqhtBKqcz)

<a id="commercial-solutions"></a>

### Commercial Solutions

- [pourtab](https://www.tabology.com/self-serve-systems/pourtab)

<a id="useful-links-friends-of-kegcop"></a>

### Friends of KegCop

- [brewskey.com/](https://brewskey.com/)
- [GitHub - kegcopr](https://github.com/ipatch/kegcopr)
- [GitHub - RaspberryPints](https://github.com/RaspberryPints/RaspberryPints)

<a id="useful-links-survey"></a>

### Survey

- [Google survey - smart kegging](https://docs.google.com/forms/d/e/1FAIpQLSeBmSriIJJjWXZ5PIyaSrT97ANjI8G2e30hBbDs-IESMP_txg/viewform)
- [builditwith.me - Keg Cop R (Pink Dolphin)](https://builditwith.me/ideas/2745)
- [homebrewtalk.com - Viva la Keg Cop R](https://www.homebrewtalk.com/forum/threads/viva-la-keg-cop-r.626401/#post-7973182)
- [KickStarter - Kegbot](https://www.kickstarter.com/projects/1275337514/kegbot-internet-beer-kegerator)

<a id="useful-links-gallery"></a>

### Gallery

- [kegbot - Geoff Culp](https://plus.google.com/photos/115760400814871236265/albums/5394711436651802865/5738149282723823026?banner=pwa)
- [imgur - kegboard case prototype](https://imgur.com/a/M04Lc)

<a id="useful-links-bluno"></a>

### Bluno

- [Official Bluno site](https://www.dfrobot.com/product-1044.html#.Ur0Tj_Yu5US)
- [Official Bluno wiki](https://www.dfrobot.com/wiki/index.php/Bluno_SKU:DFR0267#Get_start_with_the_BLUNO)

<a id="todos"></a>

## TODOs
