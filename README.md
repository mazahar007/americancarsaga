# American Car Saga — ওয়েবসাইট

ক্লাসিক ও মাসল কার নিয়ে আর্টিকেল, রিভিউ, গল্প, সুবিধা-অসুবিধা, বায়িং গাইড আর ভিডিওর ওয়েবসাইট।
**Astro** দিয়ে তৈরি একটা স্ট্যাটিক সাইট। খুব হালকা আর দ্রুত চলে, যেকোনো হোস্টিংয়ে রাখা যায়।

## ডিজাইন
- **কালার:** উষ্ণ আইভরি কাগজের মতো ব্যাকগ্রাউন্ড, হেরিটেজ নেভি, মাসল-কার রেড আর ক্রোম-গোল্ড। ধারণাটা Hagerty, Hemmings আর Classic.com থেকে নেওয়া। চোখে চাপ পড়ে না, আবার লেখা পড়তে সমস্যা হয় না (কনট্রাস্ট ৮:১ থেকে ১৫:১)।
- **৪৫–৭৫ বছরের পাঠকদের জন্য:** লেখার সাইজ বড় (১৯px), বাটনগুলো বড়, আর প্রতিটা পেজে **A− / A / A+ / A++** বাটন দিয়ে লেখা ছোট-বড় করা যায়। আছে **Night mode**, যার রং উষ্ণ, পুরো কালো না।
- **রেসপন্সিভ:** মোবাইল, ট্যাবলেট, ডেস্কটপ আর টিভি (১৬০০px ও ২২০০px-এর বেশি চওড়া স্ক্রিনে সব বড় হয়ে যায়)।
- **হালকা:** কোনো ওয়েব ফন্ট বা ভারী JS নেই। একটা পুরো পেজ মাত্র কয়েক KB। ইউটিউব ভিডিও লোড হয় শুধু Play চাপলে।

## সাইটে যা যা আছে
| অংশ | কোথায় |
|---|---|
| হোমপেজ: ফিচার্ড, টপ স্টোরিজ, ক্যাটাগরি, ভিডিও, নিউজলেটার | `/` |
| ক্যাটাগরি: Reviews, Stories, Pros & Cons, Buying Guides, Tips, Values | `/category/...` |
| আর্টিকেল পেজ: রেটিং, স্পেসিফিকেশন, Pros/Cons বক্স, এফিলিয়েট প্রোডাক্ট, শেয়ার/প্রিন্ট | `/articles/...` |
| ভিডিও: ইউটিউব এম্বেড + **Original Videos (Coming Soon)**, যেখানে সরাসরি ভিডিও আপলোড করা যাবে | `/videos` |
| সার্চ, RSS, Sitemap, robots.txt | `/search`, `/rss.xml`, `/sitemap-index.xml` |
| AdSense ও এফিলিয়েটের জন্য দরকারি পেজ: Privacy Policy, Terms, Affiliate Disclosure, About, Contact | footer-এ লিংক |
| ব্র্যান্ড প্রমোশন: Advertise পেজ + আর্টিকেলে "Sponsored" লেবেল | `/advertise` |
| ব্রাউজার থেকে আর্টিকেল লেখার প্যানেল (Decap CMS) | `/admin` |
| লগইন ও Contact ফর্ম (ছোট দুটো PHP ফাইল) | `/api/auth.php`, `/api/contact.php` |

> `src/content/` ফোল্ডারে যে আর্টিকেল আর ভিডিওগুলো আছে সেগুলো **নমুনা**। নিজের কনটেন্ট দিয়ে বদলে নিন।

## কম্পিউটারে চালানো
```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # পুরো সাইট তৈরি হবে dist/ ফোল্ডারে
```

