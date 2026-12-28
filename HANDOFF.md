# HANDOFF — ملحمة الجزار (AL GAZAR BUTCHERY)

## 1. Project & Brand
- **Base Repo:** Next.js 16 (App Router) + React 19 + TypeScript + Tailwind CSS 4 + GSAP + Supabase (Sorrel starter, MIT License)
- **Brand:** ملحمة الجزار | AL GAZAR BUTCHERY (محل إماراتي بمبدأ مصري)
- **Facebook (Verified):** Al gazar meatshop | **Instagram:** @algazar_rak
- **Bio / Hero Line:** أفخم وأرقى اللحوم والدواجن المحلية بلمسة مصرية
- **Slogan:** البلدي يا بلدي
- **Opening Date (for Story):** 1 October 2023
- **Address:** الإمارات، رأس الخيمة — شارع الشيخ محمد بن سالم، سدروه (sadroh, RAK — مكتوبة "سدوره" على المنيو)
- **Google Maps URL (primary from bio):** `https://maps.app.goo.gl/vghhjqk2aiuhblz4a?g_st=ic`
- **Google Maps URL (alternate from post — verify before launch):** `https://maps.app.goo.gl/VdKcUmh1pArBprZE7?g_st=ic`
- **Mobile / WhatsApp:** `0504965153` (`971504965153`) | **Landline:** `07-243-8500`
- **Currency:** `AED` (`د.إ`) | **Timezone:** `Asia/Dubai` | **Direction:** `lang="ar" dir="rtl"`
- **Logo path:** `public/images/logo.svg` (displayed inside a dark circular badge)
- **Theme Tokens:** Background `#F5F0E8` | Card `#FAF7F2` | Border `#E6DFD3` | Charcoal `#1A1918` | Crimson Accent `#D91B22` | Crimson Dark `#9E1117`
- **Fonts:** `Cairo` (body/UI) + `Amiri` or `IBM Plex Sans Arabic` (headings)
- **Key Brand Copy:** عجولنا بلدي كندوز وبتلو • عجول مصرية طيارة • عجل هولشتاين محلي رعي وعلف بالطريقة المصرية • رقم 1 في الجودة والنظافة في رأس الخيمة • لحم فريش ذبح يومي • تقطيع حسب الطلب • تغليف صحي يحافظ على الجودة • توصيل سريع لجميع مناطق رأس الخيمة
- **Tone of Voice:** Egyptian butcher authenticity (دافئ وواثق وأصيل) paired with clean UAE quality, hygiene, vacuum packaging, and Ras Al Khaimah delivery.

## 2. Locked Shared Contract (`lib/butcher-types.ts`)
Do NOT rename these types or keys without updating this file first.

- **PricingMode:** `'per_kg' | 'per_unit' | 'variants'`
- **WeightOptionKg:** `0.25 | 0.5 | 1 | 2`
  - Labels: `0.25` = `ربع كيلو (250 جم)` | `0.5` = `نص كيلو (500 جم)` | `1` = `كيلو (1 كجم)` | `2` = `2 كيلو`
- **PackagingOption:** `'tray' | 'vacuum'`
  - Labels: `'tray'` = `تغليف أطباق صحي` | `'vacuum'` = `تغليف فاكيوم`
- **VariantItem:** `{ id: string; label: string; priceAed: number }`
- **CutOption:** `string` (examples: `'مكعبات طبيخ'`, `'مفروم'`, `'شرائح'`, `'تقطيع شوي'`, `'بعظم'`, `'مخلي'`, `'بدون تقطيع خاص'`)
- **CartLineSelection:**
  ```ts
  {
    itemId: string;
    pricingMode: 'per_kg' | 'per_unit' | 'variants';
    weightKg?: 0.25 | 0.5 | 1 | 2;
    unitQuantity?: number; // integer >= 1 (used for per_unit and variants)
    variantId?: string;    // required when pricingMode === 'variants'
    cutOption?: string;
    packaging?: 'tray' | 'vacuum';
    butcherNote?: string;
  }
  ```
- **OrderStatus labels:**
  - `new`: `جديد`
  - `accepted`: `مقبول`
  - `preparing`: `جاري التقطيع والتجهيز`
  - `ready`: `جاهز`
  - `completed`: `مكتمل`
  - `cancelled`: `ملغي`

## 3. Parallel File Ownership (strict separation)
- **Account 1:** `public/images/logo.svg`, `app/globals.css`, `app/layout.tsx`, `lib/butcher-types.ts`
- **Account 2:** `lib/seed.ts`
- **Account 3:** `lib/pricing.ts`, `lib/whatsapp.ts`, `app/actions/orders.ts`
- **Account 4:** `components/site/*`, `components/ui/dish-orbit-carousel.tsx`, `app/(site)/*`
- **Account 5:** `components/admin/*`, `app/admin/*`, `lib/admin/*`
- **Account 6:** `supabase/migrations/0001_init.sql`, `tests/*` + final integration/typecheck/lint/test

## 4. Progress Checklist
- [ ] Account 1 — Foundation, Logo, RTL, Theme & `lib/butcher-types.ts`
- [ ] Account 2 — `lib/seed.ts` (59 items + Ras Al Khaimah copy)
- [ ] Account 3 — `lib/pricing.ts`, `lib/whatsapp.ts`, `app/actions/orders.ts`
- [ ] Account 4 — Storefront UI, RTL Carousel, Search, Cart & Checkout
- [ ] Account 5 — Admin Dashboard UI & Demo/Live State
- [ ] Account 6 — SQL Migration, Tests & Final Verification

## 5. Latest Notes / Changes
*(كل أكونت يكتب هنا 3–5 سطور فقط بالملفات اللي عدّلها وأي اسم دالة أو type مهم اتضاف)*
- Pending launch checks: verify which Google Maps pin is exact, confirm item "رز — 42" in marinated section (كفتة رز أم رز بالخلطة), and confirm exact slogan phrasing ("البلدي يا بلدي" vs "البلدي ولدي").
