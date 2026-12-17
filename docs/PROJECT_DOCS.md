# التوثيق التقني الكامل — مشروع AFC Maps (دليل مندوب الشركة العربية للأغذية)

**الغرض من هذه الوثيقة**: مرجع شامل يُسلَّم لوكيل ذكاء اصطناعي (أو مطوّر جديد) ليتمكن من فهم المشروع وتعديله وتطويره دون شرح إضافي.
**آخر تحديث**: 2026-12-17 · إصدار التطبيق الحالي: **1.4.2 (versionCode 13)**

---

## 1. نظرة عامة

تطبيق ميداني لمندوبي مبيعات شركة توزيع مواد غذائية في حلب/إدلب. يعرض خريطة أوفلاين عليها محلات الزبائن وحدود المناطق، مع بحث وفلترة ومسارات زيارات المندوبين، وإجراءات ميدانية (تحديث موقع، ملاحظة، تعديل اسم، إلغاء نهائي، تسجيل محل جديد) تصل إلى لوحة تحكم ويب. يعمل التطبيق **كاملاً بدون إنترنت** بعد المزامنة الأولى، وتُرسل الإجراءات الميدانية تلقائياً عند توفر الاتصال.

### المكونات الثلاثة

| المكوّن | التقنية | المجلد | يعمل على |
|---|---|---|---|
| الخادم (Backend) | Node.js + Express + `node:sqlite` | `server/` | VPS على `/opt/afc_maps/server` |
| لوحة التحكم (Admin) | React 18 + Vite 5 + Leaflet | `admin/` | تُبنى وتُقدَّم من الخادم |
| تطبيق أندرويد | Kotlin + osmdroid + Room | `android/` | APK يوزَّع برابط مباشر |

- **النطاق الجغرافي**: حلب وريفها + إدلب.
- **اللغة**: عربية بالكامل، RTL في التطبيق واللوحة.
- **المشروع القديم على نفس السيرفر يجب ألا يتأثر**: الجذر `https://afcaleppo.duckdns.org/` مشروع آخر؛ مشروعنا تحت `/afc_maps` فقط.

---

## 2. بنية المستودع

```
├── .tools/ssh/            أدوات نشر SSH (sshrun.mjs, upload-chunks.mjs, upload-small.mjs)
├── .tools/jdk-21.0.12.1+1 JDK محلي لبناء الأندرويد
├── admin/                 لوحة التحكم (React/Vite)
├── android/               تطبيق أندرويد (Gradle/Kotlin)
├── data/                  ملفات مصدرية قديمة (KMZ)
├── docs/                  SPEC.md (توصيف أولي قديم), TECH_DESIGN.md (تصميم أولي), PROJECT_DOCS.md (هذه الوثيقة)
└── server/                الخادم + data.sqlite + tiles/offline.sqlite
```

> ملاحظة: `docs/SPEC.md` و `docs/TECH_DESIGN.md` تصفان التصميم الأولي قبل التنفيذ ولا تشملان الميزات اللاحقة (الاستيراد الثلاثي، الزيارات، الصلاحيات، التقارير، المسارات، التحديثات الميدانية) — هذه الوثيقة هي المرجع المحدَّث.

---

## 3. الخادم (`server/`)

### 3.1 التقنيات والتشغيل

- Node.js **>= 22.5.0** إلزامي (يعتمد `node:sqlite` المدمج و `fetch`). على السيرفر node الافتراضي `/usr/bin/node` هو v20 **ولا يعمل** — الخدمة تستخدم `/opt/node22/bin/node`.
- `"type": "module"` (ESM). الحزم: `express ^4.21.2`, `jsonwebtoken ^9.0.2`, `multer ^1.4.5-lts.1`, `adm-zip ^0.5.16`, `fast-xml-parser ^4.5.1`. لا يوجد bcrypt (يستخدم `crypto.scryptSync`).
- أوامر: `npm start` (= `node src/index.js`)، `npm run seed` (تهيئة أولى قديمة)، `npm run tilegen` (توليد حزمة البلاطات).
- متغيرات البيئة: `PORT` (افتراضي 3000)، `DB_PATH` (افتراضي `server/data.sqlite`)، `JWT_SECRET` (وإلا يُولَّد عشوائياً ويُخزَّن في جدول meta)، `OSRM_URL` (افتراضي `http://127.0.0.1:5100`).
- حد body: 5MB JSON؛ رفع ملفات الاستيراد 30MB (multer في الذاكرة).
- **لا يوجد base path في الخادم** — كل المسارات على الجذر `/api/...`؛ بادئة `/afc_maps` يزيلها الـ reverse proxy (nginx) على السيرفر.