## আর্টিকেল পাবলিশ
**উপায় ১, ফাইল দিয়ে:** `src/content/articles/` ফোল্ডারে নতুন `.md` ফাইল বানান। কোন কোন ফিল্ড দিতে হয় তা নমুনা ফাইলগুলোতে দেখা যাবে। ফাইলের নামই পেজের URL হয়। ক্যাটাগরি হিসেবে এগুলোর একটা দিন: `reviews`, `stories`, `pros-cons`, `buying-guides`, `guides`, `market`।
- রিভিউ হলে `rating`, `verdict`, `specs` দিন।
- সুবিধা-অসুবিধার জন্য `pros` আর `cons` দিন।
- বায়িং গাইডে `products` দিন (এফিলিয়েট লিংকসহ, বাটন স্বয়ংক্রিয়ভাবে তৈরি হবে)।
- ব্র্যান্ড প্রমোশন হলে `sponsored: true` আর `sponsorName` দিন।
- আর্টিকেলের ভেতরে ইউটিউব ভিডিও দেখাতে চাইলে `youtubeUrl`-এ লিংক দিন।
- ছবি রাখুন `public/images/uploads/` ফোল্ডারে, তারপর লিখুন `heroImage: /images/uploads/ছবি.jpg`।

**উপায় ২, ব্রাউজার থেকে (`/admin`):** `yoursite.com/admin`-এ গিয়ে GitHub দিয়ে লগইন করুন, ফর্ম পূরণ করে Publish চাপুন। কয়েক মিনিটের মধ্যে লেখাটা সাইটে চলে আসবে। চালু করার নিয়ম নিচের "নিজের হোস্টিংয়ে সাইট চালানো" অংশে আছে।

## ভিডিও
- **ইউটিউব:** `src/content/videos/`-এ নতুন ফাইল বানান, `type: youtube` দিন আর `youtubeUrl`-এ পুরো লিংক পেস্ট করুন (watch, youtu.be, shorts সব ধরনের লিংক চলে)। লিংক না দিলে "Video coming soon" দেখাবে।
- **সরাসরি আপলোড (আপকামিং):** `type: upload` দিন। MP4 ফাইলটা `public/videos/`-এ রেখে লিখুন `videoFile: /videos/file.mp4`। ফাইল না দেওয়া পর্যন্ত "Coming soon" দেখাবে। *বড় ভিডিও গিট রিপোতে না রেখে Cloudflare R2 বা Bunny CDN-এ রাখাই ভালো। সেখানকার লিংকটা `videoFile`-এ বসালেই চলবে।*

## AdSense ও এফিলিয়েট
1. AdSense অনুমোদন পেলে `src/config.ts`-এ `adsenseClient: 'ca-pub-XXXX'` বসান। চাইলে `adSlots`-এ স্লট আইডিও দিতে পারেন।
2. Google যে লাইনটা দেবে সেটা `public/ads.txt`-এ বসান।
3. ক্লায়েন্ট আইডি না দেওয়া পর্যন্ত বিজ্ঞাপনের জায়গায় হালকা "Ad space" লেখা দেখা যাবে। এটা বন্ধ করতে `showAdPlaceholders: false` করুন।
4. এফিলিয়েট লিংকে স্বয়ংক্রিয়ভাবে `rel="sponsored nofollow"` যোগ হয়, আর ডিসক্লোজার দেখায়।

## Garage Gear (POD পেজ)
`/garage-gear` পেজে ৬টা অরিজিনাল গাড়ির ডিজাইন আছে, যা টি-শার্ট, হুডি, মগ আর পোস্টারের ওপর লাইভ প্রিভিউ করে দেখা যায়। ভিজিটর ডিজাইন, প্রোডাক্ট আর রং বেছে নিতে পারে, আর নিজের নাম বা সাল লিখতে পারে (যেমন "DAVE'S 1969 CAMARO")।

