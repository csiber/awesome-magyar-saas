# Awesome Magyar SaaS [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Kurátori lista **open-source eszközökről**, amik magyar fejlesztőknek és vállalkozásoknak (EV / Kft.) tényleg hasznosak.

A nemzetközi listák tele vannak amerikai eszközökkel — ez a lista olyan eszközöket sorol fel, amik **magyar piacra** specifikusan optimalizáltak: HUF + magyar nyelv + NAV-integráció + magyar lokalizáció. Csak **publikusan elérhető, dokumentált, licenc-felelős** projektek.

A lista forrása: [csiber/awesome-magyar-saas](https://github.com/csiber/awesome-magyar-saas) — szerkesztheted PR-rel.

---

## Tartalom

- [Számlázás & NAV](#számlázás--nav)
- [Webfejlesztés](#webfejlesztés)
- [AI & Automatizálás](#ai--automatizálás)
- [Form & Email](#form--email)
- [Hosting (csak open-source)](#hosting)
- [Hozzájárulás](#hozzájárulás)

---

## Számlázás & NAV

- **[`@promnet/nav-szamla-cloudflare`](https://github.com/csiber/nav-szamla-cloudflare)** — NAV Online Számla 3.0 kliens Cloudflare Workerben. MIT, dependency-free, Web Crypto API-ra építve. (PromNET fejlesztés.)

## Webfejlesztés

- **[`@promnet/cf-magyar-form-handler`](https://github.com/csiber/cf-magyar-form-handler)** — Spam-szűrt Cloudflare Worker form-handler (Gemini AI-classifier + honeypot + rate-limit + Resend + webhook). MIT. Self-hostolható alternatíva fizetős form-szolgáltatásokhoz. (PromNET fejlesztés.)
- **[Astro](https://astro.build)** — Modern static site framework. Kiváló SSR + magyar i18n támogatással.
- **[Cloudflare Pages](https://pages.cloudflare.com)** — Free Tier-en bőven elég kis-közepes magyar SMB-projektekhez.

## AI & Automatizálás

- **[`@promnet/gemini-html-generator`](https://github.com/csiber/gemini-html-generator)** — Single-shot HTML landing-page generátor Gemini-vel. MIT, BYOK. (PromNET fejlesztés.)
- **[Google Gemini API](https://ai.google.dev/)** — Magyar nyelvű generálás natívan, Free Tier-en 1500 RPD a Flash-modelleken.
- **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)** — Magyar tudású nyílt modellek (Llama, Mistral) Cloudflare Edge-en.

## Form & Email

- **[Cloudflare Email Routing](https://developers.cloudflare.com/email-routing/)** — Ingyenes `info@cégem.hu → te@gmail.com` továbbítás, Free Tier alatt korlátlan alias.
- **[Resend](https://resend.com)** — Tranzakciós email küldés API-val, magyar UTF-8 + ékezet teljesen működik.
- **[Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)** — NAV-hash, signature-key, exchange-token Workerben natívan.

## Hosting

Csak open-source / Free-Tier-erős platformok:

- **[Cloudflare Pages](https://pages.cloudflare.com)** — 500 build/hó, korlátlan request, Workers-integrált.
- **[Cloudflare Workers](https://workers.cloudflare.com)** — 100 000 request/nap Free, edge-szerte fut.
- **[GitHub Pages](https://pages.github.com)** — Tisztán static, custom-domain mehet rá.

---

## Hozzájárulás

Hiányzik egy **open-source eszköz**? Pull-request-tel hozzá-tehetsz:

1. Szerkeszd a megfelelő szekciót (vagy adj újat) — formátum:
   ```md
   - **[Név](URL)** — 1 mondat hogy mit csinál (License: ..., honlap: ...).
   ```
2. PR-leírásban: mire való + miért magyar-specifikus + license.
3. **Csak open-source / publikus dokumentációval rendelkező** projektek mehetnek a listára.

**Mi NEM kerülhet a listára:**
- Zárt-forrású fizetős SaaS-ek (még ha magyarok is — nem itt a helye)
- Affiliate-link nélküli reklám
- Cégek, amiknek nincs publikus API-juk vagy dokumentációjuk
- Off-topic (nem magyar piacra specifikus)

**Mi kerül a listára:**
- MIT / Apache / GPL / BSD / CC0 licensed projektek
- Magyar fejlesztésű open-source eszközök
- Külföldi open-source eszközök, amik magyar piacra (HUF, magyar nyelv, NAV) ki vannak optimalizálva

---

## Licenc

[CC0 1.0 Universal](LICENSE) — szabadon másolható, módosítható, kereskedelmi célra is.

A listát **karbantartja**: [PromNET](https://promnet.hu) — open-source magyar SaaS-csomagok + Cloudflare-hosting + AI Site Builder.
