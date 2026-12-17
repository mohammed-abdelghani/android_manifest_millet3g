<!-- SPDX-License-Identifier: Apache-2.0 -->

# Manifest structure — android_manifest_millet3g

<a id="english"></a>
## English

This document describes the generic `main`-branch manifest. The `evox-10` branch carries the Evolution X-specific manifest instead.

## Remotes (`default.xml`)

| Remote | Fetch URL | Purpose |
| ------ | --------- | ------- |
| `aosp-manifest` | `https://android.googlesource.com/platform/manifest` | AOSP platform manifest, included at `refs/heads/android11-release` |
| `github` | `https://github.com/` | Default remote for all projects |
| `device-mirrors` | `https://github.com/` | Hardware-support dependencies hosted on LineageOS mirrors |

The `<default>` element sets `revision="refs/heads/main"`, `remote="github"`, `sync-c="true"`, `sync-j="4"` — device projects without an explicit revision resolve to their `main` branch.

## Includes

- `<include name="default.xml" remote="aosp-manifest" revision="refs/heads/android11-release" />` merges the AOSP platform sources.
- `<include name="snippets/millet3g.xml" />` merges the millet3g device set.

## Hardware dependencies (inlined in `default.xml`)

| Path | Repository | Source |
| ---- | ---------- | ------ |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | LineageOS GitHub mirror, pinned `lineage-17.1` |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | LineageOS GitHub mirror, pinned `lineage-17.1` |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | LineageOS GitHub mirror, pinned `lineage-17.1` |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | LineageOS GitHub mirror, pinned `lineage-17.1` (IR/bluetooth protocol library used by the device trees) |

## millet3g section (`snippets/millet3g.xml`)

| Path | Repository | Source |
| ---- | ---------- | ------ |
| `device/samsung/millet3g` | `mohammed-abdelghani/android_device_samsung_millet3g` | this project's fork, `main` |
| `device/samsung/millet3g-common` | `mohammed-abdelghani/android_device_samsung_millet3g-common` | this project's fork, `main` |
| `kernel` | `mohammed-abdelghani/android_kernel_samsung_millet3g` | this project's fork, `main` |
| `vendor/samsung/millet3g` | `mohammed-abdelghani/android_vendor_samsung_millet3g` | this project's fork, `main` |
| `vendor/samsung/millet3g-common` | `mohammed-abdelghani/android_vendor_samsung_millet3g-common` | this project's fork, `main` |

## Sync behavior

`repo init -u <this repo> -b main` checks out every project at the manifest's resolved revisions; `repo sync -j4` (per `sync-j`) fetches them. Device projects track their `main` branches.

## Verification performed

All XML files were parsed successfully with `python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse(...)'`. `repo init`/`repo sync` and any build were not executed on the documentation machine.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

تصف هذه الوثيقة الـ manifest العام على فرع `main`. أما فرع `evox-10` فيحمل الـ manifest الخاص بـ Evolution X.

## الأجهزة البعيدة (`default.xml`)

| الجهاز البعيد | عنوان الجلب | الغرض |
| ------------- | ----------- | ----- |
| `aosp-manifest` | `https://android.googlesource.com/platform/manifest` | ‏manifest منصة AOSP، مُضمَّن عند `refs/heads/android11-release` |
| `github` | `https://github.com/` | الجهاز الافتراضي لجميع المشاريع |
| `device-mirrors` | `https://github.com/` | تبعيات دعم العتاد المستضافة على مرايا LineageOS |

يضبط عنصر `<default>` القيمة `revision="refs/heads/main"` و`remote="github"` و`sync-c="true"` و`sync-j="4"` — فتُحلّ مشاريع الجهاز بلا مراجعة صريحة إلى فرع `main` الخاص بها.

## التضمينات

- `<include name="default.xml" remote="aosp-manifest" revision="refs/heads/android11-release" />` يدمج مصادر منصة AOSP.
- `<include name="snippets/millet3g.xml" />` يدمج مجموعة أجهزة millet3g.

## تبعيات العتاد (مضمّنة في `default.xml`)

| المسار | المستودع | المصدر |
| ------ | -------- | ------ |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | مرآة LineageOS على GitHub، مثبتة على `lineage-17.1` |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | مرآة LineageOS على GitHub، مثبتة على `lineage-17.1` |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | مرآة LineageOS على GitHub، مثبتة على `lineage-17.1` |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | مرآة LineageOS على GitHub، مثبتة على `lineage-17.1` (‏مكتبة بروتوكول IR/بلوتوث تستخدمها أشجار الأجهزة) |

## قسم millet3g ‏(`snippets/millet3g.xml`)

| المسار | المستودع | المصدر |
| ------ | -------- | ------ |
| `device/samsung/millet3g` | `mohammed-abdelghani/android_device_samsung_millet3g` | فرع هذا المشروع، `main` |
| `device/samsung/millet3g-common` | `mohammed-abdelghani/android_device_samsung_millet3g-common` | فرع هذا المشروع، `main` |
| `kernel` | `mohammed-abdelghani/android_kernel_samsung_millet3g` | فرع هذا المشروع، `main` |
| `vendor/samsung/millet3g` | `mohammed-abdelghani/android_vendor_samsung_millet3g` | فرع هذا المشروع، `main` |
| `vendor/samsung/millet3g-common` | `mohammed-abdelghani/android_vendor_samsung_millet3g-common` | فرع هذا المشروع، `main` |

## سلوك المزامنة

`repo init -u <هذا المستودع> -b main` يخرج كل مشروع عند المراجعات المحلولة في الـ manifest؛ ويجلبها `repo sync -j4` (‏وفق `sync-j`). وتتتبع مشاريع الجهاز فروع `main` الخاصة بها.

## التحقق المنفَّذ

حُلّلت جميع ملفات XML بنجاح عبر `python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse(...)'`. لم يُنفَّذ `repo init`/`repo sync` ولا أي بناء على جهاز التوثيق.

</div>