- **স্টোর লিংক:** `src/config.ts`-এর `pod.storeUrl`-এ আপনার ShopBase, Printify, Etsy বা Shopify স্টোরের লিংক বসান। লিংক না দিলে "Order" বাটনটা ইমেইলে "notify me" মেসেজ পাঠায়।
- **নতুন ডিজাইন যোগ:** `src/data/pod.ts`-এ নাম ও ট্যাগলাইন লিখুন, আর `src/components/PodSymbols.astro`-তে `<symbol id="d-নতুন-আইডি">` নামে ছবির কোড যোগ করুন। চাইলে `url` দিয়ে ডিজাইনভিত্তিক আলাদা লিংকও দেওয়া যায়।
- **আসল প্রোডাক্ট বানানো:** ShopBase বা Printify-তে একই ডিজাইনের প্রোডাক্ট বানাতে হবে। সাইটের প্রিভিউ শুধু ভিজিটরকে ধারণা দেয়, প্রিন্ট করার ফাইল আলাদা করে বানাতে হবে।
- **ডিজাইন স্টাইল:** পেজটা মূল সাইটের মতোই: একই হেডার-ফুটার, রং, অক্ষর আর বাটন। Night mode আর লেখা বড় করা চলে সাইটের উপরের বাটন দিয়ে। মোশন রাখা হয়েছে হালকা: স্ক্রল করলে অংশগুলো ধীরে ফুটে ওঠে, আর "What goes into every piece" অংশে ৪টা লেয়ার আলাদা হয়ে যায়। যাদের ডিভাইসে "reduce motion" চালু, তাদের জন্য এগুলোও বন্ধ থাকে।
- **জুম:** স্টুডিওর প্রিভিউ, হিরোর হুডি আর কালেকশনের ডিজাইনের ওপর মাউস রাখলে বড় হয়ে দেখায়, আর মাউস যেদিকে যায় সেদিকটা দেখা যায়। ফোনে একবার ট্যাপ করলে জুম হয়, আঙুল টেনে চারদিক দেখা যায়, বাইরে ট্যাপ করলে ছোট হয়। কিবোর্ডে Enter চাপলে জুম, Esc চাপলে বন্ধ। জুম কতটা হবে তা প্রতিটার `data-zoom` মান দিয়ে বদলানো যায় (এখন ২ থেকে ২.৪ গুণ)।
- **ট্র্যাকিং:** `pod_select` (কী বেছে নিচ্ছে), `pod_zoom` (কোনটা জুম করে দেখছে) আর `pod_order_click` (Order বাটনে ক্লিক) নামে তিনটা ইভেন্ট GA4-এ যায়।

## ট্রাফিক ট্র্যাকিং
সব সেটিং `src/config.ts`-এর `analytics` অংশে। কোনো আইডি না দিলে কিছুই লোড হয় না, তাই সাইট হালকা থাকে।

| টুল | কী দেখায় | কোথায় পাবেন | কোন ঘরে বসাবেন |
|---|---|---|---|
| **Google Analytics 4** | কতজন এল, কোথা থেকে এল (Google, Facebook, YouTube), কোন দেশ, কোন ডিভাইস, কোন আর্টিকেল বেশি পড়া হয় | analytics.google.com → Admin → Data streams → Web | `ga4Id: 'G-XXXXXXX'` |
| **Google Search Console** | গুগলে কোন সার্চ থেকে লোক আসছে, কোন পেজ ইনডেক্স হয়েছে | search.google.com/search-console → HTML tag পদ্ধতি | `googleSiteVerification` |
| **Bing Webmaster Tools** | Bing আর Yahoo থেকে আসা ট্রাফিক | bing.com/webmasters | `bingSiteVerification` |
| **Microsoft Clarity** (ফ্রি) | হিটম্যাপ আর ভিডিও রেকর্ডিং: পাঠক কোথায় ক্লিক করছে, কোথায় আটকে যাচ্ছে | clarity.microsoft.com | `clarityId` |

Search Console আর Bing-এ নিজের সাইট যুক্ত করার পর সেখানে sitemap হিসেবে `https://আপনার-ডোমেইন/sitemap-index.xml` জমা দিন।