### 3.2 ملفات `server/src`

| الملف | الغرض |
|---|---|
| `index.js` | نقطة الدخول: Express، ربط الراوترات، تقديم `admin/dist` ثابتاً + SPA fallback |
| `db.js` | فتح SQLite، إنشاء الجداول، الترحيلات، `getDataVersion/bumpDataVersion/getMeta/setMeta/withTransaction` |
| `auth.js` | scrypt لكلمات المرور، توقيع/تحقق JWT، وسيطا `authRequired` و`adminRequired` |
| `permissions.js` | `DEFAULT_PERMISSIONS` و`resolvePermissions` (دمج JSON المخزَّن مع الافتراضي) |
| `kmz.js` | تحليل KMZ: `parseDistrictsKmz` (بنية Borders / District Names / placemark) + `normalizeName` للتطبيع العربي. (`parseKmz` القديمة يستخدمها seed فقط) |
| `xlsx.js` | تحليل Excel يدوياً (AdmZip + fast-xml-parser بلا مكتبة xlsx): `parseCustomersXlsx`, `parseRoutesXlsx` |
| `importer.js` | `assignRegionsByName`: تعيين كل محل لمنطقة بالاسم من عمود المنطقة |
| `tilegen.js` | توليد `tiles/offline.sqlite` (بلاطات OSM بصيغة osmdroid) |
| `seed.js` | تهيئة أولية (admin افتراضي + استيراد KMZ قديم البنية) — مسار قديم، الاستيراد الفعلي عبر اللوحة |
| `routes/data.js` | واجهات التطبيق: snapshot + submissions + updates |
| `routes/admin.js` | كل واجهات لوحة الإدارة |
| `routes/tiles.js` | تنزيل حزمة الخرائط الأوفلاين ومعلوماتها |
| `routes/route.js` | proxy لمحرك OSRM المحلي (رسم المسار) |

### 3.3 مخطط قاعدة البيانات (`server/data.sqlite`)

```sql
users        (id PK, name, username UNIQUE, password_hash, role 'admin'|'rep',
              active, created_at, permissions TEXT JSON -- NULL = كل الصلاحيات)
regions      (id PK, name UNIQUE)              -- أسماء مناطق فقط، بلا هندسة
polygons     (id PK, name, color, polygon TEXT JSON [[lat,lng],...], label_lat, label_lng)
stores       (id PK, name, owner_name, phone, lat, lng, region_id FK,
              notes, code INTEGER, address, account_type, status,
              map_show DEFAULT 1, category, shop_class, manager_name,
              governate, whatsapp)             -- فهارس: region_id, code
visits       (id PK, store_id FK CASCADE, rep_name, invoice_type, visit_day)
landmarks    (id PK, name, lat, lng)           -- نقاط علام من KMZ
store_submissions (id PK, store_name, lat, lng, user_id FK, created_at,
              archived DEFAULT 0, action_at)   -- محلات جديدة مسجلة ميدانياً
store_updates     (id PK, store_id, store_name, new_lat, new_lng, note,
              user_id FK, created_at, archived DEFAULT 0, new_name,
              cancel DEFAULT 0, action_at, code INTEGER)
meta         (key PK, value)                   -- data_version, jwt_secret
```

- `data_version`: عداد يتزايد عند كل تغيير بيانات؛ التطبيق يقارنه ليعرف أن عليه إعادة المزامنة.
- حزمة البلاطات `server/tiles/offline.sqlite` ملف منفصل بصيغة osmdroid: `tiles(key PK, provider, tile BLOB, expires)` + `meta(bbox, zooms, generated_at)`.

