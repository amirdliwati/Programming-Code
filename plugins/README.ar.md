[README](README.md) · **Arabic**

# Codex Toolkit

إضافة لـ Codex بتجمع 128 مهارة للبرمجة والتصميم وتحليل البيانات والمستندات والإنتاج الإبداعي. معها إعدادات 7 خوادم MCP بتشتغل على جهازك.

## التثبيت من GitHub

من الطرفية على جهازك، استخدم نسخة من Codex CLI تدعم أمر `codex plugin` وشغّل الأمرين بالترتيب.

```sh
codex plugin marketplace add amirdliwati/codex-toolkit
codex plugin add codex-toolkit@toolkit-marketplace
```

افتح محادثة جديدة وجرّب تطلب «استخدم مهارة data-visualization لتختار الرسم المناسب لبياناتي». للتحقق من التثبيت شغّل `codex plugin list --marketplace toolkit-marketplace --json` وتأكد إن `installed` و`enabled` قيمتهم `true`.

## خوادم MCP

| الخوادم | المطلوب على جهازك |
| --- | --- |
| Desktop Commander، Chrome DevTools، Playwright، Three.js DevTools، Affinity | Node.js 22.18 أو أحدث من سلسلة 22، مع npm وnpx |
| Comfy MCP | uv وفيه أمر uvx، وبيئة ComfyUI للمهام اللي بتحتاجها |
| Blender MCP | uv وGit، وBlender مع تفعيل الربط حسب تعليمات خادم Blender |

الإضافة بتضمّ إعدادات التشغيل. عند تشغيل الخوادم لأول مرة، بيحتاج npx وuvx اتصال بالإنترنت لتنزيل الحزم. الأدوات اللي بتتحكّم بتطبيق مثل Affinity أو Blender بتحتاج التطبيق والربط الخاص فيه على نفس الجهاز.

[إعدادات الخوادم](plugins/codex-toolkit/.mcp.json) · [مجلد المهارات](plugins/codex-toolkit/skills) · [توثيق إضافات Codex](https://learn.chatgpt.com/docs/plugins)

## التثبيت من نسخة محلية

افتح الطرفية داخل مجلد المستودع اللي فيه هالملف.

```sh
codex plugin marketplace add .
codex plugin add codex-toolkit@toolkit-marketplace
```

### إذا ظهر Filename too long على Windows

بعض ملفات المهارات إلها مسارات طويلة. افتح PowerShell بمجلد مساره قصير وعندك صلاحية تكتب فيه، ونزّل المستودع بهالأوامر.

```powershell
git -c core.longpaths=true clone https://github.com/amirdliwati/codex-toolkit.git ct
Set-Location ct
codex plugin marketplace add .
codex plugin add codex-toolkit@toolkit-marketplace
```

## محتوى الإضافة

ملف تعريف الإضافة موجود في `plugins/codex-toolkit/.codex-plugin/plugin.json`، وفهرس التثبيت في `.agents/plugins/marketplace.json`. لكل مهارة مجلد فيه تعليماتها وملفاتها المساعدة. ملفات الترخيص والإشعارات المرفقة موجودة داخل مجلدات المهارات المعنية.