### আলাদাভাবে যা ট্র্যাক হয় (GA4 → Reports → Engagement → Events)
| ইভেন্ট | মানে |
|---|---|
| `affiliate_click` | কোন প্রোডাক্টের "Check Price" বাটনে ক্লিক হয়েছে, লিস্টের কত নম্বরে ছিল, কোন আর্টিকেল থেকে। **আয়ের জন্য সবচেয়ে জরুরি তথ্য** |
| `article_read` | পাঠক আর্টিকেলের কতটা পড়েছে: ২৫%, ৫০%, ৭৫% বা ১০০% |
| `video_play` | কোন ভিডিও প্লে হয়েছে |
| `share` | কোন মাধ্যমে আর্টিকেল শেয়ার হয়েছে: Facebook, X, Pinterest, Email বা Print |
| `search` | সাইটের সার্চে মানুষ কী খুঁজছে। নতুন আর্টিকেলের আইডিয়া পাওয়ার ভালো উৎস |
| `generate_lead` / `sign_up` | Contact ফর্ম জমা / নিউজলেটারে সাইন আপ |
| `text_size_change` / `color_mode_change` | কতজন লেখা বড় করছেন বা Night mode চালু করছেন |
| `page_not_found` | কোন ভাঙা লিংক থেকে মানুষ 404 পেজে আসছে |

প্রতিটা পেজের সাথে ক্যাটাগরিও পাঠানো হয় (`content_group`)। তাই GA4-এ দেখা যাবে কোন ক্যাটাগরি (Reviews, Buying Guides ইত্যাদি) সবচেয়ে বেশি পড়া হয়।

**রিপোর্টে কাস্টম তথ্য দেখার জন্য একবারের সেটআপ:**
- GA4 → Admin → Custom definitions → Create custom dimension-এ গিয়ে `product_name`, `percent`, `search_term` যোগ করুন। তাহলে রিপোর্টে প্রোডাক্টের নাম, পড়ার শতাংশ আর সার্চের শব্দ আলাদা করে দেখা যাবে।
- GA4 → Admin → Events-এ `affiliate_click`-কে **Key event** হিসেবে চিহ্নিত করুন।

**ইউরোপের ভিজিটরদের জন্য:** এই এলাকার ভিজিটরদের জন্য কুকি ব্যবহারের অনুমতি নেওয়া আইনত জরুরি। AdSense চালু হলে AdSense → Privacy & messaging থেকে Google-এর নিজস্ব ফ্রি সম্মতি বার্তা (consent message) চালু করুন।

## Vercel-এ সাইট চালানো (americancarsaga.vercel.app)
Vercel PHP চালাতে পারে না। তাই সেখানে অ্যাডমিন লগইন আর Contact ফর্মের কাজ করে রিপোর `api/auth.js` আর `api/contact.js` (Vercel functions)। কোন হোস্টে বিল্ড হচ্ছে, সাইট নিজেই বুঝে নেয়: Vercel-এ এই দুটো ফাইল ব্যবহার হয়, অন্য হোস্টিংয়ে PHP ফাইল। সাইটের ঠিকানা (গুগলের জন্য canonical লিংক, sitemap, অ্যাডমিন প্যানেল) `src/config.ts`-এর `SITE.url` থেকে নেওয়া হয়, তাই সেখানে আপনার আসল ডোমেইন থাকা জরুরি। `*.vercel.app` ঠিকানাটা শুধু পরীক্ষার জন্য।

> ⚠️ **খরচ:** Vercel-এর ফ্রি (Hobby) প্ল্যান শুধু ব্যক্তিগত, আয়-বিহীন সাইটের জন্য। AdSense বা এফিলিয়েট চালু করলে Pro প্ল্যান লাগার কথা। সাইন আপের আগে vercel.com/pricing আর তাদের শর্তগুলো দেখে নিন।