### 3.4 المصادقة

- `POST /api/auth/login {username, password}` → `{token, user:{id,name,role,permissions}}`
- `GET /api/auth/me` (JWT) → بيانات المستخدم والصلاحيات.
- كلمة المرور: `scryptSync` مع salt عشوائي، التخزين `salt:hash` hex، التحقق `timingSafeEqual`.
- JWT: `{sub, role}` بانتهاء **180 يوماً**؛ السر من `JWT_SECRET` أو meta.
- `authRequired` يرفض غير الفعّالين؛ `adminRequired` يتطلب `role==='admin'`.

### 3.5 واجهات API الكاملة

**عامة**: `GET /api/health` → `{ok:true}`

**واجهات التطبيق — `/api/data` (JWT):**

| Method | Path | الطلب | الاستجابة |
|---|---|---|---|
| GET | `/snapshot` | — | `{version, regions[], polygons[], stores[], visits[], landmarks[]}` — فقط stores بـ `map_show=1` والزيارات المرتبطة بها |
| POST | `/submissions` | `{name, lat, lng, actionAt?}` (ميلي ثانية) | 201 `{id}` |
| POST | `/updates` | `{storeId?, storeName, code?, lat?, lng?, note?, newName?, cancel?, actionAt?}` — storeName + واحد على الأقل من الباقي | 201 `{id}` |

**لوحة الإدارة — `/api/admin` (JWT + admin):**

- Users: `GET/POST /users` · `PUT/DELETE /users/:id` · `POST /users/:id/reset-password` (لا يمكن حذف نفسك)
- Regions: `GET /regions` (أسماء + storeCount)
- Polygons: `GET/POST /polygons` · `PUT/DELETE /polygons/:id`
- Stores: `GET /stores` (فلترة + صفحات) · `GET /stores/filter-options` · `GET /stores/export` (CSV بـ UTF-8 BOM) · `GET/POST /stores` · `PUT/DELETE /stores/:id` · `POST /stores/bulk-update {ids? | allFiltered+filters, set}`
- Visits: `POST /stores/:id/visits` · `PUT/DELETE /visits/:id`
- Reports: `GET /reports/dimensions` · `GET /reports/pivot?rows=&cols=&metric=stores|visits`
- Submissions: `GET /submissions?archived=0|1` · `POST /submissions/:id/archive`
- Updates: `GET /updates?archived=0|1` · `POST /updates/:id/archive`
- Import: `POST /import/files` (multipart: `kmz`, `customers`, `routes` — الثلاثة إلزامية) → معاينة `{importId, stats, ...}` تنتهي خلال 10 دقائق · `POST /import/confirm {importId}`

فلاتر `GET /stores` (query): `q, code, name, address, managerName, phone, regionId, governate, category, shopClass, accountType, status, mapShow, hasCoords, hasVisits, repName, visitDay` + `page, pageSize` (10..500 أو `all`). القيم المتعددة بفواصل؛ `__empty__` = حقل فارغ؛ **عند تحديد repName + visitDay معاً يجب أن يطابقا سجل الزيارة نفسه** (EXISTS واحد).

**البلاطات — `/api/tiles` (JWT):** `GET /info` → `{available,size,bbox,zooms}` · `GET /package` → ملف SQLite.

**المسار — `/api/route` (JWT):** `GET /?from=lng,lat&to=lng,lat` → proxy لـ OSRM → `{distance(متر), duration(ثانية), points:[[lng,lat]]}`؛ 503 إن تعذر OSRM.

### 3.6 تدفق الاستيراد (ثلاثة ملفات)

الأدمن يرفع من صفحة «استيراد البيانات»:

1. **KMZ** (من Google Earth): مجلد `Borders` (مضلعات الحدود)، `District Names` (نقاط تسمية)، `placemark` (معالم). المطابقة بالاسم بعد التطبيع العربي (`normalizeName`: أإآٱ→ا، ى→ي، ؤ→و، ئ→ي).
2. **Excel الزبائن** `Qry_Upload_Guid_Customers`: الأعمدة `A:code, B:name, C:accountType, D:status, E:mapShow('1' فقط=نعم), F:category, G:shopClass, H:managerName, I:governate, J:district, K:address, L:phone, M:whatsapp, N:lat, O:lng`. الإحداثيات بصيغة **DMS** (`36°12'26.93"N`) تُحوَّل لعشري.
3. **Excel المسارات** `Qry_Upload_Guide_Routes`: `A:code, B:repName, C:invoiceType, D:visitDay`.

**قواعد حاسمة:**
- التأكيد **يستبدل كل البيانات** (visits, stores, regions, polygons, landmarks) داخل transaction واحدة — لا يوجد دمج.
- المناطق تُشتق من عمود المنطقة في ملف الزبائن فقط؛ KMZ يزود polygons و landmarks فقط (**فصل تام**: المناطق للفلترة، المضلعات للعرض).
- الزيارات تُربط بالمحلات عبر **`code`** لا الاسم؛ الزيارات اليتيمة تُسقط وتُحصى `orphanVisits`.
- يُستورَد الجميع بما فيهم cancelled؛ فقط `map_show=1` يظهر في التطبيق.
- بعد النجاح: `bumpDataVersion()`.

### 3.7 التحديثات الميدانية (`store_updates` / `store_submissions`)

أربعة أنواع من `POST /api/data/updates`: تحديث موقع (`lat`+`lng`)، ملاحظة (`note`)، اقتراح اسم (`newName`)، إلغاء نهائي (`cancel=1`).
- `code` يُخزَّن كما أرسله التطبيق (أُضيف v1.4.2) لأن `store_id` قد يبطل بعد إعادة استيراد؛ في العرض `COALESCE(s.code, st.code)` مع fallback باستخراج أول رقم ≥3 خانات من الاسم.
- الأرشفة عبر `archived` (لا حذف فيزيائي).
- `action_at` = وقت الإجراء على الجهاز (قد يسبق المزامنة أوفلاين)؛ `created_at` = وقت وصول الخادم. كلاهما يظهر في اللوحة.

### 3.8 نظام الصلاحيات

يُخزَّن JSON في `users.permissions`؛ `NULL` = كل الصلاحيات. **الخادم لا يفرض الصلاحيات على الطلبات** — تُرسل للتطبيق وهو يطبقها (الإنفاذ الخادمي الوحيد: JWT + admin). المفاتيح (كلها boolean افتراضها `true` ما عدا `reps` = null):

```
reps (null=الكل | مصفوفة أسماء مندوبين لتقييد الرؤية)
canFilterByRep, showPhone, showWhatsapp, showVisits, showCategory,
showShopClass, showGovernate, showAddress, canAddNote, canDrawRoute,
canShareLocation, canUpdateLocation, canUpdateBoth, canRename,
forceRealGps, canAddStore, showServerAddress, canDownloadMaps
```

### 3.9 توليد حزمة البلاطات (`npm run tilegen`)

bbox من stores + polygons بهامش 0.02°؛ المستويات z10–14 لكامل النطاق و z15–17 لمدينة حلب فقط (`CITY_BBOX=[36.13,37.05,36.30,37.28]`)؛ سقف 15000 بلاطة؛ يلتزم بسياسة OSM (User-Agent مخصص، تزامن 2، فاصل 300ms، استئناف). الناتج `server/tiles/offline.sqlite`.

---

## 4. لوحة التحكم (`admin/`)

- React 18 + Vite 5 + react-router-dom 6 + Leaflet 1.9 + leaflet-draw. `vite.config.js`: `base: '/afc_maps/'`، dev على 5173 مع proxy `/api` و`/afc_maps/api` → `localhost:3000`.
- المصادقة: token في `localStorage['admin_token']`؛ كل الطلبات عبر `api.js` بـ `Authorization: Bearer`؛ الجذر الأساسي `import.meta.env.BASE_URL`.
- الصفحات (كلها تحت `/afc_maps/`):

