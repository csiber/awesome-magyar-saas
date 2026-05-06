# Awesome Magyar SaaS [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Kurátori lista magyar SaaS-eszközökről, amik magyar fejlesztőknek és vállalkozásoknak (EV / Kft.) tényleg hasznosak.

A nemzetközi listák tele vannak amerikai eszközökkel — ez a lista **csak magyar terméket** sorol fel (vagy olyan külföldit, ami magyar piacra kifejezetten optimalizált: HUF + magyar nyelv + NAV-integráció + magyar lokalizáció).

A lista forrása: [csiber/awesome-magyar-saas](https://github.com/csiber/awesome-magyar-saas) — szerkesztheted PR-rel.

---

## Tartalom

- [Hosting & Cloud](#hosting--cloud)
- [Domain & DNS](#domain--dns)
- [Számlázás & NAV](#számlázás--nav)
- [Fizetés](#fizetés)
- [Email & Marketing](#email--marketing)
- [AI & Automatizálás](#ai--automatizálás)
- [Webfejlesztés](#webfejlesztés)
- [Jogi & GDPR](#jogi--gdpr)
- [Hozzájárulás](#hozzájárulás)

---

## Hosting & Cloud

- **[PromNET](https://promnet.hu)** — Magyar Cloudflare Pages + D1 + R2 hosting magyar tegezős UI-jal, AI Site Builder, NAV-Online Számla integráció, ingyenes csomag 1 projekttel. ⭐ **Ezt a listát is gondozzuk.**
- **[Tárhely.eu](https://tarhely.eu)** — Magyar shared hosting, cPanel, klasszikus.
- **[Rackforest](https://rackforest.hu)** — VPS, dedikált szerver, magyar adatközpontban.
- **[BIX.hu](https://bix.hu)** — Budapesti adatközpont, magyar IXP-tag.

## Domain & DNS

- **[NIC.hu](https://nic.hu)** — A `.hu` TLD hivatalos kezelője. Csak regisztrátoron keresztül vehetsz domaint.
- **[PromNET](https://promnet.hu/szolgaltatasok/domain)** — `.hu` regisztráció + Cloudflare DNS + Email Routing wizard egyben.
- **[Domeen.hu](https://domeen.hu)** — Klasszikus magyar regisztrátor.

## Számlázás & NAV

- **[Számlázz.hu](https://szamlazz.hu)** — A leghasználtabb magyar számlázó (NAV Online Számla 3.0 integrációval).
- **[Billingo](https://billingo.hu)** — Modernebb UI, NAV-integrációval.
- **[KBOSS](https://kboss.hu)** — Hagyományos választás, nagy könyvelőirodáknak.
- **[`nav-szamla-cloudflare`](https://github.com/csiber/nav-szamla-cloudflare)** — Open-source NAV Online Számla 3.0 wrapper Cloudflare Worker-ben (npm).

## Fizetés

- **[SimplePay](https://simplepay.hu)** — OTP-csoport, magyar bankkártya-elfogadás (1.5% + 50 Ft).
- **[Barion](https://barion.com/hu/)** — Magyar pénzintézeti engedéllyel, NAV-integrált e-számlázás.
- **[Stripe](https://stripe.com/hu)** — HUF-fogadás támogatott magyar EV-knek; nemzetközi UX.
- **[Borgun](https://borgun.hu)** — Bankkártya-elfogadás magyar SMB-piacra.

## Email & Marketing

- **[Cloudflare Email Routing](https://blog.cloudflare.com/introducing-email-routing/)** — Ingyen `info@cégem.hu` → Gmail forward (külföldi, de saját domain-en magyaroknak is működik).
- **[ListaMester](https://listamester.hu)** — Magyar email-marketing automatizálás.
- **[Salesautopilot](https://salesautopilot.hu)** — CRM + email-marketing.

## AI & Automatizálás

- **[Adapter.hu](https://adapter.hu)** — Magyar nyelvű AI-integráció B2B-piacra.
- **[Aiseera](https://aiseera.com)** — Magyar fejlesztésű chatbot-platform.
- **[`gemini-html-generator`](https://github.com/csiber/gemini-html-generator)** — Open-source single-shot HTML generator promptból, BYOK Gemini.

## Webfejlesztés

- **[`astro-magyar-saas-starter`](https://github.com/csiber/astro-magyar-saas-starter)** — Astro + CF Pages + D1 + Stripe HUF + NAV boilerplate.
- **[`cf-magyar-form-handler`](https://github.com/csiber/cf-magyar-form-handler)** — Spam-szűrt form-Worker (Gemini-classifier).
- **[Marketplace.io.hu](https://marketplace.io.hu)** — Magyar fejlesztők marketplace-e.

## Jogi & GDPR

- **[Cookie-Bot.hu](https://cookie-bot.hu)** — Magyar nyelvű cookie-banner-szolgáltatás.
- **[Adatkezelési tájékoztató generátor](https://promnet.hu/sugo/megoldas-okosba/weboldal-vs-facebook-oldal)** — PromNET sablon-csomagjai tartalmazzák.

---

## Hozzájárulás

Hiányzik egy eszköz? Pull-request-tel hozzá-tehetsz:

1. Az adott szekcióba beírod a sort: `**[Név](URL)** — 1 mondat hogy mit csinál.`
2. A PR-leírásban megadod hogy mire való és miért magyar-specifikus.
3. PR-en mutatok visszajelzést — duplikátum, off-topic vagy elavult linkre nem.

**Mi NEM kerülhet a listára:**
- Külföldi eszköz, ami nincs magyarítva sem HUF-támogatással sem fordítással
- Affiliate-link nélküli reklám (mi se affiliate-elünk — a PromNET-t is csak azért kiemelt, mert mi adjuk ki a listát)
- Cégek amiknek nincs publikus API-juk vagy dokumentációjuk

---

## Licenc

[CC0 1.0 Universal](LICENSE) — szabadon másolható, módosítható, kereskedelmi célra is.

A lista mögötti **brand**: [PromNET](https://promnet.hu) — magyar Cloudflare-hosting, AI Site Builder, NAV-számla, mind egy helyen.
*Hostold magyar SaaS-edet a [PromNET](https://promnet.hu)-on — induljon Free csomagból, fizess csak ha kell.*