### ধাপগুলো
1. **ব্রাঞ্চ ঠিক করা:** GitHub-এ রিপো → Settings → General → Default branch-এর নাম বদলে `main` করুন। এটা আগে করলে পরে কিছু বদলাতে হয় না।
2. **সাইট লাইভ করা:** vercel.com-এ GitHub দিয়ে সাইন আপ করুন। তারপর **Add New → Project** → `americancarsaga` রিপোর পাশে **Import** চাপুন। Framework হিসেবে **Astro** নিজে থেকেই আসবে, প্রজেক্টের নাম `americancarsaga` রাখুন, তারপর **Deploy** চাপুন। ঠিকানা হবে `https://americancarsaga.vercel.app`। নামটা অন্য কেউ আগে নিয়ে থাকলে Vercel একটু আলাদা ঠিকানা দেবে।
3. **অ্যাডমিন লগইন:** GitHub → Settings → Developer settings → OAuth Apps-এ গিয়ে আগের অ্যাপটা খুলুন, অথবা নতুন একটা বানান।
   - Homepage URL: `https://americancarsaga.vercel.app`
   - Authorization callback URL: `https://americancarsaga.vercel.app/api/auth`
4. **Vercel-এ গোপন তথ্য রাখা:** Vercel → প্রজেক্ট → **Settings → Environment Variables**-এ এগুলো যোগ করুন:

   | নাম | কী বসাবেন |
   |---|---|
   | `GITHUB_CLIENT_ID` | OAuth App-এর Client ID |
   | `GITHUB_CLIENT_SECRET` | OAuth App-এর Client Secret |
   | `RESEND_API_KEY` | resend.com থেকে নেওয়া API key (Contact ফর্মের ইমেইল পাঠানোর জন্য, ফ্রি প্ল্যান আছে) |
   | `CONTACT_TO` | যে ইমেইলে মেসেজ আসবে |
   | `CONTACT_FROM` | পাঠানোর ঠিকানা, Resend-এ যাচাই করা ডোমেইনের হতে হবে। যাচাইয়ের আগে খালি রাখলে Resend-এর টেস্ট ঠিকানা ব্যবহার হয়। |

   যোগ করার পর **Deployments → সবচেয়ে নতুনটা → Redeploy** চাপুন।
5. **Netlify বন্ধ করা:** Vercel-এ সব ঠিকমতো চললে Netlify-র সাইটটা মুছে দিন (Site configuration → Delete)। একই সাইটের দুটো কপি গুগলে থাকলে SEO-র ক্ষতি হয়।
6. **নিজের ডোমেইন (পরে):** Vercel → Settings → Domains → ডোমেইন যোগ করুন (Cloudflare হলে `@` আর `www` দুটোর জন্যই CNAME, Vercel যে মান দেখায় সেটা, প্রক্সি বন্ধ)। তারপর `src/config.ts`-এর `SITE.url`-এ ডোমেইন লিখুন (এখন `https://www.americancarsaga.com`), আর OAuth App-এর ঠিকানাগুলো নতুন ডোমেইনে বদলে দিন। `SITE_URL` নামে Environment Variable দিয়েও ঠিকানা বদলানো যায়, কিন্তু আর দরকার হয় না।

এরপর থেকে GitHub-এ যেকোনো পরিবর্তন হলে, `/admin` থেকে লেখা পাবলিশ করলেও, Vercel নিজে থেকেই এক–দুই মিনিটে সাইট আপডেট করে দেয়।

## নিজের হোস্টিংয়ে সাইট চালানো (cPanel)
সাইটটা চলে সাধারণ HTML ফাইল দিয়ে। আলাদা করে লাগে শুধু দুটো ছোট PHP ফাইল: `api/auth.php` (অ্যাডমিন প্যানেলের লগইন) আর `api/contact.php` (Contact ফর্মের মেসেজ ইমেইলে পাঠানো)। তাই PHP চলে এমন যেকোনো সাধারণ হোস্টিংয়ে সাইট চলবে। কোনো ডাটাবেস লাগে না।

কাজটা এভাবে হয়: আর্টিকেল লিখে Publish চাপলে → লেখাটা GitHub-এ সেভ হয় → GitHub নিজেই সাইট বিল্ড করে → FTP দিয়ে আপনার হোস্টিংয়ে আপলোড করে দেয়। এতে কয়েক মিনিট লাগে, আপনাকে কিছু করতে হয় না।

