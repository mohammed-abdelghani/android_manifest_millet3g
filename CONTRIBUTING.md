<!-- SPDX-License-Identifier: Apache-2.0 -->

# Contributing — android_manifest_millet3g

<a id="english"></a>
## English

## How to contribute

Submit changes as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_manifest_millet3g`), targeting `evox-10`.

## Change guidelines

- Keep `default.xml` well-formed XML; verify with `python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse("default.xml")'` (and the same for each file under `snippets/`).
- Project entries need `path`, `name`, and where applicable `remote`, `revision`, `groups`, `clone-depth`, `copyfile`/`linkfile` children.
- The millet3g section lives in `snippets/millet3g.xml`, included last; keep device-tree/kernel/vendor entries together.
- Do not pin projects to untested revisions; prefer upstream Evolution X/AOSP branches.

## Commit style

Follow the existing history: short imperative subjects such as `manifest: generic millet3g device set`.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## كيفية المساهمة

قدّم التغييرات كطلبات سحب إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_manifest_millet3g`) مستهدفًا `main` (أو فرع الروم المعني).

## إرشادات التغيير

- حافظ على أن `default.xml` ملف XML سليم البنية؛ تحقق عبر `python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse("default.xml")'` (‏والأمر نفسه لكل ملف تحت `snippets/`).
- تحتاج مدخلات المشاريع إلى `path` و`name` وحيثما ينطبق `remote` و`revision` و`groups` و`clone-depth` وعناصر `copyfile`/`linkfile` الفرعية.
- يوجد قسم millet3g في `snippets/millet3g.xml` المُضمَّن أخيرًا؛ أبقِ مدخلات شجرة الجهاز/النواة/المورد معًا.
- لا تثبّت المشاريع على مراجعات غير مختبرة؛ فضّل فروع AOSP/LineageOS المنبعية المثبتة.

## أسلوب الالتزامات

اتبع السجل الحالي: عناوين أمرية قصيرة مثل `manifest: generic millet3g device set`.

</div>
