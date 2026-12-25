[campaign_rule_formatter_github_ready.html](https://github.com/user-attachments/files/36850441/campaign_rule_formatter_github_ready.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Campaign Rule Formatter &amp; Multi-Language Translator</title>
  <meta
    name="description"
    content="Format e-commerce Email Exclusive campaign rules into standardized Master English and localize across 12 languages with locked headers, CTAs, and T&Cs."
  />

  <!-- Tailwind CSS (CDN) -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- React 18 & Babel Standalone (Runs JSX directly in the browser & on GitHub Pages) -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans TC", sans-serif;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased">
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useMemo, useRef } = React;

    // =========================================================================
    // INLINE SVG ICONS (Zero external icon package dependencies for GitHub Pages)
    // =========================================================================
    const IconWrap = ({ className = 'w-4 h-4', children }) => (
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        strokeWidth="2"
        strokeLinecap="round"
        strokeLinejoin="round"
        className={className}
      >
        {children}
      </svg>
    );

    const Layers = ({ className }) => (
      <IconWrap className={className}>
        <polygon points="12 2 2 7 12 12 22 7 12 2" />
        <polyline points="2 17 12 22 22 17" />
        <polyline points="2 12 12 17 22 12" />
      </IconWrap>
    );
    const Sparkles = ({ className }) => (
      <IconWrap className={className}>
        <path d="m12 3-1.9 5.8a2 2 0 0 1-1.3 1.3L3 12l5.8 1.9a2 2 0 0 1 1.3 1.3L12 21l1.9-5.8a2 2 0 0 1 1.3-1.3L21 12l-5.8-1.9a2 2 0 0 1-1.3-1.3Z" />
      </IconWrap>
    );
    const Copy = ({ className }) => (
      <IconWrap className={className}>
        <rect width="14" height="14" x="8" y="8" rx="2" ry="2" />
        <path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2" />
      </IconWrap>
    );
    const Check = ({ className }) => (
      <IconWrap className={className}>
        <polyline points="20 6 9 17 4 12" />
      </IconWrap>
    );
    const RefreshCw = ({ className }) => (
      <IconWrap className={className}>
        <path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8" />
        <path d="M21 3v5h-5" />
        <path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16" />
        <path d="M8 16H3v5" />
      </IconWrap>
    );
    const Trash2 = ({ className }) => (
      <IconWrap className={className}>
        <path d="M3 6h18" />
        <path d="M19 6v14c0 1.1-.9 2-2 2H7c-1.1 0-2-.9-2-2V6" />
        <path d="M8 6V4c0-1.1.9-2 2-2h4c1.1 0 2 .9 2 2v2" />
      </IconWrap>
    );
    const BookmarkPlus = ({ className }) => (
      <IconWrap className={className}>
        <path d="m19 21-7-4-7 4V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v16z" />
        <line x1="12" x2="12" y1="7" y2="13" />
        <line x1="15" x2="9" y1="10" y2="10" />
      </IconWrap>
    );
    const Edit3 = ({ className }) => (
      <IconWrap className={className}>
        <path d="M12 20h9" />
        <path d="M16.5 3.5a2.12 2.12 0 0 1 3 3L7 19l-4 1 1-4Z" />
      </IconWrap>
    );
    const Eye = ({ className }) => (
      <IconWrap className={className}>
        <path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z" />
        <circle cx="12" cy="12" r="3" />
      </IconWrap>
    );
    const Maximize2 = ({ className }) => (
      <IconWrap className={className}>
        <polyline points="15 3 21 3 21 9" />
        <polyline points="9 21 3 21 3 15" />
        <line x1="21" x2="14" y1="3" y2="10" />
        <line x1="3" x2="10" y1="21" y2="14" />
      </IconWrap>
    );
    const Minimize2 = ({ className }) => (
      <IconWrap className={className}>
        <polyline points="4 14 10 14 10 20" />
        <polyline points="20 10 14 10 14 4" />
        <line x1="14" x2="21" y1="10" y2="3" />
        <line x1="3" x2="10" y1="21" y2="14" />
      </IconWrap>
    );
    const Download = ({ className }) => (
      <IconWrap className={className}>
        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
        <polyline points="7 10 12 15 17 10" />
        <line x1="12" x2="12" y1="15" y2="3" />
      </IconWrap>
    );
    const Upload = ({ className }) => (
      <IconWrap className={className}>
        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
        <polyline points="17 8 12 3 7 8" />
        <line x1="12" x2="12" y1="3" y2="15" />
      </IconWrap>
    );
    const XIcon = ({ className }) => (
      <IconWrap className={className}>
        <path d="M18 6 6 18" />
        <path d="m6 6 12 12" />
      </IconWrap>
    );
    const Tag = ({ className }) => (
      <IconWrap className={className}>
        <path d="M12.586 2.586A2 2 0 0 0 11.172 2H4a2 2 0 0 0-2 2v7.172a2 2 0 0 0 .586 1.414l8.704 8.704a2.426 2.426 0 0 0 3.42 0l6.58-6.58a2.426 2.426 0 0 0 0-3.42z" />
        <circle cx="7.5" cy="7.5" r=".5" fill="currentColor" />
      </IconWrap>
    );
    const FileText = ({ className }) => (
      <IconWrap className={className}>
        <path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z" />
        <path d="M14 2v4a2 2 0 0 0 2 2h4" />
        <path d="M10 9H8" />
        <path d="M16 13H8" />
        <path d="M16 17H8" />
      </IconWrap>
    );
    const CheckCircle2 = ({ className }) => (
      <IconWrap className={className}>
        <circle cx="12" cy="12" r="10" />
        <path d="m9 12 2 2 4-4" />
      </IconWrap>
    );
    const AlertCircle = ({ className }) => (
      <IconWrap className={className}>
        <circle cx="12" cy="12" r="10" />
        <line x1="12" x2="12" y1="8" y2="12" />
        <line x1="12" x2="12.01" y1="16" y2="16" />
      </IconWrap>
    );
    const Globe = ({ className }) => (
      <IconWrap className={className}>
        <circle cx="12" cy="12" r="10" />
        <path d="M12 2a14.5 14.5 0 0 0 0 20 14.5 14.5 0 0 0 0-20" />
        <path d="M2 12h20" />
      </IconWrap>
    );
    const Lock = ({ className }) => (
      <IconWrap className={className}>
        <rect width="18" height="11" x="3" y="11" rx="2" ry="2" />
        <path d="M7 11V7a5 5 0 0 1 10 0v4" />
      </IconWrap>
    );
    const Calendar = ({ className }) => (
      <IconWrap className={className}>
        <rect width="18" height="18" x="3" y="4" rx="2" ry="2" />
        <line x1="16" x2="16" y1="2" y2="6" />
        <line x1="8" x2="8" y1="2" y2="6" />
        <line x1="3" x2="21" y1="10" y2="10" />
      </IconWrap>
    );
    const KeyIcon = ({ className }) => (
      <IconWrap className={className}>
        <circle cx="7.5" cy="15.5" r="5.5" />
        <path d="m21 2-9.6 9.6" />
        <path d="m15.5 7.5 3 3L22 7l-3-3" />
      </IconWrap>
    );

    // =========================================================================
    // CONSTANTS & LOCALIZATION DICTIONARIES
    // =========================================================================
    const LOCAL_THEMES_KEY = 'campaign_rule_formatter_themes_v1';
    const LOCAL_API_KEY_STORAGE = 'campaign_rule_formatter_gemini_key_v1';

    const EN_MONTH_INDEX = {
      jan: 0, january: 0,
      feb: 1, february: 1,
      mar: 2, march: 2,
      apr: 3, april: 3,
      may: 4,
      jun: 5, june: 5,
      jul: 6, july: 6,
      aug: 7, august: 7,
      sep: 8, sept: 8, september: 8,
      oct: 9, october: 9,
      nov: 10, november: 10,
      dec: 11, december: 11
    };

    const EN_MONTH_NAMES = [
      'January', 'February', 'March', 'April', 'May', 'June',
      'July', 'August', 'September', 'October', 'November', 'December'
    ];

    const KNOWN_REGIONS = new Set([
      'US', 'UK', 'CA', 'MX', 'LT', 'HK', 'AU', 'NZ', 'MY', 'AE',
      'EU', 'NL', 'DE', 'PL', 'FR', 'IT', 'ES', 'PT', 'EM', 'SG',
      'TW', 'JP', 'KR', 'IE', 'BE', 'AT', 'HU', 'CZ'
    ]);

    const EURO_REGIONS = ['EU', 'NL', 'DE', 'FR', 'IT', 'ES', 'PT', 'IE', 'BE', 'AT'];
    const USD_REGIONS = ['US', 'LT'];

    const RESERVED_NON_CODE_WORDS = new Set([
      'NONE', 'NULL', 'GIFT', 'GIFTS', 'FREE', 'RULE', 'CODE', 'CODES',
      'VALUE', 'ENDS', 'DATE', 'MOV1', 'MOV2', 'MOV3', 'SALE', 'DEAL',
      'SHOP', 'LOGIN', 'CLAIM', 'OFFER', 'EMAIL', 'THEME'
    ]);

    const TYPO_FIXES = [
      { regex: /\bshincare\b/gi, replacement: 'Skincare' },
      { regex: /\bskin\s*care\b/gi, replacement: 'Skincare' },
      { regex: /\bmakup\b/gi, replacement: 'Makeup' },
      { regex: /\bmake\s*up\b/gi, replacement: 'Makeup' },
      { regex: /\bbody\s*care\b/gi, replacement: 'Bodycare' },
      { regex: /\bhair\s*care\b/gi, replacement: 'Haircare' },
      { regex: /\bsun\s*care\b/gi, replacement: 'Suncare' }
    ];

    const CATEGORY_TRANSLATIONS = {
      skincare: {
        FR: 'les soins de la peau', DE: 'Hautpflege', ES: 'cuidado de la piel',
        IT: 'la cura della pelle', NL: 'huidverzorging', HK: '護膚品',
        PT: 'cuidados com a pele', MX: 'cuidado de la piel', PL: 'pielęgnację skóry',
        LT: 'cuidado de la piel', HU: 'bőrápolásra', CZ: 'péči o pleť', AE: 'Skincare'
      },
      makeup: {
        FR: 'le maquillage', DE: 'Make-up', ES: 'maquillaje',
        IT: 'il make-up', NL: 'make-up', HK: '彩妝產品',
        PT: 'maquilhagem', MX: 'maquillaje', PL: 'makijaż',
        LT: 'maquillaje', HU: 'sminkekre', CZ: 'make-up', AE: 'Makeup'
      },
      haircare: {
        FR: 'les soins capillaires', DE: 'Haarpflege', ES: 'cuidado capilar',
        IT: 'la cura dei capelli', NL: 'haarverzorging', HK: '護髮產品',
        PT: 'cuidados capilares', MX: 'cuidado del cabello', PL: 'pielęgnację włosów',
        LT: 'cuidado del cabello', HU: 'hajápolásra', CZ: 'péči o vlasy', AE: 'Haircare'
      },
      bodycare: {
        FR: 'les soins du corps', DE: 'Körperpflege', ES: 'cuidado corporal',
        IT: 'la cura del corpo', NL: 'lichaamsverzorging', HK: '身體護理產品',
        PT: 'cuidados corporais', MX: 'cuidado corporal', PL: 'pielęgnację ciała',
        LT: 'cuidado corporal', HU: 'testápolásra', CZ: 'péči o tělo', AE: 'Bodycare'
      },
      suncare: {
        FR: 'les soins solaires', DE: 'Sonnenpflege', ES: 'protección solar',
        IT: 'la protezione solare', NL: 'zonverzorging', HK: '防曬產品',
        PT: 'proteção solar', MX: 'protección solar', PL: 'ochronę przeciwsłoneczną',
        LT: 'protección solar', HU: 'fényvédelemre', CZ: 'sluneční péči', AE: 'Suncare'
      },
      others: {
        FR: 'le reste', DE: 'alles andere', ES: 'otros productos',
        IT: 'altri prodotti', NL: 'overige producten', HK: '其他產品',
        PT: 'outros produtos', MX: 'otros productos', PL: 'pozostałe produkty',
        LT: 'otros productos', HU: 'minden másra', CZ: 'ostatní produkty', AE: 'others'
      }
    };

    const TARGET_LOCALES = [
      {
        id: 'FR', num: 1, label: 'FRENCH (FR)', aiLang: 'French (France)',
        regionPriority: ['FR', 'EU', 'DE'], currencyKey: 'EUR', defaultOn: true,
        fixed: {
          header: 'EMAIL EXCLUSIF',
          codeLabel: 'Code :',
          cta: 'Connectez-vous et réclamez maintenant',
          tnc: [
            '*Vous pourriez recevoir des produits différents si le cadeau gratuit est épuisé.',
            '*Offre en quantité limitée'
          ]
        },
        valueLabel: 'VALEUR'
      },
      {
        id: 'DE', num: 2, label: 'GERMAN (DE)', aiLang: 'German',
        regionPriority: ['DE', 'EU', 'FR'], currencyKey: 'EUR', defaultOn: true,
        fixed: {
          header: 'E-MAIL EXKLUSIV',
          codeLabel: 'Code:',
          cta: 'Jetzt einloggen und sichern',
          tnc: [
            '*Sie können andere Produkte erhalten, wenn das Gratisgeschenk ausverkauft ist.',
            '*Angebot nur in begrenzter Stückzahl'
          ]
        },
        valueLabel: 'WERT'
      },
      {
        id: 'ES', num: 3, label: 'SPANISH (ES)', aiLang: 'Spanish (Spain)',
        regionPriority: ['ES', 'EU', 'FR'], currencyKey: 'EUR', defaultOn: true,
        fixed: {
          header: 'EMAIL EXCLUSIVO',
          codeLabel: 'Código:',
          cta: 'Inicia sesión y reclama ahora',
          tnc: [
            '*Puede recibir productos diferentes si el regalo gratuito está agotado.',
            '*Oferta de cantidad limitada'
          ]
        },
        valueLabel: 'VALOR'
      },
      {
        id: 'IT', num: 4, label: 'ITALIAN (IT)', aiLang: 'Italian',
        regionPriority: ['IT', 'EU', 'FR'], currencyKey: 'EUR', defaultOn: true,
        fixed: {
          header: 'EMAIL ESCLUSIVA',
          codeLabel: 'Codice:',
          cta: 'Accedi e reclama subito',
          tnc: [
            '*Potresti ricevere prodotti diversi se il regalo gratuito è esaurito.',
            '*Offerta a quantità limitata'
          ]
        },
        valueLabel: 'VALORE'
      },
      {
        id: 'NL', num: 5, label: 'DUTCH (NL)', aiLang: 'Dutch',
        regionPriority: ['NL', 'EU', 'DE'], currencyKey: 'EUR', defaultOn: true,
        fixed: {
          header: 'EMAIL EXCLUSIEF',
          codeLabel: 'Code:',
          cta: 'Log in en claim nu',
          tnc: [
            '*Je kunt andere producten ontvangen als het gratis cadeau niet op voorraad is.',
            '*Aanbod geldig zolang de voorraad strekt'
          ]
        },
        valueLabel: 'WAARDE'
      },
      {
        id: 'HK', num: 6, label: 'TRADITIONAL CHINESE (HK)', aiLang: 'Traditional Chinese (Hong Kong marketing style)',
        regionPriority: ['HK'], currencyKey: 'HKD', defaultOn: true,
        fixed: {
          header: '電郵獨家優惠',
          codeLabel: 'Code:',
          cta: '立即登入兌換',
          tnc: [
            '*若指定禮品缺貨，將送出其他禮品。',
            '*禮品數量有限，送完即止。'
          ]
        },
        valueLabel: '價值'
      },
      {
        id: 'PT', num: 7, label: 'PORTUGUESE (PT)', aiLang: 'European Portuguese (Portugal)',
        regionPriority: ['PT', 'EU', 'ES'], currencyKey: 'EUR', defaultOn: true,
        fixed: {
          header: 'EMAIL EXCLUSIVO',
          codeLabel: 'Código:',
          cta: 'Faça login e reivindique agora',
          tnc: [
            '*Poderá receber produtos diferentes se a oferta gratuita estiver esąda.',
            '*Oferta de quantidade limitada'
          ]
        },
        valueLabel: 'VALOR'
      },
      {
        id: 'MX', num: 8, label: 'SPANISH (MX)', aiLang: 'Mexican / LATAM Spanish',
        regionPriority: ['MX', 'LT', 'US'], currencyKey: 'MXN', defaultOn: true,
        fixed: {
          header: 'EMAIL EXCLUSIVO',
          codeLabel: 'Código:',
          cta: 'Inicia sesión y reclama ahora',
          tnc: [
            '*Puedes recibir productos diferentes si el regalo gratuito está agotado.',
            '*Oferta por cantidad limitada'
          ]
        },
        valueLabel: 'VALOR'
      },
      {
        id: 'PL', num: 9, label: 'POLISH (PL)', aiLang: 'Polish',
        regionPriority: ['PL', 'EU', 'DE'], currencyKey: 'PLN', defaultOn: true,
        fixed: {
          header: 'TYLKO W E-MAILU',
          codeLabel: 'Kod:',
          cta: 'Zaloguj się i odbierz teraz',
          tnc: [
            '*Możesz otrzymać inne produkty, jeśli darmowy prezent jest wyprzedany.',
            '*Oferta o ograniczonej dostępności'
          ]
        },
        valueLabel: 'WARTOŚĆ'
      },
      {
        id: 'LT', num: 10, label: 'SPANISH (LT / USD)', aiLang: 'Latin American Spanish',
        regionPriority: ['LT', 'MX', 'US'], currencyKey: 'USD', defaultOn: true,
        fixed: {
          header: 'EMAIL EXCLUSIVO',
          codeLabel: 'Código:',
          cta: 'Inicia sesión y reclama ahora',
          tnc: [
            '*Puedes recibir productos diferentes si el regalo gratuito está agotado.',
            '*Oferta por cantidad limitada'
          ]
        },
        valueLabel: 'VALOR'
      },
      {
        id: 'HU', num: 11, label: 'HUNGARIAN (HU)', aiLang: 'Hungarian',
        regionPriority: ['HU', 'EU', 'DE', 'FR'], currencyKey: 'EUR', defaultOn: true,
        fixed: {
          header: 'E-MAIL EXKLUZÍV',
          codeLabel: 'Kód:',
          cta: 'Jelentkezz be az igényléshez',
          tnc: [
            '*A kijelölt ajándék eltérő lehet, ha az ingyenes ajándék kifogyott.',
            '*Korlátozott mennyiségű ajánlat'
          ]
        },
        valueLabel: 'ÉRTÉK'
      },
      {
        id: 'CZ', num: 12, label: 'CZECH (CZ)', aiLang: 'Czech',
        regionPriority: ['CZ', 'EU', 'DE', 'FR'], currencyKey: 'EUR', defaultOn: true,
        fixed: {
          header: 'EMAILOVÝ EXKLUZIV',
          codeLabel: 'Kód:',
          cta: 'Přihlaste se pro uplatnění',
          tnc: [
            '*Pokud je dárek zdarma vyprodán, můžete obdržet jiné produkty.',
            '*Nabídka v omezeném množství'
          ]
        },
        valueLabel: 'HODNOTA'
      },
      {
        id: 'AE', num: 13, label: 'ENGLISH (AE)', aiLang: 'English',
        regionPriority: ['AE', 'EM', 'US'], currencyKey: 'AED', defaultOn: false,
        fixed: {
          header: 'EMAIL EXCLUSIVE',
          codeLabel: 'Code:',
          cta: 'Login To Claim Now',
          tnc: [
            '*You may receive different products if the free gift is out of stock.',
            '*Limited Quantity Offer'
          ]
        },
        valueLabel: 'VALUE'
      }
    ];

    // Ensure Portuguese T&C exact spelling matches specification
    TARGET_LOCALES[6].fixed.tnc[0] =
      '*Poderá receber produtos diferentes se a oferta gratuita estiver esgotada.';

    // =========================================================================
    // PARSING & FORMATTING ENGINE
    // =========================================================================
    function fixCategoryTypos(str) {
      if (!str) return '';
      let out = str.trim();
      TYPO_FIXES.forEach(({ regex, replacement }) => {
        out = out.replace(regex, replacement);
      });
      return out;
    }

    function containsCJK(str) {
      return /[\u3040-\u30ff\u3400-\u4dbf\u4e00-\u9fff\uf900-\ufaff\uff66-\uff9f]/.test(str);
    }

    function hasCurrencyTokens(str) {
      if (!str) return false;
      return /(?:AU\$|CA\$|NZ\$|HK\$|MX\$|\$\s*\d|£\s*\d|\d\s*€|€\s*\d|RM\s*\d|AED\s*\d|\d\s*zł)/i.test(str);
    }

    function isLikelyStandalonePromoCode(str) {
      if (!str) return false;
      const clean = str.trim();
      if (/^Code\s*[:\-]\s*[A-Z0-9_\-]{3,18}$/i.test(clean)) return true;
      if (!/^[A-Z0-9]{4,14}$/i.test(clean)) return false;
      const upper = clean.toUpperCase();
      if (KNOWN_REGIONS.has(upper) || RESERVED_NON_CODE_WORDS.has(upper)) return false;
      const isAllUpper = clean === upper && /[A-Z]/.test(clean);
      const isAlphaNum = /[A-Z]/i.test(clean) && /\d/.test(clean);
      return isAllUpper || isAlphaNum;
    }

    function parseStructuredDate(rawDateStr, defaultYear) {
      const fallbackYear = defaultYear || new Date().getFullYear();
      if (!rawDateStr) return null;
      const clean = rawDateStr.trim().replace(/^ends\s*[:\-]?\s*/i, '').trim();
      if (!clean) return null;

      const dmyMatch = clean.match(/^(\d{1,2})(?:st|nd|rd|th)?\s+([a-zA-Z]+)(?:\s+(\d{4}))?$/i);
      if (dmyMatch && EN_MONTH_INDEX[dmyMatch[2].toLowerCase()] !== undefined) {
        const day = parseInt(dmyMatch[1], 10);
        if (day >= 1 && day <= 31) {
          return {
            day,
            monthIndex: EN_MONTH_INDEX[dmyMatch[2].toLowerCase()],
            year: dmyMatch[3] ? parseInt(dmyMatch[3], 10) : fallbackYear
          };
        }
      }

      const mdyMatch = clean.match(/^([a-zA-Z]+)\s+(\d{1,2})(?:st|nd|rd|th)?(?:,?\s+(\d{4}))?$/i);
      if (mdyMatch && EN_MONTH_INDEX[mdyMatch[1].toLowerCase()] !== undefined) {
        const day = parseInt(mdyMatch[2], 10);
        if (day >= 1 && day <= 31) {
          return {
            day,
            monthIndex: EN_MONTH_INDEX[mdyMatch[1].toLowerCase()],
            year: mdyMatch[3] ? parseInt(mdyMatch[3], 10) : fallbackYear
          };
        }
      }

      const slashMatch = clean.match(/^(\d{1,2})[\/\-](\d{1,2})(?:[\/\-](\d{2,4}))?$/);
      if (slashMatch) {
        const day = parseInt(slashMatch[1], 10);
        const m = parseInt(slashMatch[2], 10);
        let y = slashMatch[3] ? parseInt(slashMatch[3], 10) : fallbackYear;
        if (y < 100) y += 2000;
        if (day >= 1 && day <= 31 && m >= 1 && m <= 12) {
          return { day, monthIndex: m - 1, year: y };
        }
      }

      return null;
    }

    function parseAndExpandDate(rawDateStr, defaultYear) {
      const dt = parseStructuredDate(rawDateStr, defaultYear);
      if (!dt) return (rawDateStr || '').trim().replace(/^ends\s*[:\-]?\s*/i, '').trim();
      return `${dt.day} ${EN_MONTH_NAMES[dt.monthIndex]} ${dt.year}`;
    }

    function isDateLine(line, defaultYear) {
      if (!line) return false;
      if (/^ends\s+\d{1,2}\s+[a-zA-Z]+/i.test(line.trim())) return true;
      return parseStructuredDate(line, defaultYear) !== null;
    }

    function formatLocalizedEndDate(dateObj, localeId, rawFallback = '') {
      if (!dateObj) return rawFallback ? rawFallback : '';
      const { day, monthIndex, year } = dateObj;
      const jsDate = new Date(year, monthIndex, day);

      const monthName = (bcp47, lower = true) => {
        const m = new Intl.DateTimeFormat(bcp47, { month: 'long' }).format(jsDate);
        return lower ? m.toLowerCase() : m;
      };

      switch (localeId) {
        case 'FR':
          return `Offre valable jusqu'au ${day} ${monthName('fr-FR', true)} ${year}`;
        case 'DE': {
          const m = monthName('de-DE', false);
          const cap = m.charAt(0).toUpperCase() + m.slice(1);
          return `Gültig bis zum ${day}. ${cap} ${year}`;
        }
        case 'ES':
        case 'MX':
        case 'LT':
          return `Finaliza el ${day} de ${monthName('es-ES', true)} de ${year}`;
        case 'IT':
          return `Scade il ${day} ${monthName('it-IT', true)} ${year}`;
        case 'NL':
          return `Eindigt op ${day} ${monthName('nl-NL', true)} ${year}`;
        case 'HK':
          return `優惠有效期至 ${year}年${monthIndex + 1}月${day}日`;
        case 'PT':
          return `Termina a ${day} de ${monthName('pt-PT', true)} de ${year}`;
        case 'PL': {
          const dm = new Intl.DateTimeFormat('pl-PL', { day: 'numeric', month: 'long' }).format(jsDate);
          return `Oferta ważna do ${dm} ${year} r.`;
        }
        case 'HU':
          return `A promóció érvényes: ${year}. ${monthName('hu-HU', true)} ${day}-ig`;
        case 'CZ': {
          const dm = new Intl.DateTimeFormat('cs-CZ', { day: 'numeric', month: 'long' }).format(jsDate);
          return `Platí do ${dm} ${year}`;
        }
        case 'AE':
        default:
          return `Ends ${day} ${EN_MONTH_NAMES[monthIndex]} ${year}`;
      }
    }

    function extractSkuAndName(giftStr) {
      if (!giftStr) return { sku: '', name: '', explicitMovIndex: null };
      let text = giftStr.trim().replace(/^(?:[\-\*•]|\d+[\.\)])\s+/, '').trim();

      let explicitMovIndex = null;
      const movPrefixMatch = text.match(/^(?:\(?\s*MOV\s*(\d+)\s*\)?)\s*[:\-]?\s+/i);
      if (movPrefixMatch) {
        explicitMovIndex = Math.max(0, parseInt(movPrefixMatch[1], 10) - 1);
        text = text.slice(movPrefixMatch[0].length).trim();
      }

      const skuRegex = /\b(BVA[A-Z0-9]{10,25}|[A-Z]{4,}[0-9][A-Z0-9]{9,22})\b/;
      const match = text.match(skuRegex);

      if (match) {
        const sku = match[1];
        const name = text
          .replace(sku, '')
          .replace(/\s{2,}/g, ' ')
          .replace(/^[\s\-–:]+|[\s\-–:]+$/g, '')
          .trim();
        return { sku, name, explicitMovIndex };
      }

      return { sku: '', name: text, explicitMovIndex };
    }

    function splitMovAndGluedGift(rawMovLine) {
      let line = rawMovLine
        .trim()
        .replace(/^(?:Free\s+Gift\s+on\s+orders|Orders\s+on)\s+/i, '')
        .trim();

      let label = '';
      const labelMatch = line.match(/^(?:\(?(MOV\s*\d+)\)?)\s*[:\-]?\s*/i);
      if (labelMatch) {
        label = labelMatch[1].toUpperCase().replace(/\s+/, ' ');
        line = line.slice(labelMatch[0].length).trim();
      }

      let cutIndex = -1;
      const stylevanaMatch = line.match(/Stylevana\s*\-/i);
      const skuMatch = line.match(/\b(?:BVA[A-Z0-9]{10,25}|[A-Z]{4,}[0-9][A-Z0-9]{9,22})\b/);
      const zlGlueMatch = line.match(/zł\s*([A-Z][a-zA-Z]{2,}\s*\-)/);

      if (stylevanaMatch && stylevanaMatch.index > 4) {
        cutIndex = stylevanaMatch.index;
      }
      if (skuMatch && skuMatch.index > 4 && (cutIndex === -1 || skuMatch.index < cutIndex)) {
        cutIndex = skuMatch.index;
      }
      if (zlGlueMatch && zlGlueMatch.index > 4) {
        const brandStart = zlGlueMatch.index + zlGlueMatch[0].indexOf(zlGlueMatch[1]);
        if (cutIndex === -1 || brandStart < cutIndex) {
          cutIndex = brandStart;
        }
      }

      if (cutIndex > 4) {
        const currencies = line.slice(0, cutIndex).trim().replace(/\/$/, '').trim();
        const giftPart = line.slice(cutIndex).trim();
        return { label, currencies, inlineGiftRaw: giftPart };
      }

      return { label, currencies: line, inlineGiftRaw: '' };
    }

    function stripNoMovCurrencies(currencyStr, noMovRegionsSet, movRegionsSet = new Set()) {
      if (!currencyStr || !noMovRegionsSet || noMovRegionsSet.size === 0) return currencyStr;

      const hasEuroNoMov = EURO_REGIONS.some((r) => noMovRegionsSet.has(r));
      const hasEuroWithMov = EURO_REGIONS.some((r) => movRegionsSet.has(r));
      const shouldStripEur = hasEuroNoMov && !hasEuroWithMov;

      const hasUsdNoMov = USD_REGIONS.some((r) => noMovRegionsSet.has(r));
      const hasUsdWithMov = USD_REGIONS.some((r) => movRegionsSet.has(r));
      const shouldStripUsd = hasUsdNoMov && !hasUsdWithMov;

      const segments = currencyStr.split('/').map((s) => s.trim()).filter(Boolean);
      const filtered = segments.filter((seg) => {
        if (noMovRegionsSet.has('HK') && !movRegionsSet.has('HK') && /^HK\$\s*\d+/i.test(seg)) return false;
        if (noMovRegionsSet.has('AU') && !movRegionsSet.has('AU') && /^AU\$\s*\d+/i.test(seg)) return false;
        if (noMovRegionsSet.has('CA') && !movRegionsSet.has('CA') && /^CA\$\s*\d+/i.test(seg)) return false;
        if (noMovRegionsSet.has('NZ') && !movRegionsSet.has('NZ') && /^NZ\$\s*\d+/i.test(seg)) return false;
        if (noMovRegionsSet.has('MX') && !movRegionsSet.has('MX') && /^MX\$\s*\d+/i.test(seg)) return false;
        if (noMovRegionsSet.has('UK') && !movRegionsSet.has('UK') && /^£\s*\d+/i.test(seg)) return false;
        if (noMovRegionsSet.has('MY') && !movRegionsSet.has('MY') && /^RM\s*\d+/i.test(seg)) return false;
        if (noMovRegionsSet.has('AE') && !movRegionsSet.has('AE') && /^AED\s*\d+/i.test(seg)) return false;
        if (noMovRegionsSet.has('PL') && !movRegionsSet.has('PL') && /zł$/i.test(seg)) return false;
        if (shouldStripEur && (/€$/i.test(seg) || /^€\s*\d+/i.test(seg))) return false;
        if (shouldStripUsd && /^\$\s*\d+/.test(seg)) return false;
        return true;
      });

      return filtered.join(' / ');
    }

    function normalizeValueLine(rawVal) {
      if (!rawVal) return '';
      const body = rawVal
        .trim()
        .replace(/^[\(\[]?\s*VALUE\s*[:\-]?\s*/i, '')
        .replace(/[\)\]]$/, '')
        .trim();
      if (!body) return '';
      const parts = body.split('/').map((p) => p.trim()).filter(Boolean);
      return `VALUE ${parts.join(' / ')}`;
    }

    function extractLeadingRegions(str) {
      const normalized = str.trim().replace(/([A-Za-z]{2})\s*[\/,]\s*(?=[A-Za-z]{2}\b)/g, '$1 ');
      const tokens = normalized.split(/\s+/);
      const regTokens = [];
      let idx = 0;
      while (idx < tokens.length) {
        const cleanTok = tokens[idx].toUpperCase().replace(/[,:]$/, '');
        if (KNOWN_REGIONS.has(cleanTok)) {
          regTokens.push(cleanTok);
          idx++;
        } else {
          break;
        }
      }
      if (regTokens.length === 0) return null;
      return {
        regions: regTokens.join(' '),
        rest: tokens.slice(idx).join(' ').trim()
      };
    }

    function parseDiscountLine(rawLine) {
      let line = rawLine.trim();
      if (!line) return null;

      if (line.startsWith('+') || /mini\s*gifts?|bonus\s*gifts?/i.test(line)) {
        return { type: 'perk', text: line.replace(/^\+\s*/, '').trim() };
      }

      let hasNoMov = false;
      if (/\(\s*no\s*mov\s*\)/i.test(line) || /\bno\s*mov\b/i.test(line)) {
        hasNoMov = true;
        line = line
          .replace(/\(\s*no\s*mov\s*\)/gi, ' ')
          .replace(/[\-–]?\s*\bno\s*mov\b\s*[\-–]?/gi, ' ')
          .replace(/\s{2,}/g, ' ')
          .trim();
      }

      const lead = extractLeadingRegions(line);
      if (!lead) return null;

      const { regions, rest: rawRest } = lead;
      const rest = rawRest.replace(/^[:\-–]\s*/, '').trim();
      const regionList = regions.split(' ').filter(Boolean);

      if (!rest) {
        return { type: 'region_header_only', regions, regionList, hasNoMov };
      }

      const catSplitMatch = rest.match(
        /^(\d{1,2})\s*%?\s*(?:off\s+)?(?:on\s+)?([a-zA-Z][a-zA-Z\-\s]{0,24}?)\s*(?:[,\/&]|\band\b|\s)\s*(\d{1,2})\s*%?\s*(?:off\s+)?(?:on\s+)?(all\s+others|others|[a-zA-Z][a-zA-Z\-\s]{1,24})$/i
      );
      if (catSplitMatch) {
        const pct1 = catSplitMatch[1];
        const cat1 = fixCategoryTypos(catSplitMatch[2]);
        const pct2 = catSplitMatch[3];
        const cat2Raw = catSplitMatch[4].trim();
        const cat2 = /^(?:all\s+)?others$/i.test(cat2Raw) ? 'others' : fixCategoryTypos(cat2Raw);

        return {
          type: 'category_split',
          regions,
          regionList,
          hasNoMov,
          lines: [
            `${regions}${hasNoMov ? ' (No MOV)' : ''}`,
            `${pct1}% off on ${cat1}`,
            `${pct2}% on ${cat2}`
          ]
        };
      }

      const multiTierClean = rest.replace(/\s*off$/i, '').trim();
      if (/^\d{1,2}\s*%?(?:\s*(?:[\/,&\-]|\s)\s*\d{1,2}\s*%?)+$/.test(multiTierClean)) {
        const nums = multiTierClean.match(/\d{1,2}/g) || [];
        if (nums.length >= 2) {
          return {
            type: 'multi_tier',
            regions,
            regionList,
            hasNoMov,
            tiers: nums,
            formatted: `${regions}${hasNoMov ? ' (No MOV)' : ''} ${nums.map((n) => `${n}%`).join(' / ')}`
          };
        }
      }

      const oneTierMatch = rest.match(/^(\d{1,2})\s*%?(?:\s*off)?$/i);
      if (oneTierMatch) {
        return {
          type: 'single_tier',
          regions,
          regionList,
          hasNoMov,
          tiers: [oneTierMatch[1]],
          formatted: `${regions}${hasNoMov ? ' (No MOV)' : ''} ${oneTierMatch[1]}%`
        };
      }

      return null;
    }

    function isAllRegionTokens(line) {
      const tokens = line.trim().split(/\s+/).filter(Boolean);
      if (tokens.length === 0) return false;
      return tokens.every((t) => KNOWN_REGIONS.has(t.toUpperCase()));
    }

    function parseTemplateBlueprint(templateText) {
      if (!templateText || !templateText.trim()) return null;

      const rawLines = templateText.replace(/\r\n/g, '\n').split('\n');
      const nonEmpty = rawLines.map((l) => l.trim()).filter(Boolean);
      if (nonEmpty.length === 0) return null;

      let header = 'EMAIL EXCLUSIVE';
      const firstUpper = nonEmpty.find(
        (l) =>
          /^[A-Z\s!&]{5,}$/.test(l) &&
          !/^VALUE\b/.test(l) &&
          !/^CODE\b/i.test(l) &&
          !/^(LOGIN|LOG\s+IN|SHOP\s+NOW|CLAIM\s+NOW)\b/.test(l) &&
          !isAllRegionTokens(l) &&
          (/\s/.test(l) || /EXCLUSIVE|SALE|VIP|OFFER/.test(l))
      );
      if (firstUpper) header = firstUpper;

      let movPrefix = null;
      for (const l of nonEmpty) {
        const movMatch = l.match(/^(Free\s+Gift\s+on\s+orders|Orders\s+on)\s+/i);
        if (movMatch) {
          movPrefix = movMatch[1] + ' ';
          break;
        }
      }

      let skuPosition = 'first';
      for (const l of nonEmpty) {
        const skuMatch = l.match(/\b(BVA[A-Z0-9]{10,25}|[A-Z]{4,}[0-9][A-Z0-9]{9,22})\b/);
        if (skuMatch) {
          skuPosition = skuMatch.index > 10 ? 'end' : 'first';
          break;
        }
      }

      let ctaText = null;
      let blankLineBetweenCodeAndCta = false;
      const codeLineIdx = rawLines.findIndex((l) => /^Code\s*:/i.test(l.trim()));
      if (codeLineIdx !== -1) {
        for (let j = codeLineIdx + 1; j < rawLines.length; j++) {
          const candidate = rawLines[j].trim();
          if (!candidate) continue;
          if (/^Ends\s+/i.test(candidate) || candidate.startsWith('*')) break;
          ctaText = candidate;
          blankLineBetweenCodeAndCta = j - codeLineIdx > 1;
          break;
        }
      } else {
        const fallbackCta = nonEmpty.find((l) =>
          /^(Login\s+To\s+Claim\s+Now|Log\s+In\s+to\s+Unlock\s+Your\s+Offer|Shop\s+Now|Claim\s+Now)/i.test(l)
        );
        if (fallbackCta) ctaText = fallbackCta;
      }

      const disclaimers = nonEmpty.filter((l) => l.startsWith('*'));

      return {
        header,
        movPrefix,
        skuPosition,
        ctaText,
        blankLineBetweenCodeAndCta,
        disclaimers
      };
    }

    function parseMasterEnglishCampaign(rawText, defaultYear) {
      const activeYear = defaultYear || new Date().getFullYear();
      const parsed = {
        extractedTheme: '',
        extractedHkTagline: '',
        enTagline: '',
        discountBlocks: [],
        noMovRegions: new Set(),
        movRegions: new Set(),
        perks: [],
        movs: [],
        gifts: [],
        values: [],
        code: '',
        endDate: ''
      };

      if (!rawText || !rawText.trim()) return parsed;

      const rawLines = rawText.replace(/\r\n/g, '\n').split('\n');
      let capturingHkLines = false;
      let capturingOtherCjkLang = false;
      let skipNonEnglishBlock = false;
      let currentSection = 'auto';
      const cleanEnglishLines = [];
      const hkLines = [];

      for (let i = 0; i < rawLines.length; i++) {
        const trimmed = rawLines[i].trim();

        if (/^-{3,}$/.test(trimmed)) {
          skipNonEnglishBlock = false;
          capturingHkLines = false;
          capturingOtherCjkLang = false;
          if (currentSection === 'auto' || currentSection === 'tagline') {
            currentSection = 'body';
          }
          continue;
        }

        if (!trimmed) continue;

        const themeMatch = trimmed.match(/^Theme\s*[:：\-]\s*(.+)$/i);
        if (themeMatch) {
          parsed.extractedTheme = themeMatch[1].trim();
          skipNonEnglishBlock = false;
          capturingHkLines = false;
          capturingOtherCjkLang = false;
          continue;
        }

        const hkHeaderMatch = trimmed.match(
          /^(?:\[?\(?HK\)?\]?|HK\s*Tagline|TC|ZH(?:\-HK)?|TW)\s*(?:[:：]\s*(.*)|\-\s*(.*[\u3400-\u9fff].*))$/i
        );
        if (hkHeaderMatch) {
          const candidateRest = (hkHeaderMatch[1] ?? hkHeaderMatch[2] ?? '').trim();
          const looksLikeDiscount = /^\d{1,2}\s*%/.test(candidateRest) || /\bno\s*mov\b/i.test(candidateRest);
          if (!looksLikeDiscount) {
            capturingHkLines = true;
            capturingOtherCjkLang = false;
            skipNonEnglishBlock = true;
            if (candidateRest) hkLines.push(candidateRest);
            continue;
          }
        }

        const regHeaderMatch = trimmed.match(
          /^(CN|JP|KR|FR|DE|ES|IT|NL|PL|PT|HU|CZ)\s*[:：]\s*(.*)$/i
        );
        if (regHeaderMatch) {
          const code = regHeaderMatch[1].toUpperCase();
          const restOfReg = (regHeaderMatch[2] || '').trim();
          const looksLikeDiscount = /^\d{1,2}\s*%/.test(restOfReg) || /\bno\s*mov\b/i.test(restOfReg);
          if (!looksLikeDiscount) {
            capturingHkLines = false;
            capturingOtherCjkLang = code === 'JP' || code === 'KR';
            skipNonEnglishBlock = true;
            continue;
          }
        }

        if (containsCJK(trimmed)) {
          if (capturingHkLines || !capturingOtherCjkLang) {
            hkLines.push(trimmed);
          }
          continue;
        }

        if (skipNonEnglishBlock) {
          skipNonEnglishBlock = false;
          capturingHkLines = false;
          capturingOtherCjkLang = false;
        }

        if (/^(Rule\s*[:\-]?|EMAIL\s+EXCLUSIVE)$/i.test(trimmed)) {
          continue;
        }

        const sec1 = trimmed.match(/^(?:1[\.\)]\s*)?Tagline\s*[:\-]?\s*(.*)$/i);
        if (sec1 && (/^1[\.\)]/.test(trimmed) || /^Tagline(?:\s*[:\-].*|\s*)$/i.test(trimmed))) {
          if (sec1[1].trim() && !containsCJK(sec1[1])) {
            cleanEnglishLines.push({ section: 'tagline', text: sec1[1].trim() });
            currentSection = 'auto';
          } else {
            currentSection = 'tagline';
          }
          continue;
        }

        const sec2 = trimmed.match(/^(?:2[\.\)]\s*)?Discounts?(?:\s+tiers?)?\s*[:\-]?\s*(.*)$/i);
        if (sec2 && (/^2[\.\)]/.test(trimmed) || /^Discounts?(?:\s+tiers?)?\s*[:\-]?$/i.test(trimmed))) {
          currentSection = 'discount';
          if (sec2[1].trim()) cleanEnglishLines.push({ section: 'discount', text: sec2[1].trim() });
          continue;
        }

        const sec3 = trimmed.match(/^(?:3[\.\)]\s*)?MOVs?\s*[:\-]?\s*(.*)$/i);
        if (sec3 && (/^3[\.\)]/.test(trimmed) || /^MOVs?\s*[:\-]?$/i.test(trimmed))) {
          currentSection = 'mov';
          if (sec3[1].trim()) cleanEnglishLines.push({ section: 'mov', text: sec3[1].trim() });
          continue;
        }

        const sec4 = trimmed.match(/^(?:4[\.\)]\s*)?Free\s*gifts?(?:\s*\(if any\))?\s*[:\-]?\s*(.*)$/i);
        if (sec4 && (/^4[\.\)]/.test(trimmed) || /^Free\s*gifts?(?:\s*\(if any\))?\s*[:\-]?$/i.test(trimmed))) {
          currentSection = 'gift';
          if (sec4[1].trim()) cleanEnglishLines.push({ section: 'gift', text: sec4[1].trim() });
          continue;
        }

        const sec5 = trimmed.match(/^(?:5[\.\)]\s*)?(?:Discount\s*code|Promo\s*code|Code)\s*[:\-]?\s*(.*)$/i);
        if (
          sec5 &&
          (/^5[\.\)]/.test(trimmed) ||
            /^(?:Discount\s*code|Promo\s*code|Code)\s*[:\-]/i.test(trimmed) ||
            /^(?:Discount\s*code|Promo\s*code|Code)$/i.test(trimmed))
        ) {
          if (sec5[1].trim()) {
            cleanEnglishLines.push({ section: 'code', text: sec5[1].trim() });
            currentSection = 'auto';
          } else {
            currentSection = 'code';
          }
          continue;
        }

        const sec6 = trimmed.match(/^(?:6[\.\)]\s*)?(?:End\s*day|End\s*date|Ends)\s*[:\-]?\s*(.*)$/i);
        if (
          sec6 &&
          (/^6[\.\)]/.test(trimmed) ||
            /^(?:End\s*day|End\s*date)\s*[:\-]?/i.test(trimmed) ||
            /^Ends\s*[:\-]?$/i.test(trimmed))
        ) {
          if (sec6[1].trim()) {
            cleanEnglishLines.push({ section: 'endDate', text: sec6[1].trim() });
            currentSection = 'auto';
          } else {
            currentSection = 'endDate';
          }
          continue;
        }

        cleanEnglishLines.push({ section: currentSection, text: trimmed });
      }

      if (hkLines.length > 0) {
        parsed.extractedHkTagline = hkLines.join('\n');
      }

      const inlineGifts = [];
      const standaloneGifts = [];

      for (let i = 0; i < cleanEnglishLines.length; i++) {
        const { section, text } = cleanEnglishLines[i];

        if (
          text.startsWith('*') ||
          /^(Login\s+To\s+Claim\s+Now|Log\s+In\s+to\s+Unlock\s+Your\s+Offer)$/i.test(text)
        ) {
          continue;
        }

        if (section === 'tagline' && !parsed.enTagline) {
          parsed.enTagline = text;
          continue;
        }
        if (section === 'code' && !parsed.code) {
          parsed.code = text.replace(/^Code\s*[:\-]\s*/i, '').trim().toUpperCase();
          continue;
        }
        if (section === 'endDate' && !parsed.endDate) {
          parsed.endDate = parseAndExpandDate(text, activeYear);
          continue;
        }

        if (/^[\(\[]?\s*VALUE\s*[:\-\$£€\s]/i.test(text)) {
          const normVal = normalizeValueLine(text);
          if (normVal) parsed.values.push(normVal);
          continue;
        }

        const isMovLine =
          /^(?:Free\s+Gift\s+on\s+orders|Orders\s+on)\s+/i.test(text) ||
          (/^MOV\s*\d+\b/i.test(text) && hasCurrencyTokens(text)) ||
          ((/\$/.test(text) || /£/.test(text) || /€/.test(text)) &&
            /(?:AU\$|CA\$|NZ\$|HK\$|RM\d|AED\s*\d|MX\$|zł|£|€)/i.test(text));

        if (isMovLine) {
          const { label, currencies, inlineGiftRaw } = splitMovAndGluedGift(text);
          const movIdx = parsed.movs.length;
          parsed.movs.push({
            label: label || `MOV ${movIdx + 1}`,
            currencies
          });
          if (inlineGiftRaw) {
            const { sku, name } = extractSkuAndName(inlineGiftRaw);
            if (sku || name) {
              inlineGifts.push({ sku, name, assignedMovIndex: movIdx });
            }
          }
          continue;
        }

        if (isDateLine(text, activeYear)) {
          parsed.endDate = parseAndExpandDate(text, activeYear);
          continue;
        }

        const disc = parseDiscountLine(text);
        if (disc) {
          const registerRegionMovFlags = (regList, isNoMov) => {
            regList.forEach((r) => {
              if (isNoMov) parsed.noMovRegions.add(r);
              else parsed.movRegions.add(r);
            });
          };

          if (disc.type === 'region_header_only') {
            const subLines = [`${disc.regions}${disc.hasNoMov ? ' (No MOV)' : ''}`];
            registerRegionMovFlags(disc.regionList, disc.hasNoMov);
            while (
              i + 1 < cleanEnglishLines.length &&
              /^\d{1,2}%\s*(?:off\s+)?on\s+/i.test(cleanEnglishLines[i + 1].text)
            ) {
              subLines.push(fixCategoryTypos(cleanEnglishLines[i + 1].text));
              i++;
            }
            parsed.discountBlocks.push(subLines.join('\n'));
            continue;
          }

          if (disc.type === 'perk') {
            let targetMovIndex = null;
            const movRef = disc.text.match(/mov\s*(\d+)/i);
            if (movRef) targetMovIndex = parseInt(movRef[1], 10) - 1;
            parsed.perks.push({ text: disc.text, targetMovIndex });
          } else if (disc.type === 'category_split') {
            registerRegionMovFlags(disc.regionList, disc.hasNoMov);
            parsed.discountBlocks.push(disc.lines.join('\n'));
          } else {
            registerRegionMovFlags(disc.regionList, disc.hasNoMov);
            parsed.discountBlocks.push(disc.formatted);
          }
          continue;
        }

        const hasExplicitProductSignals =
          /\bBVA[A-Z0-9]{10,25}\b/.test(text) ||
          /\bStylevana\s*\-/i.test(text) ||
          /\-\s*\d+\s*(?:ml|g|pcs|pc|sheets|pads)\b/i.test(text);

        if (!hasExplicitProductSignals && !parsed.code && isLikelyStandalonePromoCode(text)) {
          const codeMatch = text.match(/^(?:Code\s*[:\-]\s*)?([A-Z0-9_\-]{3,18})$/i);
          if (codeMatch) {
            parsed.code = codeMatch[1].toUpperCase();
            continue;
          }
        }

        const looksLikeGift =
          section === 'gift' ||
          hasExplicitProductSignals ||
          (/^(?:\(?\s*MOV\s*\d+\s*\)?)\s*[:\-]/i.test(text) && !hasCurrencyTokens(text));

        if (looksLikeGift) {
          if (!/^(none|n\/a|nil|\-)$/i.test(text)) {
            const { sku, name, explicitMovIndex } = extractSkuAndName(text);
            if (sku || name) {
              standaloneGifts.push({
                sku,
                name,
                assignedMovIndex: explicitMovIndex
              });
            }
          }
          continue;
        }

        if (!parsed.enTagline && parsed.discountBlocks.length === 0 && parsed.movs.length === 0) {
          parsed.enTagline = text;
          continue;
        }
      }

      if (parsed.movs.length >= 2) {
        const assignedStandalone = standaloneGifts.map((g) => ({
          ...g,
          assignedMovIndex: g.assignedMovIndex !== null ? g.assignedMovIndex : 0
        }));
        parsed.gifts = [...assignedStandalone, ...inlineGifts];
      } else {
        parsed.gifts = [...standaloneGifts, ...inlineGifts];
      }

      return parsed;
    }

    function formatGiftLine(gift, skuPosition = 'first') {
      const sku = (gift.sku || '').trim();
      const name = (gift.name || '').trim();
      if (sku && name) {
        return skuPosition === 'end' ? `${name} ${sku}` : `${sku} ${name}`;
      }
      return sku || name;
    }

    function buildMasterEnglishOutput(parsed, blueprint) {
      const hasParsedContent =
        parsed.enTagline ||
        parsed.discountBlocks.length > 0 ||
        parsed.movs.length > 0 ||
        parsed.gifts.length > 0 ||
        parsed.code ||
        parsed.endDate;

      if (!hasParsedContent) return '';

      const hasGifts = parsed.gifts.length > 0;
      const blocks = [];

      const header = blueprint?.header || 'EMAIL EXCLUSIVE';
      blocks.push(header);

      if (parsed.enTagline) {
        blocks.push(parsed.enTagline);
      }

      parsed.discountBlocks.forEach((b) => blocks.push(b));

      const skuPos = blueprint?.skuPosition || 'first';
      const defaultMovPrefix = hasGifts ? 'Free Gift on orders ' : 'Orders on ';
      const movPrefix = blueprint?.movPrefix || defaultMovPrefix;

      if (parsed.movs.length <= 1) {
        if (parsed.movs.length === 1) {
          const cleanCurr = stripNoMovCurrencies(
            parsed.movs[0].currencies,
            parsed.noMovRegions,
            parsed.movRegions
          );
          const perkNote =
            parsed.perks.length > 0 ? ` (+ ${parsed.perks.map((p) => p.text).join(', ')})` : '';
          if (cleanCurr) {
            blocks.push(`${movPrefix}${cleanCurr}${perkNote}`);
          }
        }

        if (parsed.gifts.length > 0) {
          const giftLines = parsed.gifts.map((g) => formatGiftLine(g, skuPos)).filter(Boolean);
          if (giftLines.length > 0) blocks.push(giftLines.join('\n'));
        }

        if (parsed.values.length > 0) {
          parsed.values.forEach((v) => blocks.push(v));
        }
      } else {
        parsed.movs.forEach((mov, idx) => {
          const cleanCurr = stripNoMovCurrencies(
            mov.currencies,
            parsed.noMovRegions,
            parsed.movRegions
          );
          const tierPerks = parsed.perks.filter(
            (p) => p.targetMovIndex === idx || (idx === 0 && p.targetMovIndex === null)
          );
          const perkSuffix =
            tierPerks.length > 0 ? ` (+ ${tierPerks.map((p) => p.text).join(', ')})` : '';
          const tierGifts = parsed.gifts.filter((g) => g.assignedMovIndex === idx);
          const tierPrefix =
            blueprint?.movPrefix ||
            (tierGifts.length > 0 || tierPerks.length > 0 ? 'Free Gift on orders ' : 'Orders on ');

          if (cleanCurr) {
            blocks.push(`${tierPrefix}(${mov.label}) ${cleanCurr}${perkSuffix}`);
          }
          if (tierGifts.length > 0) {
            blocks.push(tierGifts.map((g) => formatGiftLine(g, skuPos)).join('\n'));
          }
        });

        if (parsed.values.length > 0) {
          parsed.values.forEach((v) => blocks.push(v));
        }
      }

      const defaultCta = hasGifts ? 'Login To Claim Now' : 'Log In to Unlock Your Offer';
      const ctaText = blueprint?.ctaText || defaultCta;

      if (parsed.code) {
        if (blueprint?.blankLineBetweenCodeAndCta) {
          blocks.push(`Code: ${parsed.code}`);
          blocks.push(ctaText);
        } else {
          blocks.push(`Code: ${parsed.code}\n${ctaText}`);
        }
      } else if (hasParsedContent) {
        blocks.push(ctaText);
      }

      if (parsed.endDate) {
        blocks.push(`Ends ${parsed.endDate.replace(/^Ends\s+/i, '')}`);
      }

      if (blueprint && blueprint.disclaimers.length > 0) {
        if (hasGifts) blocks.push(blueprint.disclaimers.join('\n'));
      } else if (hasGifts) {
        blocks.push(
          '*You may receive different products if the free gift is out of stock.\n*Limited Quantity Offer'
        );
      }

      return blocks.join('\n\n');
    }

    // =========================================================================
    // STEP 2: MASTER ENGLISH EXTRACTION & 12-LANGUAGE LOCALIZATION
    // =========================================================================
    function parseCurrencyMap(slashCurrencyStr) {
      const map = {};
      if (!slashCurrencyStr) return map;

      const cleanStr = slashCurrencyStr
        .replace(/^(?:Free\s+Gift\s+on\s+orders|Orders\s+on|VALUE)\s*/i, '')
        .replace(/^\(MOV\s*\d+\)\s*/i, '')
        .replace(/\(\+\s*.*\)\s*$/g, '')
        .trim();

      const parts = cleanStr.split('/').map((s) => s.trim()).filter(Boolean);

      parts.forEach((seg) => {
        const compact = seg.replace(/\s+/g, '');
        if (/^HK\$\d+/i.test(compact)) map.HKD = compact.toUpperCase();
        else if (/^AU\$\d+/i.test(compact)) map.AUD = compact.toUpperCase();
        else if (/^CA\$\d+/i.test(compact)) map.CAD = compact.toUpperCase();
        else if (/^NZ\$\d+/i.test(compact)) map.NZD = compact.toUpperCase();
        else if (/^MX\$\d+/i.test(compact)) map.MXN = compact.toUpperCase();
        else if (/^RM\d+/i.test(compact)) map.MYR = compact.toUpperCase();
        else if (/^AED\d+/i.test(compact)) map.AED = compact.toUpperCase();
        else if (/^£\d+/i.test(compact)) map.GBP = compact;
        else if (/€$/i.test(compact) || /^€\d+/i.test(compact)) map.EUR = compact;
        else if (/zł$/i.test(compact)) map.PLN = compact;
        else if (/^\$\d+/.test(compact)) map.USD = compact;
      });

      return map;
    }

    function extractFromMasterEnglishOutput(masterText, expectedHeader = 'EMAIL EXCLUSIVE', defaultYear) {
      const activeYear = defaultYear || new Date().getFullYear();
      const data = {
        hasContent: false,
        tagline: '',
        regionOffers: {},
        movTiers: [],
        valueMaps: [],
        hasFreeGift: false,
        hasDisclaimers: false,
        code: '',
        endDateObj: null,
        endDateRaw: ''
      };

      if (!masterText || !masterText.trim()) return data;

      const lines = masterText
        .replace(/\r\n/g, '\n')
        .split('\n')
        .map((l) => l.trim())
        .filter(Boolean);

      if (lines.length === 0) return data;
      data.hasContent = true;

      const taglineLines = [];
      let bodyStarted = false;
      const normExpectedHeader = (expectedHeader || 'EMAIL EXCLUSIVE').trim().toUpperCase();

      for (let i = 0; i < lines.length; i++) {
        const line = lines[i];

        if (/^EMAIL\s+EXCLUSIVE$/i.test(line) || line.toUpperCase() === normExpectedHeader) {
          continue;
        }

        if (line.startsWith('*')) {
          bodyStarted = true;
          data.hasDisclaimers = true;
          continue;
        }

        if (
          /^(Login\s+To\s+Claim\s+Now|Log\s+In\s+to\s+Unlock\s+Your\s+Offer|Shop\s+Now|Claim\s+Now)$/i.test(line)
        ) {
          bodyStarted = true;
          continue;
        }

        const codeMatch = line.match(/^Code\s*:\s*([A-Z0-9_\-]+)/i);
        if (codeMatch) {
          bodyStarted = true;
          data.code = codeMatch[1].trim();
          continue;
        }

        if (/^Ends\s+/i.test(line) || isDateLine(line, activeYear)) {
          bodyStarted = true;
          data.endDateRaw = line;
          data.endDateObj = parseStructuredDate(line, activeYear);
          continue;
        }

        if (/^VALUE\s+/i.test(line)) {
          bodyStarted = true;
          const vMap = parseCurrencyMap(line);
          if (Object.keys(vMap).length > 0) data.valueMaps.push(vMap);
          continue;
        }

        if (
          /^(?:Free\s+Gift\s+on\s+orders|Orders\s+on)\s+/i.test(line) ||
          ((/\$/.test(line) || /€/.test(line)) && /(?:AU\$|CA\$|HK\$|AED|MX\$|zł|£|€)/i.test(line))
        ) {
          bodyStarted = true;
          const tierHasGift = /^Free\s+Gift/i.test(line);
          if (tierHasGift) data.hasFreeGift = true;
          const tierLabelMatch = line.match(/\(?(MOV\s*\d+)\)?/i);
          const cMap = parseCurrencyMap(line);
          data.movTiers.push({
            label: tierLabelMatch ? tierLabelMatch[1].toUpperCase() : '',
            currencyMap: cMap,
            hasGift: tierHasGift
          });
          continue;
        }

        if (/\b(?:BVA[A-Z0-9]{10,25}|[A-Z]{4,}[0-9][A-Z0-9]{9,22})\b/.test(line) || /\bStylevana\s*\-/i.test(line)) {
          bodyStarted = true;
          data.hasFreeGift = true;
          if (data.movTiers.length > 0) {
            data.movTiers[data.movTiers.length - 1].hasGift = true;
          }
          continue;
        }

        let cleanRegLine = line;
        let noMov = false;
        if (/\(\s*No\s*MOV\s*\)/i.test(cleanRegLine)) {
          noMov = true;
          cleanRegLine = cleanRegLine.replace(/\(\s*No\s*MOV\s*\)/gi, '').trim();
        }

        const lead = extractLeadingRegions(cleanRegLine);
        if (lead) {
          bodyStarted = true;
          const regList = lead.regions.split(' ').filter(Boolean);
          const rest = lead.rest.replace(/\s*off$/i, '').trim();

          if (!rest) {
            const catLines = [];
            while (i + 1 < lines.length && /^\d{1,2}%\s*(?:off\s+)?on\s+/i.test(lines[i + 1])) {
              catLines.push(lines[i + 1]);
              i++;
            }
            regList.forEach((r) => {
              data.regionOffers[r] = { type: 'category_split', catLines, noMov };
            });
            continue;
          }

          if (/^\d{1,2}%(?:\s*\/\s*\d{1,2}%)+$/.test(rest)) {
            const tiers = rest.match(/\d{1,2}/g) || [];
            regList.forEach((r) => {
              data.regionOffers[r] = { type: 'multi_tier', tiers, noMov };
            });
            continue;
          }

          const oneMatch = rest.match(/^(\d{1,2})%$/);
          if (oneMatch) {
            regList.forEach((r) => {
              data.regionOffers[r] = { type: 'single', pct: oneMatch[1], noMov };
            });
            continue;
          }
        }

        if (!bodyStarted) {
          taglineLines.push(line);
        }
      }

      data.tagline = taglineLines.join('\n');
      return data;
    }

    function formatDeterministicCategorySplit(localeId, catLines, mov) {
      if (!catLines || catLines.length === 0) return '';

      const translateSingleCatLine = (line) => {
        const m = line.match(/^(\d{1,2})%\s*(?:off\s+)?on\s+(.+)$/i);
        if (!m) return line;
        const pct = m[1];
        const rawCat = m[2].trim();
        const key = rawCat.toLowerCase().replace(/[\s\-]/g, '');
        const translatedCat = CATEGORY_TRANSLATIONS[key]?.[localeId] || rawCat;

        switch (localeId) {
          case 'FR': return `-${pct}% sur ${translatedCat}`;
          case 'DE': return `-${pct}% auf ${translatedCat}`;
          case 'ES':
          case 'MX':
          case 'LT': return `-${pct}% en ${translatedCat}`;
          case 'IT': return `-${pct}% su ${translatedCat}`;
          case 'NL': return `-${pct}% op ${translatedCat}`;
          case 'HK': return `${translatedCat}享 ${pct}% OFF`;
          case 'PT': return `-${pct}% em ${translatedCat}`;
          case 'PL': return `-${pct}% na ${translatedCat}`;
          case 'HU': return `-${pct}% ${translatedCat}`;
          case 'CZ': return `-${pct}% na ${translatedCat}`;
          case 'AE':
          default: return line;
        }
      };

      const localizedCats = catLines.map(translateSingleCatLine);

      if (mov) {
        switch (localeId) {
          case 'FR': localizedCats.push(`sur les commandes de ${mov}+`); break;
          case 'DE': localizedCats.push(`auf Bestellungen ab ${mov}+`); break;
          case 'ES':
          case 'MX':
          case 'LT': localizedCats.push(`en pedidos a partir de ${mov}+`); break;
          case 'IT': localizedCats.push(`sugli ordini a partire da ${mov}+`); break;
          case 'NL': localizedCats.push(`op bestellingen vanaf ${mov}+`); break;
          case 'HK': return `訂單滿 ${mov}\n${localizedCats.join('\n')}`;
          case 'PT': localizedCats.push(`em encomendas a partir de ${mov}+`); break;
          case 'PL': localizedCats.push(`przy zamówieniach od ${mov}+`); break;
          case 'HU': localizedCats.push(`${mov}+ rendelés esetén`); break;
          case 'CZ': localizedCats.push(`k objednávkám nad ${mov}+`); break;
          case 'AE':
          default: localizedCats.push(`Orders on ${mov}+`); break;
        }
      }

      return localizedCats.join('\n');
    }

    function buildLocalizedOfferLines(locale, extracted, aiOverrideOffer) {
      let offerInfo = null;
      for (const reg of locale.regionPriority) {
        if (extracted.regionOffers[reg]) {
          offerInfo = extracted.regionOffers[reg];
          break;
        }
      }

      const noMov = offerInfo?.noMov || false;
      const mov1 = noMov ? '' : extracted.movTiers[0]?.currencyMap?.[locale.currencyKey] || '';
      const globalHasGift = extracted.hasFreeGift;

      const formatSingleLine = (pct, mov, withGift) => {
        const p = pct ? `${pct}%` : '';
        switch (locale.id) {
          case 'FR':
            if (p && withGift && mov) return `-${p} + Cadeau gratuit sur les commandes de ${mov}+`;
            if (p && mov) return `-${p} sur les commandes de ${mov}+`;
            if (withGift && mov) return `Cadeau gratuit sur les commandes de ${mov}+`;
            if (p && withGift) return `-${p} + Cadeau gratuit`;
            if (withGift) return 'Cadeau gratuit';
            return p ? `-${p}` : '';
          case 'DE':
            if (p && withGift && mov) return `-${p} + Gratisgeschenk auf Bestellungen ab ${mov}+`;
            if (p && mov) return `-${p} auf Bestellungen ab ${mov}+`;
            if (withGift && mov) return `Gratisgeschenk auf Bestellungen ab ${mov}+`;
            if (p && withGift) return `-${p} + Gratisgeschenk`;
            if (withGift) return 'Gratisgeschenk';
            return p ? `-${p}` : '';
          case 'ES':
          case 'MX':
          case 'LT':
            if (p && withGift && mov) return `-${p} + Regalo gratis en pedidos a partir de ${mov}+`;
            if (p && mov) return `-${p} en pedidos a partir de ${mov}+`;
            if (withGift && mov) return `Regalo gratis en pedidos a partir de ${mov}+`;
            if (p && withGift) return `-${p} + Regalo gratis`;
            if (withGift) return 'Regalo gratis';
            return p ? `-${p}` : '';
          case 'IT':
            if (p && withGift && mov) return `-${p} + Regalo gratuito sugli ordini a partire da ${mov}+`;
            if (p && mov) return `-${p} sugli ordini a partire da ${mov}+`;
            if (withGift && mov) return `Regalo gratuito sugli ordini a partire da ${mov}+`;
            if (p && withGift) return `-${p} + Regalo gratuito`;
            if (withGift) return 'Regalo gratuito';
            return p ? `-${p}` : '';
          case 'NL':
            if (p && withGift && mov) return `-${p} + Gratis cadeau op bestellingen vanaf ${mov}+`;
            if (p && mov) return `-${p} op bestellingen vanaf ${mov}+`;
            if (withGift && mov) return `Gratis cadeau op bestellingen vanaf ${mov}+`;
            if (p && withGift) return `-${p} + Gratis cadeau`;
            if (withGift) return 'Gratis cadeau';
            return p ? `-${p}` : '';
          case 'HK':
            if (p && withGift && mov) return `訂單滿 ${mov} 享 ${p} OFF + 免費好禮`;
            if (p && mov) return `訂單滿 ${mov} 享 ${p} OFF`;
            if (withGift && mov) return `訂單滿 ${mov} 享免費好禮`;
            if (p && withGift) return `享 ${p} OFF + 免費好禮`;
            if (withGift) return '享免費好禮';
            return p ? `享 ${p} OFF` : '';
          case 'PT':
            if (p && withGift && mov) return `-${p} + Oferta grátis em encomendas a partir de ${mov}+`;
            if (p && mov) return `-${p} em encomendas a partir de ${mov}+`;
            if (withGift && mov) return `Oferta grátis em encomendas a partir de ${mov}+`;
            if (p && withGift) return `-${p} + Oferta grátis`;
            if (withGift) return 'Oferta grátis';
            return p ? `-${p}` : '';
          case 'PL':
            if (p && withGift && mov) return `-${p} + Darmowy prezent przy zamówieniach od ${mov}+`;
            if (p && mov) return `-${p} przy zamówieniach od ${mov}+`;
            if (withGift && mov) return `Darmowy prezent przy zamówieniach od ${mov}+`;
            if (p && withGift) return `-${p} + Darmowy prezent`;
            if (withGift) return 'Darmowy prezent';
            return p ? `-${p}` : '';
          case 'HU':
            if (p && withGift && mov) return `-${p} + Ingyenes ajándék ${mov}+ rendelés esetén`;
            if (p && mov) return `-${p} kedvezmény ${mov}+ rendelés esetén`;
            if (withGift && mov) return `Ingyenes ajándék ${mov}+ rendelés esetén`;
            if (p && withGift) return `-${p} + Ingyenes ajándék`;
            if (withGift) return 'Ingyenes ajándék';
            return p ? `-${p}` : '';
          case 'CZ':
            if (p && withGift && mov) return `-${p} + Dárek zdarma k objednávkám nad ${mov}+`;
            if (p && mov) return `-${p} k objednávkám nad ${mov}+`;
            if (withGift && mov) return `Dárek zdarma k objednávkám nad ${mov}+`;
            if (p && withGift) return `-${p} + Dárek zdarma`;
            if (withGift) return 'Dárek zdarma';
            return p ? `-${p}` : '';
          case 'AE':
          default:
            if (p && withGift && mov) return `${p} OFF + Free Gift on orders ${mov}+`;
            if (p && mov) return `${p} OFF on orders ${mov}+`;
            if (withGift && mov) return `Free Gift on orders ${mov}+`;
            if (p && withGift) return `${p} OFF + Free Gift`;
            if (withGift) return 'Free Gift';
            return p ? `${p} OFF` : '';
        }
      };

      if (!offerInfo) {
        const tier0Gift = extracted.movTiers[0]?.hasGift ?? globalHasGift;
        return formatSingleLine('', mov1, tier0Gift);
      }

      if (offerInfo.type === 'single') {
        const tier0Gift = extracted.movTiers[0]?.hasGift ?? globalHasGift;
        return formatSingleLine(offerInfo.pct, mov1, tier0Gift);
      }

      if (offerInfo.type === 'multi_tier') {
        const lines = offerInfo.tiers.map((tierPct, idx) => {
          const tierObj = extracted.movTiers[idx];
          const tierMov = noMov ? '' : tierObj?.currencyMap?.[locale.currencyKey] || '';
          const tierHasGift = tierObj ? tierObj.hasGift : globalHasGift;
          if (idx > 0 && !tierMov && !noMov) return '';
          return formatSingleLine(tierPct, tierMov, tierHasGift);
        });
        return lines.filter(Boolean).join('\n');
      }

      if (offerInfo.type === 'category_split') {
        if (aiOverrideOffer && aiOverrideOffer.trim()) {
          return aiOverrideOffer.trim();
        }
        return formatDeterministicCategorySplit(locale.id, offerInfo.catLines, mov1);
      }

      return '';
    }

    function buildCompleteLocalizedOutput(locale, extracted, aiLocaleData, fallbackHkTagline = '') {
      if (!extracted.hasContent) return '';

      const blocks = [];
      blocks.push(locale.fixed.header);

      let localizedTagline = '';
      if (locale.id === 'HK') {
        localizedTagline =
          (fallbackHkTagline && fallbackHkTagline.trim()) ||
          aiLocaleData?.tagline?.trim() ||
          extracted.tagline;
      } else if (locale.id === 'AE') {
        localizedTagline = extracted.tagline;
      } else {
        localizedTagline = aiLocaleData?.tagline?.trim() || extracted.tagline;
      }

      if (localizedTagline) {
        blocks.push(localizedTagline);
      }

      const offerBlock = buildLocalizedOfferLines(locale, extracted, aiLocaleData?.offerLine);
      if (offerBlock) {
        blocks.push(offerBlock);
      }

      if (extracted.valueMaps.length > 0) {
        extracted.valueMaps.forEach((vMap) => {
          const valCurr = vMap[locale.currencyKey];
          if (valCurr) {
            blocks.push(`${locale.valueLabel} ${valCurr}`);
          }
        });
      }

      if (extracted.code) {
        blocks.push(`${locale.fixed.codeLabel} ${extracted.code}\n${locale.fixed.cta}`);
      } else {
        blocks.push(locale.fixed.cta);
      }

      if (extracted.endDateObj || extracted.endDateRaw) {
        const dateLine = formatLocalizedEndDate(
          extracted.endDateObj,
          locale.id,
          extracted.endDateRaw
        );
        if (dateLine) blocks.push(dateLine);
      }

      if (extracted.hasFreeGift || extracted.hasDisclaimers) {
        blocks.push(locale.fixed.tnc.join('\n'));
      }

      return blocks.join('\n\n');
    }

    // =========================================================================
    // MAIN REACT APPLICATION
    // =========================================================================
    function App() {
      const currentSystemYear = new Date().getFullYear();
      const yearOptions = useMemo(
        () => [currentSystemYear - 1, currentSystemYear, currentSystemYear + 1, currentSystemYear + 2],
        [currentSystemYear]
      );

      // Persistent Saved Themes (Stored in Browser localStorage for GitHub Pages)
      const [savedThemes, setSavedThemes] = useState(() => {
        try {
          const raw = localStorage.getItem(LOCAL_THEMES_KEY);
          if (raw) {
            const parsed = JSON.parse(raw);
            if (Array.isArray(parsed)) return parsed;
          }
        } catch (err) {}
        return [];
      });
      const [activeThemeId, setActiveThemeId] = useState(null);

      // Optional Browser-Only Gemini API Key (Never stored in code / GitHub!)
      const [userApiKey, setUserApiKey] = useState(() => {
        try {
          return localStorage.getItem(LOCAL_API_KEY_STORAGE) || '';
        } catch (err) {
          return '';
        }
      });
      const [showApiKeyModal, setShowApiKeyModal] = useState(false);
      const [draftApiKey, setDraftApiKey] = useState('');

      // Step 1 Inputs & Output State
      const [defaultYear, setDefaultYear] = useState(currentSystemYear);
      const [themeInput, setThemeInput] = useState('');
      const [rawRuleInput, setRawRuleInput] = useState('');
      const [templateInput, setTemplateInput] = useState('');
      const [isTemplateExpanded, setIsTemplateExpanded] = useState(false);

      const [isEditMode, setIsEditMode] = useState(false);
      const [manualOutput, setManualOutput] = useState('');
      const [isManuallyEdited, setIsManuallyEdited] = useState(false);
      const [copiedMaster, setCopiedMaster] = useState(false);
      const [isAiParsing, setIsAiParsing] = useState(false);

      // Step 2 Multi-Language State
      const [selectedLocales, setSelectedLocales] = useState(() =>
        TARGET_LOCALES.filter((l) => l.defaultOn).map((l) => l.id)
      );
      const [aiTranslations, setAiTranslations] = useState({});
      const [manualLangEdits, setManualLangEdits] = useState({});
      const [editingLangIds, setEditingLangIds] = useState({});
      const [copiedLangId, setCopiedLangId] = useState(null);
      const [copiedAllLangs, setCopiedAllLangs] = useState(false);
      const [isAiTranslating, setIsAiTranslating] = useState(false);

      const [toast, setToast] = useState(null);
      const toastTimerRef = useRef(null);
      const lastAutoExtractedThemeRef = useRef('');
      const fileInputRef = useRef(null);
      const step2SectionRef = useRef(null);
      const translationReqIdRef = useRef(0);

      const showToast = (text, type = 'info') => {
        if (toastTimerRef.current) clearTimeout(toastTimerRef.current);
        setToast({ text, type });
        toastTimerRef.current = setTimeout(() => setToast(null), 3400);
      };

      // Sync Saved Themes to localStorage automatically
      const persistThemes = (nextThemes) => {
        setSavedThemes(nextThemes);
        try {
          localStorage.setItem(LOCAL_THEMES_KEY, JSON.stringify(nextThemes));
        } catch (err) {}
      };

      const handleSaveApiKey = () => {
        const trimmed = draftApiKey.trim();
        setUserApiKey(trimmed);
        try {
          if (trimmed) localStorage.setItem(LOCAL_API_KEY_STORAGE, trimmed);
          else localStorage.removeItem(LOCAL_API_KEY_STORAGE);
        } catch (err) {}
        setShowApiKeyModal(false);
        showToast(
          trimmed
            ? 'Gemini API key saved in your browser! Auto-translating taglines...'
            : 'Cleared Gemini API key from browser.',
          'success'
        );
      };

      const parsedCampaign = useMemo(
        () => parseMasterEnglishCampaign(rawRuleInput, defaultYear),
        [rawRuleInput, defaultYear]
      );

      const templateBlueprint = useMemo(
        () => parseTemplateBlueprint(templateInput),
        [templateInput]
      );

      const generatedOutput = useMemo(
        () => buildMasterEnglishOutput(parsedCampaign, templateBlueprint),
        [parsedCampaign, templateBlueprint]
      );

      useEffect(() => {
        const incoming = parsedCampaign.extractedTheme;
        if (incoming) {
          if (!themeInput.trim() || themeInput === lastAutoExtractedThemeRef.current) {
            setThemeInput(incoming);
            lastAutoExtractedThemeRef.current = incoming;
          }
        }
      }, [parsedCampaign.extractedTheme]);

      useEffect(() => {
        if (!isManuallyEdited) {
          setManualOutput(generatedOutput);
        }
      }, [generatedOutput, isManuallyEdited]);

      const finalOutputText = isManuallyEdited ? manualOutput : generatedOutput;

      const extractedMaster = useMemo(
        () =>
          extractFromMasterEnglishOutput(
            finalOutputText,
            templateBlueprint?.header || 'EMAIL EXCLUSIVE',
            defaultYear
          ),
        [finalOutputText, templateBlueprint, defaultYear]
      );

      const categorySplitSignature = useMemo(() => {
        return Object.entries(extractedMaster.regionOffers)
          .filter(([, info]) => info.type === 'category_split')
          .map(
            ([reg, info]) =>
              `${reg}:${(info.catLines || []).join('|')}:${info.noMov ? 'nomov' : 'mov'}`
          )
          .sort()
          .join(';');
      }, [extractedMaster.regionOffers]);

      const localizedOutputs = useMemo(() => {
        const out = {};
        TARGET_LOCALES.forEach((loc) => {
          out[loc.id] = buildCompleteLocalizedOutput(
            loc,
            extractedMaster,
            aiTranslations[loc.id],
            parsedCampaign.extractedHkTagline
          );
        });
        return out;
      }, [extractedMaster, aiTranslations, parsedCampaign.extractedHkTagline]);

      const matchingExistingTheme = useMemo(() => {
        const clean = themeInput.trim().toLowerCase();
        if (!clean) return null;
        return savedThemes.find((t) => t.name.trim().toLowerCase() === clean) || null;
      }, [themeInput, savedThemes]);

      // Gemini API Helper (uses browser-saved key when on GitHub Pages)
      const callGeminiApi = async (systemPrompt, userQuery, responseSchema = null) => {
        const activeKey = (userApiKey || '').trim();
        const models = ['gemini-2.5-flash', 'gemini-2.5-flash-preview-09-2025'];
        const delays = [1000, 2000];

        for (const modelName of models) {
          const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/${modelName}:generateContent?key=${encodeURIComponent(activeKey)}`;
          const payload = {
            contents: [{ parts: [{ text: userQuery }] }],
            systemInstruction: { parts: [{ text: systemPrompt }] }
          };

          if (responseSchema) {
            payload.generationConfig = {
              responseMimeType: 'application/json',
              responseSchema
            };
          }

          for (let attempt = 0; attempt <= delays.length; attempt++) {
            try {
              const response = await fetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
              });
              if (!response.ok) {
                if (response.status >= 400 && response.status < 500 && response.status !== 429) {
                  break;
                }
                throw new Error(`HTTP ${response.status}`);
              }
              const result = await response.json();
              const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
              if (text) return text;
            } catch (err) {
              if (attempt < delays.length) {
                await new Promise((r) => setTimeout(r, delays[attempt]));
              }
            }
          }
        }
        return null;
      };

      const handleAiSmartParse = async () => {
        if (!rawRuleInput.trim()) {
          showToast('Paste campaign notes into Campaign Rule first.', 'error');
          return;
        }
        if (!userApiKey.trim()) {
          setDraftApiKey(userApiKey);
          setShowApiKeyModal(true);
          showToast('Add your free Gemini API key to use AI Parse on GitHub Pages.', 'info');
          return;
        }

        setIsAiParsing(true);
        const systemPrompt = `You are a precision e-commerce Email Exclusive Rule formatter (Master English only).
Convert the raw campaign notes into clean Master English plain text:
1. Ignore non-English / HK / Chinese lines and ignore "Theme:" lines.
2. Fix category typos ("shincare" -> "Skincare", "makup" -> "Makeup").
3. Format category-split lines like "US UK 24% on skincare 22% others" on consecutive lines:
US UK
24% off on Skincare
22% on others
4. Format "(no mov) HK ..." as "HK (No MOV)" and omit HK$ from the MOV currency threshold line.
5. Place SKUs (like BVASSTV...) at the start of gift lines unless the reference template puts them at the end.
6. Expand short end dates like "4 Dec" to "Ends 4 December ${defaultYear}".
7. If a Reference Template is given, mirror its header, MOV prefix, CTA wording, and disclaimers without copying old template data.
8. Output ONLY plain text with blank lines between blocks.`;

        const userQuery = `RAW CAMPAIGN RULE:\n${rawRuleInput}\n\n${
          templateInput.trim()
            ? `OPTIONAL REFERENCE TEMPLATE:\n${templateInput}`
            : 'NO REFERENCE TEMPLATE.'
        }`;

        const text = await callGeminiApi(systemPrompt, userQuery, null);
        if (text) {
          setManualOutput(text.trim());
          setIsManuallyEdited(true);
          showToast('AI Smart Parse formatted your Master English rule!', 'success');
        } else {
          showToast('AI request failed — check your Gemini API key in AI Key settings.', 'error');
        }
        setIsAiParsing(false);
      };

      const runFlexibleTranslation = async ({ silent = false } = {}) => {
        if (!extractedMaster.hasContent || (!extractedMaster.tagline && !categorySplitSignature)) {
          return;
        }
        if (!userApiKey.trim()) {
          if (!silent) {
            setDraftApiKey(userApiKey);
            setShowApiKeyModal(true);
            showToast('Click "AI Key" to paste your Gemini API key for automatic tagline translation.', 'info');
          }
          return;
        }

        const reqId = ++translationReqIdRef.current;
        setIsAiTranslating(true);

        const translatableLocales = TARGET_LOCALES.filter((l) => l.id !== 'AE');
        const hasComplexCategories = Boolean(categorySplitSignature);

        const localeSpecs = translatableLocales.map((loc) => {
          let regionOffer = null;
          for (const r of loc.regionPriority) {
            if (extractedMaster.regionOffers[r]) {
              regionOffer = extractedMaster.regionOffers[r];
              break;
            }
          }
          const mov = regionOffer?.noMov
            ? 'No MOV'
            : extractedMaster.movTiers[0]?.currencyMap?.[loc.currencyKey] || '';
          return {
            id: loc.id,
            language: loc.aiLang,
            isCategorySplit: regionOffer?.type === 'category_split',
            categorySource: regionOffer?.catLines || [],
            movCurrency: mov
          };
        });

        const schemaProps = {};
        const requiredIds = [];
        translatableLocales.forEach((loc) => {
          requiredIds.push(loc.id);
          schemaProps[loc.id] = {
            type: 'OBJECT',
            properties: {
              tagline: { type: 'STRING' },
              offerLine: { type: 'STRING' }
            },
            required: ['tagline', 'offerLine']
          };
        });

        const responseSchema = {
          type: 'OBJECT',
          properties: schemaProps,
          required: requiredIds
        };

        const systemPrompt = `You are an expert beauty & skincare e-commerce localization specialist.
Translate the Master English campaign tagline${
          hasComplexCategories ? ' and category-split offer lines' : ''
        } naturally into every target language listed.
STRICT RULES:
1. Translate "masterEnglishTagline" into natural, high-converting skincare/beauty campaign copy for each locale (FR=France French, DE=German, ES=Spain Spanish, IT=Italian, NL=Dutch, HK=Hong Kong Traditional Chinese, PT=European Portuguese, MX=Mexican Spanish, PL=Polish, LT=Latin American Spanish, HU=Hungarian, CZ=Czech).
2. Never leave "tagline" in English for non-English locales. Fix minor grammar slips naturally during translation.
3. Do NOT include headers ("EMAIL EXCLUSIVE"), promo codes, CTAs, values, dates, or T&C disclaimers.
4. Only populate "offerLine" for a locale if "isCategorySplit" is true for that locale (translate category names like Skincare/Makeup/others naturally while keeping exact % numbers and MOV currency threshold; omit MOV if movCurrency is "No MOV"). If "isCategorySplit" is false, set "offerLine" to "".`;

        const userQuery = JSON.stringify({
          masterEnglishTagline: extractedMaster.tagline,
          locales: localeSpecs
        });

        const rawJsonText = await callGeminiApi(systemPrompt, userQuery, responseSchema);
        if (reqId !== translationReqIdRef.current) return;

        if (rawJsonText) {
          try {
            const cleaned = rawJsonText.replace(/^```json\s*/i, '').replace(/```\s*$/i, '').trim();
            const parsedJson = JSON.parse(cleaned);
            if (parsedJson && typeof parsedJson === 'object') {
              setAiTranslations(parsedJson);
              setManualLangEdits({});
              if (!silent) {
                showToast(
                  parsedCampaign.extractedHkTagline
                    ? 'Taglines translated! (HK kept exact tagline from copied text)'
                    : 'Taglines translated across all languages!',
                  'success'
                );
              }
              setIsAiTranslating(false);
              return;
            }
          } catch (e) {}
        }

        if (!silent) {
          showToast('Could not reach Gemini API — verify your key in AI Key settings.', 'error');
        }
        setIsAiTranslating(false);
      };

      const translationSignature = `${extractedMaster.tagline || ''}__${categorySplitSignature}__${Boolean(userApiKey.trim())}`;
      useEffect(() => {
        setAiTranslations({});
        setManualLangEdits({});

        if (
          !userApiKey.trim() ||
          !extractedMaster.hasContent ||
          (!extractedMaster.tagline && !categorySplitSignature)
        ) {
          setIsAiTranslating(false);
          return;
        }

        const timer = setTimeout(() => {
          runFlexibleTranslation({ silent: true });
        }, 650);

        return () => clearTimeout(timer);
      }, [translationSignature]);

      const handleAiTranslateAll = () => {
        if (!extractedMaster.hasContent) {
          showToast('Paste a Campaign Rule in Step 1 first.', 'error');
          return;
        }
        step2SectionRef.current?.scrollIntoView({ behavior: 'smooth', block: 'start' });
        runFlexibleTranslation({ silent: false });
      };

      const handleSaveTheme = () => {
        const cleanName = themeInput.trim();
        if (!cleanName) {
          showToast('Enter a campaign theme name first (e.g. Double gift, Triple gift).', 'error');
          return;
        }

        const templateToSave = templateInput.trim() || finalOutputText.trim();
        if (!templateToSave) {
          showToast('Paste a Template or Campaign Rule first so this theme has a layout to save.', 'error');
          return;
        }

        const themeId =
          matchingExistingTheme?.id ||
          cleanName.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '') ||
          `theme-${Date.now()}`;

        const payload = {
          id: themeId,
          name: cleanName,
          template: templateToSave,
          updatedAt: Date.now()
        };

        const others = savedThemes.filter((item) => item.id !== themeId);
        persistThemes([payload, ...others]);
        setActiveThemeId(themeId);

        if (!templateInput.trim() && finalOutputText.trim()) {
          setTemplateInput(finalOutputText.trim());
        }

        showToast(
          matchingExistingTheme
            ? `Updated theme "${cleanName}".`
            : `Saved theme "${cleanName}"!`,
          'success'
        );
      };

      const handleSelectTheme = (themeObj) => {
        setActiveThemeId(themeObj.id);
        setThemeInput(themeObj.name);
        lastAutoExtractedThemeRef.current = '';
        setTemplateInput(themeObj.template || '');
        setIsManuallyEdited(false);
        showToast(`Loaded "${themeObj.name}" template layout.`, 'info');
      };

      const handleDeleteTheme = (e, themeObj) => {
        e.stopPropagation();
        const next = savedThemes.filter((t) => t.id !== themeObj.id);
        persistThemes(next);
        if (activeThemeId === themeObj.id) setActiveThemeId(null);
        showToast(`Removed theme "${themeObj.name}".`, 'info');
      };

      const handleExportThemes = () => {
        if (savedThemes.length === 0) {
          showToast('No saved themes to export yet.', 'info');
          return;
        }
        const blob = new Blob([JSON.stringify(savedThemes, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'campaign-themes-backup.json';
        a.click();
        URL.revokeObjectURL(url);
        showToast(`Exported ${savedThemes.length} theme(s).`, 'success');
      };

      const handleImportThemes = (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          try {
            const imported = JSON.parse(ev.target.result);
            if (!Array.isArray(imported)) throw new Error('Invalid format');
            const valid = imported.filter((item) => item && item.name && item.template);
            if (valid.length === 0) throw new Error('No valid themes');

            const normalized = valid.map((item) => ({
              id:
                item.id ||
                item.name.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, ''),
              name: item.name,
              template: item.template,
              updatedAt: item.updatedAt || Date.now()
            }));

            const map = new Map(savedThemes.map((t) => [t.id, t]));
            normalized.forEach((t) => map.set(t.id, t));
            const merged = Array.from(map.values()).sort((a, b) => (b.updatedAt || 0) - (a.updatedAt || 0));
            persistThemes(merged);
            showToast(`Imported ${normalized.length} theme(s)!`, 'success');
          } catch (err) {
            showToast('Invalid JSON theme backup file.', 'error');
          }
        };
        reader.readAsText(file);
        e.target.value = '';
      };

      const copyPlainText = async (text) => {
        if (navigator.clipboard && window.isSecureContext) {
          try {
            await navigator.clipboard.writeText(text);
            return true;
          } catch (err) {}
        }
        const textarea = document.createElement('textarea');
        textarea.value = text;
        textarea.style.position = 'fixed';
        textarea.style.opacity = '0';
        document.body.appendChild(textarea);
        textarea.select();
        let ok = false;
        try {
          ok = document.execCommand('copy');
        } catch (err) {
          ok = false;
        }
        document.body.removeChild(textarea);
        return ok;
      };

      const handleCopyMaster = async () => {
        if (!finalOutputText.trim()) {
          showToast('Nothing to copy yet — paste a Campaign Rule on the left.', 'info');
          return;
        }
        if (await copyPlainText(finalOutputText)) {
          setCopiedMaster(true);
          setTimeout(() => setCopiedMaster(false), 2000);
          showToast('Copied Master English output!', 'success');
        }
      };

      const handleCopySingleLanguage = async (localeId, label) => {
        const text = manualLangEdits[localeId] ?? localizedOutputs[localeId] ?? '';
        if (!text.trim()) return;
        if (await copyPlainText(text)) {
          setCopiedLangId(localeId);
          setTimeout(() => setCopiedLangId((prev) => (prev === localeId ? null : prev)), 1800);
          showToast(`Copied ${label}!`, 'success');
        }
      };

      const handleCopyAllLanguages = async () => {
        if (!extractedMaster.hasContent) {
          showToast('Format a Master English rule first before copying translations.', 'info');
          return;
        }
        const activeList = TARGET_LOCALES.filter((l) => selectedLocales.includes(l.id));
        if (activeList.length === 0) {
          showToast('Select at least one target language below.', 'error');
          return;
        }

        const combined = activeList
          .map((loc) => {
            const body = manualLangEdits[loc.id] ?? localizedOutputs[loc.id] ?? '';
            return `${loc.label}\n${body}`;
          })
          .join('\n\n----------------------------------------\n\n');

        if (await copyPlainText(combined)) {
          setCopiedAllLangs(true);
          setTimeout(() => setCopiedAllLangs(false), 2200);
          showToast(`Copied all ${activeList.length} localized versions!`, 'success');
        }
      };

      const toggleLocaleSelection = (id) => {
        setSelectedLocales((prev) =>
          prev.includes(id) ? prev.filter((item) => item !== id) : [...prev, id]
        );
      };

      const selectDefault12 = () => {
        setSelectedLocales(TARGET_LOCALES.filter((l) => l.defaultOn).map((l) => l.id));
      };

      const visibleLocaleObjects = useMemo(
        () => TARGET_LOCALES.filter((l) => selectedLocales.includes(l.id)),
        [selectedLocales]
      );

      return (
        <div className="min-h-screen bg-slate-50 text-slate-800 flex flex-col">
          {/* TOP HEADER + SAVED THEMES STRIP */}
          <header className="bg-white border-b border-slate-200 sticky top-0 z-30">
            <div className="max-w-[1440px] mx-auto px-3 sm:px-5 py-2 flex flex-wrap items-center justify-between gap-2">
              <div className="flex items-center gap-2">
                <div className="w-7 h-7 rounded-lg bg-indigo-600 text-white flex items-center justify-center shadow-sm">
                  <Layers className="w-4 h-4" />
                </div>
                <div className="flex items-center gap-2 flex-wrap">
                  <h1 className="text-sm font-bold text-slate-800 tracking-tight">
                    Campaign Rule Formatter &amp; Translator
                  </h1>
                  <span className="px-2 py-0.5 rounded-full text-[11px] font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">
                    Step 1: Master EN
                  </span>
                  <span className="px-2 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">
                    Step 2: 12 Languages
                  </span>
                </div>
              </div>

              <div className="flex items-center gap-1.5">
                <button
                  type="button"
                  onClick={() => {
                    setDraftApiKey(userApiKey);
                    setShowApiKeyModal(true);
                  }}
                  className={`inline-flex items-center gap-1 px-2.5 py-1 rounded-md text-[11px] font-semibold border transition-colors ${
                    userApiKey.trim()
                      ? 'bg-emerald-50 text-emerald-700 border-emerald-200 hover:bg-emerald-100'
                      : 'bg-amber-50 text-amber-800 border-amber-200 hover:bg-amber-100'
                  }`}
                  title="Configure browser-only Gemini API key for AI Tagline Translation"
                >
                  <KeyIcon className="w-3 h-3" />
                  {userApiKey.trim() ? 'AI Key Active' : 'Set AI Key'}
                </button>

                <input
                  ref={fileInputRef}
                  type="file"
                  accept=".json"
                  onChange={handleImportThemes}
                  className="hidden"
                />
                <button
                  type="button"
                  onClick={() => fileInputRef.current?.click()}
                  className="inline-flex items-center gap-1 px-2 py-1 rounded-md text-[11px] font-medium bg-slate-50 text-slate-600 border border-slate-200 hover:bg-slate-100 transition-colors"
                  title="Import Saved Themes JSON"
                >
                  <Upload className="w-3 h-3" />
                  Import
                </button>
                <button
                  type="button"
                  onClick={handleExportThemes}
                  className="inline-flex items-center gap-1 px-2 py-1 rounded-md text-[11px] font-medium bg-slate-50 text-slate-600 border border-slate-200 hover:bg-slate-100 transition-colors"
                  title="Export Saved Themes JSON"
                >
                  <Download className="w-3 h-3" />
                  Export
                </button>
              </div>
            </div>

            {/* Saved Themes Bar */}
            <div className="bg-slate-50/80 border-t border-slate-100 px-3 sm:px-5 py-1.5">
              <div className="max-w-[1440px] mx-auto flex items-center gap-2 overflow-x-auto">
                <span className="text-[11px] font-semibold text-slate-500 shrink-0 flex items-center gap-1">
                  <Tag className="w-3 h-3 text-indigo-500" />
                  Saved Themes:
                </span>

                {savedThemes.length === 0 ? (
                  <span className="text-[11px] text-slate-400 italic">
                    No saved themes yet — enter a theme below (e.g. Double gift, Triple gift) and click Save Theme.
                  </span>
                ) : (
                  <div className="flex items-center gap-1.5 flex-wrap">
                    {savedThemes.map((t) => {
                      const isActive = activeThemeId === t.id;
                      return (
                        <div
                          key={t.id}
                          onClick={() => handleSelectTheme(t)}
                          className={`group inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium cursor-pointer border transition-all ${
                            isActive
                              ? 'bg-indigo-600 text-white border-indigo-600 shadow-sm'
                              : 'bg-white text-slate-700 border-slate-200 hover:border-indigo-300 hover:bg-indigo-50/50'
                          }`}
                        >
                          <span>{t.name}</span>
                          <button
                            type="button"
                            onClick={(e) => handleDeleteTheme(e, t)}
                            className={`rounded-full p-0.5 transition-opacity opacity-60 group-hover:opacity-100 ${
                              isActive
                                ? 'hover:bg-indigo-500 text-white'
                                : 'hover:bg-rose-100 hover:text-rose-600 text-slate-400'
                            }`}
                            title={`Delete "${t.name}"`}
                          >
                            <XIcon className="w-2.5 h-2.5" />
                          </button>
                        </div>
                      );
                    })}
                  </div>
                )}
              </div>
            </div>
          </header>

          {/* BROWSER-ONLY GEMINI API KEY MODAL */}
          {showApiKeyModal && (
            <div className="fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-[1px] flex items-center justify-center p-4">
              <div className="bg-white border border-slate-200 rounded-2xl shadow-xl max-w-md w-full p-5 space-y-3.5">
                <div className="flex items-center justify-between">
                  <div className="flex items-center gap-2">
                    <div className="w-7 h-7 rounded-lg bg-indigo-50 text-indigo-600 flex items-center justify-center">
                      <KeyIcon className="w-4 h-4" />
                    </div>
                    <h3 className="text-sm font-bold text-slate-800">
                      Gemini API Key (Saved Only in Your Browser)
                    </h3>
                  </div>
                  <button
                    type="button"
                    onClick={() => setShowApiKeyModal(false)}
                    className="p-1 rounded-lg text-slate-400 hover:text-slate-600 hover:bg-slate-100"
                  >
                    <XIcon className="w-4 h-4" />
                  </button>
                </div>

                <p className="text-xs text-slate-600 leading-relaxed">
                  To enable automatic <strong>AI Tagline Translation</strong> on GitHub Pages without exposing your key in public GitHub code, paste a free key from{' '}
                  <a
                    href="https://aistudio.google.com/app/apikey"
                    target="_blank"
                    rel="noreferrer"
                    className="text-indigo-600 font-semibold underline"
                  >
                    Google AI Studio
                  </a>
                  . It stays strictly in this browser&apos;s <code className="bg-slate-100 px-1 py-0.5 rounded">localStorage</code>.
                </p>

                <input
                  type="password"
                  value={draftApiKey}
                  onChange={(e) => setDraftApiKey(e.target.value)}
                  placeholder="AIzaSy..."
                  className="w-full h-9 px-3 rounded-lg border border-slate-200 bg-slate-50 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/15 outline-none text-xs font-mono text-slate-800"
                />

                <div className="flex items-center justify-end gap-2 pt-1">
                  {userApiKey && (
                    <button
                      type="button"
                      onClick={() => {
                        setDraftApiKey('');
                        setUserApiKey('');
                        try { localStorage.removeItem(LOCAL_API_KEY_STORAGE); } catch (e) {}
                        setShowApiKeyModal(false);
                        showToast('Removed API key from this browser.', 'info');
                      }}
                      className="px-3 py-1.5 rounded-lg text-xs font-semibold text-rose-600 hover:bg-rose-50"
                    >
                      Remove Key
                    </button>
                  )}
                  <button
                    type="button"
                    onClick={() => setShowApiKeyModal(false)}
                    className="px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-600 bg-slate-100 hover:bg-slate-200"
                  >
                    Cancel
                  </button>
                  <button
                    type="button"
                    onClick={handleSaveApiKey}
                    className="px-3.5 py-1.5 rounded-lg text-xs font-semibold text-white bg-indigo-600 hover:bg-indigo-700 shadow-sm"
                  >
                    Save in Browser
                  </button>
                </div>
              </div>
            </div>
          )}

          {/* TOAST NOTIFICATION */}
          {toast && (
            <div className="fixed bottom-4 right-4 z-50 max-w-sm">
              <div
                className={`flex items-center gap-2 px-3.5 py-2.5 rounded-xl shadow-md border text-xs font-medium ${
                  toast.type === 'error'
                    ? 'bg-rose-50 border-rose-200 text-rose-800'
                    : toast.type === 'success'
                    ? 'bg-emerald-50 border-emerald-200 text-emerald-800'
                    : 'bg-indigo-50 border-indigo-200 text-indigo-800'
                }`}
              >
                {toast.type === 'success' ? (
                  <CheckCircle2 className="w-4 h-4 shrink-0 text-emerald-600" />
                ) : (
                  <AlertCircle className="w-4 h-4 shrink-0 text-indigo-600" />
                )}
                <span>{toast.text}</span>
              </div>
            </div>
          )}

          <main className="flex-1 max-w-[1440px] w-full mx-auto p-3 sm:p-5 space-y-6">
            {/* STEP 1: SIDE-BY-SIDE MASTER ENGLISH WORKSPACE */}
            <section className="grid grid-cols-1 min-[540px]:grid-cols-2 gap-4 items-start">
              {/* LEFT COLUMN */}
              <div className="flex flex-col gap-2.5">
                {/* 1. Theme Bar */}
                <div className="bg-white border border-slate-200 rounded-xl p-2.5 shadow-sm">
                  <div className="flex items-center gap-2">
                    <label htmlFor="theme-input" className="text-xs font-bold text-slate-700 shrink-0 px-1">
                      Theme
                    </label>
                    <input
                      id="theme-input"
                      type="text"
                      value={themeInput}
                      onChange={(e) => {
                        setThemeInput(e.target.value);
                        lastAutoExtractedThemeRef.current = '';
                      }}
                      placeholder="Enter campaign theme (e.g. Double gift, Triple gift)"
                      className="flex-1 min-w-0 h-8 px-2.5 rounded-lg border border-slate-200 bg-slate-50/60 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/15 outline-none text-xs text-slate-800 placeholder:text-slate-400 transition-all"
                    />
                    <button
                      type="button"
                      onClick={handleSaveTheme}
                      className="shrink-0 h-8 inline-flex items-center gap-1 px-2.5 rounded-lg text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200 hover:bg-indigo-100 transition-colors"
                    >
                      <BookmarkPlus className="w-3.5 h-3.5" />
                      <span>{matchingExistingTheme ? 'Update Theme' : 'Save Theme'}</span>
                    </button>
                  </div>
                </div>

                {/* 2. Campaign Rule Input */}
                <div className="bg-white border border-slate-200 rounded-xl shadow-sm flex flex-col overflow-hidden">
                  <div className="px-3 py-2 border-b border-slate-100 bg-slate-50/60 flex items-center justify-between gap-2 flex-wrap">
                    <div className="flex items-center gap-1.5">
                      <FileText className="w-3.5 h-3.5 text-indigo-600" />
                      <h2 className="text-xs font-bold text-slate-800">Campaign Rule</h2>
                      <span className="text-[10px] font-medium text-slate-400">
                        (Paste raw campaign brief)
                      </span>
                    </div>

                    <div className="flex items-center gap-2">
                      <label
                        className="inline-flex items-center gap-1 text-[11px] font-medium text-slate-500"
                        title="Default year used when pasted end date has no year (e.g. 4 Dec)"
                      >
                        <Calendar className="w-3 h-3 text-slate-400" />
                        <span>Year:</span>
                        <select
                          value={defaultYear}
                          onChange={(e) => {
                            setDefaultYear(parseInt(e.target.value, 10));
                            setIsManuallyEdited(false);
                          }}
                          className="bg-white border border-slate-200 rounded px-1.5 py-0.5 text-[11px] font-semibold text-slate-700 focus:border-indigo-500 outline-none"
                        >
                          {yearOptions.map((yr) => (
                            <option key={yr} value={yr}>{yr}</option>
                          ))}
                        </select>
                      </label>

                      {rawRuleInput && (
                        <button
                          type="button"
                          onClick={() => {
                            setRawRuleInput('');
                            if (themeInput === lastAutoExtractedThemeRef.current) {
                              setThemeInput('');
                              lastAutoExtractedThemeRef.current = '';
                            }
                            setIsManuallyEdited(false);
                            setAiTranslations({});
                            setManualLangEdits({});
                          }}
                          className="inline-flex items-center gap-1 px-2 py-0.5 rounded text-[11px] font-medium text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition-colors"
                        >
                          <Trash2 className="w-3 h-3" />
                          Clear
                        </button>
                      )}
                    </div>
                  </div>

                  <div className="p-2.5 space-y-2">
                    <textarea
                      rows={14}
                      value={rawRuleInput}
                      onChange={(e) => {
                        setRawRuleInput(e.target.value);
                        setIsManuallyEdited(false);
                      }}
                      placeholder={`Paste raw campaign notes here...\n\nSupports:\n• English Tagline + HK: 繁體中文標語 (HK automatically routes to #6 HK card)\n• Standard & multi-gift briefs (Single / Double / Triple gift)\n• Category-split & (No MOV) rules (e.g. US UK 24% on skincare 22% others)\n• 1-MOV, 2-MOV & 3-MOV tiers, glued SKUs, VALUE lines, short dates (e.g. 4 Dec)`}
                      className="w-full min-h-[320px] p-3 rounded-lg border border-slate-200 bg-slate-50/30 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/15 outline-none text-xs sm:text-[13px] font-mono text-slate-800 leading-relaxed resize-y placeholder:text-slate-400 transition-all"
                    />

                    {parsedCampaign.extractedHkTagline && (
                      <div className="flex items-start gap-2 px-2.5 py-1.5 rounded-lg bg-amber-50/80 border border-amber-200 text-[11px] text-amber-900">
                        <span className="font-bold shrink-0">HK Tagline Detected:</span>
                        <span className="whitespace-pre-line break-words">
                          {parsedCampaign.extractedHkTagline}
                        </span>
                      </div>
                    )}
                  </div>
                </div>

                {/* 3. Template (Optional) */}
                <div className="bg-white border border-slate-200 rounded-xl p-2.5 shadow-sm">
                  <div className="flex items-center justify-between gap-2 mb-1.5">
                    <div className="flex items-center gap-1.5 flex-wrap">
                      <span className="text-xs font-bold text-slate-700">Template (Optional)</span>
                      {templateInput.trim() ? (
                        <span className="px-2 py-0.5 rounded-full text-[10px] font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">
                          Following Template Layout
                        </span>
                      ) : (
                        <span className="text-[10px] text-slate-400">
                          Paste regular campaign template to mirror layout
                        </span>
                      )}
                    </div>

                    <div className="flex items-center gap-1.5 shrink-0">
                      {templateInput && (
                        <button
                          type="button"
                          onClick={() => {
                            setTemplateInput('');
                            setActiveThemeId(null);
                            setIsManuallyEdited(false);
                          }}
                          className="text-[11px] font-medium text-slate-400 hover:text-rose-600 px-1.5 py-0.5 rounded hover:bg-rose-50 transition-colors"
                        >
                          Clear
                        </button>
                      )}
                      <button
                        type="button"
                        onClick={() => setIsTemplateExpanded(!isTemplateExpanded)}
                        className="inline-flex items-center gap-1 px-2 py-0.5 rounded text-[11px] font-medium text-indigo-600 bg-indigo-50/70 hover:bg-indigo-100 transition-colors"
                      >
                        {isTemplateExpanded ? (
                          <>
                            <Minimize2 className="w-3 h-3" />
                            Compact
                          </>
                        ) : (
                          <>
                            <Maximize2 className="w-3 h-3" />
                            Expand
                          </>
                        )}
                      </button>
                    </div>
                  </div>

                  <textarea
                    rows={isTemplateExpanded ? 10 : 2}
                    value={templateInput}
                    onChange={(e) => {
                      setTemplateInput(e.target.value);
                      setIsManuallyEdited(false);
                    }}
                    placeholder="Optional: Paste a previous regular campaign rule to inherit its exact header, MOV prefix, SKU order, CTA & disclaimers..."
                    className={`w-full ${
                      isTemplateExpanded ? 'h-52' : 'h-16'
                    } p-2 rounded-lg border border-slate-200 bg-slate-50/40 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/15 outline-none text-xs font-mono text-slate-700 leading-snug resize-y placeholder:text-slate-400 transition-all`}
                  />
                </div>
              </div>

              {/* RIGHT COLUMN: MASTER ENGLISH OUTPUT */}
              <div className="bg-white border border-slate-200 rounded-xl shadow-sm flex flex-col overflow-hidden">
                <div className="px-3 py-2 border-b border-slate-100 bg-slate-50/60 flex flex-wrap items-center justify-between gap-2">
                  <div className="flex items-center gap-1.5">
                    <span className="text-xs font-bold text-slate-800">Master English Output</span>
                    {templateBlueprint && (
                      <span className="px-1.5 py-0.5 rounded text-[10px] font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">
                        Template Active
                      </span>
                    )}
                  </div>

                  <div className="flex items-center gap-1.5 flex-wrap">
                    {isManuallyEdited && (
                      <button
                        type="button"
                        onClick={() => setIsManuallyEdited(false)}
                        className="inline-flex items-center gap-1 px-2 py-1 rounded-lg text-[11px] font-semibold bg-amber-50 text-amber-700 border border-amber-200 hover:bg-amber-100 transition-colors"
                      >
                        <RefreshCw className="w-3 h-3" />
                        Reset
                      </button>
                    )}

                    <button
                      type="button"
                      onClick={() => setIsEditMode(!isEditMode)}
                      className={`inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-[11px] font-semibold border transition-colors ${
                        isEditMode
                          ? 'bg-indigo-50 text-indigo-700 border-indigo-200'
                          : 'bg-white text-slate-600 border-slate-200 hover:bg-slate-50'
                      }`}
                    >
                      {isEditMode ? (
                        <>
                          <Eye className="w-3 h-3" />
                          Preview
                        </>
                      ) : (
                        <>
                          <Edit3 className="w-3 h-3" />
                          Edit Text
                        </>
                      )}
                    </button>

                    <button
                      type="button"
                      onClick={handleAiSmartParse}
                      disabled={isAiParsing}
                      className="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-violet-50 text-violet-700 border border-violet-200 hover:bg-violet-100 disabled:opacity-50 transition-colors"
                    >
                      <Sparkles className={`w-3 h-3 ${isAiParsing ? 'animate-spin' : ''}`} />
                      {isAiParsing ? 'Parsing...' : 'AI Parse'}
                    </button>

                    <button
                      type="button"
                      onClick={handleCopyMaster}
                      className={`inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-xs font-semibold shadow-sm transition-all ${
                        copiedMaster
                          ? 'bg-emerald-600 text-white'
                          : 'bg-indigo-600 hover:bg-indigo-700 text-white'
                      }`}
                    >
                      {copiedMaster ? (
                        <>
                          <Check className="w-3.5 h-3.5" />
                          Copied
                        </>
                      ) : (
                        <>
                          <Copy className="w-3.5 h-3.5" />
                          Copy EN
                        </>
                      )}
                    </button>
                  </div>
                </div>

                <div className="p-3.5 sm:p-5 bg-slate-50/40 flex-1 flex flex-col gap-3">
                  <div className="bg-white border border-slate-200/90 rounded-xl shadow-sm flex-1 min-h-[415px] flex flex-col justify-center p-4 sm:p-6">
                    {isEditMode ? (
                      <textarea
                        value={finalOutputText}
                        onChange={(e) => {
                          setManualOutput(e.target.value);
                          setIsManuallyEdited(true);
                        }}
                        placeholder="Formatted center-aligned Master English campaign output will appear here..."
                        className="w-full flex-1 min-h-[380px] bg-white text-slate-800 text-center text-xs sm:text-[13.5px] leading-relaxed outline-none resize-y border border-indigo-200 rounded-lg p-3 focus:ring-2 focus:ring-indigo-500/15"
                      />
                    ) : finalOutputText.trim() ? (
                      <div className="w-full text-center text-slate-800 text-xs sm:text-[13.5px] leading-relaxed whitespace-pre-wrap break-words select-all">
                        {finalOutputText}
                      </div>
                    ) : (
                      <div className="text-center space-y-2 py-12 px-4">
                        <p className="text-xs sm:text-sm font-semibold text-slate-400">
                          Ready to Format (Master English)
                        </p>
                        <p className="text-[11px] sm:text-xs text-slate-400 max-w-xs mx-auto leading-relaxed">
                          Paste your campaign notes into <span className="font-semibold text-slate-500">Campaign Rule</span> on the left. Step 2 below automatically maps regional %, currencies, and locked localized templates from this Master English output.
                        </p>
                      </div>
                    )}
                  </div>

                  {extractedMaster.hasContent && (
                    <div className="flex items-center justify-between gap-2 bg-emerald-50/70 border border-emerald-200 rounded-xl px-3 py-2">
                      <div className="flex items-center gap-1.5 text-xs text-emerald-800 font-medium">
                        <Globe className="w-3.5 h-3.5 text-emerald-600 shrink-0" />
                        <span>
                          {!userApiKey.trim()
                            ? 'Regional %, currencies & locked wording ready • Set AI Key to auto-translate taglines'
                            : isAiTranslating
                            ? 'Auto-translating taglines across target languages...'
                            : parsedCampaign.extractedHkTagline
                            ? 'Taglines auto-translated • HK using tagline from copied text'
                            : `Taglines auto-translated (${selectedLocales.length} languages)`}
                        </span>
                      </div>
                      <button
                        type="button"
                        onClick={handleAiTranslateAll}
                        disabled={isAiTranslating}
                        className="shrink-0 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold bg-emerald-600 hover:bg-emerald-700 text-white shadow-sm disabled:opacity-50 transition-colors"
                      >
                        <Sparkles className={`w-3.5 h-3.5 ${isAiTranslating ? 'animate-spin' : ''}`} />
                        {!userApiKey.trim()
                          ? 'Translate Taglines'
                          : isAiTranslating
                          ? 'Translating...'
                          : 'Re-translate Taglines'}
                      </button>
                    </div>
                  )}
                </div>
              </div>
            </section>

            {/* STEP 2: MULTI-LANGUAGE TRANSLATIONS */}
            <section
              ref={step2SectionRef}
              className="bg-white border border-slate-200 rounded-2xl shadow-sm overflow-hidden"
            >
              <div className="p-3.5 sm:p-4 border-b border-slate-200 bg-slate-50/70 flex flex-col gap-3">
                <div className="flex flex-wrap items-center justify-between gap-3">
                  <div className="flex items-center gap-2 flex-wrap">
                    <div className="w-7 h-7 rounded-lg bg-emerald-600 text-white flex items-center justify-center shadow-sm">
                      <Globe className="w-4 h-4" />
                    </div>
                    <div>
                      <div className="flex items-center gap-2 flex-wrap">
                        <h2 className="text-sm font-bold text-slate-800">
                          Step 2: Multi-Language Translations
                        </h2>
                        <span className="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[11px] font-semibold bg-amber-50 text-amber-800 border border-amber-200">
                          <Lock className="w-2.5 h-2.5" />
                          Locked: Header • CTA • T&amp;C
                        </span>
                      </div>
                      <p className="text-[11px] text-slate-500">
                        HK automatically uses the HK tagline from your copied text when present; click &ldquo;Set AI Key&rdquo; once to enable automatic tagline translation for all other languages.
                      </p>
                    </div>
                  </div>

                  <div className="flex items-center gap-2 flex-wrap">
                    <button
                      type="button"
                      onClick={handleAiTranslateAll}
                      disabled={isAiTranslating || !extractedMaster.hasContent}
                      className="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-emerald-600 hover:bg-emerald-700 text-white shadow-sm disabled:opacity-50 transition-colors"
                    >
                      <Sparkles className={`w-3.5 h-3.5 ${isAiTranslating ? 'animate-spin' : ''}`} />
                      {isAiTranslating ? 'Auto-Translating Taglines...' : 'Translate Taglines'}
                    </button>

                    <button
                      type="button"
                      onClick={handleCopyAllLanguages}
                      disabled={!extractedMaster.hasContent || selectedLocales.length === 0}
                      className={`inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg text-xs font-semibold border transition-all disabled:opacity-50 ${
                        copiedAllLangs
                          ? 'bg-indigo-600 text-white border-indigo-600'
                          : 'bg-white text-slate-700 border-slate-200 hover:bg-slate-50'
                      }`}
                    >
                      {copiedAllLangs ? (
                        <>
                          <Check className="w-3.5 h-3.5" />
                          Copied All
                        </>
                      ) : (
                        <>
                          <Copy className="w-3.5 h-3.5" />
                          Copy All ({selectedLocales.length})
                        </>
                      )}
                    </button>
                  </div>
                </div>

                <div className="flex items-center gap-1.5 flex-wrap pt-1 border-t border-slate-200/70">
                  <button
                    type="button"
                    onClick={selectDefault12}
                    className="px-2 py-0.5 rounded-md text-[11px] font-semibold bg-slate-200/70 text-slate-700 hover:bg-slate-200 transition-colors mr-1"
                  >
                    Default 12
                  </button>
                  {TARGET_LOCALES.map((loc) => {
                    const active = selectedLocales.includes(loc.id);
                    return (
                      <button
                        key={loc.id}
                        type="button"
                        onClick={() => toggleLocaleSelection(loc.id)}
                        className={`px-2.5 py-0.5 rounded-full text-[11px] font-semibold border transition-all ${
                          active
                            ? 'bg-indigo-600 text-white border-indigo-600 shadow-sm'
                            : 'bg-white text-slate-500 border-slate-200 hover:border-slate-300'
                        }`}
                      >
                        {loc.num <= 12 ? `${loc.num}. ${loc.id}` : `+ ${loc.id}`}
                      </button>
                    );
                  })}
                </div>
              </div>

              <div className="p-3.5 sm:p-5 bg-slate-50/50">
                {!extractedMaster.hasContent ? (
                  <div className="bg-white border border-dashed border-slate-200 rounded-xl py-12 px-4 text-center">
                    <p className="text-xs sm:text-sm font-semibold text-slate-400">
                      Waiting for Master English Output
                    </p>
                    <p className="text-[11px] sm:text-xs text-slate-400 max-w-md mx-auto mt-1">
                      Once you paste a campaign rule in Step 1 above, all 12 localized cards will appear here with their locked Email Exclusive header, CTA, and T&amp;C plus matched regional discounts and currencies.
                    </p>
                  </div>
                ) : (
                  <div className="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4">
                    {visibleLocaleObjects.map((loc) => {
                      const autoText = localizedOutputs[loc.id] || '';
                      const hasManual = manualLangEdits[loc.id] !== undefined;
                      const cardText = hasManual ? manualLangEdits[loc.id] : autoText;
                      const isEditingThis = !!editingLangIds[loc.id];
                      const isCopiedThis = copiedLangId === loc.id;
                      const usesCopiedHkTagline =
                        loc.id === 'HK' && Boolean(parsedCampaign.extractedHkTagline);
                      const isAiReady =
                        !usesCopiedHkTagline && loc.id !== 'AE' && Boolean(aiTranslations[loc.id]?.tagline);

                      let locOffer = null;
                      for (const r of loc.regionPriority) {
                        if (extractedMaster.regionOffers[r]) {
                          locOffer = extractedMaster.regionOffers[r];
                          break;
                        }
                      }
                      const movPreview = locOffer?.noMov
                        ? 'No MOV'
                        : extractedMaster.movTiers[0]?.currencyMap?.[loc.currencyKey] || '';

                      return (
                        <div
                          key={loc.id}
                          className="bg-white border border-slate-200 rounded-xl shadow-sm flex flex-col overflow-hidden"
                        >
                          <div className="px-3 py-2 border-b border-slate-100 bg-slate-50/70 flex items-center justify-between gap-2">
                            <div className="flex items-center gap-1.5 min-w-0">
                              <span className="px-1.5 py-0.5 rounded text-[10px] font-bold bg-indigo-50 text-indigo-700 border border-indigo-200 shrink-0">
                                {loc.num <= 12 ? `#${loc.num}` : 'AE'}
                              </span>
                              <h3 className="text-xs font-bold text-slate-800 truncate">
                                {loc.label}
                              </h3>
                              {movPreview && (
                                <span className="text-[10px] font-medium text-slate-500 bg-slate-100 px-1.5 py-0.5 rounded shrink-0">
                                  {movPreview}
                                </span>
                              )}
                              {usesCopiedHkTagline ? (
                                <span
                                  className="px-1.5 py-0.5 rounded text-[10px] font-semibold bg-amber-50 text-amber-800 border border-amber-200 shrink-0"
                                  title="Using exact HK tagline from your pasted brief"
                                >
                                  From Copied Text
                                </span>
                              ) : isAiTranslating && loc.id !== 'AE' && !isAiReady ? (
                                <span className="px-1.5 py-0.5 rounded text-[10px] font-medium bg-emerald-50 text-emerald-700 border border-emerald-200 shrink-0 animate-pulse">
                                  Translating...
                                </span>
                              ) : isAiReady ? (
                                <span className="px-1.5 py-0.5 rounded text-[10px] font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200 shrink-0">
                                  Translated
                                </span>
                              ) : null}
                            </div>

                            <div className="flex items-center gap-1 shrink-0">
                              {hasManual && (
                                <button
                                  type="button"
                                  onClick={() =>
                                    setManualLangEdits((prev) => {
                                      const next = { ...prev };
                                      delete next[loc.id];
                                      return next;
                                    })
                                  }
                                  className="p-1 rounded text-amber-600 hover:bg-amber-50 transition-colors"
                                  title="Reset manual edits"
                                >
                                  <RefreshCw className="w-3 h-3" />
                                </button>
                              )}

                              <button
                                type="button"
                                onClick={() =>
                                  setEditingLangIds((prev) => ({
                                    ...prev,
                                    [loc.id]: !prev[loc.id]
                                  }))
                                }
                                className={`px-2 py-0.5 rounded text-[11px] font-medium border transition-colors ${
                                  isEditingThis
                                    ? 'bg-indigo-50 text-indigo-700 border-indigo-200'
                                    : 'bg-white text-slate-600 border-slate-200 hover:bg-slate-50'
                                }`}
                              >
                                {isEditingThis ? 'Done' : 'Edit'}
                              </button>

                              <button
                                type="button"
                                onClick={() => handleCopySingleLanguage(loc.id, loc.label)}
                                className={`inline-flex items-center gap-1 px-2.5 py-0.5 rounded text-[11px] font-semibold transition-colors ${
                                  isCopiedThis
                                    ? 'bg-emerald-600 text-white'
                                    : 'bg-indigo-600 hover:bg-indigo-700 text-white'
                                }`}
                              >
                                {isCopiedThis ? (
                                  <>
                                    <Check className="w-3 h-3" />
                                    Copied
                                  </>
                                ) : (
                                  <>
                                    <Copy className="w-3 h-3" />
                                    Copy
                                  </>
                                )}
                              </button>
                            </div>
                          </div>

                          <div className="p-4 bg-white flex-1 flex flex-col justify-center min-h-[260px]">
                            {isEditingThis ? (
                              <textarea
                                rows={10}
                                value={cardText}
                                onChange={(e) =>
                                  setManualLangEdits((prev) => ({
                                    ...prev,
                                    [loc.id]: e.target.value
                                  }))
                                }
                                className="w-full flex-1 min-h-[230px] bg-white text-slate-800 text-center text-xs leading-relaxed outline-none resize-y border border-indigo-200 rounded-lg p-2.5 focus:ring-2 focus:ring-indigo-500/15"
                              />
                            ) : (
                              <div className="w-full text-center text-slate-800 text-xs leading-relaxed whitespace-pre-wrap break-words select-all">
                                {cardText}
                              </div>
                            )}
                          </div>
                        </div>
                      );
                    })}
                  </div>
                )}
              </div>
            </section>
          </main>
        </div>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<App />);
  </script>
</body>
</html>