### একবারের সেটআপ
1. **ডোমেইন ও SSL:** ডোমেইনের DNS আপনার হোস্টিংয়ের দিকে দিন। তারপর cPanel থেকে SSL চালু করুন (AutoSSL বা Let's Encrypt)। SSL চালু হলে `public/.htaccess` ফাইলে HTTPS redirect-এর লাইনগুলোর শুরুর `#` মুছে দিন।
2. **ডোমেইনের নাম বসানো:** দুটো জায়গায় নিজের ডোমেইন লিখুন: `src/config.ts`-এর `url`, আর `public/admin/config.yml`-এর `base_url`, `site_url` ও `display_url`।
3. **`main` ব্রাঞ্চ:** GitHub-এ রিপো → Settings → General → Default branch-এর নাম বদলে `main` করুন।
4. **FTP-র তথ্য GitHub-এ রাখা:** cPanel → FTP Accounts থেকে সার্ভারের নাম, ইউজারনেম আর পাসওয়ার্ড নিন। তারপর GitHub রিপো → Settings → Secrets and variables → Actions-এ যান।
   - **Secrets** ট্যাবে যোগ করুন: `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`
   - **Variables** ট্যাবে যোগ করুন: `SITE_URL` (যেমন `https://www.americancarsaga.com`)। সাইট `public_html` ছাড়া অন্য ফোল্ডারে রাখতে চাইলে `FTP_SERVER_DIR`-ও দিন।
   - Variables-এ `FTP_DEPLOY` = `true` দিন (এটা না দিলে FTP আপলোড বন্ধ থাকে, যাতে Vercel ব্যবহার করলে অকারণে এরর না আসে)।
   - এরপর থেকে `main`-এ যেকোনো পরিবর্তন হলে সাইট নিজে থেকেই আপলোড হবে। হাতে চালাতে চাইলে: Actions → Deploy to hosting → Run workflow।
5. **অ্যাডমিন লগইনের জন্য GitHub OAuth App:** GitHub → Settings → Developer settings → OAuth Apps → New OAuth App খুলুন।
   - Homepage URL: `https://www.আপনার-ডোমেইন.com`
   - Authorization callback URL: `https://www.আপনার-ডোমেইন.com/api/auth.php`
6. **গোপন তথ্যের ফাইল:** `deploy/acs-config.sample.php` ফাইলটা কপি করে `acs-config.php` নামে **public_html-এর বাইরে** রাখুন, যেমন `/home/আপনার-cpanel-ইউজার/acs-config.php`। ফাইলে বসান OAuth App-এর Client ID ও Secret, আর কোন ইমেইলে Contact ফর্মের মেসেজ যাবে। এই ফাইল কখনো GitHub-এ বা public_html-এ রাখবেন না।
7. সব শেষে `yoursite.com/admin` → Login with GitHub।

### হোস্টিং বদলাতে চাইলে
নতুন হোস্টিংয়ের FTP তথ্য দিয়ে GitHub Secrets আপডেট করুন, `acs-config.php` নতুন হোস্টিংয়ে রাখুন, তারপর ডোমেইনের DNS নতুন হোস্টিংয়ের দিকে দিন। কোনো ডাটাবেস নেই, তাই আর কিছু সরাতে হয় না।

FTP ছাড়া হাতে আপলোড করতে চাইলে: `npm run build` চালিয়ে `dist/` ফোল্ডারের সবকিছু (লুকানো `.htaccess` ফাইলসহ) `public_html`-এ আপলোড করুন।

## সেটিংস কোথায়
`src/config.ts` ফাইলে সাইটের নাম, URL, ইমেইল, AdSense, নিউজলেটার ফর্ম আর সোশ্যাল লিংক। কালার বদলাতে চাইলে `src/styles/global.css`-এর উপরের অংশ দেখুন।