| المسار | الصفحة | أبرز الميزات |
|---|---|---|
| `/login` | تسجيل الدخول | |
| `/` | لوحة المعلومات | عدّادات: مناطق/محلات/مستخدمون |
| `/users` | المستخدمون | إنشاء/تعديل/تعطيل/حذف/إعادة كلمة مرور + **محرر صلاحيات** (18 مفتاحاً + تقييد الرؤية بمندوبين `reps`؛ `null` = كاملة) |
| `/regions` + `/regions/new` + `:id/edit` | المضلعات | قائمة + رسم مضلع على خريطة Leaflet (leaflet-draw معرّب) + لون + نقطة تسمية |
| `/stores` + `/stores/new` + `:id/edit` | الزبائن | انظر أدناه |
| `/reports` | التقارير | pivot + drill-down (أدناه) |
| `/submissions` | المحلات الميدانية | تبويبان: محلات جديدة + تحديثات؛ أرشفة |
| `/import` | استيراد البيانات | رفع 3 ملفات → معاينة إحصاءات → تأكيد استبدال كامل |

**صفحة الزبائن (`/stores`)**: كل الأعمدة (code, name, accountType, status, mapShow, category, shopClass, managerName, governate, region, address, phone, whatsapp, lat, lng, visits, actions) مع إظهار/إخفاء أعمدة (محفوظ في localStorage)، فلتر لكل عمود (نصي أو multi-select مع خيار `(فارغ)`)، تحديد صفوف/كل النتائج + تعديل جماعي، أحجام صفحات 50/100/200/500/الكل، تصدير CSV، زر مسح الفلاتر. `mapShow` checkbox مباشر في الجدول. `q` و`regionId` متزامنان مع URL (للروابط العميقة من التقارير).

**صفحة التقارير (`/reports`)**: pivot بأبعاد من الخادم (`region, governate, status, mapShow, category, shopClass, managerName, accountType, hasCoords, hasVisits, repName, visitDay`) ومقياسين (عدد الزبائن / عدد الزيارات) + 5 قوالب جاهزة + فلاتر multi-select؛ النقر على أي خلية/إجمالي ينقل إلى `/stores` بفلاتر مطابقة (drill-down).

**صفحة المحلات الميدانية (`/submissions`)**: عمود الكود منفصل عن الاسم، Latitude/Longitude بعمودين، المستخدم، **تاريخ الإجراء** و**تاريخ المزامنة**، أرشفة/إلغاء أرشفة.

**تحرير زبون (`StoreEdit`)**: نموذج كامل + خريطة اختيار موقع + دبابيس سياقية لمحلات المنطقة + إدارة زيارات (إضافة/حذف: repName, invoiceType, visitDay).

---

## 5. تطبيق أندرويد (`android/`)

- `applicationId: com.repguide.app` · minSdk 24 · target/compileSdk 35 · versionCode 13 / versionName **1.4.2**
- `BuildConfig.DEFAULT_SERVER_URL = "https://afcaleppo.duckdns.org/afc_maps"`
- الحزم: osmdroid 6.1.20، Room 2.6.1، OkHttp 4.12، Material 1.12.
- `app_name` = «دليل مندوب الشركة العربية للأغذية». الصلاحيات في Manifest: INTERNET, ACCESS_FINE/COARSE_LOCATION؛ `usesCleartextTraffic=true`، `supportsRtl=true`.

### 5.1 ملفات Kotlin (`com.repguide.app`)

`LoginActivity` (دخول) · `MainActivity` (الخريطة: osmdroid، بحث، سبينر مناطق، فلاتر، تأكيد GPS، أوفلاين، مسار) · `MainViewModel` (مزامنة + طابور أوفلاين) · `Permissions.kt` (صلاحيات) · `Prefs.kt` (SharedPreferences: token, server_url, data_version, permissions, rep_filter_multi, day_filter, pins_hidden) · `RegionStoresSheet` (لائحة محلات المنطقة) · `StoreDetailSheet` (بطاقة الزبون والإجراءات) · `StoresOverlay` (رسم الدبابيس على Canvas) · `api/ApiClient` · `data/` (Entities, AppDatabase v8, DataDao).

