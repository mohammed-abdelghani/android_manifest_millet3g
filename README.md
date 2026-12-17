<!-- SPDX-License-Identifier: Apache-2.0 -->

# android_manifest_millet3g

<a id="english"></a>
## English

Generic repo manifest for the Samsung Galaxy Tab 4 8.0 3G (millet3g).

[العربية](#arabic)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Overview

This repository contains the `repo`-tool manifest for an Android source tree for `millet3g` (SM-T331). `default.xml` includes the AOSP platform manifest (`android11-release`) and the hardware-support dependencies from the LineageOS mirrors, then pulls the millet3g device trees, kernel, and vendor repositories from `github.com/mohammed-abdelghani` on their `main` branches via `snippets/millet3g.xml`.

ROM-specific manifests (e.g. Evolution X on branch `evox-10`) live on their own branches and are not part of `main`.

## Status and verification scope

- Verified in this repository: all XML files parse cleanly (`python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse(...)'`).
- Not verified: `repo init`/`repo sync` (the `repo` tool is not installed on the documentation machine), and any build. No hardware was attached.

## Features

- AOSP platform sources via the `aosp-manifest` remote (`android11-release`).
- Hardware support dependencies (`msm8226-common`, `qcom-common`, `hardware/samsung`, `timekeep`) pinned to `lineage-17.1`.
- millet3g device set on `main` branches: device trees, kernel, and vendor repositories.

See [docs/01-architecture.md](docs/01-architecture.md) for the manifest structure.

## Architecture

```mermaid
flowchart LR
    RI["repo init -u this manifest -b main"] --> ST["synced source tree<br/>(AOSP + device set)"]
    ST --> LG["lunch millet3g"]
    LG --> D["device/samsung/millet3g*"]
    LG --> K["kernel"]
    LG --> V["vendor/samsung/millet3g*"]
```

## Devices

| Device (codename / model) | SoC | Architecture | DTS file (kernel repo) | defconfig (kernel repo) | UART / console | Storage | Build verified | Runtime verified | Hardware status |
| ------------------------------ | -------------------- | ------------ | ------------------------------------------------------- | ------------------------------------------ | ------------------------- | ------------ | -------------- | ---------------- | ---------------------- |
| millet3g / SM-T331 (Tab 4 8.0 3G) | Qualcomm Snapdragon 400 (MSM8226) | ARM          | `arch/arm/boot/dts/msm8226/msm8226-sec-millet3geur-r02.dts` (SKU variants r02–r06) | `arch/arm/configs/millet3g_defconfig` | Not documented | eMMC | No — sync not run | No | Not tested |

## Getting started

```bash
repo init -u https://github.com/mohammed-abdelghani/android_manifest_millet3g.git -b main
repo sync
```

Then place the synced tree's device repos and build the `millet3g` target per the [Android source build documentation](https://source.android.com/docs/setup/build/building). Vendor blobs ship in `vendor/samsung/millet3g*`; re-extraction from SM-T331 stock firmware is recommended to confirm hashes.

## Repository layout

```
android_manifest_millet3g/
├── default.xml              # generic manifest: AOSP + hw deps + millet3g include
├── snippets/
│   └── millet3g.xml         # millet3g device set on main branches
├── docs/                    # project documentation
└── scripts/                 # repository tooling (check-docs.sh)
```

## Customizing the manifest

Edit `default.xml` for platform-level changes and `snippets/millet3g.xml` for the device set. Keep device projects on their `main` branches unless a ROM-specific branch is intended.

## Known limitations

- Whether the resulting tree builds a bootable image for `millet3g` is unverified; the device trees derive from the LineageOS msm8226 port.
- SIM/telephony may need additional RIL work (known upstream millet3g issue).

## Safety and disclaimer

`repo sync` only writes inside the destination directory; it does not touch device hardware. Building and flashing images does — follow the warnings in the device repositories' documentation.

## Documentation index

| Document | Description |
| -------- | ----------- |
| [docs/01-architecture.md](docs/01-architecture.md) | Manifest structure: remotes, revisions, snippets, and the millet3g project set |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute changes and submit patches |
| [SECURITY.md](SECURITY.md) | How to report security issues |

## Contributing and security reporting

Contributions are submitted as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_manifest_millet3g`). See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

The manifest XML files carry no license headers; this documentation is provided under Apache-2.0, consistent with the upstream Android manifest convention. The projects listed in the manifest carry their own licenses.

## Credits

AOSP for the platform manifest; LineageOS for the hardware-support mirrors; the millet3g device repositories for the device-specific projects.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

ملف manifest عام لـ `repo` لـ Samsung Galaxy Tab 4 8.0 3G (‏millet3g‏).

[English](#english)

## نظرة عامة

يحتوي هذا المستودع على ملف manifest لأداة `repo` لشجرة مصدر Android لـ `millet3g` (‏SM-T331). يُلحق `default.xml` ملف manifest الخاص بـ AOSP ‏(‏`android11-release`)‏ وتبعيات دعم العتاد من مرايا LineageOS، ثم يسحب أشجار أجهزة millet3g ومستودع النواة ومستودعات المورد من `github.com/mohammed-abdelghani` على فروع `main` عبر `snippets/millet3g.xml`.

ملفات الـ manifest الخاصة بالرومات (مثل Evolution X على فرع `evox-10`) توجد على فروعها الخاصة وليست جزءًا من `main`.

## حالة المشروع ونطاق التحقق

- تم التحقق في هذا المستودع: أن ملفات XML تُحلَّل بنجاح (`python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse(...)'`).
- لم يتم التحقق من: `repo init`/`repo sync` (‏أداة `repo` غير مثبتة على جهاز التوثيق)، وأي بناء. لم يُوصَل عتاد.

## المزايا

- مصادر منصة AOSP عبر الجهاز `aosp-manifest` ‏(‏`android11-release`)‏.
- تبعيات دعم العتاد ‏(`msm8226-common`، `qcom-common`، `hardware/samsung`، `timekeep`) مثبتة على `lineage-17.1`.
- مجموعة أجهزة millet3g على فروع `main`: أشجار الأجهزة والنواة ومستودعات المورد.

راجع [docs/01-architecture.md](docs/01-architecture.md) لهيكل الـ manifest.

## المعمارية

```
+------------------+     +---------------------+     +----------------------+
|  repo init -u    | --> |  synced source tree | --> |  lunch millet3g      |
|  this manifest   |     |  (AOSP + device set)|     |                      |
|  -b main         |     |                     |     |                      |
+------------------+     +---------------------+     +----------+-----------+
                                                                |
                          +-------------------------------------+-------------------------------------+
                          |                                     |                                     |
                  +-------v--------+                    +-------v--------+                    +-------v--------+
                  | device/samsung |                    | kernel         |                    | vendor/samsung |
                  | /millet3g*     |                    |                |                    | /millet3g*     |
                  +----------------+                    +----------------+                    +----------------+
```

يقع هذا المستودع في طبقة مزامنة المستودعات من عملية البناء: فهو يصف مصدر Android وكيف تُجلب المشاريع. ولا يحتوي على شيفرة جهاز أو نواة.

## الأجهزة

| الجهاز (الاسم الرمزي / الطراز) | المعالج | المعمارية | ملف DTS (مستودع النواة) | defconfig (مستودع النواة) | UART / وحدة التحكم | التخزين | التحقق من البناء | التحقق من التشغيل | حالة العتاد الفعلي |
| ------------------------------ | ------ | --------- | ---------------------- | ------------------------ | ------------------ | ------- | ---------------- | ----------------- | ----------------- |
| millet3g / SM-T331 (‏Tab 4 8.0 3G) | Qualcomm Snapdragon 400 (MSM8226) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-millet3geur-r02.dts` (‏متغيرات SKU‏ من r02 إلى r06) | `arch/arm/configs/millet3g_defconfig` | غير موثّق | eMMC | لا — المزامنة لم تُنفَّذ | لا | لم يُختبر |

## البدء السريع

```bash
repo init -u https://github.com/mohammed-abdelghani/android_manifest_millet3g.git -b main
repo sync
```

ثم ضع أشجار الجهاز في الشجرة المتزامَنة وابنِ هدف `millet3g` وفق [وثائق بناء مصدر أندرويد](https://source.android.com/docs/setup/build/building). تأتي الـ blobs في `vendor/samsung/millet3g*`؛ ويُنصح بإعادة استخراجها من firmware ستوك لـ SM-T331 لتأكيد البصمات.

## هيكل المستودع

```
android_manifest_millet3g/
├── default.xml              # manifest عام: ‏AOSP + تبعيات العتاد + تضمين millet3g
├── snippets/
│   └── millet3g.xml         # مجموعة أجهزة millet3g على فروع main
├── docs/                    # وثائق المشروع
└── scripts/                 # أدوات المستودع (‏check-docs.sh)
```

## تخصيص الـ manifest

عدّل `default.xml` لتغييرات مستوى المنصة و`snippets/millet3g.xml` لمجموعة الأجهزة. أبقِ مشاريع الجهاز على فروع `main` ما لم يكن فرع خاص بروم مقصودًا.

## القيود المعروفة

- ما إذا كانت الشجرة الناتجة تبني صورة قابلة للإقلاع لـ `millet3g` غير متحقق منه؛ فأشجار الأجهزة مشتقة من بورت LineageOS لـ msm8226.
- قد تحتاج SIM/الهاتف إلى عمل RIL إضافي (مشكلة upstream معروفة على millet3g).

## السلامة وإخلاء المسؤولية

`repo sync` يكتب فقط داخل مجلد الوجهة؛ ولا يمس عتاد الجهاز. أما البناء والفلاش فيعدّلان — اتبع تحذيرات وثائق مستودعات الجهاز.

## فهرس الوثائق

| الوثيقة | الوصف |
| ------- | ----- |
| [docs/01-architecture.md](docs/01-architecture.md) | هيكل الـ manifest: الأجهزة والمراجعات والمقتطفات ومجموعة millet3g |
| [CONTRIBUTING.md](CONTRIBUTING.md) | كيفية المساهمة وإرسال التصحيحات |
| [SECURITY.md](SECURITY.md) | كيفية الإبلاغ عن الثغرات الأمنية |

## المساهمة والإبلاغ الأمني

تُقدَّم المساهمات كطلبات سحب (pull requests) إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_manifest_millet3g`). راجع [CONTRIBUTING.md](CONTRIBUTING.md) و[SECURITY.md](SECURITY.md).

## الترخيص

ملفات manifest XML لا تحمل ترويسات ترخيص؛ وتُقدَّم هذه الوثائق بموجب Apache-2.0 بما يتسق مع اصطلاح manifest أندرويد في المنبع. تحمل المشاريع المدرجة في الـ manifest تراخيصها الخاصة.

## الاعتمادات

AOSP لهيكل manifest المنصة؛ وLineageOS لمرايا دعم العتاد؛ ومستودعات أجهزة millet3g للمشاريع الخاصة بالجهاز.

</div>