### 5.2 قاعدة Room (`rep_guide.db`, الإصدار 8، ترحيلات 1→8)

`regions(id,name)` · `polygons(id,name,color,polygonJson,labelLat,labelLng)` · `stores(id,name,ownerName,phone,lat?,lng?,regionId,notes,code?,address,whatsapp,accountType,status,category,shopClass,managerName,governate)` · `visits(id,storeId,repName,invoiceType,visitDay)` · `landmarks` · `pending_submissions(id,name,lat,lng,createdAt)` · `pending_updates(id,storeId?,storeName,code?,lat?,lng?,note?,newName?,cancel,createdAt)`.

### 5.3 الميزات الرئيسية

- **الخريطة**: zoom 10–22 (z20–22 تقريب مكبّر — بلاطات OSM الحقيقية حتى z19)، الافتتاح على زوم **20** عند حلب. الدبابيس: z<13.5 نقاط صغيرة، 13.5–16 دبابيس صغيرة، ≥16 دبابيس كاملة مع اسم + كود. المضلعات بألوانها + تسمياتها. المعالم toggle من القائمة.
- **البحث**: تطبيع عربي، مطابقة بالاسم/الكود/الهاتف، اقتراحات مع اسم المنطقة وشارة «بلا موقع»؛ الاختيار يذهب للمحل ويكبّر z17 ويفتح البطاقة (لا يفلتر البقية).
- **المناطق**: سبينر «كل المناطق» + مناطق؛ الاختيار يفتح `RegionStoresSheet` ببحث داخلي، وزر عائم «محلات المنطقة (N)» يعيد فتحها.
- **فلتر المسارات** (`canFilterByRep`): اختيار مندوبين (محصور بـ `permissions.reps`) + أيام؛ rep+day يطابقان **نفس سجل الزيارة**.
- **رسم المسار**: `GET /api/route` (OSRM driving عبر الخادم) → خط أزرق بحد أبيض + مسافة/مدة.
- **بطاقة الزبون**: كل الحقول مع إخفاء حسب الصلاحيات؛ اتصال (`ACTION_DIAL`)، واتساب (`wa.me`)، مشاركة موقع عبر واتساب (`https://maps.google.com/?q=lat,lng`). ملاحظة معروفة: `rowAccountType` مخفي عمداً (`StoreDetailSheet.kt:108`).
- **الإجراءات** (كلها ترسل `code` مع الطلب): تحديث موقع، ملاحظة، تعديل اسم، إلغاء نهائي، تسجيل محل جديد، تحديد موقع لزبون بلا إحداثيات. تدفق تأكيد GPS: دبوس أزرق على موقع GPS + شريط تأكيد بالأسفل؛ `forceRealGps=true` يمنع التحريك اليدوي، `false` يسمح بتحريك الخريطة.
- **أوفلاين**: طابور `pending_*`؛ الإرسال الفوري وإلا حفظ محلياً؛ `flush` في بداية كل مزامنة (الأقدم أولاً؛ 4xx يُحذف، خطأ شبكة يتوقف ويعاد لاحقاً). `createdAt` على الجهاز = `actionAt` للخادم. الخرائط: `offline.sqlite` في مسار osmdroid الخاص، سلسلة: أرشيف → شبكة → تقريب؛ تنزيل مع تحقق وتبديل ذري.
- **عنوان الخادم**: من القائمة (`showServerAddress`) أو ضغطة مطولة على زر المزامنة.

### 5.4 خريطة الصلاحيات في التطبيق

| المفتاح | يتحكم بـ |
|---|---|
| `reps` | سقف رؤية: فقط زبائن هؤلاء المندوبين + حصر فلتر المسارات بهم |
| `canFilterByRep` | بند «فلتر المسارات» |
| `showPhone` / `showWhatsapp` / `showVisits` / `showCategory` / `showShopClass` / `showGovernate` / `showAddress` | صفوف بطاقة الزبون |
| `canAddNote` / `canDrawRoute` / `canShareLocation` / `canUpdateLocation` / `canUpdateBoth` (إلغاء نهائي) / `canRename` / `canAddStore` | أزرار الإجراءات |
| `showServerAddress` / `canDownloadMaps` | بنود القائمة |
| `forceRealGps` | true = إجبار GPS الحقيقي؛ false = سماح بتحديد يدوي على الخريطة |

غياب المفتاح = مسموح (تساهل مع الخوادم القديمة).

---

## 6. النشر على الـ VPS

- **السيرفر**: `95.133.236.141` (Almalinux 9) · النطاق `afcaleppo.duckdns.org` (SSL مفعّل) · المشروع القديم على الجذر — **يجب ألا يتأثر**.
- **المسارات على السيرفر**: الخادم `/opt/afc_maps/server` (خدمة systemd باسم `afc_maps`، تعمل بـ `/opt/node22/bin/node` لأن `/usr/bin/node` هو v20 بلا node:sqlite) · اللوحة `/opt/afc_maps/admin/dist` · الـ APK `/opt/afc_maps/app-debug.apk` (يُقدَّم من nginx على `https://afcaleppo.duckdns.org/afc_maps/app-debug.apk`، وليس من Express) · OSRM محلي على `127.0.0.1:5100`.
- **أدوات النشر** (تُشغَّل من مجلد `.tools/ssh` مع `export MSYS_NO_PATHCONV=1`): `node sshrun.mjs "<cmd>"` · `node upload-chunks.mjs "<local>" "<remote>"` · بيانات الاتصال مخزنة داخل `sshrun.mjs`.
- **بناء الأندرويد**:
  ```bash
  cd /d/kimi_code/first_project-kimi/android
  export JAVA_HOME="/d/kimi_code/first_project-kimi/.tools/jdk-21.0.12.1+1"
  ./gradlew assembleDebug   # الناتج: app/build/outputs/apk/debug/app-debug.apk
  ```
- **بناء اللوحة**: `cd admin && npm run build` → رفع `dist/index.html` + `dist/assets/index-*.js` إلى `/opt/afc_maps/admin/dist/` وحذف الحزمة القديمة.
- **نشر APK**: احذف البعيد أولاً ثم ارفع، وتحقق: `curl -s https://afcaleppo.duckdns.org/afc_maps/app-debug.apk | sha256sum` يطابق المحلي.
- **بعد نشر الخادم**: `systemctl restart afc_maps` والتحقق أنها active.
- **قائمة تحقق بعد كل نشر**: login admin يعمل · رابط اللوحة يحمل حزمة js الجديدة · المشروع القديم على الجذر يرد 200 · ثم `git add -A && git commit && git push origin main`.
- SSH ينقطع دورياً — المستخدم يشغّل VPN عند الحاجة.
- رفع versionCode/versionName في `android/app/build.gradle` عند كل إصدار APK جديد.

---

## 7. ملاحظات وقيود معروفة

1. `server/data.sqlite` المحلية قد تكون قديمة عن الإنتاج — الاختبار العددي الحقيقي على السيرفر (API أو SSH بـ `/opt/node22/bin/node`).
2. الصلاحيات تُنفَّذ في التطبيق فقط، والخادم يثق بالتوكن — أي عميل آخر يتجاوزها نظرياً.
3. الاستيراد استبدال كامل (destructive) — لا يوجد دمج؛ `store_id` يتغير بعد كل استيراد، لذلك يُعتمد `code` في التحديثات الميدانية.
4. نوع الحساب (`accountType`) مخفي عمداً في بطاقة الزبون بالتطبيق.
5. المشروع القديم على الجذر حساس — أي تعديل nginx يجب ألا يمسه.
6. `seed.js` و`parseKmz` القديمة مسارات تاريخية؛ الاستيراد الفعلي ثلاثي الملفات عبر اللوحة.

## 8. أسلوب العمل المتفق عليه مع المستخدم

- الردود بالعربية.
- الميزات الكبيرة: خطة مقترحة أولاً ولا تنفيذ قبل موافقة صريحة. إصلاحات الأخطاء الصغيرة تنفذ مباشرة.
- بعد كل نشر: اختبار إنتاجي + commit/push إلى `https://github.com/Anas-Azizi/AFC_Maps.git` (main).
