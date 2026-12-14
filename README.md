import React, { useState, useEffect, useRef, useCallback } from 'react';

// ============================================================================
// 1. PHOTOREALISTIC AI PHOTOGRAPHY ENGINE (GEMINI 3.1 FLASH IMAGE + INDEXEDDB)
// ============================================================================

const PHOTO = (sceneId) => ({ sceneId });

const SCENE_PHOTO_PROMPTS = {
  'germany-market':
    'National Geographic 35mm documentary photograph of a traditional outdoor December winter market in Nuremberg Germany at twilight, glowing warm wooden stalls, twinkling lights, families in winter coats, realistic natural photography, no text',
  'germany-gingerbread':
    'Close-up 35mm food photograph of authentic German Lebkuchen spiced gingerbread cookies glazed with sugar icing and whole almonds arranged on rustic wooden bakery paper, warm natural lighting, realistic photography, no text',
  'germany-advent':
    'Warm documentary photograph of a traditional German evergreen Advent wreath on a wooden dining table with four red pillar candles lit, pinecones and dried orange slices, soft window light, realistic photography, no text',
  'germany-stnicholas':
    'Charming 35mm holiday photograph of polished children winter boots and shoes lined up neatly beside a wooden door filled with fresh clementine oranges, walnuts, and wrapped chocolates on December morning, realistic photography, no text',
  'germany-tree':
    'Warm interior 35mm photograph of a traditional German living room with a lush green evergreen Christmas tree decorated with hand-blown glass ornaments, wooden stars, and warm glowing lights, realistic photography, no text',
  'brazil-floating-tree':
    'Wide scenic twilight documentary photograph of the giant illuminated floating holiday tree rising over Rodrigo de Freitas Lagoon in Rio de Janeiro Brazil with colorful lights reflecting on calm water, realistic photography, no text',
  'brazil-beach':
    'Sunny December summer documentary photograph of Copacabana beach and Sugarloaf Mountain in Rio de Janeiro Brazil under bright blue sky, families enjoying warm coastal weather, realistic photography, no text',
  'brazil-fireworks':
    'Vibrant 35mm night photograph of colorful golden and multicolored fireworks bursting over the ocean bay in Rio de Janeiro Brazil during a summer holiday celebration, realistic photography, no text',
  'brazil-panettone':
    'Warm natural-light food photograph of sliced sweet panettone holiday bread studded with golden raisins and candied fruit alongside fresh sliced mango and pineapple on a festive Brazilian table, realistic photography, no text',
  'brazil-flowers':
    'Close-up 35mm botanical photograph of vibrant red and tropical summer blossoms arranged in a sunlit courtyard in Brazil, crisp natural daylight, realistic photography, no text',
  'england-pudding':
    'Close-up 35mm food photograph of a traditional English Christmas pudding on a ceramic plate topped with a sprig of green holly leaves and red berries, warm festive table lighting, realistic photography, no text',
  'england-card':
    'Warm 35mm documentary photograph of classic illustrated English holiday greeting cards displayed on a festive red ribbon across a cozy brick fireplace mantel, realistic photography, no text',
  'england-crackers':
    'Close-up 35mm holiday table photograph of colorful wrapped English Christmas crackers tied with gold ribbons resting beside dinner plates, warm candlelight, realistic photography, no text',
  'england-mincepies':
    'Warm bakery food photograph of golden-brown English mince pies dusted with powdered sugar on a porcelain platter, shallow depth of field, realistic photography, no text',
  'diwali-diyas':
    'Warm evening 35mm documentary photograph of hand-painted terracotta clay diya oil lamps with glowing cotton wicks arranged on stone steps during Diwali Festival of Lights in India, bokeh lights, realistic photography, no text',
  'diwali-rangoli':
    'Overhead 35mm documentary photograph of an intricate circular colorful Diwali rangoli pattern made from vibrant colored powders and marigold flower petals on a courtyard floor, realistic photography, no text',
  'diwali-mithai':
    'Close-up 35mm food photograph of a festive silver platter filled with golden round Indian laddoo sweets, barfi squares, and pistachios for Diwali, warm natural lighting, realistic photography, no text',
  'hanukkah-menorah':
    'Warm evening 35mm photograph of a brass nine-branch Hanukkah menorah with glowing candles placed on a windowsill with soft twilight outside, realistic photography, no text',
  'hanukkah-dreidel':
    'Close-up 35mm photograph of wooden and blue-and-gold Hanukkah dreidel spinning tops resting beside foil-wrapped chocolate gelt coins on a wooden table, warm natural light, realistic photography, no text',
  'hanukkah-latkes':
    'Close-up 35mm food photograph of crispy golden-brown potato latkes served on a ceramic plate with a small bowl of applesauce and sour cream, warm natural light, realistic photography, no text',
  'netherlands-sinterklaas':
    'Documentary 35mm daytime photograph of Sinterklaas dressed in a traditional red velvet bishop robe and tall red miter hat waving kindly from a white horse along a historic Dutch town square, realistic photography, no text',
  'netherlands-pepernoten':
    'Close-up 35mm food photograph of small round golden-brown Dutch pepernoten spiced cookies in a ceramic bowl on a cozy wooden table, realistic photography, no text',
  'netherlands-clogs':
    'Charming 35mm photograph of traditional painted Dutch wooden klompen clogs sitting by a hearth with a fresh orange carrot tucked inside for Sinterklaas horse, realistic photography, no text',
  'netherlands-canal':
    'Scenic winter dusk 35mm photograph of a picturesque Amsterdam canal in the Netherlands with arched bridges lit by warm string lights reflecting in the water, realistic photography, no text',
  'kwanzaa-kinara':
    'Warm 35mm documentary photograph of a wooden Kwanzaa kinara holding seven lit candles—three red, one black in the center, and three green—on a woven straw mkeka mat, realistic photography, no text',
  'kwanzaa-table':
    'Documentary 35mm photograph of a Kwanzaa celebration table arranged with a lit seven-candle kinara, woven mat, unity cup, ears of corn, and colorful African textiles, warm natural lighting, realistic photography, no text',
  'kwanzaa-harvest':
    'Vibrant 35mm food photograph of a woven basket overflowing with fresh harvest fruits, yellow plantains, sweet potatoes, and green vegetables for a Kwanzaa Karamu feast, realistic photography, no text',
  'russia-matryoshka':
    'Close-up 35mm documentary photograph of traditional hand-painted Russian wooden Matryoshka nesting dolls lined up from largest to smallest on a wooden table, intricate floral folk art, realistic photography, no text',
  'russia-dedmoroz':
    'Winter 35mm documentary photograph of Ded Moroz Grandfather Frost wearing a long embroidered blue-and-silver winter coat and fur hat in a snowy Russian pine forest, realistic photography, no text',
  'russia-yolka':
    'Warm interior 35mm photograph of a decorated evergreen Yolka New Year tree sparkling with colorful glass ornaments and warm lights in a cozy Russian home, realistic photography, no text',
  'russia-tangerines':
    'Close-up 35mm winter food photograph of bright fresh mandarin tangerines with green leaves beside a traditional Russian tea glass on a cozy table, realistic photography, no text',
  'sweden-lucia':
    'Peaceful 35mm documentary photograph of a Swedish St. Lucia choir procession in white gowns with red sashes singing indoors by warm candlelight, realistic photography, no text',
  'sweden-lussekatter':
    'Close-up 35mm bakery photograph of golden-yellow S-shaped Swedish Lussekatter saffron buns studded with dark raisins cooling on a baking tray, warm morning light, realistic photography, no text',
  'sweden-window':
    'Cozy winter twilight 35mm photograph of a Swedish wooden-framed window glowing with a traditional seven-candle electric advent arch and paper star lantern overlooking snowy rooftops, realistic photography, no text',
  'mexico-poinsettia':
    'Close-up 35mm botanical photograph of vibrant crimson red Mexican Nochebuena poinsettia flowers in full bloom in a sunlit courtyard in Mexico, realistic photography, no text',
  'mexico-pinata':
    'Colorful 35mm documentary photograph of a traditional handcrafted seven-pointed Mexican star piñata covered in bright tissue paper hanging outdoors in a sunny courtyard, realistic photography, no text',
  'mexico-posadas':
    'Warm evening 35mm documentary photograph of families and children holding small glowing paper-cup candles walking together along a cobblestone street in Mexico during Las Posadas, realistic photography, no text',
  'mexico-tamales':
    'Close-up 35mm food photograph of warm handmade Mexican corn tamales wrapped in corn husks served on a colorful clay platter, natural daylight, realistic photography, no text',
};

const ALL_SCENE_IDS = Object.keys(SCENE_PHOTO_PROMPTS);

const memoryPhotoCache = new Map();
const inFlightPhotoRequests = new Map();

let activeGenerations = 0;
const MAX_CONCURRENT_GENERATIONS = 2;
const generationQueue = [];

function acquireGenerationSlot() {
  if (activeGenerations < MAX_CONCURRENT_GENERATIONS) {
    activeGenerations += 1;
    return Promise.resolve();
  }
  return new Promise((resolve) => {
    generationQueue.push(() => {
      activeGenerations += 1;
      resolve();
    });
  });
}

function releaseGenerationSlot() {
  activeGenerations = Math.max(0, activeGenerations - 1);
  if (generationQueue.length > 0) {
    const next = generationQueue.shift();
    next();
  }
}

const PHOTO_DB_NAME = 'holiday_passport_ai_photos_v1';
const PHOTO_STORE_NAME = 'photos';

function openPhotoDb() {
  return new Promise((resolve, reject) => {
    if (typeof window === 'undefined' || !window.indexedDB) {
      reject(new Error('IndexedDB unavailable'));
      return;
    }
    const req = window.indexedDB.open(PHOTO_DB_NAME, 1);
    req.onupgradeneeded = () => {
      const db = req.result;
      if (!db.objectStoreNames.contains(PHOTO_STORE_NAME)) {
        db.createObjectStore(PHOTO_STORE_NAME);
      }
    };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
}

async function readCachedPhotoFromDb(sceneId) {
  try {
    const db = await openPhotoDb();
    return await new Promise((resolve) => {
      const tx = db.transaction(PHOTO_STORE_NAME, 'readonly');
      const store = tx.objectStore(PHOTO_STORE_NAME);
      const getReq = store.get(sceneId);
      getReq.onsuccess = () => resolve(getReq.result || null);
      getReq.onerror = () => resolve(null);
    });
  } catch {
    return null;
  }
}

async function writeCachedPhotoToDb(sceneId, dataUrl) {
  try {
    const db = await openPhotoDb();
    await new Promise((resolve) => {
      const tx = db.transaction(PHOTO_STORE_NAME, 'readwrite');
      const store = tx.objectStore(PHOTO_STORE_NAME);
      store.put(dataUrl, sceneId);
      tx.oncomplete = () => resolve();
      tx.onerror = () => resolve();
    });
  } catch {
    // Ignore storage quota issues on restricted devices
  }
}

async function clearAllCachedPhotosFromDb() {
  memoryPhotoCache.clear();
  try {
    const db = await openPhotoDb();
    await new Promise((resolve) => {
      const tx = db.transaction(PHOTO_STORE_NAME, 'readwrite');
      tx.objectStore(PHOTO_STORE_NAME).clear();
      tx.oncomplete = () => resolve();
      tx.onerror = () => resolve();
    });
  } catch {
    // Ignore
  }
}

/**
 * Calls Gemini 3.1 Flash Image (`gemini-3.1-flash-image`) with exponential backoff
 * to generate a genuine, high-resolution 4:3 photorealistic image.
 */
async function generateAiPhotographWithBackoff(sceneId) {
  const prompt =
    SCENE_PHOTO_PROMPTS[sceneId] ||
    'National Geographic style 35mm documentary holiday photograph, warm natural lighting, realistic photography, no text';

  const apiKey = '';
  const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-image:generateContent?key=${apiKey}`;

  const payload = {
    contents: [
      {
        role: 'user',
        parts: [{ text: prompt }],
      },
    ],
    generationConfig: {
      responseModalities: ['IMAGE'],
      imageConfig: { aspectRatio: '4:3' },
    },
  };

  const maxAttempts = 4;
  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    try {
      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }

      const result = await response.json();
      const part = result?.candidates?.[0]?.content?.parts?.find((p) => p.inlineData);
      if (part?.inlineData?.data) {
        const mimeType = part.inlineData.mimeType || 'image/png';
        return `data:${mimeType};base64,${part.inlineData.data}`;
      }
      throw new Error('Empty image response');
    } catch {
      if (attempt === maxAttempts - 1) {
        return null;
      }
      const delayMs = 1000 * Math.pow(2, attempt);
      await new Promise((r) => setTimeout(r, delayMs));
    }
  }
  return null;
}

/**
 * Retrieves an AI-generated photorealistic image from memory, IndexedDB, or API.
 */
async function fetchOrGenerateScenePhoto(sceneId) {
  if (!sceneId) return null;
  if (memoryPhotoCache.has(sceneId)) {
    return memoryPhotoCache.get(sceneId);
  }
  if (inFlightPhotoRequests.has(sceneId)) {
    return inFlightPhotoRequests.get(sceneId);
  }

  const task = (async () => {
    const dbCached = await readCachedPhotoFromDb(sceneId);
    if (dbCached) {
      memoryPhotoCache.set(sceneId, dbCached);
      return dbCached;
    }

    await acquireGenerationSlot();
    try {
      if (memoryPhotoCache.has(sceneId)) {
        return memoryPhotoCache.get(sceneId);
      }
      const generatedDataUrl = await generateAiPhotographWithBackoff(sceneId);
      if (generatedDataUrl) {
        memoryPhotoCache.set(sceneId, generatedDataUrl);
        await writeCachedPhotoToDb(sceneId, generatedDataUrl);
      }
      return generatedDataUrl;
    } finally {
      releaseGenerationSlot();
    }
  })();

  inFlightPhotoRequests.set(sceneId, task);
  try {
    return await task;
  } finally {
    inFlightPhotoRequests.delete(sceneId);
  }
}

/**
 * Displays a properly formatted 4:3 photorealistic AI-generated image
 * with a clean loading state and zero awkward cropping or distortion.
 */
function RealPhoto({ src, alt, caption, compact = false }) {
  const sceneId = typeof src === 'object' && src?.sceneId ? src.sceneId : src;
  const [imageUrl, setImageUrl] = useState(() => memoryPhotoCache.get(sceneId) || null);
  const [status, setStatus] = useState(() =>
    memoryPhotoCache.has(sceneId) ? 'loaded' : 'loading'
  );
  const [retryCount, setRetryCount] = useState(0);

  useEffect(() => {
    let active = true;
    if (!sceneId) return;

    if (memoryPhotoCache.has(sceneId)) {
      setImageUrl(memoryPhotoCache.get(sceneId));
      setStatus('loaded');
      return;
    }

    setStatus('loading');
    fetchOrGenerateScenePhoto(sceneId).then((url) => {
      if (!active) return;
      if (url) {
        setImageUrl(url);
        setStatus('loaded');
      } else {
        setStatus('error');
      }
    });

    return () => {
      active = false;
    };
  }, [sceneId, retryCount]);

  return (
    <figure className="overflow-hidden rounded-2xl border-2 border-slate-200 bg-white shadow-sm">
      <div className="relative aspect-[4/3] w-full overflow-hidden bg-slate-900">
        {status === 'loaded' && imageUrl ? (
          <img
            src={imageUrl}
            alt={alt}
            className="h-full w-full object-cover object-center transition-opacity duration-500"
          />
        ) : status === 'loading' ? (
          <div className="flex h-full w-full flex-col items-center justify-center gap-2 bg-gradient-to-br from-slate-800 via-slate-900 to-slate-800 p-4 text-center text-white">
            <div className="h-8 w-8 animate-spin rounded-full border-4 border-sky-400 border-t-transparent" />
            {!compact && (
              <span className="text-xs font-bold tracking-wide text-slate-200">
                Developing real-life photo...
              </span>
            )}
          </div>
        ) : (
          <div className="flex h-full w-full flex-col items-center justify-center gap-2 bg-slate-800 p-3 text-center text-white">
            <span className="text-xs font-bold text-slate-200">{alt || 'Photo paused'}</span>
            <button
              type="button"
              onClick={() => setRetryCount((c) => c + 1)}
              className="rounded-lg bg-sky-500 px-3 py-1.5 text-xs font-extrabold text-white hover:bg-sky-400"
            >
              Load Photo
            </button>
          </div>
        )}
      </div>
      {caption && (
        <figcaption className="border-t border-slate-100 bg-slate-50 px-3.5 py-2.5 text-sm font-semibold leading-snug text-slate-700">
          {caption}
        </figcaption>
      )}
    </figure>
  );
}

// ============================================================================
// 2. CRISP SVG FLAGS & CULTURAL EMBLEMS (NO EMOJIS)
// ============================================================================

function FlagGraphic({ id, className = 'w-20 h-14' }) {
  const baseClass = `${className} rounded-lg border-2 border-slate-300 shadow-sm shrink-0 overflow-hidden bg-white`;
  switch (id) {
    case 'germany':
      return (
        <svg viewBox="0 0 60 40" className={baseClass} aria-label="Flag of Germany">
          <rect width="60" height="13.4" y="0" fill="#111827" />
          <rect width="60" height="13.4" y="13.3" fill="#DC2626" />
          <rect width="60" height="13.4" y="26.6" fill="#FACC15" />
        </svg>
      );
    case 'brazil':
      return (
        <svg viewBox="0 0 60 40" className={baseClass} aria-label="Flag of Brazil">
          <rect width="60" height="40" fill="#16A34A" />
          <polygon points="30,5 54,20 30,35 6,20" fill="#FACC15" />
          <circle cx="30" cy="20" r="8.5" fill="#1D4ED8" />
          <path d="M22,19 Q30,16 38,22" stroke="#FFFFFF" strokeWidth="1.8" fill="none" />
        </svg>
      );
    case 'england':
      return (
        <svg viewBox="0 0 60 40" className={baseClass} aria-label="Flag of England">
          <rect width="60" height="40" fill="#FFFFFF" />
          <rect x="26" y="0" width="8" height="40" fill="#DC2626" />
          <rect x="0" y="16" width="60" height="8" fill="#DC2626" />
        </svg>
      );
    case 'netherlands':
      return (
        <svg viewBox="0 0 60 40" className={baseClass} aria-label="Flag of the Netherlands">
          <rect width="60" height="13.4" y="0" fill="#DC2626" />
          <rect width="60" height="13.4" y="13.3" fill="#FFFFFF" />
          <rect width="60" height="13.4" y="26.6" fill="#1D4ED8" />
        </svg>
      );
    case 'russia':
      return (
        <svg viewBox="0 0 60 40" className={baseClass} aria-label="Flag of Russia">
          <rect width="60" height="13.4" y="0" fill="#FFFFFF" />
          <rect width="60" height="13.4" y="13.3" fill="#2563EB" />
          <rect width="60" height="13.4" y="26.6" fill="#DC2626" />
        </svg>
      );
    case 'sweden':
      return (
        <svg viewBox="0 0 60 40" className={baseClass} aria-label="Flag of Sweden">
          <rect width="60" height="40" fill="#0284C7" />
          <rect x="18" y="0" width="7" height="40" fill="#FACC15" />
          <rect x="0" y="16.5" width="60" height="7" fill="#FACC15" />
        </svg>
      );
    case 'mexico':
      return (
        <svg viewBox="0 0 60 40" className={baseClass} aria-label="Flag of Mexico">
          <rect width="20" height="40" x="0" fill="#15803D" />
          <rect width="20" height="40" x="20" fill="#FFFFFF" />
          <rect width="20" height="40" x="40" fill="#DC2626" />
          <circle cx="30" cy="20" r="4.5" fill="#92400E" />
          <path d="M24,23 Q30,27 36,23" stroke="#15803D" strokeWidth="1.5" fill="none" />
        </svg>
      );
    case 'diwali':
      return (
        <svg viewBox="0 0 60 40" className={baseClass} aria-label="Diwali Lamp Emblem">
          <rect width="60" height="40" fill="#FFF7ED" />
          <path d="M30,6 C35,13 35,18 30,21 C25,18 25,13 30,6 Z" fill="#F97316" />
          <path d="M30,10 C32.5,14 32.5,17 30,19 C27.5,17 27.5,14 30,10 Z" fill="#FACC15" />
          <path d="M14,22 Q30,36 46,22 Z" fill="#B45309" />
          <rect x="20" y="31" width="20" height="4" rx="2" fill="#92400E" />
        </svg>
      );
    case 'hanukkah':
      return (
        <svg viewBox="0 0 60 40" className={baseClass} aria-label="Hanukkah Menorah Emblem">
          <rect width="60" height="40" fill="#EFF6FF" />
          <rect x="28.5" y="9" width="3" height="24" fill="#1D4ED8" />
          <rect x="20" y="32" width="20" height="3.5" rx="1.5" fill="#1D4ED8" />
          <path d="M14,14 C14,23 46,23 46,14" stroke="#1D4ED8" strokeWidth="2.5" fill="none" />
          <path d="M19,14 C19,20 41,20 41,14" stroke="#1D4ED8" strokeWidth="2.5" fill="none" />
          <circle cx="30" cy="6.5" r="2" fill="#F59E0B" />
          <circle cx="14" cy="11" r="1.7" fill="#F59E0B" />
          <circle cx="19" cy="11" r="1.7" fill="#F59E0B" />
          <circle cx="41" cy="11" r="1.7" fill="#F59E0B" />
          <circle cx="46" cy="11" r="1.7" fill="#F59E0B" />
        </svg>
      );
    case 'kwanzaa':
    default:
      return (
        <svg viewBox="0 0 60 40" className={baseClass} aria-label="Kwanzaa Kinara Emblem">
          <rect width="60" height="13.4" y="0" fill="#DC2626" />
          <rect width="60" height="13.4" y="13.3" fill="#111827" />
          <rect width="60" height="13.4" y="26.6" fill="#16A34A" />
          <rect x="14" y="28" width="32" height="5" rx="2" fill="#FBBF24" />
          <rect x="28.5" y="12" width="3" height="16" fill="#FFFFFF" />
          <circle cx="30" cy="9" r="2.2" fill="#FDE047" />
        </svg>
      );
  }
}

// ============================================================================
// 3. STEP-BY-STEP CRAFT ILLUSTRATIONS (MATCHING ATTACHED PACKET)
// ============================================================================

function CraftDiagram({ id, stepIndex = 0 }) {
  const boxClass = 'w-full h-44 rounded-xl border-2 border-slate-200 bg-white p-2';
  switch (id) {
    case 'germany':
      return (
        <svg viewBox="0 0 200 140" className={boxClass} aria-label="German Gingerbread Craft">
          <rect width="200" height="140" fill="#F8FAFC" rx="8" />
          <circle cx="100" cy="36" r="22" fill="#B45309" stroke="#451A03" strokeWidth="2.5" />
          <path
            d="M80,55 L52,64 C46,66 46,78 54,80 L76,77 L76,105 L66,128 C64,134 76,136 80,130 L100,110 L120,130 C124,136 136,134 134,128 L124,105 L124,77 L146,80 C154,78 154,66 148,64 L120,55 Z"
            fill="#B45309"
            stroke="#451A03"
            strokeWidth="2.5"
          />
          {stepIndex !== 1 && (
            <>
              <circle cx="93" cy="32" r="3.5" fill="#FFFFFF" />
              <circle cx="93" cy="32" r="1.5" fill="#111827" />
              <circle cx="107" cy="32" r="3.5" fill="#FFFFFF" />
              <circle cx="107" cy="32" r="1.5" fill="#111827" />
              <path d="M92,43 Q100,50 108,43" stroke="#FFFFFF" strokeWidth="2.5" fill="none" strokeLinecap="round" />
              <circle cx="100" cy="70" r="3.5" fill="#DC2626" />
              <circle cx="100" cy="83" r="3.5" fill="#DC2626" />
              <circle cx="100" cy="96" r="3.5" fill="#DC2626" />
              <path d="M58,64 L62,77" stroke="#22C55E" strokeWidth="3" />
              <path d="M142,64 L138,77" stroke="#22C55E" strokeWidth="3" />
            </>
          )}
        </svg>
      );
    case 'brazil':
      return (
        <svg viewBox="0 0 200 140" className={boxClass} aria-label="Brazil Festive Crown Craft">
          <rect width="200" height="140" fill="#F8FAFC" rx="8" />
          <polygon points="30,112 40,42 75,78 100,28 125,78 160,42 170,112" fill="#FEF08A" stroke="#1E293B" strokeWidth="2.5" />
          {stepIndex !== 1 && (
            <>
              <polyline points="38,62 75,92 100,45 125,92 162,62" fill="none" stroke="#2563EB" strokeWidth="5" />
              <polyline points="36,75 75,103 100,58 125,103 164,75" fill="none" stroke="#16A34A" strokeWidth="4" />
              <circle cx="62" cy="98" r="6" fill="#2563EB" />
              <polygon points="100,84 107,96 100,108 93,96" fill="#9333EA" />
              <circle cx="138" cy="98" r="6" fill="#DC2626" />
            </>
          )}
        </svg>
      );
    case 'england':
      return (
        <svg viewBox="0 0 200 140" className={boxClass} aria-label="England Holiday Card Craft">
          <rect width="200" height="140" fill="#F8FAFC" rx="8" />
          <rect x="46" y="18" width="108" height="104" rx="4" fill="#DBEAFE" stroke="#1E3A8A" strokeWidth="2.5" />
          <line x1="54" y1="18" x2="54" y2="122" stroke="#1E3A8A" strokeWidth="2" strokeDasharray="4 3" />
          <rect x="64" y="42" width="78" height="68" fill="#FFFFFF" stroke="#1E3A8A" strokeWidth="1.5" />
          {stepIndex !== 1 && (
            <>
              <polygon points="103,52 84,84 122,84" fill="#16A34A" />
              <polygon points="103,64 80,96 126,96" fill="#15803D" />
              <rect x="99" y="96" width="8" height="10" fill="#78350F" />
              <circle cx="103" cy="50" r="4" fill="#FACC15" />
            </>
          )}
        </svg>
      );
    case 'diwali':
      return (
        <svg viewBox="0 0 200 140" className={boxClass} aria-label="Diwali Rangoli Craft">
          <rect width="200" height="140" fill="#FDF2F8" rx="8" />
          <circle cx="100" cy="70" r="54" fill="#FFFFFF" stroke="#1E293B" strokeWidth="2.5" />
          <circle cx="100" cy="70" r="44" fill={stepIndex === 1 ? '#FFFFFF' : '#F97316'} stroke="#1E293B" strokeWidth="2" />
          <circle cx="100" cy="70" r="33" fill={stepIndex === 1 ? '#FFFFFF' : '#A855F7'} stroke="#1E293B" strokeWidth="2" />
          <circle cx="100" cy="70" r="22" fill={stepIndex === 1 ? '#FFFFFF' : '#FACC15'} stroke="#1E293B" strokeWidth="2" />
          <circle cx="100" cy="70" r="11" fill={stepIndex === 1 ? '#FFFFFF' : '#EC4899'} stroke="#1E293B" strokeWidth="2" />
        </svg>
      );
    case 'hanukkah':
      return (
        <svg viewBox="0 0 200 140" className={boxClass} aria-label="Hanukkah Paper Dreidel Craft">
          <rect width="200" height="140" fill="#ECFEFF" rx="8" />
          <rect x="94" y="12" width="12" height="18" fill="#60A5FA" stroke="#1E3A8A" strokeWidth="2" />
          <polygon points="62,30 138,30 138,82 62,82" fill="#EFF6FF" stroke="#1E3A8A" strokeWidth="2.5" />
          <polygon points="62,82 138,82 100,126" fill="#93C5FD" stroke="#1E3A8A" strokeWidth="2.5" />
          {stepIndex !== 1 && (
            <path d="M88,44 L88,68 L112,68 L112,44 M100,48 L100,68" stroke="#F59E0B" strokeWidth="4.5" fill="none" strokeLinecap="round" />
          )}
        </svg>
      );
    case 'netherlands':
      return (
        <svg viewBox="0 0 200 140" className={boxClass} aria-label="Netherlands Candy Wreath Craft">
          <rect width="200" height="140" fill="#F0F9FF" rx="8" />
          <circle cx="100" cy="68" r="48" fill="#86EFAC" stroke="#14532D" strokeWidth="2.5" />
          <circle cx="100" cy="68" r="24" fill="#F0F9FF" stroke="#14532D" strokeWidth="2.5" />
          {stepIndex !== 1 && (
            <>
              <circle cx="65" cy="52" r="7" fill="#A855F7" stroke="#FFFFFF" strokeWidth="1.5" />
              <circle cx="100" cy="32" r="7" fill="#EC4899" stroke="#FFFFFF" strokeWidth="1.5" />
              <circle cx="135" cy="52" r="7" fill="#A855F7" stroke="#FFFFFF" strokeWidth="1.5" />
              <polygon points="100,106 76,94 76,118" fill="#DC2626" stroke="#7F1D1D" strokeWidth="1.5" />
              <polygon points="100,106 124,94 124,118" fill="#DC2626" stroke="#7F1D1D" strokeWidth="1.5" />
              <circle cx="100" cy="106" r="7" fill="#EF4444" stroke="#7F1D1D" strokeWidth="1.5" />
            </>
          )}
        </svg>
      );
    case 'kwanzaa':
      return (
        <svg viewBox="0 0 200 140" className={boxClass} aria-label="Kwanzaa Unity Wreath Craft">
          <rect width="200" height="140" fill="#FEFCE8" rx="8" />
          {[0, 40, 80, 120, 160, 200, 240, 280, 320].map((deg, idx) => {
            const colors = ['#DC2626', '#111827', '#16A34A'];
            return (
              <g key={deg} transform={`translate(100,70) rotate(${deg})`}>
                <ellipse cx="0" cy="-42" rx="11" ry="18" fill={colors[idx % 3]} />
              </g>
            );
          })}
          <circle cx="100" cy="70" r="28" fill="#FEFCE8" stroke="#92400E" strokeWidth="2" />
          <text x="100" y="74" textAnchor="middle" fontSize="10" fontWeight="bold" fill="#1E293B">
            UMOJA
          </text>
        </svg>
      );
    case 'russia':
      return (
        <svg viewBox="0 0 200 140" className={boxClass} aria-label="Russia Matryoshka Doll Craft">
          <rect width="200" height="140" fill="#F8FAFC" rx="8" />
          <path
            d="M84,42 C84,20 116,20 116,42 C116,54 126,64 126,92 C126,114 116,124 100,124 C84,124 74,114 74,92 C74,64 84,54 84,42 Z"
            fill="#EF4444"
            stroke="#1E293B"
            strokeWidth="2.5"
          />
          <circle cx="100" cy="40" r="12" fill="#FDE68A" stroke="#15803D" strokeWidth="2" />
          <circle cx="96" cy="38" r="1.5" fill="#1E293B" />
          <circle cx="104" cy="38" r="1.5" fill="#1E293B" />
          <path d="M96,44 Q100,47 104,44" stroke="#DC2626" strokeWidth="1.5" fill="none" />
          <path d="M77,76 Q100,66 123,76 L123,98 L77,98 Z" fill="#4ADE80" />
          <circle cx="114" cy="94" r="3.5" fill="#FACC15" stroke="#78350F" strokeWidth="1" />
        </svg>
      );
    case 'sweden':
      return (
        <svg viewBox="0 0 200 140" className={boxClass} aria-label="Sweden St. Lucia Crown Craft">
          <rect width="200" height="140" fill="#EFF6FF" rx="8" />
          <rect x="64" y="42" width="12" height="52" fill="#FFFFFF" stroke="#1E293B" strokeWidth="2" />
          <rect x="124" y="42" width="12" height="52" fill="#FFFFFF" stroke="#1E293B" strokeWidth="2" />
          <path d="M70,22 C77,32 77,39 70,42 C63,39 63,32 70,22 Z" fill="#FACC15" stroke="#B45309" strokeWidth="1.5" />
          <path d="M130,22 C137,32 137,39 130,42 C123,39 123,32 130,22 Z" fill="#FACC15" stroke="#B45309" strokeWidth="1.5" />
          <rect x="38" y="92" width="124" height="24" rx="4" fill="#FFFFFF" stroke="#1E293B" strokeWidth="2" />
          <polygon points="52,96 76,82 94,104 70,116" fill="#22C55E" stroke="#14532D" strokeWidth="1.5" />
          <polygon points="106,104 124,82 148,96 130,116" fill="#22C55E" stroke="#14532D" strokeWidth="1.5" />
          <circle cx="100" cy="112" r="6" fill="#DC2626" />
        </svg>
      );
    case 'mexico':
    default:
      return (
        <svg viewBox="0 0 200 140" className={boxClass} aria-label="Mexico Poinsettia Craft">
          <rect width="200" height="140" fill="#FEF2F2" rx="8" />
          <path d="M100,26 Q112,12 122,24" stroke="#DC2626" strokeWidth="3" fill="none" />
          <circle cx="100" cy="76" r="46" fill="#FFFFFF" stroke="#1E293B" strokeWidth="2.5" />
          <circle cx="100" cy="36" r="3" fill="#B45309" />
          {[0, 60, 120, 180, 240, 300].map((deg) => (
            <g key={deg} transform={`translate(100,76) rotate(${deg})`}>
              <ellipse cx="0" cy="-22" rx="8" ry="18" fill="#DC2626" />
            </g>
          ))}
          <circle cx="100" cy="76" r="6" fill="#FACC15" />
        </svg>
      );
  }
}

// ============================================================================
// 4. COMPLETE CURRICULUM DATA (ALL 10 DESTINATIONS AT 1ST-GRADE READING LEVEL)
// ============================================================================

const DESTINATIONS = [
  {
    id: 'germany',
    name: 'Germany',
    category: 'country',
    holidayTitle: 'Winter Markets & Saint Nicholas Day',
    region: 'Europe',
    themeColor: '#DC2626',
    videos: [
      { id: '03XYAGnAMnM', title: 'Christmas in Germany' },
    ],
    explore: {
      intro:
        'Welcome to Germany! Germany is a country in Europe with snowy winters, tall green forests, and cozy towns. Every December, families light candles, visit outdoor markets, and bake sweet treats.',
      photos: [
        {
          src: PHOTO('germany-market'),
          alt: 'A brightly lit outdoor winter market in Nuremberg, Germany',
          caption: 'Families visit outdoor holiday markets in Germany.',
        },
        {
          src: PHOTO('germany-gingerbread'),
          alt: 'Decorated German gingerbread cookies at a holiday booth',
          caption: 'Sweet gingerbread cookies are a favorite German treat.',
        },
      ],
    },
    sections: [
      {
        heading: 'What Is the Celebration?',
        text: 'In Germany, December is a special time of warmth and light. Many families celebrate Advent, Saint Nicholas Day, and Christmas. People get ready for the holidays all month long.',
        vocab: { word: 'Advent', meaning: 'The four weeks before Christmas.' },
        photo: {
          src: PHOTO('germany-advent'),
          alt: 'An evergreen Advent wreath with glowing candles',
          caption: 'Families light one candle each Sunday on an Advent wreath.',
        },
      },
      {
        heading: 'Saint Nicholas Day',
        text: 'On the night of December 5, children clean their shoes or boots. They put them outside their bedroom door. In the morning, good children find oranges, nuts, and small toys inside!',
        vocab: { word: 'Tradition', meaning: 'A special custom passed down in families.' },
        photo: {
          src: PHOTO('germany-stnicholas'),
          alt: 'Oranges, nuts, and treats for Saint Nicholas Day',
          caption: 'Oranges, nuts, and sweets are classic Saint Nicholas Day treats.',
        },
      },
      {
        heading: 'Special Foods',
        text: 'German bakers make soft gingerbread cookies called Lebkuchen. Families also eat sweet fruit bread with powdered sugar and drink warm spiced apple juice at winter markets.',
        vocab: { word: 'Lebkuchen', meaning: 'Soft, spiced German gingerbread cookies.' },
        photo: {
          src: PHOTO('germany-gingerbread'),
          alt: 'German Lebkuchen gingerbread cookies',
          caption: 'Lebkuchen cookies are decorated with icing and nuts.',
        },
      },
      {
        heading: 'Decorations and Trees',
        text: 'The tradition of bringing an evergreen tree inside the home started in Germany! Families decorate their tree with wooden ornaments, glass balls, stars, and bright lights.',
        vocab: { word: 'Evergreen', meaning: 'A tree that stays green all winter long.' },
        photo: {
          src: PHOTO('germany-tree'),
          alt: 'A decorated evergreen tree with warm lights',
          caption: 'Decorated evergreen trees shine brightly inside German homes.',
        },
      },
    ],
    questions: [
      {
        type: 'mc',
        question: 'Where do German children put their clean shoes on December 5?',
        choices: [
          { text: 'Outside their bedroom door' },
          { text: 'Under the kitchen sink' },
          { text: 'Inside the car trunk' },
        ],
        answerIndex: 0,
        hint: 'Look back at the Saint Nicholas Day section. Where do children leave their boots at night?',
      },
      {
        type: 'picture',
        question: 'Which picture shows Lebkuchen, the sweet German gingerbread treat?',
        choices: [
          { text: 'Gingerbread Cookies', image: PHOTO('germany-gingerbread') },
          { text: 'Clay Oil Lamps', image: PHOTO('diwali-diyas') },
          { text: 'Spinning Dreidel', image: PHOTO('hanukkah-dreidel') },
        ],
        answerIndex: 0,
        hint: 'Lebkuchen are soft spiced cookies baked in Germany.',
      },
      {
        type: 'tf',
        question: 'True or False: The tradition of decorating an evergreen tree started in Germany.',
        choices: [{ text: 'True' }, { text: 'False' }],
        answerIndex: 0,
        hint: 'Read the Decorations and Trees section again to check where the tree tradition began!',
      },
      {
        type: 'mc',
        question: 'What do families light each Sunday on an Advent wreath?',
        choices: [
          { text: 'A candle' },
          { text: 'A flashlight' },
          { text: 'A campfire' },
        ],
        answerIndex: 0,
        hint: 'Look at the picture in Section 1 showing the evergreen wreath.',
      },
      {
        type: 'matching',
        question: 'Match each German holiday word to what it means.',
        pairs: [
          { left: 'Lebkuchen', right: 'Spiced gingerbread cookies' },
          { left: 'Advent', right: 'Four weeks before Christmas' },
          { left: 'Evergreen', right: 'A tree that stays green all winter' },
        ],
        hint: 'Check the yellow Word to Know boxes in your reading!',
      },
    ],
    writing: {
      frame1Prompt: 'One German tradition I learned about is',
      frame1Placeholder: 'putting clean shoes by the door or baking gingerbread...',
      frame2Prompt: 'This is like a celebration I know (or would like to join) because',
      frame2Placeholder: 'families share sweet treats and lights together...',
      wordBank: [
        { word: 'shoes', photo: PHOTO('germany-stnicholas') },
        { word: 'gingerbread', photo: PHOTO('germany-gingerbread') },
        { word: 'candles', photo: PHOTO('germany-advent') },
        { word: 'market', photo: PHOTO('germany-market') },
        { word: 'tree', photo: PHOTO('germany-tree') },
      ],
    },
    craft: {
      title: 'German Gingerbread Man',
      materials: [
        'Brown construction paper',
        'Gingerbread template',
        'Child-safe scissors',
        'Glue stick',
        'Ribbon, buttons, or crayons to decorate',
      ],
      steps: [
        'Trace or print the gingerbread shape onto brown paper.',
        'Carefully cut out your gingerbread man with scissors.',
        'Glue on buttons, ribbon, and draw a happy face!',
      ],
    },
  },
  {
    id: 'brazil',
    name: 'Brazil',
    category: 'country',
    holidayTitle: 'Sunny Summer Holiday Celebrations',
    region: 'South America',
    themeColor: '#16A34A',
    videos: [],
    explore: {
      intro:
        'Welcome to Brazil! Brazil is the largest country in South America. Because Brazil is south of the equator, December is warm and sunny! Families celebrate with bright lights, music, fireworks, and joyful parties.',
      photos: [
        {
          src: PHOTO('brazil-floating-tree'),
          alt: 'Tall glowing floating holiday tree lit up over the water in Rio de Janeiro, Brazil',
          caption: 'A giant floating tree glows with thousands of lights in Rio de Janeiro, Brazil.',
        },
        {
          src: PHOTO('brazil-beach'),
          alt: 'Sunny beach and mountains in Rio de Janeiro, Brazil',
          caption: 'Families gather near the water in warm summer weather to enjoy the lights.',
        },
      ],
    },
    sections: [
      {
        heading: 'A Warm Summer Holiday',
        text: 'In Brazil, December happens during summer! Instead of snow, people enjoy warm sunshine and ocean breezes. Many families go to the beach or gather outdoors for music and fireworks.',
        vocab: { word: 'Summer', meaning: 'The warmest season of the year.' },
        photo: {
          src: PHOTO('brazil-beach'),
          alt: 'Sunny coast of Rio de Janeiro, Brazil',
          caption: 'December is warm and sunny in Brazil.',
        },
      },
      {
        heading: 'Who Brings Gifts?',
        text: 'Children in Brazil look forward to a visit from Papai Noel, which means Father Christmas. Because it is hot in Brazil, Papai Noel often wears cool silk clothes instead of a heavy winter coat!',
        vocab: { word: 'Papai Noel', meaning: 'The Brazilian name for Father Christmas.' },
        photo: {
          src: PHOTO('brazil-fireworks'),
          alt: 'Colorful fireworks over the water in Rio de Janeiro, Brazil',
          caption: 'Fireworks light up the night sky during holiday celebrations in Brazil.',
        },
      },
      {
        heading: 'Special Foods',
        text: 'Families eat a big holiday dinner late on December 24. They enjoy roast turkey, colorful rice, fresh tropical fruits like mango and pineapple, and sweet fruit bread called Panettone.',
        vocab: { word: 'Tropical', meaning: 'Warm, sunny places near the equator.' },
        photo: {
          src: PHOTO('brazil-panettone'),
          alt: 'Sliced sweet Panettone holiday bread',
          caption: 'Sweet Panettone bread is a favorite holiday dessert in Brazil.',
        },
      },
      {
        heading: 'Decorations and Lights',
        text: 'Cities in Brazil shine with millions of twinkling lights! In Rio de Janeiro, a giant metal holiday tree floats on a lagoon and puts on a light show over the water.',
        vocab: { word: 'Lagoon', meaning: 'A calm body of water near the ocean.' },
        photo: {
          src: PHOTO('brazil-floating-tree'),
          alt: 'Giant floating lighted holiday tree on a lagoon in Brazil',
          caption: 'The floating tree in Brazil sparkles with bright colors at night.',
        },
      },
    ],
    questions: [
      {
        type: 'mc',
        question: 'What is the weather like in Brazil during December?',
        choices: [
          { text: 'Warm and sunny summer weather' },
          { text: 'Freezing with deep snow' },
          { text: 'Icy blizzards every day' },
        ],
        answerIndex: 0,
        hint: 'Remember that Brazil is south of the equator, so December is summer!',
      },
      {
        type: 'picture',
        question: 'Which picture shows the famous floating holiday tree in Brazil?',
        choices: [
          { text: 'Floating Tree on the Water', image: PHOTO('brazil-floating-tree') },
          { text: 'Wooden Nesting Dolls', image: PHOTO('russia-matryoshka') },
          { text: 'Wooden Clogs', image: PHOTO('netherlands-clogs') },
        ],
        answerIndex: 0,
        hint: 'Look for the tall lighted tree shining over the lagoon water.',
      },
      {
        type: 'tf',
        question: 'True or False: In Brazil, Papai Noel often wears cool silk clothes because it is hot.',
        choices: [{ text: 'True' }, { text: 'False' }],
        answerIndex: 0,
        hint: 'Check Section 2 (Who Brings Gifts?) to see what Papai Noel wears in warm weather.',
      },
      {
        type: 'mc',
        question: 'What sweet bread do families enjoy in Brazil during the holidays?',
        choices: [
          { text: 'Panettone' },
          { text: 'Potato latkes' },
          { text: 'Saffron buns' },
        ],
        answerIndex: 0,
        hint: 'Look at Section 3 (Special Foods) for the name of the sweet fruit bread.',
      },
      {
        type: 'matching',
        question: 'Match each Brazil holiday word to its meaning.',
        pairs: [
          { left: 'Papai Noel', right: 'Father Christmas in Brazil' },
          { left: 'Summer', right: 'The warm season in December in Brazil' },
          { left: 'Lagoon', right: 'Calm water where the giant tree floats' },
        ],
        hint: 'Check the Word to Know boxes in the Brazil reading!',
      },
    ],
    writing: {
      frame1Prompt: 'In Brazil, people celebrate the holidays by',
      frame1Placeholder: 'going to the beach, watching fireworks, or eating Panettone...',
      frame2Prompt: 'I would like to visit Brazil because',
      frame2Placeholder: 'it is warm and sunny in December...',
      wordBank: [
        { word: 'sunny', photo: PHOTO('brazil-beach') },
        { word: 'fireworks', photo: PHOTO('brazil-fireworks') },
        { word: 'floating tree', photo: PHOTO('brazil-floating-tree') },
        { word: 'Panettone', photo: PHOTO('brazil-panettone') },
        { word: 'beach', photo: PHOTO('brazil-beach') },
      ],
    },
    craft: {
      title: 'Festive Brazilian Celebration Crown',
      materials: [
        'Crown template on cardstock',
        'Crayons or markers',
        'Child-safe scissors',
        'Glue stick and paper gems/sequins',
      ],
      steps: [
        'Carefully cut out the crown shape along the black outline.',
        'Color bright stripes and glue paper gems onto your crown.',
        'Glue the headband strip to fit your head and wear it proudly!',
      ],
    },
  },
  {
    id: 'england',
    name: 'England',
    category: 'country',
    holidayTitle: 'Holiday Cards, Crackers & Pudding',
    region: 'Europe',
    themeColor: '#1D4ED8',
    videos: [
      { id: 'f8jwRHKJPWI', title: 'Christmas in England' },
    ],
    explore: {
      intro:
        'Welcome to England! England is a country in the United Kingdom with historic castles, cozy villages, and lively cities like London. Many favorite holiday traditions around the world began right here in England.',
      photos: [
        {
          src: PHOTO('england-pudding'),
          alt: 'Traditional English Christmas pudding topped with holly',
          caption: 'English Christmas pudding is a classic holiday dessert.',
        },
        {
          src: PHOTO('england-card'),
          alt: 'Holiday greeting cards displayed on a ribbon',
          caption: 'Sending paper holiday cards started in England!',
        },
      ],
    },
    sections: [
      {
        heading: 'Holiday Greeting Cards',
        text: 'The very first holiday card was made in England in 1843! Today, families in England love sending colorful cards to friends and hanging the cards they receive across their living rooms.',
        vocab: { word: 'Greeting Card', meaning: 'A folded card with a kind message inside.' },
        photo: {
          src: PHOTO('england-card'),
          alt: 'Holiday greeting cards',
          caption: 'Families display cards from friends and family.',
        },
      },
      {
        heading: 'Christmas Crackers at Dinner',
        text: 'Before holiday dinner, English families pull paper tubes called Christmas crackers! When two people pull the ends, the cracker makes a loud pop. Inside is a paper crown, a joke, and a small toy.',
        vocab: { word: 'Cracker', meaning: 'A paper party tube that pops when pulled open.' },
        photo: {
          src: PHOTO('england-crackers'),
          alt: 'Colorful wrapped English Christmas crackers',
          caption: 'Everyone wears the colorful paper crown found inside the cracker!',
        },
      },
      {
        heading: 'Special Foods',
        text: 'For holiday dinner, families eat roast turkey, potatoes, and sweet mince pies. Dessert is a rich fruit cake called Christmas pudding decorated with a sprig of green holly.',
        vocab: { word: 'Mince Pie', meaning: 'A small sweet pastry filled with spiced fruit.' },
        photo: {
          src: PHOTO('england-mincepies'),
          alt: 'Sweet English mince pies',
          caption: 'Warm mince pies are a favorite holiday snack in England.',
        },
      },
      {
        heading: 'Father Christmas and Boxing Day',
        text: 'On Christmas Eve, children hang stockings by the fireplace for Father Christmas. The day after Christmas is called Boxing Day, when people relax, watch sports, and give gifts to helpers.',
        vocab: { word: 'Boxing Day', meaning: 'A holiday in England on December 26.' },
        photo: {
          src: PHOTO('england-pudding'),
          alt: 'Festive pudding with holly berries',
          caption: 'Families spend time together on Christmas and Boxing Day.',
        },
      },
    ],
    questions: [
      {
        type: 'mc',
        question: 'What pops open at an English holiday dinner and has a paper crown inside?',
        choices: [
          { text: 'A Christmas cracker' },
          { text: 'A balloon' },
          { text: 'A soup can' },
        ],
        answerIndex: 0,
        hint: 'Read Section 2 (Christmas Crackers at Dinner) to find out what pops!',
      },
      {
        type: 'picture',
        question: 'Which picture shows traditional English mince pies?',
        choices: [
          { text: 'Mince Pies', image: PHOTO('england-mincepies') },
          { text: 'Clay Diyas', image: PHOTO('diwali-diyas') },
          { text: 'Mexican Tamales', image: PHOTO('mexico-tamales') },
        ],
        answerIndex: 0,
        hint: 'Mince pies are small round pastries dusted with sweet sugar.',
      },
      {
        type: 'tf',
        question: 'True or False: The tradition of sending holiday cards began in England.',
        choices: [{ text: 'True' }, { text: 'False' }],
        answerIndex: 0,
        hint: 'Look at Section 1 (Holiday Greeting Cards) to check the year the first card was made.',
      },
      {
        type: 'mc',
        question: 'What is December 26 called in England?',
        choices: [
          { text: 'Boxing Day' },
          { text: 'Flag Day' },
          { text: 'April Fools Day' },
        ],
        answerIndex: 0,
        hint: 'Check Section 4 (Father Christmas and Boxing Day).',
      },
      {
        type: 'matching',
        question: 'Match each English holiday word to what it means.',
        pairs: [
          { left: 'Cracker', right: 'Paper tube with a crown and joke inside' },
          { left: 'Boxing Day', right: 'Holiday celebrated on December 26' },
          { left: 'Greeting Card', right: 'Folded card with a kind note' },
        ],
        hint: 'Look at the Word to Know boxes in the England story!',
      },
    ],
    writing: {
      frame1Prompt: 'One holiday tradition in England is',
      frame1Placeholder: 'pulling Christmas crackers or sending holiday cards...',
      frame2Prompt: 'If I made a holiday card, I would give it to',
      frame2Placeholder: 'my family or my best friend because...',
      wordBank: [
        { word: 'card', photo: PHOTO('england-card') },
        { word: 'cracker', photo: PHOTO('england-crackers') },
        { word: 'pudding', photo: PHOTO('england-pudding') },
        { word: 'mince pies', photo: PHOTO('england-mincepies') },
        { word: 'crown', photo: PHOTO('england-crackers') },
      ],
    },
    craft: {
      title: 'English Holiday Greeting Card',
      materials: [
        'Card template',
        'Crayons or markers',
        'Child-safe scissors',
      ],
      steps: [
        'Cut out the holiday card along the solid outer black line.',
        'Fold the card neatly in half on the dotted center line.',
        'Draw a cheerful picture on the front and write a kind note inside!',
      ],
    },
  },
  {
    id: 'diwali',
    name: 'Diwali',
    category: 'cultural',
    holidayTitle: 'The Festival of Lights',
    region: 'India & Worldwide',
    themeColor: '#EA580C',
    videos: [
      { id: 'SKCisZeb300', title: 'All About Diwali for Kids (Twinkl USA)' },
    ],
    explore: {
      intro:
        'Welcome to Diwali! Diwali is known as the Festival of Lights. It is celebrated in autumn by millions of Hindu, Sikh, and Jain families in India and all around the world.',
      photos: [
        {
          src: PHOTO('diwali-diyas'),
          alt: 'Glowing clay diya oil lamps lit for Diwali',
          caption: 'Families light small clay lamps called diyas during Diwali.',
        },
        {
          src: PHOTO('diwali-rangoli'),
          alt: 'Colorful circular Rangoli floor art made for Diwali',
          caption: 'Bright Rangoli patterns welcome guests at the front door.',
        },
      ],
    },
    sections: [
      {
        heading: 'What Is Diwali?',
        text: 'Diwali is a joyful five-day festival celebrated in October or November. The word Diwali means a row of lights. It celebrates light shining over darkness and good winning over evil.',
        vocab: { word: 'Festival', meaning: 'A joyful celebration with special traditions.' },
        photo: {
          src: PHOTO('diwali-diyas'),
          alt: 'Row of glowing Diwali lamps',
          caption: 'Rows of warm lights glow outside homes and windows.',
        },
      },
      {
        heading: 'Lighting Diyas',
        text: 'To get ready, families clean and decorate their homes. At night, they light small clay oil lamps called diyas. The glowing diyas fill neighborhoods with warm light.',
        vocab: { word: 'Diya', meaning: 'A small clay lamp lit during Diwali.' },
        photo: {
          src: PHOTO('diwali-diyas'),
          alt: 'Close-up of a lit clay diya lamp',
          caption: 'Diyas are made from baked clay and hold oil and a cotton wick.',
        },
      },
      {
        heading: 'Colorful Rangoli Art',
        text: 'People create beautiful circle designs on the floor near their front doors. This art is called Rangoli. Artists use colored powder, rice, and flower petals to make bright patterns.',
        vocab: { word: 'Rangoli', meaning: 'Colorful floor art made to welcome guests.' },
        photo: {
          src: PHOTO('diwali-rangoli'),
          alt: 'Colorful Diwali Rangoli pattern',
          caption: 'Rangoli designs use bright colors and shapes.',
        },
      },
      {
        heading: 'Sweets and New Clothes',
        text: 'During Diwali, families wear bright new clothes, watch fireworks, and share boxes of sweet treats called mithai, such as golden round laddoos.',
        vocab: { word: 'Mithai', meaning: 'Sweet Indian treats shared with family and friends.' },
        photo: {
          src: PHOTO('diwali-mithai'),
          alt: 'Indian Diwali sweets platter',
          caption: 'Families share sweet mithai treats with neighbors and friends.',
        },
      },
    ],
    questions: [
      {
        type: 'mc',
        question: 'What is another name for Diwali?',
        choices: [
          { text: 'The Festival of Lights' },
          { text: 'The Snow Festival' },
          { text: 'The Kite Race' },
        ],
        answerIndex: 0,
        hint: 'Read the introduction or Section 1 to see what Diwali means!',
      },
      {
        type: 'picture',
        question: 'Which picture shows colorful Rangoli floor art?',
        choices: [
          { text: 'Rangoli Pattern', image: PHOTO('diwali-rangoli') },
          { text: 'Hanukkah Menorah', image: PHOTO('hanukkah-menorah') },
          { text: 'German Market', image: PHOTO('germany-market') },
        ],
        answerIndex: 0,
        hint: 'Rangoli is a bright circular design made with colored powders and petals.',
      },
      {
        type: 'tf',
        question: 'True or False: Families light small clay lamps called diyas during Diwali.',
        choices: [{ text: 'True' }, { text: 'False' }],
        answerIndex: 0,
        hint: 'Check Section 2 (Lighting Diyas) to verify!',
      },
      {
        type: 'mc',
        question: 'Where do people make Rangoli designs?',
        choices: [
          { text: 'On the floor near their front doors' },
          { text: 'On the roof of a car' },
          { text: 'Inside a refrigerator' },
        ],
        answerIndex: 0,
        hint: 'Read Section 3 (Colorful Rangoli Art) to see where Rangoli welcomes guests.',
      },
      {
        type: 'matching',
        question: 'Match each Diwali word to what it means.',
        pairs: [
          { left: 'Diya', right: 'Small glowing clay lamp' },
          { left: 'Rangoli', right: 'Colorful floor art at the doorway' },
          { left: 'Mithai', right: 'Sweet Indian treats shared at Diwali' },
        ],
        hint: 'Look at the Word to Know boxes in the Diwali story!',
      },
    ],
    writing: {
      frame1Prompt: 'During Diwali, families celebrate by',
      frame1Placeholder: 'lighting clay diyas, making Rangoli, or sharing sweets...',
      frame2Prompt: 'Lights and bright colors make a celebration special because',
      frame2Placeholder: 'they make people feel happy and welcome...',
      wordBank: [
        { word: 'diyas', photo: PHOTO('diwali-diyas') },
        { word: 'Rangoli', photo: PHOTO('diwali-rangoli') },
        { word: 'lights', photo: PHOTO('diwali-diyas') },
        { word: 'sweets', photo: PHOTO('diwali-mithai') },
        { word: 'colors', photo: PHOTO('diwali-rangoli') },
      ],
    },
    craft: {
      title: 'Colorful Diwali Rangoli Design',
      materials: [
        'Rangoli circle template on cardstock',
        'Bright markers or crayons',
        'Child-safe scissors',
      ],
      steps: [
        'Cut out the large circle along the outer black line.',
        'Color each ring using bright Diwali colors like orange, pink, yellow, and purple.',
        'Draw repeating shapes and flower petals inside each circle!',
      ],
    },
  },
  {
    id: 'hanukkah',
    name: 'Hanukkah',
    category: 'cultural',
    holidayTitle: 'The Eight-Night Festival of Lights',
    region: 'Israel & Worldwide',
    themeColor: '#2563EB',
    videos: [
      { id: 'btsxOO6DUkU', start: 24, title: 'All About Hanukkah' },
    ],
    explore: {
      intro:
        'Welcome to Hanukkah! Hanukkah is a joyful eight-day Jewish holiday celebrated in Israel and by Jewish families all around the world. Families light candles, play games, and share special foods.',
      photos: [
        {
          src: PHOTO('hanukkah-menorah'),
          alt: 'Lit nine-branch Hanukkah menorah with glowing candles',
          caption: 'Families light one more candle on the menorah each night of Hanukkah.',
        },
        {
          src: PHOTO('hanukkah-dreidel'),
          alt: 'Wooden and colorful Hanukkah dreidels',
          caption: 'Children spin four-sided tops called dreidels.',
        },
      ],
    },
    sections: [
      {
        heading: 'Eight Nights of Light',
        text: 'Hanukkah lasts for eight nights in November or December. It remembers an ancient miracle in Jerusalem when a tiny jar of oil kept a temple lamp burning for eight full days!',
        vocab: { word: 'Miracle', meaning: 'An amazing event that seems impossible.' },
        photo: {
          src: PHOTO('hanukkah-menorah'),
          alt: 'Glowing menorah candles',
          caption: 'Hanukkah celebrates light, hope, and religious freedom.',
        },
      },
      {
        heading: 'Lighting the Menorah',
        text: 'A Hanukkah menorah holds nine candles. The middle candle is called the shamash, or helper candle. It is used to light one new candle each night until all nine are glowing!',
        vocab: { word: 'Menorah', meaning: 'A special candle holder with nine branches.' },
        photo: {
          src: PHOTO('hanukkah-menorah'),
          alt: 'Nine candles on a Hanukkah menorah',
          caption: 'By the eighth night, all nine candles shine in the window.',
        },
      },
      {
        heading: 'Playing Dreidel',
        text: 'Kids love playing a spinning game with a four-sided top called a dreidel. Each side has a Hebrew letter. Players win chocolate coins wrapped in gold foil called gelt!',
        vocab: { word: 'Dreidel', meaning: 'A four-sided spinning top used in a Hanukkah game.' },
        photo: {
          src: PHOTO('hanukkah-dreidel'),
          alt: 'Colorful Hanukkah dreidels',
          caption: 'Four Hebrew letters are printed on the sides of a dreidel.',
        },
      },
      {
        heading: 'Special Foods',
        text: 'To remember the miracle of the oil, families cook foods in oil. Crispy potato pancakes called latkes and jelly-filled doughnuts called sufganiyot are favorite Hanukkah treats.',
        vocab: { word: 'Latkes', meaning: 'Crispy fried potato pancakes eaten on Hanukkah.' },
        photo: {
          src: PHOTO('hanukkah-latkes'),
          alt: 'Golden potato latkes with applesauce',
          caption: 'Latkes are delicious with applesauce or sour cream.',
        },
      },
    ],
    questions: [
      {
        type: 'mc',
        question: 'How many nights does Hanukkah last?',
        choices: [
          { text: 'Eight nights' },
          { text: 'Two nights' },
          { text: 'Twenty nights' },
        ],
        answerIndex: 0,
        hint: 'Read Section 1 (Eight Nights of Light) to see how long the oil burned!',
      },
      {
        type: 'picture',
        question: 'Which picture shows a Hanukkah menorah?',
        choices: [
          { text: 'Hanukkah Menorah', image: PHOTO('hanukkah-menorah') },
          { text: 'Poinsettia Flower', image: PHOTO('mexico-poinsettia') },
          { text: 'Swedish Saffron Buns', image: PHOTO('sweden-lussekatter') },
        ],
        answerIndex: 0,
        hint: 'A Hanukkah menorah holds nine glowing candles.',
      },
      {
        type: 'tf',
        question: 'True or False: A dreidel is a four-sided spinning top.',
        choices: [{ text: 'True' }, { text: 'False' }],
        answerIndex: 0,
        hint: 'Check Section 3 (Playing Dreidel) to see how many sides a dreidel has.',
      },
      {
        type: 'mc',
        question: 'What are crispy Hanukkah potato pancakes called?',
        choices: [
          { text: 'Latkes' },
          { text: 'Tamales' },
          { text: 'Gingerbread' },
        ],
        answerIndex: 0,
        hint: 'Look at Section 4 (Special Foods) for the word that starts with L.',
      },
      {
        type: 'matching',
        question: 'Match each Hanukkah word to its meaning.',
        pairs: [
          { left: 'Menorah', right: 'Candle holder with nine branches' },
          { left: 'Dreidel', right: 'Four-sided spinning top' },
          { left: 'Latkes', right: 'Crispy fried potato pancakes' },
        ],
        hint: 'Check the Word to Know boxes in your Hanukkah reading!',
      },
    ],
    writing: {
      frame1Prompt: 'One Hanukkah tradition I learned about is',
      frame1Placeholder: 'lighting the menorah, spinning a dreidel, or eating latkes...',
      frame2Prompt: 'A game or food I enjoy with family or friends is',
      frame2Placeholder: 'playing board games or eating pancakes...',
      wordBank: [
        { word: 'menorah', photo: PHOTO('hanukkah-menorah') },
        { word: 'dreidel', photo: PHOTO('hanukkah-dreidel') },
        { word: 'latkes', photo: PHOTO('hanukkah-latkes') },
        { word: 'candles', photo: PHOTO('hanukkah-menorah') },
        { word: 'eight nights', photo: PHOTO('hanukkah-menorah') },
      ],
    },
    craft: {
      title: '3D Paper Hanukkah Dreidel',
      materials: [
        'Dreidel net template',
        'Crayons or markers',
        'Child-safe scissors',
        'Glue stick',
      ],
      steps: [
        'Color the four Hebrew letters and sides of your dreidel template.',
        'Cut out ONLY around the outside solid edges.',
        'Fold along every dotted line and glue the tabs to form a 3D dreidel!',
      ],
    },
  },
  {
    id: 'netherlands',
    name: 'Netherlands',
    category: 'country',
    holidayTitle: 'Sinterklaas & Wooden Clogs',
    region: 'Europe',
    themeColor: '#EA580C',
    videos: [
      { id: 'Vk2wTifr1kk', title: 'Sinterklaas & Holidays in the Netherlands' },
    ],
    explore: {
      intro:
        'Welcome to the Netherlands! The Netherlands is a country in Europe famous for colorful tulips, windmills, canals, and wooden shoes called clogs. Every December, children celebrate Sinterklaas!',
      photos: [
        {
          src: PHOTO('netherlands-sinterklaas'),
          alt: 'Sinterklaas riding a white horse in the Netherlands',
          caption: 'Sinterklaas rides a white horse during parades in the Netherlands.',
        },
        {
          src: PHOTO('netherlands-clogs'),
          alt: 'Traditional Dutch wooden shoes called clogs',
          caption: 'Children leave shoes or wooden clogs by the fireplace for treats.',
        },
      ],
    },
    sections: [
      {
        heading: 'Who Is Sinterklaas?',
        text: 'In the Netherlands, Sinterklaas arrives from Spain by steamboat in November! He wears a tall red hat and a long red cape, and he rides a white horse through town parades.',
        vocab: { word: 'Sinterklaas', meaning: 'A kind gift-giver celebrated in the Netherlands.' },
        photo: {
          src: PHOTO('netherlands-sinterklaas'),
          alt: 'Sinterklaas in red cape on a white horse',
          caption: 'Crowds cheer when Sinterklaas arrives on his white horse.',
        },
      },
      {
        heading: 'Carrots in Wooden Shoes',
        text: 'Before December 5, children put their shoes or wooden clogs near the fireplace. They tuck a carrot or hay inside for Sinterklaas’s white horse. In the morning, the carrot is gone and small treats are inside!',
        vocab: { word: 'Clogs', meaning: 'Traditional Dutch shoes carved from wood.' },
        photo: {
          src: PHOTO('netherlands-clogs'),
          alt: 'Painted Dutch wooden clogs',
          caption: 'Carrots go inside the shoes for the horse, and treats appear by morning!',
        },
      },
      {
        heading: 'Special Dutch Treats',
        text: 'Families enjoy tiny round spiced cookies called pepernoten and chocolate letters shaped like the first letter of each child’s name!',
        vocab: { word: 'Pepernoten', meaning: 'Small, crunchy spiced cookies eaten in December.' },
        photo: {
          src: PHOTO('netherlands-pepernoten'),
          alt: 'Small round Dutch pepernoten cookies',
          caption: 'Pepernoten cookies taste like cinnamon and nutmeg.',
        },
      },
      {
        heading: 'Lights Along the Canals',
        text: 'In Dutch cities like Amsterdam, twinkling winter lights shine along the water canals and arched bridges all through December.',
        vocab: { word: 'Canal', meaning: 'A waterway built for boats through a town or city.' },
        photo: {
          src: PHOTO('netherlands-canal'),
          alt: 'Amsterdam canal lit up at night in the Netherlands',
          caption: 'Winter lights reflect in the canals of the Netherlands.',
        },
      },
    ],
    questions: [
      {
        type: 'mc',
        question: 'What do Dutch children put inside their shoes for Sinterklaas’s horse?',
        choices: [
          { text: 'A carrot or hay' },
          { text: 'Ice cream' },
          { text: 'A rubber ball' },
        ],
        answerIndex: 0,
        hint: 'Read Section 2 (Carrots in Wooden Shoes) to see what horses like to eat!',
      },
      {
        type: 'picture',
        question: 'Which picture shows traditional Dutch wooden clogs?',
        choices: [
          { text: 'Dutch Wooden Clogs', image: PHOTO('netherlands-clogs') },
          { text: 'Kwanzaa Kinara', image: PHOTO('kwanzaa-kinara') },
          { text: 'Mexican Piñata', image: PHOTO('mexico-pinata') },
        ],
        answerIndex: 0,
        hint: 'Clogs are traditional wooden shoes from the Netherlands.',
      },
      {
        type: 'tf',
        question: 'True or False: Sinterklaas rides a white horse in the Netherlands.',
        choices: [{ text: 'True' }, { text: 'False' }],
        answerIndex: 0,
        hint: 'Look at Section 1 (Who Is Sinterklaas?) and the photo.',
      },
      {
        type: 'mc',
        question: 'What special shape are Dutch chocolate treats made into for children?',
        choices: [
          { text: 'The first letter of their name' },
          { text: 'A bicycle wheel' },
          { text: 'A pencil' },
        ],
        answerIndex: 0,
        hint: 'Check Section 3 (Special Dutch Treats).',
      },
      {
        type: 'matching',
        question: 'Match each Dutch holiday word to what it means.',
        pairs: [
          { left: 'Clogs', right: 'Traditional Dutch wooden shoes' },
          { left: 'Pepernoten', right: 'Small crunchy spiced cookies' },
          { left: 'Canal', right: 'A waterway through a Dutch city' },
        ],
        hint: 'Check the Word to Know boxes in your Netherlands story!',
      },
    ],
    writing: {
      frame1Prompt: 'In the Netherlands, children celebrate Sinterklaas by',
      frame1Placeholder: 'putting a carrot in their shoe or eating pepernoten...',
      frame2Prompt: 'If I got a chocolate letter, my letter would be',
      frame2Placeholder: 'the first letter of my name...',
      wordBank: [
        { word: 'clogs', photo: PHOTO('netherlands-clogs') },
        { word: 'white horse', photo: PHOTO('netherlands-sinterklaas') },
        { word: 'pepernoten', photo: PHOTO('netherlands-pepernoten') },
        { word: 'canal', photo: PHOTO('netherlands-canal') },
        { word: 'Sinterklaas', photo: PHOTO('netherlands-sinterklaas') },
      ],
    },
    craft: {
      title: 'Dutch Candy & Ribbon Wreath',
      materials: [
        'Candy wreath template',
        'Ribbon bow template',
        'Crayons or markers',
        'Child-safe scissors and glue stick',
      ],
      steps: [
        'Color the wreath green and color the candies bright festive colors.',
        'Color the bow red and cut out both the wreath and the bow.',
        'Glue the red bow onto the bottom of your candy wreath!',
      ],
    },
  },
  {
    id: 'kwanzaa',
    name: 'Kwanzaa',
    category: 'cultural',
    holidayTitle: 'Seven Days of Family, Culture & Unity',
    region: 'United States & Worldwide',
    themeColor: '#15803D',
    videos: [
      { id: 'LUIdFiOMX5k', title: 'Kwanzaa Celebration (Video 1)' },
      { id: 'pI6ndzWgqRg', title: 'Kwanzaa Celebration (Video 2)' },
    ],
    explore: {
      intro:
        'Welcome to Kwanzaa! Kwanzaa is a joyful seven-day celebration of African heritage, family, and community. It was created in the United States in 1966 and is celebrated from December 26 to January 1.',
      photos: [
        {
          src: PHOTO('kwanzaa-kinara'),
          alt: 'Kwanzaa kinara with seven lit red, black, and green candles',
          caption: 'Families light one candle each night on the seven-candle kinara.',
        },
        {
          src: PHOTO('kwanzaa-table'),
          alt: 'Kwanzaa table with kinara, woven mat, and harvest fruits',
          caption: 'A Kwanzaa table displays symbols of harvest, unity, and family.',
        },
      ],
    },
    sections: [
      {
        heading: 'What Is Kwanzaa?',
        text: 'Kwanzaa lasts seven days, from December 26 to January 1. The name Kwanzaa comes from a Swahili phrase that means first fruits of the harvest. It celebrates African culture and community.',
        vocab: { word: 'Heritage', meaning: 'Traditions and history shared by a family or culture.' },
        photo: {
          src: PHOTO('kwanzaa-table'),
          alt: 'Kwanzaa celebration table symbols',
          caption: 'Kwanzaa brings families and neighbors together.',
        },
      },
      {
        heading: 'Lighting the Kinara',
        text: 'Each night, families light a candle in a wooden holder called a kinara. There are seven candles: three red on the left, one black in the middle, and three green on the right.',
        vocab: { word: 'Kinara', meaning: 'The seven-candle holder lit during Kwanzaa.' },
        photo: {
          src: PHOTO('kwanzaa-kinara'),
          alt: 'Lit Kwanzaa kinara candles',
          caption: 'Red, black, and green are the three special colors of Kwanzaa.',
        },
      },
      {
        heading: 'The Seven Principles',
        text: 'Each day of Kwanzaa celebrates one important value, such as Umoja (Unity), Kuumba (Creativity), and Imani (Faith). Families talk about how to help their community all year long.',
        vocab: { word: 'Umoja', meaning: 'A Swahili word that means unity and working together.' },
        photo: {
          src: PHOTO('kwanzaa-kinara'),
          alt: 'Seven candles representing the seven principles of Kwanzaa',
          caption: 'Each of the seven candles stands for one principle.',
        },
      },
      {
        heading: 'The Karamu Feast',
        text: 'On December 31, families enjoy a big feast called Karamu. They place fresh fruits, corn, and a woven mat called a mkeka on the table, share stories, and give handmade gifts.',
        vocab: { word: 'Karamu', meaning: 'The special family feast celebrated on Kwanzaa.' },
        photo: {
          src: PHOTO('kwanzaa-harvest'),
          alt: 'Basket of fresh harvest fruits and vegetables',
          caption: 'Fresh fruits and crops honor the harvest during Kwanzaa.',
        },
      },
    ],
    questions: [
      {
        type: 'mc',
        question: 'How many candles are in a Kwanzaa kinara?',
        choices: [
          { text: 'Seven candles' },
          { text: 'Two candles' },
          { text: 'Twelve candles' },
        ],
        answerIndex: 0,
        hint: 'Count the candles in the kinara photo or read Section 2!',
      },
      {
        type: 'picture',
        question: 'Which picture shows a Kwanzaa kinara?',
        choices: [
          { text: 'Kwanzaa Kinara', image: PHOTO('kwanzaa-kinara') },
          { text: 'German Gingerbread', image: PHOTO('germany-gingerbread') },
          { text: 'English Christmas Pudding', image: PHOTO('england-pudding') },
        ],
        answerIndex: 0,
        hint: 'Look for the candle holder with red, black, and green candles.',
      },
      {
        type: 'tf',
        question: 'True or False: Kwanzaa starts on December 26 and lasts for seven days.',
        choices: [{ text: 'True' }, { text: 'False' }],
        answerIndex: 0,
        hint: 'Check Section 1 (What Is Kwanzaa?) to confirm the dates!',
      },
      {
        type: 'mc',
        question: 'What does the Swahili word Umoja mean?',
        choices: [
          { text: 'Unity and working together' },
          { text: 'Snowstorm' },
          { text: 'Bicycle' },
        ],
        answerIndex: 0,
        hint: 'Look at Section 3 (The Seven Principles).',
      },
      {
        type: 'matching',
        question: 'Match each Kwanzaa word to its meaning.',
        pairs: [
          { left: 'Kinara', right: 'Candle holder with seven candles' },
          { left: 'Umoja', right: 'Unity and working together' },
          { left: 'Karamu', right: 'Special Kwanzaa family feast' },
        ],
        hint: 'Check the Word to Know boxes in your Kwanzaa reading!',
      },
    ],
    writing: {
      frame1Prompt: 'During Kwanzaa, families celebrate by',
      frame1Placeholder: 'lighting the kinara, talking about unity, or sharing a feast...',
      frame2Prompt: 'One way I can show unity (Umoja) at school or home is',
      frame2Placeholder: 'helping a classmate or sharing with others...',
      wordBank: [
        { word: 'kinara', photo: PHOTO('kwanzaa-kinara') },
        { word: 'unity', photo: PHOTO('kwanzaa-table') },
        { word: 'harvest', photo: PHOTO('kwanzaa-harvest') },
        { word: 'seven days', photo: PHOTO('kwanzaa-kinara') },
        { word: 'feast', photo: PHOTO('kwanzaa-harvest') },
      ],
    },
    craft: {
      title: 'Kwanzaa Unity Handprint Wreath',
      materials: [
        'Red, black, and green construction paper',
        'White wreath ring & 7 Principles labels',
        'Child-safe scissors and glue stick',
      ],
      steps: [
        'Cut out handprints on red, black, and green paper (or trace your own hand!).',
        'Glue the colorful handprints in a circle around the white wreath ring.',
        'Glue the 7 Principles labels (like Umoja and Kuumba) around the wreath!',
      ],
    },
  },
  {
    id: 'russia',
    name: 'Russia',
    category: 'country',
    holidayTitle: 'New Year Yolka & Grandfather Frost',
    region: 'Europe & Asia',
    themeColor: '#1D4ED8',
    videos: [],
    explore: {
      intro:
        'Welcome to Russia! Russia is the largest country in the world, stretching across Europe and Asia. Winters are snowy and cold, and New Year’s Eve is the biggest winter celebration of the year!',
      photos: [
        {
          src: PHOTO('russia-matryoshka'),
          alt: 'Colorful painted Russian Matryoshka nesting dolls',
          caption: 'Hand-painted Matryoshka nesting dolls are a famous Russian folk craft.',
        },
        {
          src: PHOTO('russia-dedmoroz'),
          alt: 'Ded Moroz Grandfather Frost in a winter coat',
          caption: 'Ded Moroz (Grandfather Frost) visits children in snowy winter weather.',
        },
      ],
    },
    sections: [
      {
        heading: 'Celebrating New Year’s Eve',
        text: 'In Russia, the biggest winter party happens on New Year’s Eve, December 31! Families stay up to hear the Kremlin clock strike midnight, watch fireworks, and wish each other a Happy New Year.',
        vocab: { word: 'Midnight', meaning: 'Twelve o’clock at night when a new day begins.' },
        photo: {
          src: PHOTO('russia-yolka'),
          alt: 'Decorated Russian New Year tree',
          caption: 'Families gather around the decorated tree on New Year’s Eve.',
        },
      },
      {
        heading: 'Ded Moroz (Grandfather Frost)',
        text: 'Gifts are brought by Ded Moroz, which means Grandfather Frost! He wears a long blue or red winter coat and travels with his granddaughter, Snegurochka, the Snow Maiden.',
        vocab: { word: 'Ded Moroz', meaning: 'Grandfather Frost, the Russian winter gift-giver.' },
        photo: {
          src: PHOTO('russia-dedmoroz'),
          alt: 'Ded Moroz wearing a warm winter coat',
          caption: 'Ded Moroz carries a magic staff and a sack of gifts.',
        },
      },
      {
        heading: 'The New Year Yolka Tree',
        text: 'Families decorate a tall evergreen tree called a Yolka. They hang shiny glass ornaments, snowflakes, and colorful lights, and children dance in a circle singing songs around the tree.',
        vocab: { word: 'Yolka', meaning: 'The decorated Russian New Year tree.' },
        photo: {
          src: PHOTO('russia-yolka'),
          alt: 'Brightly decorated Yolka tree',
          caption: 'A Yolka tree sparkles with ornaments and winter lights.',
        },
      },
      {
        heading: 'Sweet Tangerines and Nesting Dolls',
        text: 'Sweet orange tangerines are a classic winter treat in Russia! Many children also receive painted wooden Matryoshka dolls, where smaller dolls hide inside larger ones.',
        vocab: { word: 'Matryoshka', meaning: 'Wooden dolls that fit inside one another.' },
        photo: {
          src: PHOTO('russia-tangerines'),
          alt: 'Bowl of bright orange tangerines',
          caption: 'Fresh tangerines fill Russian homes with a sweet winter scent.',
        },
      },
    ],
    questions: [
      {
        type: 'mc',
        question: 'Which night is the biggest winter celebration in Russia?',
        choices: [
          { text: 'New Year’s Eve (December 31)' },
          { text: 'The Fourth of July' },
          { text: 'Halloween' },
        ],
        answerIndex: 0,
        hint: 'Read Section 1 (Celebrating New Year’s Eve) to check the date!',
      },
      {
        type: 'picture',
        question: 'Which picture shows Russian Matryoshka nesting dolls?',
        choices: [
          { text: 'Matryoshka Dolls', image: PHOTO('russia-matryoshka') },
          { text: 'Rangoli Art', image: PHOTO('diwali-rangoli') },
          { text: 'Dutch Clogs', image: PHOTO('netherlands-clogs') },
        ],
        answerIndex: 0,
        hint: 'Matryoshka dolls are painted wooden dolls lined up from big to small.',
      },
      {
        type: 'tf',
        question: 'True or False: Ded Moroz means Grandfather Frost.',
        choices: [{ text: 'True' }, { text: 'False' }],
        answerIndex: 0,
        hint: 'Check Section 2 (Ded Moroz) to see what his name means in English.',
      },
      {
        type: 'mc',
        question: 'What sweet orange fruit is a favorite winter treat in Russia?',
        choices: [
          { text: 'Tangerines' },
          { text: 'Watermelon' },
          { text: 'Bananas' },
        ],
        answerIndex: 0,
        hint: 'Look at the picture in Section 4 (Sweet Tangerines and Nesting Dolls).',
      },
      {
        type: 'matching',
        question: 'Match each Russian holiday word to its meaning.',
        pairs: [
          { left: 'Ded Moroz', right: 'Grandfather Frost' },
          { left: 'Yolka', right: 'Decorated Russian New Year tree' },
          { left: 'Matryoshka', right: 'Wooden dolls that fit inside each other' },
        ],
        hint: 'Check the Word to Know boxes in your Russia story!',
      },
    ],
    writing: {
      frame1Prompt: 'In Russia, people celebrate the New Year by',
      frame1Placeholder: 'decorating a Yolka tree, eating tangerines, or watching fireworks...',
      frame2Prompt: 'One way I celebrate the New Year (or a special day) is',
      frame2Placeholder: 'staying up with my family or making a wish...',
      wordBank: [
        { word: 'Yolka tree', photo: PHOTO('russia-yolka') },
        { word: 'Ded Moroz', photo: PHOTO('russia-dedmoroz') },
        { word: 'tangerines', photo: PHOTO('russia-tangerines') },
        { word: 'nesting dolls', photo: PHOTO('russia-matryoshka') },
        { word: 'snow', photo: PHOTO('russia-dedmoroz') },
      ],
    },
    craft: {
      title: 'Russian Matryoshka Nesting Dolls',
      materials: [
        'Matryoshka doll templates',
        'Crayons or markers',
        'Child-safe scissors',
        'Optional: paper fastener (brad)',
      ],
      steps: [
        'Color the big and small Matryoshka dolls with bright patterns and flowers.',
        'Carefully cut out each doll along the outside black line.',
        'Arrange your dolls from largest to smallest (or connect them with a brad)!',
      ],
    },
  },
  {
    id: 'sweden',
    name: 'Sweden',
    category: 'country',
    holidayTitle: 'Saint Lucia Day & Festival of Light',
    region: 'Northern Europe',
    themeColor: '#0284C7',
    videos: [
      { id: '5Is5mNXwaH0', title: 'St. Lucia Day in Sweden' },
    ],
    explore: {
      intro:
        'Welcome to Sweden! Sweden is a snowy northern country in Scandinavia. Because winter days are very short and dark, Swedish people bring warm light indoors with candles, stars, and songs!',
      photos: [
        {
          src: PHOTO('sweden-lucia'),
          alt: 'Swedish Saint Lucia procession in white robes',
          caption: 'Children wear white robes and sing songs on Saint Lucia Day.',
        },
        {
          src: PHOTO('sweden-lussekatter'),
          alt: 'Golden Swedish saffron buns with raisins',
          caption: 'Warm golden saffron buns are baked for Saint Lucia Day.',
        },
      ],
    },
    sections: [
      {
        heading: 'What Is Saint Lucia Day?',
        text: 'Every year on December 13, Sweden celebrates Saint Lucia Day. Lucia brings light and hope during the darkest weeks of winter. Children dress in white gowns with red sashes and sing cheerful songs.',
        vocab: { word: 'Lucia', meaning: 'A name that means light.' },
        photo: {
          src: PHOTO('sweden-lucia'),
          alt: 'Singers in white gowns during Saint Lucia Day',
          caption: 'Morning songs and candlelight celebrate Saint Lucia Day on December 13.',
        },
      },
      {
        heading: 'The Crown of Lights',
        text: 'The girl chosen to lead the procession wears a green wreath crown on her head with glowing lights on top! In schools, safe battery-powered lights are used.',
        vocab: { word: 'Procession', meaning: 'A group of people walking together in a ceremony.' },
        photo: {
          src: PHOTO('sweden-lucia'),
          alt: 'Saint Lucia celebration in Sweden',
          caption: 'The wreath crown symbolizes bringing light into dark winter days.',
        },
      },
      {
        heading: 'Golden Saffron Buns',
        text: 'On Saint Lucia morning, families eat warm yellow sweet buns called Lussekatter. They are flavored with a golden spice called saffron and curled into an S-shape with raisins.',
        vocab: { word: 'Lussekatter', meaning: 'Golden yellow Swedish saffron buns with raisins.' },
        photo: {
          src: PHOTO('sweden-lussekatter'),
          alt: 'Swedish Lussekatter saffron buns',
          caption: 'Lussekatter buns are golden yellow and shaped like the letter S.',
        },
      },
      {
        heading: 'Glowing Windows',
        text: 'All through December, Swedish families place seven-candle arches and glowing paper stars in their windows so streets shine warmly in the snow.',
        vocab: { word: 'Scandinavia', meaning: 'A region of northern countries in Europe including Sweden.' },
        photo: {
          src: PHOTO('sweden-window'),
          alt: 'Swedish window glowing with candle arch and snow outside',
          caption: 'Candle arches shine in Swedish windows all winter long.',
        },
      },
    ],
    questions: [
      {
        type: 'mc',
        question: 'When is Saint Lucia Day celebrated in Sweden?',
        choices: [
          { text: 'December 13' },
          { text: 'July 4' },
          { text: 'October 31' },
        ],
        answerIndex: 0,
        hint: 'Read Section 1 (What Is Saint Lucia Day?) to find the exact date in December.',
      },
      {
        type: 'picture',
        question: 'Which picture shows Swedish Lussekatter saffron buns?',
        choices: [
          { text: 'Golden Saffron Buns', image: PHOTO('sweden-lussekatter') },
          { text: 'Clay Diyas', image: PHOTO('diwali-diyas') },
          { text: 'Mexican Tamales', image: PHOTO('mexico-tamales') },
        ],
        answerIndex: 0,
        hint: 'Look for the golden-yellow S-shaped buns with raisins!',
      },
      {
        type: 'tf',
        question: 'True or False: The name Lucia means light.',
        choices: [{ text: 'True' }, { text: 'False' }],
        answerIndex: 0,
        hint: 'Check the Word to Know box in Section 1!',
      },
      {
        type: 'mc',
        question: 'What do Swedish families put in their windows to brighten dark winter days?',
        choices: [
          { text: 'Candle arches and glowing stars' },
          { text: 'Beach umbrellas' },
          { text: 'Garden hoses' },
        ],
        answerIndex: 0,
        hint: 'Look at Section 4 (Glowing Windows) and its photograph.',
      },
      {
        type: 'matching',
        question: 'Match each Swedish holiday word to what it means.',
        pairs: [
          { left: 'Lucia', right: 'A name that means light' },
          { left: 'Lussekatter', right: 'Golden yellow saffron buns' },
          { left: 'Procession', right: 'People walking together singing songs' },
        ],
        hint: 'Check the Word to Know boxes in your Sweden reading!',
      },
    ],
    writing: {
      frame1Prompt: 'In Sweden, people celebrate Saint Lucia Day by',
      frame1Placeholder: 'wearing a wreath crown, singing songs, or eating saffron buns...',
      frame2Prompt: 'When it is dark outside, light makes me feel',
      frame2Placeholder: 'warm, safe, and happy...',
      wordBank: [
        { word: 'crown', photo: PHOTO('sweden-lucia') },
        { word: 'light', photo: PHOTO('sweden-window') },
        { word: 'saffron buns', photo: PHOTO('sweden-lussekatter') },
        { word: 'songs', photo: PHOTO('sweden-lucia') },
        { word: 'candles', photo: PHOTO('sweden-window') },
      ],
    },
    craft: {
      title: 'Swedish Saint Lucia Candle Crown',
      materials: [
        'Headband strips, candles, flames, holly leaves & berries templates',
        'Green, yellow, and red crayons or markers',
        'Child-safe scissors and glue stick',
      ],
      steps: [
        'Color the flames yellow, the holly leaves green, and the berries red.',
        'Cut out all pieces and glue the two white headband strips together.',
        'Glue the candles and holly leaves onto the headband, then glue the ends into a crown!',
      ],
    },
  },
  {
    id: 'mexico',
    name: 'Mexico',
    category: 'country',
    holidayTitle: 'Las Posadas, Piñatas & Poinsettias',
    region: 'North America',
    themeColor: '#15803D',
    videos: [
      { id: 'Yi-KUMDXbfw', title: 'Las Posadas & Holidays in Mexico' },
    ],
    explore: {
      intro:
        'Welcome to Mexico! Mexico is our neighbor in North America, filled with vibrant colors, music, and warm family traditions. Every December, families celebrate Las Posadas for nine nights!',
      photos: [
        {
          src: PHOTO('mexico-poinsettia'),
          alt: 'Bright red Mexican poinsettia flowers',
          caption: 'Red poinsettia flowers are native to Mexico and bloom in December.',
        },
        {
          src: PHOTO('mexico-pinata'),
          alt: 'Colorful seven-pointed star piñata in Mexico',
          caption: 'Breaking a colorful star piñata is a favorite party game!',
        },
      ],
    },
    sections: [
      {
        heading: 'What Is Las Posadas?',
        text: 'From December 16 to December 24, families in Mexico celebrate Las Posadas. Neighbors walk together holding small candles and singing songs as they visit homes for a joyful party.',
        vocab: { word: 'Las Posadas', meaning: 'A nine-night Mexican celebration with songs and parties.' },
        photo: {
          src: PHOTO('mexico-posadas'),
          alt: 'Festive celebration in Mexico',
          caption: 'Friends and neighbors gather each evening for music and treats.',
        },
      },
      {
        heading: 'Breaking the Star Piñata',
        text: 'At Las Posadas parties, children take turns wearing a blindfold and tapping a colorful seven-pointed star piñata. When it breaks open, fruit, peanuts, and candies fall out for everyone!',
        vocab: { word: 'Piñata', meaning: 'A colorful paper container filled with treats.' },
        photo: {
          src: PHOTO('mexico-pinata'),
          alt: 'Colorful Mexican star piñata',
          caption: 'Traditional Mexican piñatas are shaped like seven-pointed stars.',
        },
      },
      {
        heading: 'Delicious Tamales',
        text: 'Families work together in the kitchen to make tamales! Tamales are made from corn dough filled with meat, cheese, or sweet fruit, wrapped in a corn husk and steamed until warm.',
        vocab: { word: 'Tamales', meaning: 'Warm corn dough wrapped and steamed in a corn husk.' },
        photo: {
          src: PHOTO('mexico-tamales'),
          alt: 'Warm Mexican tamales wrapped in corn husks',
          caption: 'Families share warm tamales and sweet hot cinnamon punch.',
        },
      },
      {
        heading: 'Flor de Nochebuena (Poinsettias)',
        text: 'Red poinsettia plants grow wild in Mexico! In Mexico, they are called Flor de Nochebuena, or Christmas Eve Flower, and are used to decorate homes and plazas.',
        vocab: { word: 'Poinsettia', meaning: 'A bright red and green holiday plant from Mexico.' },
        photo: {
          src: PHOTO('mexico-poinsettia'),
          alt: 'Bright red poinsettia plant',
          caption: 'Poinsettias bring bright red and green colors to celebrations.',
        },
      },
    ],
    questions: [
      {
        type: 'mc',
        question: 'How many nights does Las Posadas last in Mexico?',
        choices: [
          { text: 'Nine nights (December 16 to 24)' },
          { text: 'One night' },
          { text: 'Thirty nights' },
        ],
        answerIndex: 0,
        hint: 'Read Section 1 (What Is Las Posadas?) to check the dates in December!',
      },
      {
        type: 'picture',
        question: 'Which picture shows Flor de Nochebuena (the Mexican poinsettia)?',
        choices: [
          { text: 'Red Poinsettia Plant', image: PHOTO('mexico-poinsettia') },
          { text: 'Hanukkah Dreidel', image: PHOTO('hanukkah-dreidel') },
          { text: 'Swedish Candle Window', image: PHOTO('sweden-window') },
        ],
        answerIndex: 0,
        hint: 'Look for the bright red and green holiday leaves!',
      },
      {
        type: 'tf',
        question: 'True or False: Traditional Mexican piñatas are shaped like seven-pointed stars.',
        choices: [{ text: 'True' }, { text: 'False' }],
        answerIndex: 0,
        hint: 'Check Section 2 (Breaking the Star Piñata) and its photograph.',
      },
      {
        type: 'mc',
        question: 'What are Mexican tamales wrapped in before they are steamed?',
        choices: [
          { text: 'A corn husk' },
          { text: 'Aluminum foil' },
          { text: 'Newspaper' },
        ],
        answerIndex: 0,
        hint: 'Read Section 3 (Delicious Tamales) to see what wraps the corn dough.',
      },
      {
        type: 'matching',
        question: 'Match each Mexican holiday word to its meaning.',
        pairs: [
          { left: 'Piñata', right: 'Colorful star filled with treats' },
          { left: 'Tamales', right: 'Corn dough steamed in a corn husk' },
          { left: 'Poinsettia', right: 'Bright red flower native to Mexico' },
        ],
        hint: 'Check the Word to Know boxes in your Mexico reading!',
      },
    ],
    writing: {
      frame1Prompt: 'In Mexico, families celebrate Las Posadas by',
      frame1Placeholder: 'breaking a star piñata, eating tamales, or singing songs...',
      frame2Prompt: 'My favorite party food or game to share with others is',
      frame2Placeholder: 'eating warm food or playing party games...',
      wordBank: [
        { word: 'piñata', photo: PHOTO('mexico-pinata') },
        { word: 'tamales', photo: PHOTO('mexico-tamales') },
        { word: 'poinsettia', photo: PHOTO('mexico-poinsettia') },
        { word: 'Las Posadas', photo: PHOTO('mexico-posadas') },
        { word: 'star', photo: PHOTO('mexico-pinata') },
      ],
    },
    craft: {
      title: 'Mexican Poinsettia Ornament',
      materials: [
        'White circle ornament template',
        'Red and green crayons, markers, or sponge paint',
        'Child-safe scissors',
        'Hole punch and red ribbon',
      ],
      steps: [
        'Cut out the white circle template along the black border.',
        'Color or sponge-paint bright red poinsettia petals and green leaves in the center.',
        'Punch a hole at the top and tie a red ribbon loop to hang!',
      ],
    },
  },
];

// ============================================================================
// 5. HUMAN NEURAL TTS AUDIO ENGINE (GEMINI 2.5 FLASH TTS)
// ============================================================================

const HUMAN_READER_VOICES = [
  { id: 'Sulafat', label: 'Warm Storyteller (Recommended)', desc: 'Warm, expressive elementary teacher voice' },
  { id: 'Achird', label: 'Friendly Guide', desc: 'Friendly, encouraging conversational voice' },
  { id: 'Zephyr', label: 'Bright Teacher', desc: 'Clear, upbeat classroom reader' },
  { id: 'Vindemiatrix', label: 'Gentle Reader', desc: 'Soft, calm, unhurried reading voice' },
];

function base64ToUint8Array(base64) {
  const binaryString = atob(base64);
  const len = binaryString.length;
  const bytes = new Uint8Array(len);
  for (let i = 0; i < len; i++) {
    bytes[i] = binaryString.charCodeAt(i);
  }
  return bytes;
}

/**
 * Wraps raw signed 16-bit PCM audio bytes into a playable WAV Blob.
 */
function pcmBytesToWavBlob(pcmBytes, sampleRate = 24000, numChannels = 1) {
  const bytesPerSample = 2;
  const blockAlign = numChannels * bytesPerSample;
  const byteRate = sampleRate * blockAlign;
  const dataSize = pcmBytes.byteLength;
  const buffer = new ArrayBuffer(44 + dataSize);
  const view = new DataView(buffer);

  const writeString = (offset, str) => {
    for (let i = 0; i < str.length; i++) {
      view.setUint8(offset + i, str.charCodeAt(i));
    }
  };

  writeString(0, 'RIFF');
  view.setUint32(4, 36 + dataSize, true);
  writeString(8, 'WAVE');
  writeString(12, 'fmt ');
  view.setUint32(16, 16, true);
  view.setUint16(20, 1, true);
  view.setUint16(22, numChannels, true);
  view.setUint32(24, sampleRate, true);
  view.setUint32(28, byteRate, true);
  view.setUint16(32, blockAlign, true);
  view.setUint16(34, 16, true);
  writeString(36, 'data');
  view.setUint32(40, dataSize, true);

  new Uint8Array(buffer, 44).set(pcmBytes);
  return new Blob([buffer], { type: 'audio/wav' });
}

/**
 * Generates expressive, warm human read-aloud audio via Gemini 2.5 Flash TTS
 * with exponential backoff retry handling.
 */
async function generateHumanReaderAudioUrl(text, voiceName = 'Sulafat') {
  const apiKey = '';
  const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;

  const styledPrompt = `Read warmly, clearly, and naturally like a kind elementary school teacher reading aloud to a young student, with genuine human expression and gentle pauses: ${text}`;

  const payload = {
    contents: [
      {
        parts: [{ text: styledPrompt }],
      },
    ],
    generationConfig: {
      responseModalities: ['AUDIO'],
      speechConfig: {
        voiceConfig: {
          prebuiltVoiceConfig: { voiceName },
        },
      },
    },
    model: 'gemini-2.5-flash-preview-tts',
  };

  const maxAttempts = 4;
  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    try {
      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      });

      if (!response.ok) {
        throw new Error(`TTS HTTP ${response.status}`);
      }

      const result = await response.json();
      const part = result?.candidates?.[0]?.content?.parts?.[0];
      const audioData = part?.inlineData?.data;
      const mimeType = part?.inlineData?.mimeType || '';

      if (audioData && mimeType.startsWith('audio/')) {
        const rateMatch = mimeType.match(/rate=(\d+)/);
        const sampleRate = rateMatch ? parseInt(rateMatch[1], 10) : 24000;
        const pcmBytes = base64ToUint8Array(audioData);
        const wavBlob = pcmBytesToWavBlob(pcmBytes, sampleRate, 1);
        return URL.createObjectURL(wavBlob);
      }
      throw new Error('Missing audio inlineData');
    } catch {
      if (attempt === maxAttempts - 1) {
        return null;
      }
      const delayMs = 1000 * Math.pow(2, attempt);
      await new Promise((r) => setTimeout(r, delayMs));
    }
  }
  return null;
}

// ============================================================================
// 6. REUSABLE AUDIO BUTTON COMPONENT
// ============================================================================

function AudioButton({
  audioKey,
  text,
  label = 'Listen',
  size = 'md',
  variant = 'primary',
  speakingKey,
  loadingAudioKey,
  isPaused,
  onSpeak,
  onReplay,
}) {
  const isLoading = loadingAudioKey === audioKey;
  const isPlaying = speakingKey === audioKey && !isPaused;
  const isThisPaused = speakingKey === audioKey && isPaused;

  const sizeClasses =
    size === 'sm' ? 'px-3 py-2 text-sm gap-1.5' : 'px-4 py-2.5 text-base gap-2';

  const variantClasses =
    variant === 'secondary'
      ? 'bg-sky-50 text-sky-900 border-2 border-sky-300 hover:bg-sky-100'
      : 'bg-amber-500 text-slate-950 border-2 border-amber-600 hover:bg-amber-400 shadow-sm';

  return (
    <div className="inline-flex flex-wrap items-center gap-2">
      <button
        type="button"
        onClick={(e) => {
          e.stopPropagation();
          onSpeak(audioKey, text);
        }}
        className={`inline-flex items-center justify-center rounded-xl font-bold transition focus:outline-none focus:ring-4 focus:ring-sky-300 ${sizeClasses} ${variantClasses}`}
        aria-label={isPlaying ? `Pause ${label}` : label}
      >
        {isLoading ? (
          <>
            <span className="inline-block h-4 w-4 animate-spin rounded-full border-2 border-slate-800 border-t-transparent" />
            <span>Loading Reader...</span>
          </>
        ) : isPlaying ? (
          <>
            <svg className="h-5 w-5" viewBox="0 0 24 24" fill="currentColor">
              <rect x="6" y="5" width="4" height="14" rx="1" />
              <rect x="14" y="5" width="4" height="14" rx="1" />
            </svg>
            <span>Pause</span>
          </>
        ) : isThisPaused ? (
          <>
            <svg className="h-5 w-5" viewBox="0 0 24 24" fill="currentColor">
              <polygon points="6,4 20,12 6,20" />
            </svg>
            <span>Resume</span>
          </>
        ) : (
          <>
            <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.3">
              <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5" fill="currentColor" />
              <path d="M15.54 8.46a5 5 0 0 1 0 7.07" strokeLinecap="round" />
              <path d="M19.07 4.93a10 10 0 0 1 0 14.14" strokeLinecap="round" />
            </svg>
            <span>{label}</span>
          </>
        )}
      </button>

      {(isPlaying || isThisPaused) && (
        <button
          type="button"
          onClick={(e) => {
            e.stopPropagation();
            onReplay(audioKey, text);
          }}
          className="inline-flex items-center gap-1 rounded-xl border-2 border-slate-300 bg-white px-3 py-2 text-sm font-bold text-slate-700 hover:bg-slate-100"
        >
          <svg className="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.3">
            <polyline points="1 4 1 10 7 10" />
            <path d="M3.51 15a9 9 0 1 0 2.13-9.36L1 10" />
          </svg>
          <span>Replay</span>
        </button>
      )}
    </div>
  );
}

// ============================================================================
// 7. TOP NAVIGATION BAR
// ============================================================================

function TopNavBar({ view, stampedCount, onNavigate }) {
  return (
    <header className="sticky top-0 z-30 border-b-2 border-slate-200 bg-white/95 backdrop-blur">
      <div className="mx-auto flex max-w-6xl flex-wrap items-center justify-between gap-3 px-4 py-3">
        <button
          type="button"
          onClick={() => onNavigate('home')}
          className="flex items-center gap-3 rounded-2xl px-2 py-1 text-left transition hover:bg-slate-100 focus:outline-none focus:ring-4 focus:ring-sky-300"
        >
          <div className="flex h-12 w-12 items-center justify-center rounded-2xl bg-sky-600 text-white shadow-sm">
            <svg className="h-7 w-7" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2">
              <path d="M21 16v-2l-8-5V3.5a1.5 1.5 0 0 0-3 0V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5l8 2.5z" fill="currentColor" />
            </svg>
          </div>
          <div>
            <span className="block text-lg font-extrabold tracking-tight text-slate-900 sm:text-xl">
              Holiday Passport Adventure
            </span>
            <span className="block text-xs font-bold uppercase tracking-wider text-sky-700">
              World Celebrations Explorer
            </span>
          </div>
        </button>

        <nav className="flex flex-wrap items-center gap-2 sm:gap-3" aria-label="Main Navigation">
          <button
            type="button"
            onClick={() => onNavigate('home')}
            className={`inline-flex items-center gap-2 rounded-xl border-2 px-4 py-2.5 text-base font-bold transition ${
              view === 'home'
                ? 'border-sky-700 bg-sky-600 text-white shadow-sm'
                : 'border-slate-300 bg-white text-slate-800 hover:bg-slate-100'
            }`}
          >
            <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.3">
              <path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z" />
              <polyline points="9 22 9 12 15 12 15 22" />
            </svg>
            <span>Home</span>
          </button>

          <button
            type="button"
            onClick={() => onNavigate('passport')}
            className={`inline-flex items-center gap-2 rounded-xl border-2 px-4 py-2.5 text-base font-bold transition ${
              view === 'passport'
                ? 'border-emerald-700 bg-emerald-600 text-white shadow-sm'
                : 'border-emerald-300 bg-emerald-50 text-emerald-900 hover:bg-emerald-100'
            }`}
          >
            <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.3">
              <rect x="4" y="2" width="16" height="20" rx="2" />
              <circle cx="12" cy="10" r="3" />
              <line x1="8" y1="17" x2="16" y2="17" />
            </svg>
            <span>
              My Passport ({stampedCount}/{DESTINATIONS.length})
            </span>
          </button>

          <button
            type="button"
            onClick={() => onNavigate('teacher')}
            className={`inline-flex items-center gap-2 rounded-xl border-2 px-4 py-2.5 text-base font-bold transition ${
              view === 'teacher'
                ? 'border-slate-800 bg-slate-800 text-white shadow-sm'
                : 'border-slate-300 bg-slate-100 text-slate-700 hover:bg-slate-200'
            }`}
          >
            <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.3">
              <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20" />
              <path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z" />
            </svg>
            <span>Teacher Guide</span>
          </button>
        </nav>
      </div>
    </header>
  );
}

// ============================================================================
// 8. VIEW 1: HOMEPAGE (WELCOME + INTERACTIVE WORLD MAP + DESTINATION CARDS)
// ============================================================================

const ACCURATE_MAP_POINTS = {
  kwanzaa: { dotX: 228, dotY: 147, labelX: 228, labelY: 144 },
  mexico: { dotX: 215, dotY: 192, labelX: 162, labelY: 216 },
  brazil: { dotX: 356, dotY: 301, labelX: 356, labelY: 310 },
  england: { dotX: 496, dotY: 108, labelX: 398, labelY: 96 },
  netherlands: { dotX: 515, dotY: 109, labelX: 396, labelY: 136 },
  germany: { dotX: 529, dotY: 112, labelX: 516, labelY: 168 },
  sweden: { dotX: 543, dotY: 81, labelX: 522, labelY: 40 },
  hanukkah: { dotX: 597, dotY: 169, labelX: 614, labelY: 208 },
  russia: { dotX: 681, dotY: 87, labelX: 716, labelY: 87 },
  diwali: { dotX: 719, dotY: 196, labelX: 734, labelY: 234 },
};

const FEATURED_COUNTRY_PATHS = {
  kwanzaa:
    'M154,118 L188,118 L224,118 L258,118 L272,126 L284,124 L298,116 L313,115 L317,124 L305,134 L295,146 L287,162 L277,176 L278,194 L272,195 L266,181 L252,180 L236,182 L226,193 L218,191 L209,179 L192,174 L172,171 L162,158 L155,142 Z',
  mexico:
    'M172,171 L192,174 L209,179 L218,191 L226,193 L228,208 L236,213 L248,208 L256,208 L254,219 L241,223 L231,221 L218,214 L204,205 L191,192 L185,204 L179,192 L175,180 Z',
  brazil:
    'M305,264 L322,258 L338,262 L352,268 L368,274 L388,282 L403,294 L398,312 L391,328 L382,344 L368,358 L355,374 L346,368 L342,352 L334,338 L322,326 L312,312 L302,296 L298,278 Z',
  england:
    'M487,114 L494,114 L503,112 L503,107 L498,101 L493,97 L489,102 L490,108 L486,111 Z',
  netherlands:
    'M510,112 L513,106 L519,106 L519,113 L513,115 Z',
  germany:
    'M519,106 L525,102 L531,103 L539,104 L541,113 L536,121 L528,122 L521,121 L519,113 Z',
  sweden:
    'M532,96 L536,84 L542,72 L549,60 L558,62 L555,74 L550,86 L544,98 L536,101 Z',
  hanukkah:
    'M595,165 L599,165 L599,175 L595,175 Z',
  russia:
    'M565,98 L568,84 L575,70 L592,62 L614,66 L632,56 L662,52 L695,46 L732,36 L775,28 L822,32 L875,40 L928,48 L972,58 L956,72 L935,68 L918,86 L898,98 L878,104 L864,122 L852,114 L832,108 L802,112 L768,114 L735,112 L702,116 L672,118 L645,114 L618,122 L598,124 L585,118 L572,112 Z',
  diwali:
    'M692,186 L708,174 L724,176 L742,184 L754,188 L746,198 L734,206 L724,224 L718,238 L711,224 L702,204 L694,194 Z',
};

const MAP_VIEWBOXES = {
  world: '0 0 1000 520',
  europe: '345 18 330 185',
  americas: '95 45 360 365',
  asia: '545 25 430 275',
};

function HomeView({ progress, audioProps, onOpenDestination }) {
  const [mapRegion, setMapRegion] = useState('world');
  const [hoveredDestId, setHoveredDestId] = useState(null);

  const welcomeText =
    'Pack your bags! We are traveling around the world to learn how people celebrate different holidays and traditions. Choose your next adventure, learn something new, and earn a passport stamp!';

  const countryList = DESTINATIONS.filter((d) => d.category === 'country');
  const culturalList = DESTINATIONS.filter((d) => d.category === 'cultural');
  const hoveredDest = DESTINATIONS.find((d) => d.id === hoveredDestId) || null;

  return (
    <main className="mx-auto max-w-6xl space-y-8 px-4 py-6">
      {/* Welcome Banner with Suitcase & Globe Travel Theme */}
      <section className="rounded-3xl border-2 border-sky-200 bg-gradient-to-br from-sky-50 via-white to-amber-50 p-6 shadow-sm sm:p-8">
        <div className="flex flex-col items-start justify-between gap-6 md:flex-row md:items-center">
          <div className="max-w-2xl space-y-3">
            <div className="inline-flex items-center gap-2 rounded-full bg-sky-100 px-3.5 py-1 text-xs font-extrabold uppercase tracking-wider text-sky-900">
              <span>Ready for Takeoff</span>
            </div>
            <h1 className="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Welcome, World Travelers!
            </h1>
            <p className="text-lg leading-relaxed text-slate-700 sm:text-xl">
              {welcomeText}
            </p>
            <div className="pt-1">
              <AudioButton
                {...audioProps}
                audioKey="home-welcome"
                text={welcomeText}
                label="Listen to Welcome"
              />
            </div>
          </div>

          <div className="mx-auto shrink-0 md:mx-0">
            <svg
              viewBox="0 0 210 165"
              className="h-36 w-48 drop-shadow-sm sm:h-40 sm:w-52"
              aria-label="Travel Suitcase and Globe Illustration"
            >
              <rect x="78" y="24" width="54" height="28" rx="8" fill="none" stroke="#334155" strokeWidth="6" />
              <rect x="35" y="46" width="140" height="96" rx="18" fill="#0284C7" stroke="#0F172A" strokeWidth="3.5" />
              <rect x="60" y="46" width="12" height="96" fill="#F59E0B" />
              <rect x="138" y="46" width="12" height="96" fill="#F59E0B" />
              <circle cx="105" cy="94" r="24" fill="#38BDF8" stroke="#FFFFFF" strokeWidth="2.5" />
              <path d="M92 90 Q102 80 112 88 Q116 98 104 106 Q92 102 92 90 Z" fill="#22C55E" />
              <rect x="44" y="60" width="28" height="16" rx="4" fill="#FEF08A" transform="rotate(-12 44 60)" />
              <circle cx="158" cy="118" r="13" fill="#F43F5E" />
              <path d="M152 118 L156 122 L164 114" stroke="#FFFFFF" strokeWidth="2.5" fill="none" />
            </svg>
          </div>
        </div>
      </section>

      {/* Interactive World Map with High-Precision Cartography & Regional Zoom */}
      <section className="rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm">
        <div className="mb-4 flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 className="text-xl font-extrabold text-slate-900 sm:text-2xl">
              Interactive World Map
            </h2>
            <p className="text-base font-medium text-slate-600">
              Tap any country badge on the map to begin your trip!
            </p>
          </div>

          <div className="flex flex-wrap items-center gap-2 sm:gap-3">
            <div className="inline-flex flex-wrap rounded-xl border-2 border-slate-300 bg-slate-100 p-1">
              {[
                { id: 'world', label: 'Full World' },
                { id: 'europe', label: 'Europe' },
                { id: 'americas', label: 'Americas' },
                { id: 'asia', label: 'Asia & Middle East' },
              ].map((tab) => (
                <button
                  key={tab.id}
                  type="button"
                  onClick={() => setMapRegion(tab.id)}
                  className={`rounded-lg px-2.5 py-1.5 text-xs font-extrabold transition sm:text-sm ${
                    mapRegion === tab.id
                      ? 'bg-sky-600 text-white shadow-sm'
                      : 'text-slate-700 hover:bg-white'
                  }`}
                >
                  {tab.label}
                </button>
              ))}
            </div>

            <div className="flex items-center gap-3 text-xs font-bold sm:text-sm">
              <span className="inline-flex items-center gap-1.5 text-sky-800">
                <span className="h-3.5 w-3.5 rounded-full bg-sky-600" /> Ready
              </span>
              <span className="inline-flex items-center gap-1.5 text-emerald-800">
                <span className="h-3.5 w-3.5 rounded-full bg-emerald-600" /> Stamped
              </span>
            </div>
          </div>
        </div>

        <div className="relative mx-auto aspect-[1000/520] w-full overflow-hidden rounded-2xl border-2 border-sky-300 bg-[#CBE7F8] shadow-inner">
          <svg
            viewBox={MAP_VIEWBOXES[mapRegion]}
            className="h-full w-full transition-all duration-300"
            aria-label="Interactive World Map"
          >
            <defs>
              <linearGradient id="oceanGrad" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stopColor="#BAE6FD" />
                <stop offset="50%" stopColor="#E0F2FE" />
                <stop offset="100%" stopColor="#BAE6FD" />
              </linearGradient>
              <linearGradient id="landGrad" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stopColor="#DCFCE7" />
                <stop offset="55%" stopColor="#BBF7D0" />
                <stop offset="100%" stopColor="#86EFAC" />
              </linearGradient>
              <filter id="landShadow" x="-3%" y="-3%" width="106%" height="106%">
                <feDropShadow dx="0" dy="1.2" stdDeviation="1.6" floodColor="#0F172A" floodOpacity="0.14" />
              </filter>
              <filter id="badgeShadow" x="-15%" y="-15%" width="130%" height="135%">
                <feDropShadow dx="0" dy="2" stdDeviation="2" floodColor="#0F172A" floodOpacity="0.24" />
              </filter>
            </defs>

            <rect x="-100" y="-100" width="1200" height="720" fill="url(#oceanGrad)" />

            <g stroke="#7DD3FC" strokeWidth="0.8" strokeDasharray="3 3" opacity="0.8">
              <line x1="0" y1="68" x2="1000" y2="68" />
              <line x1="0" y1="130" x2="1000" y2="130" />
              <line x1="0" y1="192" x2="1000" y2="192" />
              <line x1="0" y1="260" x2="1000" y2="260" strokeDasharray="none" stroke="#38BDF8" strokeWidth="1.2" />
              <line x1="0" y1="328" x2="1000" y2="328" />
              <line x1="0" y1="390" x2="1000" y2="390" />
              <line x1="167" y1="0" x2="167" y2="520" />
              <line x1="333" y1="0" x2="333" y2="520" />
              <line x1="500" y1="0" x2="500" y2="520" stroke="#38BDF8" strokeWidth="1" />
              <line x1="667" y1="0" x2="667" y2="520" />
              <line x1="833" y1="0" x2="833" y2="520" />
            </g>

            <g
              fill="url(#landGrad)"
              stroke="#15803D"
              strokeWidth="1.35"
              strokeLinejoin="round"
              filter="url(#landShadow)"
            >
              {/* North America */}
              <path d="M36,64 L62,48 L92,46 L112,56 L138,54 L164,58 L195,52 L212,68 L208,88 L226,96 L242,84 L244,64 L274,62 L292,82 L318,96 L326,108 L313,115 L305,134 L295,146 L287,162 L277,176 L278,194 L272,195 L266,181 L252,180 L236,182 L226,193 L228,208 L236,213 L248,208 L256,208 L254,219 L264,228 L278,236 L284,242 L276,244 L260,236 L244,225 L231,221 L218,214 L204,205 L191,192 L185,204 L179,192 L175,180 L162,158 L155,142 L154,118 L142,96 L116,80 L88,82 L64,96 L44,88 Z" />
              {/* Canadian Arctic Archipelago & Newfoundland */}
              <path d="M254,44 L282,36 L306,56 L292,68 L266,60 Z" />
              <path d="M214,34 L242,30 L248,46 L218,48 Z" />
              <path d="M256,14 L294,10 L300,24 L262,28 Z" />
              <path d="M328,106 L342,104 L344,114 L330,116 Z" />
              {/* Caribbean Islands */}
              <path d="M266,196 L292,202 L290,206 L264,200 Z" />
              <path d="M296,206 L312,208 L310,213 L295,211 Z" />
              {/* Greenland */}
              <path d="M352,66 L342,42 L354,18 L398,8 L438,16 L432,42 L404,64 L374,76 Z" />
              {/* South America */}
              <path d="M284,242 L302,236 L322,244 L338,262 L368,274 L388,282 L403,294 L398,312 L391,328 L382,344 L368,358 L355,374 L344,394 L332,414 L322,424 L314,412 L310,388 L306,356 L302,324 L296,296 L284,272 L280,254 Z" />
              {/* Iceland */}
              <path d="M438,68 L458,64 L460,72 L440,74 Z" />
              {/* Great Britain & Ireland */}
              <path d="M487,114 L494,114 L503,112 L503,107 L498,101 L493,97 L491,87 L485,90 L488,101 L486,111 Z" />
              <path d="M474,108 L483,106 L483,98 L475,99 Z" />
              {/* Eurasia */}
              <path d="M474,154 L475,141 L492,140 L490,126 L504,117 L513,106 L525,102 L528,93 L533,96 L532,102 L542,101 L544,98 L550,86 L555,74 L558,62 L572,62 L575,70 L592,62 L614,66 L632,56 L662,52 L695,46 L732,36 L775,28 L822,32 L875,40 L928,48 L972,58 L956,72 L935,68 L918,86 L898,98 L878,104 L864,122 L852,114 L848,132 L838,136 L836,124 L824,126 L828,144 L816,162 L798,168 L786,162 L784,186 L774,196 L768,182 L758,174 L754,188 L746,198 L734,206 L724,224 L718,238 L711,224 L702,204 L692,186 L678,182 L666,188 L646,204 L622,212 L606,192 L598,175 L599,165 L594,158 L576,156 L574,148 L592,146 L594,138 L576,138 L572,146 L562,156 L555,158 L550,146 L540,138 L536,144 L544,156 L538,158 L528,144 L522,136 L516,140 L504,142 L494,154 Z" />
              {/* Scandinavian Peninsula */}
              <path d="M518,92 L524,74 L538,60 L556,54 L568,62 L566,76 L556,88 L544,98 L532,96 L524,94 Z" />
              {/* Mediterranean Islands */}
              <path d="M534,158 L540,158 L538,163 L533,162 Z" />
              <path d="M522,146 L526,146 L526,154 L522,154 Z" />
              {/* Asian & Pacific Islands */}
              <path d="M724,239 L728,243 L723,246 Z" />
              <path d="M862,152 L878,136 L886,120 L892,124 L882,142 L866,156 Z" />
              <path d="M834,188 L838,193 L833,195 Z" />
              <path d="M832,208 L842,220 L844,240 L833,236 Z" />
              <path d="M768,246 L794,274 L788,279 L763,251 Z" />
              <path d="M798,278 L822,282 L821,287 L797,283 Z" />
              <path d="M804,252 L826,248 L828,268 L806,268 Z" />
              <path d="M834,258 L844,262 L840,274 L832,270 Z" />
              <path d="M868,266 L912,288 L906,294 L864,272 Z" />
              {/* Africa & Madagascar */}
              <path d="M484,158 L516,156 L538,166 L568,168 L592,172 L598,186 L614,212 L636,216 L622,248 L604,278 L592,318 L576,348 L556,356 L544,334 L538,298 L530,264 L516,248 L492,248 L468,236 L456,214 L462,186 Z" />
              <path d="M626,304 L632,314 L624,342 L616,339 L621,312 Z" />
              {/* Australia & New Zealand */}
              <path d="M826,318 L856,304 L882,312 L896,298 L914,324 L924,352 L910,378 L886,384 L862,374 L832,378 L818,354 Z" />
              <path d="M896,392 L906,393 L903,401 L895,399 Z" />
              <path d="M976,368 L988,378 L982,390 L974,380 Z" />
              <path d="M972,392 L978,397 L962,412 L957,406 Z" />
            </g>

            <path
              d="M0,504 Q250,496 500,504 Q750,496 1000,504 L1000,520 L0,520 Z"
              fill="#F1F5F9"
              stroke="#94A3B8"
              strokeWidth="1"
            />

            {/* Featured Country Highlight Layer */}
            <g pointerEvents="none">
              {DESTINATIONS.map((dest) => {
                const isHovered = hoveredDestId === dest.id;
                const isDone = progress[dest.id]?.stamped;
                return (
                  <path
                    key={`country-${dest.id}`}
                    d={FEATURED_COUNTRY_PATHS[dest.id]}
                    fill={
                      isHovered
                        ? '#FACC15'
                        : isDone
                        ? '#34D399'
                        : '#3B82F6'
                    }
                    fillOpacity={isHovered ? 0.88 : 0.45}
                    stroke={isHovered ? '#B45309' : '#0369A1'}
                    strokeWidth={isHovered ? 2 : 1.15}
                    className="transition-all duration-200"
                  />
                );
              })}
            </g>

            {mapRegion === 'world' && (
              <g
                fill="#166534"
                opacity="0.52"
                fontSize="10.5"
                fontWeight="800"
                letterSpacing="1.4"
                textAnchor="middle"
                pointerEvents="none"
              >
                <text x="198" y="106">NORTH AMERICA</text>
                <text x="346" y="334">SOUTH AMERICA</text>
                <text x="536" y="226">AFRICA</text>
                <text x="772" y="142">ASIA</text>
                <text x="872" y="352">AUSTRALIA</text>
              </g>
            )}

            {/* Leader Lines */}
            <g pointerEvents="none">
              {DESTINATIONS.map((dest) => {
                const { dotX, dotY, labelX, labelY } = ACCURATE_MAP_POINTS[dest.id];
                const isDone = progress[dest.id]?.stamped;
                const isHovered = hoveredDestId === dest.id;
                const hasLeader = Math.hypot(labelX - dotX, labelY - dotY) > 6;

                return (
                  <g key={`pin-anchor-${dest.id}`}>
                    {hasLeader && (
                      <line
                        x1={dotX}
                        y1={dotY}
                        x2={labelX}
                        y2={labelY}
                        stroke={isHovered ? '#B45309' : isDone ? '#065F46' : '#0C4A6E'}
                        strokeWidth={isHovered ? 2.4 : 1.7}
                        strokeDasharray={isHovered ? 'none' : '3 2'}
                      />
                    )}
                    <circle
                      cx={dotX}
                      cy={dotY}
                      r={isHovered ? 6 : 4.2}
                      fill={isHovered ? '#F59E0B' : isDone ? '#059669' : '#0284C7'}
                      stroke="#FFFFFF"
                      strokeWidth="1.8"
                    />
                  </g>
                );
              })}
            </g>

            {/* Interactive Non-Overlapping Destination Badges */}
            {DESTINATIONS.map((dest) => {
              const { labelX, labelY } = ACCURATE_MAP_POINTS[dest.id];
              const isDone = progress[dest.id]?.stamped;
              const isHovered = hoveredDestId === dest.id;
              const badgeWidth = Math.max(76, dest.name.length * 8.2 + (isDone ? 26 : 18));
              const badgeHeight = 25;

              return (
                <g
                  key={dest.id}
                  role="button"
                  tabIndex={0}
                  aria-label={`Explore ${dest.name}${isDone ? ' (Stamp Earned)' : ''}`}
                  onClick={() => onOpenDestination(dest.id)}
                  onKeyDown={(e) => {
                    if (e.key === 'Enter' || e.key === ' ') {
                      e.preventDefault();
                      onOpenDestination(dest.id);
                    }
                  }}
                  onMouseEnter={() => setHoveredDestId(dest.id)}
                  onMouseLeave={() => setHoveredDestId(null)}
                  onFocus={() => setHoveredDestId(dest.id)}
                  onBlur={() => setHoveredDestId(null)}
                  transform={`translate(${labelX}, ${labelY})`}
                  className="cursor-pointer focus:outline-none"
                  filter="url(#badgeShadow)"
                >
                  <rect
                    x={-badgeWidth / 2}
                    y={-badgeHeight / 2}
                    width={badgeWidth}
                    height={badgeHeight}
                    rx={badgeHeight / 2}
                    fill={
                      isHovered
                        ? '#D97706'
                        : isDone
                        ? '#059669'
                        : '#0284C7'
                    }
                    stroke={isHovered ? '#FEF08A' : '#FFFFFF'}
                    strokeWidth={isHovered ? 2.4 : 1.8}
                  />
                  <text
                    x={isDone ? -6 : 0}
                    y="4"
                    textAnchor="middle"
                    fill="#FFFFFF"
                    fontSize="11.5"
                    fontWeight="800"
                    fontFamily="Inter, system-ui, sans-serif"
                  >
                    {dest.name}
                  </text>
                  {isDone && (
                    <g transform={`translate(${badgeWidth / 2 - 14}, -5)`}>
                      <circle cx="5" cy="5" r="6" fill="#FDE047" />
                      <path
                        d="M2.5 5.2 L4.3 7 L7.8 3.2"
                        stroke="#065F46"
                        strokeWidth="1.8"
                        fill="none"
                        strokeLinecap="round"
                        strokeLinejoin="round"
                      />
                    </g>
                  )}
                </g>
              );
            })}
          </svg>
        </div>

        {/* Live Map Destination Preview Bar */}
        <div className="mt-3 flex min-h-[3.25rem] flex-wrap items-center justify-between gap-2 rounded-2xl border border-sky-200 bg-sky-50/80 px-4 py-2">
          {hoveredDest ? (
            <>
              <div className="flex items-center gap-3">
                <FlagGraphic id={hoveredDest.id} className="h-8 w-12" />
                <div>
                  <span className="text-base font-extrabold text-slate-900">
                    {hoveredDest.name}
                  </span>
                  <span className="ml-2 text-sm font-semibold text-sky-900">
                    — {hoveredDest.holidayTitle} ({hoveredDest.region})
                  </span>
                </div>
              </div>
              <span className="text-xs font-extrabold uppercase tracking-wider text-sky-700">
                Click badge to visit
              </span>
            </>
          ) : (
            <p className="text-sm font-semibold text-slate-600">
              Hover or tap any country badge on the map to preview its celebration and start your journey!
            </p>
          )}
        </div>
      </section>

      {/* Category 1: Country Holiday Traditions */}
      <section className="space-y-4">
        <div>
          <h2 className="text-2xl font-extrabold text-slate-900">
            Country Holiday Destinations
          </h2>
          <p className="text-base text-slate-600">
            Explore winter and summer holiday traditions in countries around the globe.
          </p>
        </div>

        <div className="grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-3">
          {countryList.map((dest) => {
            const isStamped = progress[dest.id]?.stamped;
            return (
              <div
                key={dest.id}
                className="flex flex-col justify-between rounded-3xl border-2 border-slate-200 bg-white p-5 shadow-sm transition hover:border-sky-400 hover:shadow-md"
              >
                <div>
                  <div className="mb-3 flex items-center justify-between gap-3">
                    <FlagGraphic id={dest.id} />
                    {isStamped ? (
                      <span className="inline-flex items-center gap-1 rounded-full border border-emerald-400 bg-emerald-100 px-3 py-1 text-xs font-extrabold text-emerald-900">
                        <svg className="h-4 w-4" viewBox="0 0 20 20" fill="currentColor">
                          <path
                            fillRule="evenodd"
                            d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
                            clipRule="evenodd"
                          />
                        </svg>
                        <span>Stamped</span>
                      </span>
                    ) : (
                      <span className="rounded-full bg-slate-100 px-3 py-1 text-xs font-bold text-slate-600">
                        {dest.region}
                      </span>
                    )}
                  </div>
                  <h3 className="text-xl font-extrabold text-slate-900">{dest.name}</h3>
                  <p className="mt-1 text-base font-medium text-slate-600">{dest.holidayTitle}</p>
                </div>

                <div className="mt-5 flex flex-wrap items-center gap-2">
                  <button
                    type="button"
                    onClick={() => onOpenDestination(dest.id)}
                    className="flex-1 rounded-xl bg-sky-600 px-4 py-3 text-center text-base font-extrabold text-white shadow-sm hover:bg-sky-700 focus:outline-none focus:ring-4 focus:ring-sky-300"
                  >
                    {isStamped ? 'Visit Again' : 'Start Adventure'}
                  </button>
                  <AudioButton
                    {...audioProps}
                    audioKey={`card-${dest.id}`}
                    text={`${dest.name}. ${dest.holidayTitle}.`}
                    label="Hear"
                    size="sm"
                    variant="secondary"
                  />
                </div>
              </div>
            );
          })}
        </div>
      </section>

      {/* Category 2: Cultural & Global Celebrations */}
      <section className="space-y-4">
        <div>
          <h2 className="text-2xl font-extrabold text-slate-900">
            Cultural & Global Celebrations
          </h2>
          <p className="text-base text-slate-600">
            These special holidays are celebrated by families across many countries and communities around the world!
          </p>
        </div>

        <div className="grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-3">
          {culturalList.map((dest) => {
            const isStamped = progress[dest.id]?.stamped;
            return (
              <div
                key={dest.id}
                className="flex flex-col justify-between rounded-3xl border-2 border-amber-200 bg-white p-5 shadow-sm transition hover:border-amber-400 hover:shadow-md"
              >
                <div>
                  <div className="mb-3 flex items-center justify-between gap-3">
                    <FlagGraphic id={dest.id} />
                    {isStamped ? (
                      <span className="inline-flex items-center gap-1 rounded-full border border-emerald-400 bg-emerald-100 px-3 py-1 text-xs font-extrabold text-emerald-900">
                        <svg className="h-4 w-4" viewBox="0 0 20 20" fill="currentColor">
                          <path
                            fillRule="evenodd"
                            d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
                            clipRule="evenodd"
                          />
                        </svg>
                        <span>Stamped</span>
                      </span>
                    ) : (
                      <span className="rounded-full bg-amber-100 px-3 py-1 text-xs font-bold text-amber-900">
                        Celebrated Worldwide
                      </span>
                    )}
                  </div>
                  <h3 className="text-xl font-extrabold text-slate-900">{dest.name}</h3>
                  <p className="mt-1 text-base font-medium text-slate-600">{dest.holidayTitle}</p>
                </div>

                <div className="mt-5 flex flex-wrap items-center gap-2">
                  <button
                    type="button"
                    onClick={() => onOpenDestination(dest.id)}
                    className="flex-1 rounded-xl bg-amber-500 px-4 py-3 text-center text-base font-extrabold text-slate-950 shadow-sm hover:bg-amber-400 focus:outline-none focus:ring-4 focus:ring-amber-300"
                  >
                    {isStamped ? 'Visit Again' : 'Start Adventure'}
                  </button>
                  <AudioButton
                    {...audioProps}
                    audioKey={`card-${dest.id}`}
                    text={`${dest.name}. ${dest.holidayTitle}.`}
                    label="Hear"
                    size="sm"
                    variant="secondary"
                  />
                </div>
              </div>
            );
          })}
        </div>
      </section>
    </main>
  );
}

// ============================================================================
// 9. VIEW 2: PREDICTABLE LESSON STEPS + VISUAL CHECKLIST
// ============================================================================

function LessonView({
  activeDest,
  destProg,
  activeStep,
  setActiveStep,
  stopAudio,
  updateDestProgress,
  audioProps,
  onNavigate,
}) {
  const [videoMode, setVideoMode] = useState('youtube');
  const [slideIdx, setSlideIdx] = useState(0);
  const [activeWritingBox, setActiveWritingBox] = useState(1);
  const [feedbackByQ, setFeedbackByQ] = useState({});
  const [selectedLeftMatch, setSelectedLeftMatch] = useState(null);
  const [matchedPairs, setMatchedPairs] = useState({});
  const [matchHint, setMatchHint] = useState('');

  useEffect(() => {
    setVideoMode('youtube');
    setSlideIdx(0);
    setActiveWritingBox(1);
    setFeedbackByQ({});
    setSelectedLeftMatch(null);
    setMatchedPairs({});
    setMatchHint('');
  }, [activeDest.id]);

  const allSectionsRead = destProg.readSections.length >= activeDest.sections.length;
  const mcQuestionsDone =
    Object.keys(destProg.answers).length >= 4 &&
    [0, 1, 2, 3].every((idx) => destProg.answers[idx] === activeDest.questions[idx].answerIndex);
  const allQuestionsDone = mcQuestionsDone && destProg.matchingSolved;
  const writingDone =
    destProg.writing1.trim().length >= 3 && destProg.writing2.trim().length >= 3;
  const readyToStamp = allSectionsRead && allQuestionsDone && writingDone;

  const hasVideo = Array.isArray(activeDest.videos) && activeDest.videos.length > 0;
  const lessonSteps = hasVideo
    ? ['explore', 'read', 'watch', 'quiz', 'write', 'stamp', 'craft']
    : ['explore', 'read', 'quiz', 'write', 'stamp', 'craft'];
  const totalPages = lessonSteps.length;

  useEffect(() => {
    if (!hasVideo && activeStep === 'watch') {
      setActiveStep('quiz');
    }
  }, [hasVideo, activeStep, setActiveStep]);

  const checklistItems = hasVideo
    ? [
        { num: 1, label: 'Explore', done: destProg.explored, step: 'explore' },
        { num: 2, label: 'Read and listen', done: allSectionsRead, step: 'read' },
        { num: 3, label: 'Watch', done: destProg.watched, step: 'watch' },
        { num: 4, label: 'Answer questions', done: allQuestionsDone, step: 'quiz' },
        { num: 5, label: 'Write', done: writingDone, step: 'write' },
        { num: 6, label: 'Stamp your passport', done: destProg.stamped, step: 'stamp' },
        { num: 7, label: 'Make your craft', done: destProg.craftDone, step: 'craft' },
        { num: 8, label: 'Clean up', done: destProg.cleanupDone, step: 'craft' },
      ]
    : [
        { num: 1, label: 'Explore', done: destProg.explored, step: 'explore' },
        { num: 2, label: 'Read and listen', done: allSectionsRead, step: 'read' },
        { num: 3, label: 'Answer questions', done: allQuestionsDone, step: 'quiz' },
        { num: 4, label: 'Write', done: writingDone, step: 'write' },
        { num: 5, label: 'Stamp your passport', done: destProg.stamped, step: 'stamp' },
        { num: 6, label: 'Make your craft', done: destProg.craftDone, step: 'craft' },
        { num: 7, label: 'Clean up', done: destProg.cleanupDone, step: 'craft' },
      ];

  const goStep = (stepKey) => {
    stopAudio();
    setActiveStep(stepKey);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  const fullStoryText = `${activeDest.name}: ${activeDest.holidayTitle}. ${activeDest.sections
    .map((s) => `${s.heading}. ${s.text}`)
    .join(' ')}`;

  const handleChoiceSelect = (qIdx, choiceIdx) => {
    const q = activeDest.questions[qIdx];
    updateDestProgress(activeDest.id, (c) => ({
      ...c,
      answers: { ...c.answers, [qIdx]: choiceIdx },
    }));
    if (choiceIdx === q.answerIndex) {
      setFeedbackByQ((prev) => ({
        ...prev,
        [qIdx]: { correct: true, message: 'Great job! That is right!' },
      }));
    } else {
      setFeedbackByQ((prev) => ({
        ...prev,
        [qIdx]: {
          correct: false,
          message: `Good try! Let's look closer. Hint: ${q.hint}`,
        },
      }));
    }
  };

  const matchingQ = activeDest.questions[4];
  const shuffledRightOptions = [
    matchingQ.pairs[1].right,
    matchingQ.pairs[2].right,
    matchingQ.pairs[0].right,
  ];

  const handleMatchRightClick = (rightText) => {
    if (!selectedLeftMatch) {
      setMatchHint('First tap a word on the left side, then tap its matching meaning on the right!');
      return;
    }
    const pairObj = matchingQ.pairs.find((p) => p.left === selectedLeftMatch);
    if (pairObj && pairObj.right === rightText) {
      const updated = { ...matchedPairs, [selectedLeftMatch]: rightText };
      setMatchedPairs(updated);
      setSelectedLeftMatch(null);
      setMatchHint('Awesome match!');
      if (Object.keys(updated).length === matchingQ.pairs.length) {
        updateDestProgress(activeDest.id, (c) => ({ ...c, matchingSolved: true }));
      }
    } else {
      setMatchHint(`Not quite! ${matchingQ.hint}`);
    }
  };

  return (
    <main className="mx-auto max-w-6xl space-y-6 px-4 py-6">
      {/* Destination Header Banner */}
      <div className="flex flex-wrap items-center justify-between gap-4 rounded-3xl border-2 border-slate-200 bg-white p-5 shadow-sm">
        <div className="flex items-center gap-4">
          <FlagGraphic id={activeDest.id} className="h-16 w-24" />
          <div>
            <span className="text-xs font-extrabold uppercase tracking-wider text-sky-700">
              Destination: {activeDest.region}
            </span>
            <h1 className="text-2xl font-extrabold text-slate-900 sm:text-3xl">
              {activeDest.name} — {activeDest.holidayTitle}
            </h1>
          </div>
        </div>

        <button
          type="button"
          onClick={() => onNavigate('home')}
          className="inline-flex items-center gap-2 rounded-xl border-2 border-slate-300 bg-slate-50 px-4 py-2.5 text-base font-bold text-slate-800 hover:bg-slate-100"
        >
          <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.3">
            <polyline points="15 18 9 12 15 6" />
          </svg>
          <span>All Destinations</span>
        </button>
      </div>

      {/* Independent Learning Visual Checklist */}
      <section
        aria-label="Lesson Steps Checklist"
        className="rounded-3xl border-2 border-sky-200 bg-sky-50/70 p-4 shadow-sm"
      >
        <p className="mb-3 text-sm font-extrabold uppercase tracking-wider text-sky-900">
          My Travel Checklist (Tap any step to jump)
        </p>
        <div
          className={`grid grid-cols-2 gap-2 sm:grid-cols-4 ${
            hasVideo ? 'lg:grid-cols-8' : 'lg:grid-cols-7'
          }`}
        >
          {checklistItems.map((item) => {
            const isCurrent =
              activeStep === item.step && (item.num !== checklistItems.length || activeStep === 'craft');
            return (
              <button
                key={item.num}
                type="button"
                onClick={() => goStep(item.step)}
                className={`flex flex-col items-start justify-between rounded-2xl border-2 p-2.5 text-left transition focus:outline-none focus:ring-4 focus:ring-sky-300 ${
                  isCurrent
                    ? 'border-sky-700 bg-sky-600 text-white shadow-sm'
                    : item.done
                    ? 'border-emerald-400 bg-emerald-50 text-emerald-950'
                    : 'border-slate-200 bg-white text-slate-800 hover:border-sky-300'
                }`}
              >
                <div className="flex w-full items-center justify-between">
                  <span className="text-xs font-extrabold">Step {item.num}</span>
                  {item.done ? (
                    <span
                      className={`flex h-5 w-5 items-center justify-center rounded-full ${
                        isCurrent ? 'bg-white text-sky-700' : 'bg-emerald-600 text-white'
                      }`}
                    >
                      <svg className="h-3.5 w-3.5" viewBox="0 0 20 20" fill="currentColor">
                        <path
                          fillRule="evenodd"
                          d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
                          clipRule="evenodd"
                        />
                      </svg>
                    </span>
                  ) : (
                    <span className="h-4 w-4 rounded-full border-2 border-current opacity-40" />
                  )}
                </div>
                <span className="mt-1.5 text-sm font-bold leading-tight">{item.label}</span>
              </button>
            );
          })}
        </div>
      </section>

      {/* STEP 1: EXPLORE */}
      {activeStep === 'explore' && (
        <section className="space-y-6 rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm sm:p-8">
          <div className="flex flex-wrap items-center justify-between gap-3 border-b-2 border-slate-100 pb-4">
            <div>
              <span className="text-sm font-extrabold uppercase tracking-wider text-sky-700">
                Step 1 of {totalPages}
              </span>
              <h2 className="text-2xl font-extrabold text-slate-900 sm:text-3xl">
                Explore {activeDest.name}
              </h2>
            </div>
            <AudioButton
              {...audioProps}
              audioKey={`explore-${activeDest.id}`}
              text={activeDest.explore.intro}
              label="Listen to Introduction"
            />
          </div>

          <p className="text-xl leading-relaxed text-slate-800">{activeDest.explore.intro}</p>

          <div className="grid grid-cols-1 gap-6 md:grid-cols-2">
            {activeDest.explore.photos.map((photo, idx) => (
              <RealPhoto
                key={idx}
                src={photo.src}
                alt={photo.alt}
                caption={photo.caption}
              />
            ))}
          </div>

          <div className="flex justify-end pt-4">
            <button
              type="button"
              onClick={() => goStep('read')}
              className="inline-flex items-center gap-2 rounded-2xl bg-sky-600 px-6 py-3.5 text-lg font-extrabold text-white shadow-sm hover:bg-sky-700"
            >
              <span>Next: Step 2 — Read and Listen</span>
              <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5">
                <polyline points="9 18 15 12 9 6" />
              </svg>
            </button>
          </div>
        </section>
      )}

      {/* STEP 2: READ AND LISTEN */}
      {activeStep === 'read' && (
        <section className="space-y-6 rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm sm:p-8">
          <div className="flex flex-wrap items-center justify-between gap-3 border-b-2 border-slate-100 pb-4">
            <div>
              <span className="text-sm font-extrabold uppercase tracking-wider text-sky-700">
                Step 2 of {totalPages}
              </span>
              <h2 className="text-2xl font-extrabold text-slate-900 sm:text-3xl">
                Read and Listen
              </h2>
              <p className="text-base text-slate-600">
                Listen to the whole story or tap Listen on each section, then check off each part.
              </p>
            </div>
            <AudioButton
              {...audioProps}
              audioKey={`full-story-${activeDest.id}`}
              text={fullStoryText}
              label="Listen to Whole Story"
            />
          </div>

          <div className="space-y-6">
            {activeDest.sections.map((sec, idx) => {
              const isRead = destProg.readSections.includes(idx);
              const sectionAudioText = `${sec.heading}. ${sec.text} Vocabulary word: ${sec.vocab.word}. ${sec.vocab.meaning}`;
              return (
                <article
                  key={idx}
                  className={`rounded-2xl border-2 p-5 transition ${
                    isRead ? 'border-emerald-300 bg-emerald-50/30' : 'border-slate-200 bg-slate-50/50'
                  }`}
                >
                  <div className="grid grid-cols-1 items-center gap-6 lg:grid-cols-12">
                    <div className="space-y-3 lg:col-span-7">
                      <div className="flex flex-wrap items-center justify-between gap-2">
                        <h3 className="text-xl font-extrabold text-slate-900">{sec.heading}</h3>
                        <AudioButton
                          {...audioProps}
                          audioKey={`sec-${activeDest.id}-${idx}`}
                          text={sectionAudioText}
                          label="Listen to Section"
                          size="sm"
                        />
                      </div>
                      <p className="text-lg leading-relaxed text-slate-800">{sec.text}</p>

                      <div className="rounded-xl border border-amber-300 bg-amber-50 p-3">
                        <p className="text-sm font-extrabold text-amber-950">
                          Word to Know: <span className="underline">{sec.vocab.word}</span>
                        </p>
                        <p className="text-sm font-medium text-amber-900">{sec.vocab.meaning}</p>
                      </div>

                      <div className="pt-1">
                        <button
                          type="button"
                          onClick={() =>
                            updateDestProgress(activeDest.id, (c) => {
                              const exists = c.readSections.includes(idx);
                              const nextList = exists
                                ? c.readSections
                                : [...c.readSections, idx];
                              return { ...c, readSections: nextList };
                            })
                          }
                          className={`inline-flex items-center gap-2 rounded-xl border-2 px-4 py-2 text-sm font-extrabold transition ${
                            isRead
                              ? 'border-emerald-600 bg-emerald-600 text-white'
                              : 'border-slate-300 bg-white text-slate-800 hover:border-emerald-500'
                          }`}
                        >
                          <svg className="h-4 w-4" viewBox="0 0 20 20" fill="currentColor">
                            <path
                              fillRule="evenodd"
                              d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
                              clipRule="evenodd"
                            />
                          </svg>
                          <span>{isRead ? 'Section Read!' : 'Mark Section Read'}</span>
                        </button>
                      </div>
                    </div>

                    <div className="lg:col-span-5">
                      <RealPhoto
                        src={sec.photo.src}
                        alt={sec.photo.alt}
                        caption={sec.photo.caption}
                      />
                    </div>
                  </div>
                </article>
              );
            })}
          </div>

          <div className="flex flex-wrap items-center justify-between gap-3 pt-4">
            <button
              type="button"
              onClick={() => goStep('explore')}
              className="rounded-2xl border-2 border-slate-300 bg-white px-5 py-3 text-base font-bold text-slate-700 hover:bg-slate-100"
            >
              Back to Step 1
            </button>
            <button
              type="button"
              onClick={() => {
                updateDestProgress(activeDest.id, (c) => ({
                  ...c,
                  readSections: [0, 1, 2, 3],
                }));
                goStep(hasVideo ? 'watch' : 'quiz');
              }}
              className="inline-flex items-center gap-2 rounded-2xl bg-sky-600 px-6 py-3.5 text-lg font-extrabold text-white shadow-sm hover:bg-sky-700"
            >
              <span>
                {hasVideo
                  ? 'Next: Step 3 — Watch'
                  : 'Next: Step 3 — Show What You Know'}
              </span>
              <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5">
                <polyline points="9 18 15 12 9 6" />
              </svg>
            </button>
          </div>
        </section>
      )}

      {/* STEP 3: WATCH (ONLY FOR DESTINATIONS WITH VIDEOS) */}
      {hasVideo && activeStep === 'watch' && (
        <section className="space-y-6 rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm sm:p-8">
          <div className="flex flex-wrap items-center justify-between gap-3 border-b-2 border-slate-100 pb-4">
            <div>
              <span className="text-sm font-extrabold uppercase tracking-wider text-sky-700">
                Step 3 of {totalPages}
              </span>
              <h2 className="text-2xl font-extrabold text-slate-900 sm:text-3xl">
                Watch and Learn
              </h2>
              <p className="text-base text-slate-600">
                {activeDest.videos.length > 1
                  ? `Watch these two short videos about ${activeDest.name}. Keep your volume low or use headphones!`
                  : `Watch this short educational video about ${activeDest.name}. Keep your volume low or use headphones!`}
              </p>
            </div>
            <AudioButton
              {...audioProps}
              audioKey={`watch-dir-${activeDest.id}`}
              text={`Watch ${
                activeDest.videos.length > 1 ? 'these two short videos' : 'this short video'
              } about ${activeDest.name}. If the video does not load on your school Chromebook, tap the button that says Photo Slideshow Tour.`}
              label="Hear Directions"
            />
          </div>

          <div className="flex flex-wrap gap-3">
            <button
              type="button"
              onClick={() => setVideoMode('youtube')}
              className={`rounded-xl border-2 px-4 py-2.5 text-base font-bold transition ${
                videoMode === 'youtube'
                  ? 'border-sky-700 bg-sky-600 text-white'
                  : 'border-slate-300 bg-white text-slate-800 hover:bg-slate-100'
              }`}
            >
              {activeDest.videos.length > 1
                ? `Educational Videos (${activeDest.videos.length} Videos)`
                : `Educational Video (${activeDest.videos[0].title})`}
            </button>
            <button
              type="button"
              onClick={() => setVideoMode('slideshow')}
              className={`rounded-xl border-2 px-4 py-2.5 text-base font-bold transition ${
                videoMode === 'slideshow'
                  ? 'border-amber-600 bg-amber-500 text-slate-950'
                  : 'border-slate-300 bg-white text-slate-800 hover:bg-slate-100'
              }`}
            >
              Photo Slideshow Tour (If Video Is Blocked)
            </button>
          </div>

          {videoMode === 'youtube' ? (
            <div className="space-y-4">
              <div
                className={`grid gap-6 ${
                  activeDest.videos.length > 1 ? 'grid-cols-1 lg:grid-cols-2' : 'grid-cols-1'
                }`}
              >
                {activeDest.videos.map((vid, vIdx) => {
                  const startParam = vid.start ? `start=${vid.start}&` : '';
                  return (
                    <div key={vid.id} className="space-y-2">
                      {activeDest.videos.length > 1 && (
                        <h3 className="text-lg font-extrabold text-slate-900">
                          Video {vIdx + 1}: {vid.title}
                        </h3>
                      )}
                      <div className="aspect-video w-full overflow-hidden rounded-2xl border-2 border-slate-300 bg-slate-900 shadow-sm">
                        <iframe
                          className="h-full w-full"
                          src={`https://www.youtube-nocookie.com/embed/${vid.id}?${startParam}rel=0&modestbranding=1&cc_load_policy=1`}
                          title={vid.title}
                          allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
                          allowFullScreen
                        />
                      </div>
                    </div>
                  );
                })}
              </div>
              <p className="text-sm font-medium text-slate-600">
                If your school Chromebook blocks videos, tap <strong>Photo Slideshow Tour</strong> above to view the visual photo tour instead.
              </p>
            </div>
          ) : (
            <div className="rounded-2xl border-2 border-amber-300 bg-amber-50/50 p-5">
              <div className="mx-auto max-w-xl space-y-4">
                <RealPhoto
                  src={activeDest.sections[slideIdx].photo.src}
                  alt={activeDest.sections[slideIdx].photo.alt}
                  caption={`Slide ${slideIdx + 1} of ${activeDest.sections.length}: ${activeDest.sections[slideIdx].photo.caption}`}
                />
                <p className="text-lg font-bold text-slate-800">
                  {activeDest.sections[slideIdx].text}
                </p>
                <div className="flex flex-wrap items-center justify-between gap-3">
                  <AudioButton
                    {...audioProps}
                    audioKey={`slide-${activeDest.id}-${slideIdx}`}
                    text={activeDest.sections[slideIdx].text}
                    label="Listen to Slide"
                    size="sm"
                  />
                  <div className="flex gap-2">
                    <button
                      type="button"
                      disabled={slideIdx === 0}
                      onClick={() => setSlideIdx((s) => Math.max(0, s - 1))}
                      className="rounded-xl border-2 border-slate-300 bg-white px-4 py-2 text-sm font-bold disabled:opacity-40"
                    >
                      Previous Slide
                    </button>
                    <button
                      type="button"
                      disabled={slideIdx === activeDest.sections.length - 1}
                      onClick={() =>
                        setSlideIdx((s) => Math.min(activeDest.sections.length - 1, s + 1))
                      }
                      className="rounded-xl border-2 border-sky-600 bg-sky-600 px-4 py-2 text-sm font-bold text-white disabled:opacity-40"
                    >
                      Next Slide
                    </button>
                  </div>
                </div>
              </div>
            </div>
          )}

          <div className="flex flex-wrap items-center justify-between gap-3 pt-4">
            <button
              type="button"
              onClick={() => goStep('read')}
              className="rounded-2xl border-2 border-slate-300 bg-white px-5 py-3 text-base font-bold text-slate-700 hover:bg-slate-100"
            >
              Back to Step 2
            </button>
            <button
              type="button"
              onClick={() => {
                updateDestProgress(activeDest.id, (c) => ({ ...c, watched: true }));
                goStep('quiz');
              }}
              className="inline-flex items-center gap-2 rounded-2xl bg-sky-600 px-6 py-3.5 text-lg font-extrabold text-white shadow-sm hover:bg-sky-700"
            >
              <span>Done Watching — Next: Step 4</span>
              <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5">
                <polyline points="9 18 15 12 9 6" />
              </svg>
            </button>
          </div>
        </section>
      )}

      {/* SHOW WHAT YOU KNOW */}
      {activeStep === 'quiz' && (
        <section className="space-y-6 rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm sm:p-8">
          <div className="border-b-2 border-slate-100 pb-4">
            <span className="text-sm font-extrabold uppercase tracking-wider text-sky-700">
              Step {hasVideo ? 4 : 3} of {totalPages}
            </span>
            <h2 className="text-2xl font-extrabold text-slate-900 sm:text-3xl">
              Show What You Know
            </h2>
            <p className="text-base text-slate-600">
              Answer all 5 questions. Use the audio button below each choice if you want to hear it read aloud!
            </p>
          </div>

          <div className="space-y-6">
            {activeDest.questions.slice(0, 4).map((q, qIdx) => {
              const chosenIdx = destProg.answers[qIdx];
              const isCorrect = chosenIdx === q.answerIndex;
              const fb = feedbackByQ[qIdx];

              return (
                <div
                  key={qIdx}
                  className={`rounded-2xl border-2 p-5 ${
                    isCorrect ? 'border-emerald-400 bg-emerald-50/40' : 'border-slate-200 bg-slate-50/40'
                  }`}
                >
                  <div className="mb-4 flex flex-wrap items-start justify-between gap-3">
                    <h3 className="text-xl font-extrabold text-slate-900">
                      Question {qIdx + 1}: {q.question}
                    </h3>
                    <AudioButton
                      {...audioProps}
                      audioKey={`q-${activeDest.id}-${qIdx}`}
                      text={`Question ${qIdx + 1}. ${q.question}`}
                      label="Hear Question"
                      size="sm"
                    />
                  </div>

                  <div
                    className={`grid gap-4 ${
                      q.type === 'picture'
                        ? 'grid-cols-1 sm:grid-cols-3'
                        : q.type === 'tf'
                        ? 'grid-cols-1 sm:grid-cols-2'
                        : 'grid-cols-1 md:grid-cols-3'
                    }`}
                  >
                    {q.choices.map((choice, cIdx) => {
                      const isSelected = chosenIdx === cIdx;
                      const isRightChoice = isSelected && cIdx === q.answerIndex;
                      const isWrongChoice = isSelected && cIdx !== q.answerIndex;

                      return (
                        <div
                          key={cIdx}
                          className={`flex flex-col justify-between rounded-2xl border-2 p-3 transition ${
                            isRightChoice
                              ? 'border-emerald-600 bg-emerald-100/70'
                              : isWrongChoice
                              ? 'border-amber-500 bg-amber-50'
                              : 'border-slate-300 bg-white'
                          }`}
                        >
                          <button
                            type="button"
                            onClick={() => handleChoiceSelect(qIdx, cIdx)}
                            className="flex flex-1 flex-col items-start text-left focus:outline-none focus:ring-4 focus:ring-sky-300"
                          >
                            {choice.image && (
                              <div className="mb-2.5 w-full">
                                <RealPhoto
                                  src={choice.image}
                                  alt={choice.text}
                                  compact
                                />
                              </div>
                            )}
                            <div className="flex w-full items-center gap-2.5 py-1">
                              <span
                                className={`flex h-8 w-8 shrink-0 items-center justify-center rounded-full border-2 text-sm font-extrabold ${
                                  isRightChoice
                                    ? 'border-emerald-700 bg-emerald-600 text-white'
                                    : isWrongChoice
                                    ? 'border-amber-600 bg-amber-500 text-slate-950'
                                    : 'border-slate-400 bg-slate-100 text-slate-800'
                                }`}
                              >
                                {String.fromCharCode(65 + cIdx)}
                              </span>
                              <span className="text-lg font-bold text-slate-900">
                                {choice.text}
                              </span>
                            </div>
                          </button>

                          <div className="mt-3 border-t border-slate-200 pt-2.5">
                            <AudioButton
                              {...audioProps}
                              audioKey={`choice-${activeDest.id}-${qIdx}-${cIdx}`}
                              text={choice.text}
                              label="Hear This Choice"
                              size="sm"
                              variant="secondary"
                            />
                          </div>
                        </div>
                      );
                    })}
                  </div>

                  {(fb || isCorrect) && (
                    <div
                      role="status"
                      className={`mt-4 rounded-xl border-2 p-3.5 text-base font-bold ${
                        isCorrect
                          ? 'border-emerald-500 bg-emerald-100 text-emerald-950'
                          : 'border-amber-400 bg-amber-100 text-amber-950'
                      }`}
                    >
                      {isCorrect ? 'Great job! That is right!' : fb?.message}
                    </div>
                  )}
                </div>
              );
            })}

            {/* Question 5: Interactive Matching Activity */}
            <div
              className={`rounded-2xl border-2 p-5 ${
                destProg.matchingSolved
                  ? 'border-emerald-400 bg-emerald-50/40'
                  : 'border-slate-200 bg-slate-50/40'
              }`}
            >
              <div className="mb-4 flex flex-wrap items-start justify-between gap-3">
                <div>
                  <h3 className="text-xl font-extrabold text-slate-900">
                    Question 5: {matchingQ.question}
                  </h3>
                  <p className="text-sm font-medium text-slate-600">
                    1. Tap a word on the left. 2. Tap what it means on the right.
                  </p>
                </div>
                <AudioButton
                  {...audioProps}
                  audioKey={`q5-${activeDest.id}`}
                  text={`Question 5. ${matchingQ.question} Tap a word on the left, then tap what it means on the right.`}
                  label="Hear Question"
                  size="sm"
                />
              </div>

              <div className="grid grid-cols-1 gap-4 md:grid-cols-2">
                <div className="space-y-3">
                  {matchingQ.pairs.map((pair, idx) => {
                    const isMatched = Boolean(matchedPairs[pair.left]) || destProg.matchingSolved;
                    const isSelected = selectedLeftMatch === pair.left;
                    return (
                      <div
                        key={idx}
                        className={`rounded-2xl border-2 p-3 ${
                          isMatched
                            ? 'border-emerald-500 bg-emerald-100'
                            : isSelected
                            ? 'border-sky-600 bg-sky-100'
                            : 'border-slate-300 bg-white'
                        }`}
                      >
                        <button
                          type="button"
                          disabled={isMatched}
                          onClick={() => {
                            setSelectedLeftMatch(pair.left);
                            setMatchHint(`Selected "${pair.left}". Now tap its meaning on the right!`);
                          }}
                          className="w-full text-left text-lg font-extrabold text-slate-900"
                        >
                          {pair.left} {isMatched ? '— Matched!' : ''}
                        </button>
                        <div className="mt-2 border-t border-slate-200 pt-2">
                          <AudioButton
                            {...audioProps}
                            audioKey={`match-left-${activeDest.id}-${idx}`}
                            text={pair.left}
                            label="Hear This Word"
                            size="sm"
                            variant="secondary"
                          />
                        </div>
                      </div>
                    );
                  })}
                </div>

                <div className="space-y-3">
                  {shuffledRightOptions.map((rightText, idx) => {
                    const isMatched =
                      Object.values(matchedPairs).includes(rightText) || destProg.matchingSolved;
                    return (
                      <div
                        key={idx}
                        className={`rounded-2xl border-2 p-3 ${
                          isMatched
                            ? 'border-emerald-500 bg-emerald-100'
                            : 'border-slate-300 bg-white'
                        }`}
                      >
                        <button
                          type="button"
                          disabled={isMatched}
                          onClick={() => handleMatchRightClick(rightText)}
                          className="w-full text-left text-lg font-bold text-slate-800"
                        >
                          {rightText}
                        </button>
                        <div className="mt-2 border-t border-slate-200 pt-2">
                          <AudioButton
                            {...audioProps}
                            audioKey={`match-right-${activeDest.id}-${idx}`}
                            text={rightText}
                            label="Hear This Choice"
                            size="sm"
                            variant="secondary"
                          />
                        </div>
                      </div>
                    );
                  })}
                </div>
              </div>

              {(matchHint || destProg.matchingSolved) && (
                <div
                  role="status"
                  className={`mt-4 rounded-xl border-2 p-3.5 text-base font-bold ${
                    destProg.matchingSolved
                      ? 'border-emerald-500 bg-emerald-100 text-emerald-950'
                      : 'border-sky-300 bg-sky-50 text-sky-950'
                  }`}
                >
                  {destProg.matchingSolved
                    ? 'Wonderful! You matched all three words!'
                    : matchHint}
                </div>
              )}
            </div>
          </div>

          <div className="flex flex-wrap items-center justify-between gap-3 pt-4">
            <button
              type="button"
              onClick={() => goStep(hasVideo ? 'watch' : 'read')}
              className="rounded-2xl border-2 border-slate-300 bg-white px-5 py-3 text-base font-bold text-slate-700 hover:bg-slate-100"
            >
              Back to Step {hasVideo ? 3 : 2}
            </button>
            <button
              type="button"
              onClick={() => goStep('write')}
              className="inline-flex items-center gap-2 rounded-2xl bg-sky-600 px-6 py-3.5 text-lg font-extrabold text-white shadow-sm hover:bg-sky-700"
            >
              <span>Next: Step {hasVideo ? 5 : 4} — Make a Connection</span>
              <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5">
                <polyline points="9 18 15 12 9 6" />
              </svg>
            </button>
          </div>
        </section>
      )}

      {/* MAKE A CONNECTION */}
      {activeStep === 'write' && (
        <section className="space-y-6 rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm sm:p-8">
          <div className="border-b-2 border-slate-100 pb-4">
            <span className="text-sm font-extrabold uppercase tracking-wider text-sky-700">
              Step {hasVideo ? 5 : 4} of {totalPages}
            </span>
            <h2 className="text-2xl font-extrabold text-slate-900 sm:text-3xl">
              Make a Connection
            </h2>
            <p className="text-base text-slate-600">
              Finish both sentences below. You can type on your keyboard or tap any word card in the Word Bank to add it!
            </p>
          </div>

          <div className="rounded-2xl border-2 border-amber-300 bg-amber-50/70 p-4">
            <p className="mb-3 text-base font-extrabold text-amber-950">
              Picture Word Bank (Tap a word to add it to Sentence {activeWritingBox})
            </p>
            <div className="grid grid-cols-2 gap-3 sm:grid-cols-5">
              {activeDest.writing.wordBank.map((item, idx) => (
                <div
                  key={idx}
                  className="flex flex-col justify-between rounded-xl border-2 border-amber-300 bg-white p-2 shadow-sm"
                >
                  <button
                    type="button"
                    onClick={() => {
                      if (activeWritingBox === 1) {
                        updateDestProgress(activeDest.id, (c) => ({
                          ...c,
                          writing1: c.writing1 ? `${c.writing1.trim()} ${item.word}` : item.word,
                        }));
                      } else {
                        updateDestProgress(activeDest.id, (c) => ({
                          ...c,
                          writing2: c.writing2 ? `${c.writing2.trim()} ${item.word}` : item.word,
                        }));
                      }
                    }}
                    className="text-left focus:outline-none focus:ring-2 focus:ring-sky-400"
                  >
                    <RealPhoto
                      src={item.photo}
                      alt={item.word}
                      compact
                    />
                    <span className="mt-2 block text-center text-base font-extrabold text-slate-900">
                      {item.word}
                    </span>
                  </button>
                  <div className="mt-2 border-t border-slate-100 pt-1.5 text-center">
                    <AudioButton
                      {...audioProps}
                      audioKey={`wb-${activeDest.id}-${idx}`}
                      text={item.word}
                      label="Hear"
                      size="sm"
                      variant="secondary"
                    />
                  </div>
                </div>
              ))}
            </div>
          </div>

          <div
            onClick={() => setActiveWritingBox(1)}
            className={`rounded-2xl border-2 p-5 transition ${
              activeWritingBox === 1
                ? 'border-sky-600 bg-sky-50/50'
                : 'border-slate-200 bg-slate-50/40'
            }`}
          >
            <div className="mb-2 flex flex-wrap items-center justify-between gap-2">
              <label htmlFor="writing-frame-1" className="text-lg font-extrabold text-slate-900">
                1. What I Learned: {activeDest.writing.frame1Prompt}...
              </label>
              <AudioButton
                {...audioProps}
                audioKey={`wf1-${activeDest.id}`}
                text={activeDest.writing.frame1Prompt}
                label="Hear Sentence Starter"
                size="sm"
              />
            </div>
            <input
              id="writing-frame-1"
              type="text"
              value={destProg.writing1}
              onFocus={() => setActiveWritingBox(1)}
              onChange={(e) =>
                updateDestProgress(activeDest.id, (c) => ({ ...c, writing1: e.target.value }))
              }
              placeholder={activeDest.writing.frame1Placeholder}
              className="w-full rounded-xl border-2 border-slate-300 bg-white px-4 py-3 text-lg font-semibold text-slate-900 focus:border-sky-600 focus:outline-none"
            />
          </div>

          <div
            onClick={() => setActiveWritingBox(2)}
            className={`rounded-2xl border-2 p-5 transition ${
              activeWritingBox === 2
                ? 'border-sky-600 bg-sky-50/50'
                : 'border-slate-200 bg-slate-50/40'
            }`}
          >
            <div className="mb-2 flex flex-wrap items-center justify-between gap-2">
              <label htmlFor="writing-frame-2" className="text-lg font-extrabold text-slate-900">
                2. My Connection (or Imagination): {activeDest.writing.frame2Prompt}...
              </label>
              <AudioButton
                {...audioProps}
                audioKey={`wf2-${activeDest.id}`}
                text={`${activeDest.writing.frame2Prompt}. You can write about a tradition you know or one you would like to imagine!`}
                label="Hear Sentence Starter"
                size="sm"
              />
            </div>
            <p className="mb-2 text-sm font-medium text-slate-600">
              Write about a celebration you know, or imagine a celebration you would like to join!
            </p>
            <input
              id="writing-frame-2"
              type="text"
              value={destProg.writing2}
              onFocus={() => setActiveWritingBox(2)}
              onChange={(e) =>
                updateDestProgress(activeDest.id, (c) => ({ ...c, writing2: e.target.value }))
              }
              placeholder={activeDest.writing.frame2Placeholder}
              className="w-full rounded-xl border-2 border-slate-300 bg-white px-4 py-3 text-lg font-semibold text-slate-900 focus:border-sky-600 focus:outline-none"
            />
          </div>

          <div className="flex flex-wrap items-center justify-between gap-3 pt-4">
            <button
              type="button"
              onClick={() => goStep('quiz')}
              className="rounded-2xl border-2 border-slate-300 bg-white px-5 py-3 text-base font-bold text-slate-700 hover:bg-slate-100"
            >
              Back to Step {hasVideo ? 4 : 3}
            </button>
            <button
              type="button"
              onClick={() => goStep('stamp')}
              className="inline-flex items-center gap-2 rounded-2xl bg-sky-600 px-6 py-3.5 text-lg font-extrabold text-white shadow-sm hover:bg-sky-700"
            >
              <span>Next: Step {hasVideo ? 6 : 5} — Stamp Your Passport</span>
              <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5">
                <polyline points="9 18 15 12 9 6" />
              </svg>
            </button>
          </div>
        </section>
      )}

      {/* STAMP YOUR PASSPORT */}
      {activeStep === 'stamp' && (
        <section className="space-y-6 rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm sm:p-8">
          <div className="border-b-2 border-slate-100 pb-4">
            <span className="text-sm font-extrabold uppercase tracking-wider text-sky-700">
              Step {hasVideo ? 6 : 5} of {totalPages}
            </span>
            <h2 className="text-2xl font-extrabold text-slate-900 sm:text-3xl">
              Stamp Your Passport
            </h2>
          </div>

          {!readyToStamp && !destProg.stamped ? (
            <div className="space-y-4 rounded-2xl border-2 border-amber-300 bg-amber-50 p-6">
              <h3 className="text-xl font-extrabold text-amber-950">
                Almost ready for your stamp! Let’s check these steps first:
              </h3>
              <ul className="space-y-2 text-lg font-bold text-slate-800">
                <li>
                  {allSectionsRead ? 'Completed:' : 'Still needed:'} Step 2 — Read all 4 story sections
                </li>
                <li>
                  {allQuestionsDone ? 'Completed:' : 'Still needed:'} Step {hasVideo ? 4 : 3} — Answer all 5 questions correctly
                </li>
                <li>
                  {writingDone ? 'Completed:' : 'Still needed:'} Step {hasVideo ? 5 : 4} — Finish both writing sentences
                </li>
              </ul>
              <div className="flex flex-wrap gap-3 pt-2">
                {!allSectionsRead && (
                  <button
                    type="button"
                    onClick={() => goStep('read')}
                    className="rounded-xl bg-sky-600 px-4 py-2.5 text-base font-bold text-white"
                  >
                    Go to Reading
                  </button>
                )}
                {!allQuestionsDone && (
                  <button
                    type="button"
                    onClick={() => goStep('quiz')}
                    className="rounded-xl bg-sky-600 px-4 py-2.5 text-base font-bold text-white"
                  >
                    Go to Questions
                  </button>
                )}
                {!writingDone && (
                  <button
                    type="button"
                    onClick={() => goStep('write')}
                    className="rounded-xl bg-sky-600 px-4 py-2.5 text-base font-bold text-white"
                  >
                    Go to Writing
                  </button>
                )}
              </div>
            </div>
          ) : (
            <div className="space-y-6 text-center">
              {!destProg.stamped ? (
                <div className="mx-auto max-w-xl space-y-4 rounded-3xl border-2 border-emerald-300 bg-emerald-50 p-6">
                  <h3 className="text-2xl font-extrabold text-emerald-950">
                    You completed your {activeDest.name} adventure!
                  </h3>
                  <p className="text-lg text-emerald-900">
                    Tap the button below to stamp your digital passport!
                  </p>
                  <button
                    type="button"
                    onClick={() => {
                      const today = new Date().toLocaleDateString('en-US', {
                        month: 'short',
                        day: 'numeric',
                        year: 'numeric',
                      });
                      updateDestProgress(activeDest.id, (c) => ({
                        ...c,
                        stamped: true,
                        stampedDate: today,
                      }));
                    }}
                    className="inline-flex items-center gap-3 rounded-2xl bg-emerald-600 px-8 py-4 text-xl font-extrabold text-white shadow-md hover:bg-emerald-700 focus:outline-none focus:ring-4 focus:ring-emerald-300"
                  >
                    <svg className="h-7 w-7" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.4">
                      <circle cx="12" cy="12" r="9" />
                      <polyline points="9 12 11 14 15 10" />
                    </svg>
                    <span>Stamp My Passport!</span>
                  </button>
                </div>
              ) : (
                <div className="mx-auto max-w-xl space-y-5 rounded-3xl border-2 border-emerald-500 bg-emerald-50 p-6">
                  <div
                    className="mx-auto flex h-44 w-44 flex-col items-center justify-center rounded-full border-4 border-dashed p-3 shadow-inner"
                    style={{
                      borderColor: activeDest.themeColor,
                      color: activeDest.themeColor,
                    }}
                  >
                    <span className="text-xs font-extrabold uppercase tracking-widest">
                      OFFICIAL STAMP
                    </span>
                    <span className="my-1 text-xl font-black uppercase">
                      {activeDest.name}
                    </span>
                    <span className="text-xs font-bold">{destProg.stampedDate}</span>
                  </div>

                  <h3 className="text-2xl font-extrabold text-emerald-950">
                    Congratulations! You earned your {activeDest.name} passport stamp!
                  </h3>
                  <div className="rounded-2xl border-2 border-amber-300 bg-amber-50 p-4 text-left">
                    <p className="text-lg font-extrabold text-amber-950">
                      Classroom Reminder:
                    </p>
                    <p className="text-base font-medium text-amber-900">
                      Remember to add the matching <strong>{activeDest.name}</strong> stamp to your paper classroom passport!
                    </p>
                  </div>
                  <AudioButton
                    {...audioProps}
                    audioKey={`congrats-${activeDest.id}`}
                    text={`Congratulations! You earned your ${activeDest.name} passport stamp! Remember to add the matching stamp to your paper classroom passport, then go to Step ${hasVideo ? 7 : 6} to make your craft!`}
                    label="Hear Congratulations"
                  />
                </div>
              )}
            </div>
          )}

          <div className="flex flex-wrap items-center justify-between gap-3 pt-4">
            <button
              type="button"
              onClick={() => goStep('write')}
              className="rounded-2xl border-2 border-slate-300 bg-white px-5 py-3 text-base font-bold text-slate-700 hover:bg-slate-100"
            >
              Back to Step {hasVideo ? 5 : 4}
            </button>
            <button
              type="button"
              onClick={() => goStep('craft')}
              className="inline-flex items-center gap-2 rounded-2xl bg-sky-600 px-6 py-3.5 text-lg font-extrabold text-white shadow-sm hover:bg-sky-700"
            >
              <span>Next: Step {hasVideo ? 7 : 6} — Make Your Craft</span>
              <svg className="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5">
                <polyline points="9 18 15 12 9 6" />
              </svg>
            </button>
          </div>
        </section>
      )}

      {/* CREATE CRAFT & CLEAN UP */}
      {activeStep === 'craft' && (
        <section className="space-y-6 rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm sm:p-8">
          <div className="flex flex-wrap items-center justify-between gap-3 border-b-2 border-slate-100 pb-4">
            <div>
              <span className="text-sm font-extrabold uppercase tracking-wider text-sky-700">
                {hasVideo ? 'Step 7 & 8 of 8' : 'Step 6 & 7 of 7'}
              </span>
              <h2 className="text-2xl font-extrabold text-slate-900 sm:text-3xl">
                Create: {activeDest.craft.title}
              </h2>
            </div>
            <AudioButton
              {...audioProps}
              audioKey={`craft-${activeDest.id}`}
              text={`${activeDest.craft.title}. Materials needed: ${activeDest.craft.materials.join(', ')}. Directions: ${activeDest.craft.steps
                .map((s, i) => `Step ${i + 1}. ${s}`)
                .join(' ')} When you finish, clean up your desk and put scraps in the recycling bin.`}
              label="Listen to Craft Directions"
            />
          </div>

          <div className="grid grid-cols-1 gap-6 md:grid-cols-2">
            <div className="rounded-2xl border-2 border-sky-200 bg-sky-50/50 p-5 text-center">
              <h3 className="mb-3 text-lg font-extrabold text-slate-900">
                Finished Craft Example
              </h3>
              <CraftDiagram id={activeDest.id} stepIndex={0} />
            </div>

            <div className="rounded-2xl border-2 border-amber-200 bg-amber-50/50 p-5">
              <h3 className="mb-3 text-lg font-extrabold text-slate-900">
                Materials You Need
              </h3>
              <ul className="space-y-2 text-base font-bold text-slate-800">
                {activeDest.craft.materials.map((mat, idx) => (
                  <li key={idx} className="flex items-center gap-2.5">
                    <span className="flex h-6 w-6 shrink-0 items-center justify-center rounded-full bg-amber-400 text-xs font-extrabold text-slate-950">
                      {idx + 1}
                    </span>
                    <span>{mat}</span>
                  </li>
                ))}
              </ul>
            </div>
          </div>

          <div className="space-y-4">
            <h3 className="text-xl font-extrabold text-slate-900">
              Step-by-Step Directions
            </h3>
            <div className="grid grid-cols-1 gap-4 md:grid-cols-3">
              {activeDest.craft.steps.map((stepText, idx) => (
                <div
                  key={idx}
                  className="flex flex-col justify-between rounded-2xl border-2 border-slate-200 bg-slate-50/60 p-4"
                >
                  <div>
                    <span className="inline-block rounded-full bg-sky-600 px-3 py-1 text-sm font-extrabold text-white">
                      Step {idx + 1}
                    </span>
                    <div className="my-3">
                      <CraftDiagram id={activeDest.id} stepIndex={idx + 1} />
                    </div>
                    <p className="text-base font-bold text-slate-800">{stepText}</p>
                  </div>
                </div>
              ))}
            </div>
          </div>

          <div className="grid grid-cols-1 gap-4 md:grid-cols-2">
            <button
              type="button"
              onClick={() =>
                updateDestProgress(activeDest.id, (c) => ({ ...c, craftDone: !c.craftDone }))
              }
              className={`flex items-center gap-4 rounded-2xl border-2 p-5 text-left transition ${
                destProg.craftDone
                  ? 'border-emerald-600 bg-emerald-100 text-emerald-950'
                  : 'border-slate-300 bg-white text-slate-900 hover:border-emerald-400'
              }`}
            >
              <span
                className={`flex h-9 w-9 shrink-0 items-center justify-center rounded-xl border-2 ${
                  destProg.craftDone
                    ? 'border-emerald-700 bg-emerald-600 text-white'
                    : 'border-slate-400 bg-slate-50'
                }`}
              >
                {destProg.craftDone && (
                  <svg className="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
                    <path
                      fillRule="evenodd"
                      d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
                      clipRule="evenodd"
                    />
                  </svg>
                )}
              </span>
              <div>
                <span className="block text-lg font-extrabold">
                  Step {hasVideo ? 7 : 6}: I finished my craft!
                </span>
                <span className="text-sm font-medium">Tap to check off your craft</span>
              </div>
            </button>

            <button
              type="button"
              onClick={() =>
                updateDestProgress(activeDest.id, (c) => ({
                  ...c,
                  cleanupDone: !c.cleanupDone,
                }))
              }
              className={`flex items-center gap-4 rounded-2xl border-2 p-5 text-left transition ${
                destProg.cleanupDone
                  ? 'border-emerald-600 bg-emerald-100 text-emerald-950'
                  : 'border-slate-300 bg-white text-slate-900 hover:border-emerald-400'
              }`}
            >
              <span
                className={`flex h-9 w-9 shrink-0 items-center justify-center rounded-xl border-2 ${
                  destProg.cleanupDone
                    ? 'border-emerald-700 bg-emerald-600 text-white'
                    : 'border-slate-400 bg-slate-50'
                }`}
              >
                {destProg.cleanupDone && (
                  <svg className="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
                    <path
                      fillRule="evenodd"
                      d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
                      clipRule="evenodd"
                    />
                  </svg>
                )}
              </span>
              <div>
                <span className="block text-lg font-extrabold">
                  Step {hasVideo ? 8 : 7}: I cleaned up my space!
                </span>
                <span className="text-sm font-medium">
                  Put paper scraps in recycling and put away glue, scissors, and markers
                </span>
              </div>
            </button>
          </div>

          <div className="rounded-2xl border-2 border-sky-200 bg-sky-50 p-5">
            <h3 className="text-lg font-extrabold text-sky-950">
              Finished Early? Choose a Quiet Activity:
            </h3>
            <div className="mt-3 flex flex-wrap gap-3">
              <button
                type="button"
                onClick={() => onNavigate('passport')}
                className="rounded-xl bg-emerald-600 px-4 py-2.5 text-base font-bold text-white hover:bg-emerald-700"
              >
                View My Passport & Vocabulary Game
              </button>
              <button
                type="button"
                onClick={() => goStep('read')}
                className="rounded-xl border-2 border-sky-600 bg-white px-4 py-2.5 text-base font-bold text-sky-900 hover:bg-sky-100"
              >
                Reread the Story
              </button>
              <button
                type="button"
                onClick={() => onNavigate('home')}
                className="rounded-xl border-2 border-slate-300 bg-white px-4 py-2.5 text-base font-bold text-slate-800 hover:bg-slate-100"
              >
                Choose Another Destination (If Allowed)
              </button>
            </div>
          </div>
        </section>
      )}
    </main>
  );
}

// ============================================================================
// 10. VIEW 3: DIGITAL PASSPORT BOOKLET + QUIET MATCHING GAME
// ============================================================================

function PassportView({ progress, stampedCount, onNavigate, onOpenDestination }) {
  const [gamePickedWord, setGamePickedWord] = useState(null);
  const [gameSolved, setGameSolved] = useState({});
  const [gameMessage, setGameMessage] = useState('');

  const vocabPairs = [
    { word: 'Lebkuchen (Germany)', def: 'Sweet German gingerbread cookies' },
    { word: 'Diya (Diwali)', def: 'Small glowing clay oil lamp' },
    { word: 'Dreidel (Hanukkah)', def: 'Four-sided spinning top' },
    { word: 'Matryoshka (Russia)', def: 'Wooden dolls that fit inside each other' },
    { word: 'Piñata (Mexico)', def: 'Colorful star filled with treats' },
  ];

  const shuffledDefs = [
    vocabPairs[2].def,
    vocabPairs[4].def,
    vocabPairs[0].def,
    vocabPairs[3].def,
    vocabPairs[1].def,
  ];

  return (
    <main className="mx-auto max-w-6xl space-y-8 px-4 py-6">
      <section className="rounded-3xl border-4 border-amber-400 bg-slate-900 p-6 text-white shadow-md sm:p-8">
        <div className="flex flex-wrap items-center justify-between gap-4">
          <div>
            <span className="text-xs font-extrabold uppercase tracking-widest text-amber-400">
              OFFICIAL STUDENT TRAVEL DOCUMENT
            </span>
            <h1 className="mt-1 text-3xl font-black tracking-wide text-white">
              MY WORLD HOLIDAY PASSPORT
            </h1>
            <p className="mt-1 text-base text-slate-300">
              Stamps Collected: {stampedCount} of {DESTINATIONS.length}
            </p>
          </div>
          <button
            type="button"
            onClick={() => onNavigate('home')}
            className="rounded-2xl bg-amber-400 px-5 py-3 text-base font-extrabold text-slate-950 hover:bg-amber-300"
          >
            Back to World Map
          </button>
        </div>
      </section>

      <section className="rounded-3xl border-2 border-slate-200 bg-amber-50/40 p-6 shadow-sm">
        <h2 className="mb-4 text-2xl font-extrabold text-slate-900">
          Destination Stamps
        </h2>
        <div className="grid grid-cols-2 gap-4 sm:grid-cols-3 md:grid-cols-5">
          {DESTINATIONS.map((dest) => {
            const p = progress[dest.id];
            const isStamped = p?.stamped;
            return (
              <button
                key={dest.id}
                type="button"
                onClick={() => onOpenDestination(dest.id)}
                className={`flex flex-col items-center justify-between rounded-2xl border-2 p-4 text-center transition hover:shadow-md ${
                  isStamped
                    ? 'border-emerald-500 bg-white'
                    : 'border-dashed border-slate-300 bg-slate-50/70 opacity-85'
                }`}
              >
                <FlagGraphic id={dest.id} className="h-10 w-16" />
                {isStamped ? (
                  <div
                    className="my-3 flex h-24 w-24 flex-col items-center justify-center rounded-full border-4 border-dashed p-1"
                    style={{ borderColor: dest.themeColor, color: dest.themeColor }}
                  >
                    <span className="text-[10px] font-black uppercase">VISITED</span>
                    <span className="text-xs font-black uppercase">{dest.name}</span>
                    <span className="text-[9px] font-bold">{p.stampedDate}</span>
                  </div>
                ) : (
                  <div className="my-3 flex h-24 w-24 items-center justify-center rounded-full border-2 border-dashed border-slate-300 text-xs font-bold text-slate-400">
                    Not Yet Stamped
                  </div>
                )}
                <span className="text-base font-extrabold text-slate-900">{dest.name}</span>
              </button>
            );
          })}
        </div>
      </section>

      <section className="rounded-3xl border-2 border-sky-200 bg-white p-6 shadow-sm">
        <div className="mb-4 flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 className="text-xl font-extrabold text-slate-900">
              Quiet Early-Finisher Activity: World Words Match
            </h2>
            <p className="text-base text-slate-600">
              Tap a holiday word on the left, then tap its matching meaning on the right.
            </p>
          </div>
          {Object.keys(gameSolved).length > 0 && (
            <button
              type="button"
              onClick={() => {
                setGameSolved({});
                setGamePickedWord(null);
                setGameMessage('');
              }}
              className="rounded-xl border-2 border-slate-300 px-3 py-1.5 text-sm font-bold text-slate-700"
            >
              Play Again
            </button>
          )}
        </div>

        <div className="grid grid-cols-1 gap-4 md:grid-cols-2">
          <div className="space-y-2.5">
            {vocabPairs.map((pair, idx) => {
              const done = Boolean(gameSolved[pair.word]);
              const active = gamePickedWord === pair.word;
              return (
                <button
                  key={idx}
                  type="button"
                  disabled={done}
                  onClick={() => {
                    setGamePickedWord(pair.word);
                    setGameMessage(`Picked "${pair.word}". Now tap what it means!`);
                  }}
                  className={`w-full rounded-xl border-2 p-3 text-left text-base font-extrabold ${
                    done
                      ? 'border-emerald-500 bg-emerald-100 text-emerald-950'
                      : active
                      ? 'border-sky-600 bg-sky-100 text-sky-950'
                      : 'border-slate-300 bg-slate-50 text-slate-900'
                  }`}
                >
                  {pair.word}
                </button>
              );
            })}
          </div>

          <div className="space-y-2.5">
            {shuffledDefs.map((def, idx) => {
              const done = Object.values(gameSolved).includes(def);
              return (
                <button
                  key={idx}
                  type="button"
                  disabled={done}
                  onClick={() => {
                    if (!gamePickedWord) {
                      setGameMessage('First tap a word on the left!');
                      return;
                    }
                    const match = vocabPairs.find((p) => p.word === gamePickedWord);
                    if (match && match.def === def) {
                      setGameSolved((prev) => ({ ...prev, [gamePickedWord]: def }));
                      setGamePickedWord(null);
                      setGameMessage('Great match!');
                    } else {
                      setGameMessage('Not quite—try another meaning!');
                    }
                  }}
                  className={`w-full rounded-xl border-2 p-3 text-left text-base font-bold ${
                    done
                      ? 'border-emerald-500 bg-emerald-100 text-emerald-950'
                      : 'border-slate-300 bg-white text-slate-800 hover:border-sky-400'
                  }`}
                >
                  {def}
                </button>
              );
            })}
          </div>
        </div>

        {gameMessage && (
          <p className="mt-4 rounded-xl bg-sky-50 p-3 text-base font-bold text-sky-950">
            {gameMessage}
          </p>
        )}
      </section>
    </main>
  );
}

// ============================================================================
// 11. VIEW 4: TEACHER INFORMATION PAGE
// ============================================================================

function TeacherView({
  readerVoice,
  setReaderVoice,
  stopAudio,
  audioProps,
  onResetAllProgress,
  onNavigate,
}) {
  const [confirmReset, setConfirmReset] = useState(false);
  const [resetDoneMsg, setResetDoneMsg] = useState('');
  const [preloadingPhotos, setPreloadingPhotos] = useState(false);
  const [cachedPhotoCount, setCachedPhotoCount] = useState(() => memoryPhotoCache.size);

  useEffect(() => {
    let active = true;
    Promise.all(ALL_SCENE_IDS.map((id) => readCachedPhotoFromDb(id))).then((items) => {
      if (!active) return;
      const count = items.filter(Boolean).length;
      setCachedPhotoCount(count);
    });
    return () => {
      active = false;
    };
  }, []);

  const handlePreloadAllPhotos = async () => {
    if (preloadingPhotos) return;
    setPreloadingPhotos(true);
    let completed = 0;
    for (const sceneId of ALL_SCENE_IDS) {
      await fetchOrGenerateScenePhoto(sceneId);
      completed += 1;
      setCachedPhotoCount(completed);
    }
    setPreloadingPhotos(false);
  };

  const printCraftTemplate = (dest) => {
    const printWin = window.open('', '_blank', 'width=800,height=950');
    if (!printWin) return;

    const templatesSvg = {
      germany: `<svg viewBox="0 0 400 500" width="90%">
        <circle cx="200" cy="110" r="65" fill="none" stroke="#000" stroke-width="5"/>
        <path d="M145,165 L65,185 C45,190 45,235 70,240 L135,235 L135,345 L105,455 C100,480 145,490 155,465 L200,375 L245,465 C255,490 300,480 295,455 L265,345 L265,235 L330,240 C355,235 355,190 335,185 L255,165" fill="none" stroke="#000" stroke-width="5"/>
      </svg>`,
      brazil: `<svg viewBox="0 0 500 300" width="95%">
        <polygon points="30,250 55,60 150,155 250,35 350,155 445,60 470,250" fill="none" stroke="#000" stroke-width="5"/>
        <rect x="30" y="265" width="440" height="28" fill="none" stroke="#000" stroke-width="3"/>
      </svg>`,
      england: `<svg viewBox="0 0 500 360" width="95%">
        <rect x="30" y="30" width="440" height="300" fill="none" stroke="#000" stroke-width="5"/>
        <line x1="250" y1="30" x2="250" y2="330" stroke="#000" stroke-width="4" stroke-dasharray="10 8"/>
        <rect x="275" y="95" width="170" height="190" fill="none" stroke="#000" stroke-width="3"/>
        <text x="360" y="75" text-anchor="middle" font-size="22" font-family="sans-serif">Happy Holidays!</text>
        <text x="360" y="305" text-anchor="middle" font-size="14" font-family="sans-serif">Draw Picture Here</text>
      </svg>`,
      diwali: `<svg viewBox="0 0 420 420" width="85%">
        <circle cx="210" cy="210" r="190" fill="none" stroke="#000" stroke-width="5"/>
        <circle cx="210" cy="210" r="150" fill="none" stroke="#000" stroke-width="4"/>
        <circle cx="210" cy="210" r="110" fill="none" stroke="#000" stroke-width="4"/>
        <circle cx="210" cy="210" r="70" fill="none" stroke="#000" stroke-width="4"/>
        <circle cx="210" cy="210" r="35" fill="none" stroke="#000" stroke-width="4"/>
      </svg>`,
      hanukkah: `<svg viewBox="0 0 500 420" width="95%">
        <rect x="70" y="70" width="360" height="150" fill="none" stroke="#000" stroke-width="4"/>
        <line x1="160" y1="70" x2="160" y2="220" stroke="#000" stroke-width="3" stroke-dasharray="8 6"/>
        <line x1="250" y1="70" x2="250" y2="220" stroke="#000" stroke-width="3" stroke-dasharray="8 6"/>
        <line x1="340" y1="70" x2="340" y2="220" stroke="#000" stroke-width="3" stroke-dasharray="8 6"/>
        <polygon points="70,220 115,350 160,220" fill="none" stroke="#000" stroke-width="4"/>
        <polygon points="160,220 205,350 250,220" fill="none" stroke="#000" stroke-width="4"/>
        <polygon points="250,220 295,350 340,220" fill="none" stroke="#000" stroke-width="4"/>
        <polygon points="340,220 385,350 430,220" fill="none" stroke="#000" stroke-width="4"/>
        <rect x="235" y="20" width="30" height="50" fill="none" stroke="#000" stroke-width="4"/>
      </svg>`,
      netherlands: `<svg viewBox="0 0 440 460" width="85%">
        <circle cx="220" cy="175" r="150" fill="none" stroke="#000" stroke-width="5"/>
        <circle cx="220" cy="175" r="85" fill="none" stroke="#000" stroke-width="5"/>
        <polygon points="220,385 130,340 130,430" fill="none" stroke="#000" stroke-width="4"/>
        <polygon points="220,385 310,340 310,430" fill="none" stroke="#000" stroke-width="4"/>
        <circle cx="220" cy="385" r="24" fill="#fff" stroke="#000" stroke-width="4"/>
      </svg>`,
      kwanzaa: `<svg viewBox="0 0 460 440" width="88%">
        <circle cx="230" cy="165" r="135" fill="none" stroke="#000" stroke-width="5"/>
        <circle cx="230" cy="165" r="85" fill="none" stroke="#000" stroke-width="5"/>
        <text x="230" y="345" text-anchor="middle" font-size="16" font-family="sans-serif">
          Umoja (Unity) • Kujichagulia • Ujima • Ujamaa • Nia • Kuumba • Imani
        </text>
      </svg>`,
      russia: `<svg viewBox="0 0 460 420" width="90%">
        <path d="M110,120 C110,50 210,50 210,120 C210,155 240,185 240,260 C240,320 210,350 160,350 C110,350 80,320 80,260 C80,185 110,155 110,120 Z" fill="none" stroke="#000" stroke-width="5"/>
        <circle cx="160" cy="105" r="35" fill="none" stroke="#000" stroke-width="4"/>
        <path d="M310,165 C310,115 385,115 385,165 C385,190 405,215 405,270 C405,315 385,340 347,340 C310,340 290,315 290,270 C290,215 310,190 310,165 Z" fill="none" stroke="#000" stroke-width="4"/>
        <circle cx="347" cy="155" r="26" fill="none" stroke="#000" stroke-width="3"/>
      </svg>`,
      sweden: `<svg viewBox="0 0 500 380" width="95%">
        <rect x="30" y="30" width="440" height="55" fill="none" stroke="#000" stroke-width="4"/>
        <rect x="30" y="100" width="440" height="55" fill="none" stroke="#000" stroke-width="4"/>
        <rect x="50" y="185" width="32" height="120" fill="none" stroke="#000" stroke-width="4"/>
        <rect x="110" y="185" width="32" height="120" fill="none" stroke="#000" stroke-width="4"/>
        <rect x="170" y="185" width="32" height="120" fill="none" stroke="#000" stroke-width="4"/>
        <rect x="230" y="185" width="32" height="120" fill="none" stroke="#000" stroke-width="4"/>
        <path d="M340,185 C365,220 365,250 340,265 C315,250 315,220 340,185 Z" fill="none" stroke="#000" stroke-width="4"/>
      </svg>`,
      mexico: `<svg viewBox="0 0 420 420" width="85%">
        <circle cx="210" cy="210" r="185" fill="none" stroke="#000" stroke-width="5"/>
        <circle cx="210" cy="52" r="12" fill="none" stroke="#000" stroke-width="3"/>
      </svg>`,
    };

    printWin.document.write(`
      <!DOCTYPE html>
      <html>
        <head>
          <title>${dest.craft.title} — Printable Template</title>
          <style>
            body { font-family: Arial, sans-serif; text-align: center; padding: 24px; }
            h1 { font-size: 24px; margin-bottom: 6px; }
            p { font-size: 14px; color: #333; margin-bottom: 20px; }
            .box { border: 2px dashed #999; padding: 20px; border-radius: 12px; }
            @media print { .no-print { display: none; } }
          </style>
        </head>
        <body>
          <button class="no-print" onclick="window.print()" style="padding:10px 20px;font-size:16px;font-weight:bold;margin-bottom:16px;">Print This Template</button>
          <h1>${dest.craft.title}</h1>
          <p>Destination: ${dest.name} — ${dest.holidayTitle}</p>
          <div class="box">${templatesSvg[dest.id] || ''}</div>
        </body>
      </html>
    `);
    printWin.document.close();
  };

  return (
    <main className="mx-auto max-w-6xl space-y-8 px-4 py-6">
      <div className="flex flex-wrap items-center justify-between gap-4 rounded-3xl border-2 border-slate-300 bg-white p-6 shadow-sm">
        <div>
          <span className="text-xs font-extrabold uppercase tracking-wider text-sky-700">
            EDUCATOR RESOURCE CENTER
          </span>
          <h1 className="text-2xl font-extrabold text-slate-900 sm:text-3xl">
            Teacher Information & Classroom Guide
          </h1>
        </div>
        <button
          type="button"
          onClick={() => onNavigate('home')}
          className="rounded-xl bg-sky-600 px-5 py-2.5 text-base font-bold text-white hover:bg-sky-700"
        >
          Back to Student Home
        </button>
      </div>

      <div className="grid grid-cols-1 gap-6 md:grid-cols-2">
        <section className="rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm">
          <h2 className="mb-3 text-xl font-extrabold text-slate-900">
            How to Use This Website During Testing
          </h2>
          <ul className="space-y-2.5 text-base text-slate-700">
            <li>
              <strong>Chromebook & Google Classroom Ready:</strong> Post the direct link in Google Classroom. No student login, account, or personal information is required.
            </li>
            <li>
              <strong>Quiet Classroom Mode:</strong> There is no background music or auto-playing audio. All read-aloud buttons are student-initiated (recommend headphones).
            </li>
            <li>
              <strong>YouTube Filter Fallback:</strong> Every video step includes a built-in <em>Photo Slideshow Tour</em> button in case YouTube is restricted on student accounts.
            </li>
            <li>
              <strong>Local Progress Saving:</strong> Earned passport stamps and writing responses save automatically in the browser on the student’s Chromebook.
            </li>
          </ul>
        </section>

        <section className="rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm">
          <h2 className="mb-3 text-xl font-extrabold text-slate-900">
            Estimated Lesson Length (30–45 Minutes)
          </h2>
          <ul className="space-y-2 text-base text-slate-700">
            <li><strong>Explore:</strong> 3 minutes</li>
            <li><strong>Read & Listen (1st Grade Level):</strong> 7–10 minutes</li>
            <li><strong>Watch Video / Slideshow (Where Included):</strong> 3–5 minutes</li>
            <li><strong>5 Comprehension Questions:</strong> 5 minutes</li>
            <li><strong>Differentiated Writing:</strong> 5 minutes</li>
            <li><strong>Digital & Paper Passport Stamp:</strong> 2 minutes</li>
            <li><strong>Classroom Craft & Clean-Up:</strong> 10–15 minutes</li>
          </ul>
        </section>
      </div>

      <section className="rounded-3xl border-2 border-sky-200 bg-sky-50/60 p-6 shadow-sm">
        <div className="flex flex-wrap items-center justify-between gap-4">
          <div className="max-w-2xl">
            <h2 className="text-xl font-extrabold text-slate-900">
              Real-Life AI Photo Cache ({cachedPhotoCount} / {ALL_SCENE_IDS.length} Photos Saved)
            </h2>
            <p className="mt-1 text-base text-slate-700">
              Photos automatically generate as students visit each page and save permanently on this browser. You can also pre-load all {ALL_SCENE_IDS.length} photographs right now so every destination opens instantaneously!
            </p>
          </div>
          <div className="flex flex-wrap gap-3">
            <button
              type="button"
              disabled={preloadingPhotos}
              onClick={handlePreloadAllPhotos}
              className="rounded-xl bg-sky-600 px-5 py-2.5 text-base font-extrabold text-white shadow-sm hover:bg-sky-700 disabled:opacity-60"
            >
              {preloadingPhotos
                ? `Generating Photos (${cachedPhotoCount}/${ALL_SCENE_IDS.length})...`
                : 'Pre-Load All Real-Life Photos'}
            </button>
            <button
              type="button"
              onClick={async () => {
                await clearAllCachedPhotosFromDb();
                setCachedPhotoCount(0);
              }}
              className="rounded-xl border-2 border-slate-300 bg-white px-4 py-2.5 text-sm font-bold text-slate-700 hover:bg-slate-100"
            >
              Refresh Photo Cache
            </button>
          </div>
        </div>
      </section>

      <section className="rounded-3xl border-2 border-amber-200 bg-amber-50/60 p-6 shadow-sm">
        <div className="flex flex-wrap items-center justify-between gap-4">
          <div className="max-w-2xl">
            <h2 className="text-xl font-extrabold text-slate-900">
              Human Read-Aloud Storyteller Voice
            </h2>
            <p className="mt-1 text-base text-slate-700">
              All read-aloud buttons use a natural, warm human storyteller voice. Choose your preferred classroom reader below:
            </p>
          </div>
          <AudioButton
            {...audioProps}
            audioKey="teacher-voice-sample"
            text="Welcome, World Travelers! Let's explore wonderful holiday celebrations together around the globe!"
            label="Test Reader Voice"
          />
        </div>

        <div className="mt-4 grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-4">
          {HUMAN_READER_VOICES.map((v) => {
            const selected = readerVoice === v.id;
            return (
              <button
                key={v.id}
                type="button"
                onClick={() => {
                  stopAudio();
                  setReaderVoice(v.id);
                }}
                className={`rounded-2xl border-2 p-3.5 text-left transition ${
                  selected
                    ? 'border-amber-600 bg-white shadow-sm'
                    : 'border-slate-200 bg-white/70 hover:border-amber-400'
                }`}
              >
                <div className="flex items-center justify-between">
                  <span className="text-base font-extrabold text-slate-900">{v.label}</span>
                  {selected && (
                    <span className="rounded-full bg-amber-500 px-2 py-0.5 text-xs font-extrabold text-slate-950">
                      Active
                    </span>
                  )}
                </div>
                <p className="mt-1 text-xs font-medium text-slate-600">{v.desc}</p>
              </button>
            );
          })}
        </div>
      </section>

      <section className="rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm">
        <h2 className="mb-2 text-xl font-extrabold text-slate-900">
          Craft Materials & Printable Templates by Destination
        </h2>
        <p className="mb-5 text-base text-slate-600">
          All crafts use basic classroom supplies (paper, crayons, markers, scissors, glue) and match your Holidays Around the World packet.
        </p>

        <div className="grid grid-cols-1 gap-4 md:grid-cols-2">
          {DESTINATIONS.map((dest) => (
            <div
              key={dest.id}
              className="flex flex-col justify-between rounded-2xl border-2 border-slate-200 bg-slate-50 p-4"
            >
              <div>
                <div className="flex items-center justify-between gap-2">
                  <h3 className="text-lg font-extrabold text-slate-900">
                    {dest.name}: {dest.craft.title}
                  </h3>
                  <button
                    type="button"
                    onClick={() => printCraftTemplate(dest)}
                    className="rounded-xl bg-sky-600 px-3.5 py-2 text-sm font-bold text-white hover:bg-sky-700"
                  >
                    Print Template
                  </button>
                </div>
                <p className="mt-2 text-sm font-semibold text-slate-700">
                  <strong>Materials:</strong> {dest.craft.materials.join(', ')}
                </p>
              </div>
            </div>
          ))}
        </div>
      </section>

      <section className="rounded-3xl border-2 border-slate-200 bg-white p-6 shadow-sm">
        <h2 className="mb-4 text-xl font-extrabold text-slate-900">
          Comprehension Answer Keys (All 10 Destinations)
        </h2>
        <div className="grid grid-cols-1 gap-4 md:grid-cols-2">
          {DESTINATIONS.map((dest) => (
            <div key={dest.id} className="rounded-2xl border border-slate-200 bg-slate-50 p-4">
              <h3 className="text-lg font-extrabold text-slate-900">{dest.name}</h3>
              <ol className="mt-2 list-decimal space-y-1 pl-5 text-sm text-slate-700">
                {dest.questions.slice(0, 4).map((q, idx) => (
                  <li key={idx}>
                    <span className="font-semibold">{q.question}</span>{' '}
                    <strong className="text-emerald-800">
                      ({q.choices[q.answerIndex].text})
                    </strong>
                  </li>
                ))}
                <li>
                  <span className="font-semibold">Matching:</span>{' '}
                  <strong className="text-emerald-800">
                    {dest.questions[4].pairs.map((p) => `${p.left} = ${p.right}`).join('; ')}
                  </strong>
                </li>
              </ol>
            </div>
          ))}
        </div>
      </section>

      <section className="rounded-3xl border-2 border-rose-200 bg-rose-50/60 p-6 shadow-sm">
        <h2 className="text-xl font-extrabold text-rose-950">
          Reset Locally Saved Progress
        </h2>
        <p className="mt-1 text-base text-rose-900">
          Use this button between testing groups or school years to clear all saved passport stamps, quiz answers, and writing responses on this Chromebook.
        </p>

        {!confirmReset ? (
          <button
            type="button"
            onClick={() => {
              setConfirmReset(true);
              setResetDoneMsg('');
            }}
            className="mt-4 rounded-xl border-2 border-rose-600 bg-white px-5 py-2.5 text-base font-extrabold text-rose-700 hover:bg-rose-100"
          >
            Reset Student Progress on This Device
          </button>
        ) : (
          <div className="mt-4 flex flex-wrap items-center gap-3">
            <span className="text-base font-extrabold text-rose-950">
              Are you sure you want to clear all saved stamps and work on this browser?
            </span>
            <button
              type="button"
              onClick={() => {
                onResetAllProgress();
                setConfirmReset(false);
                setResetDoneMsg('All locally saved student progress has been cleared.');
              }}
              className="rounded-xl bg-rose-600 px-4 py-2 text-base font-bold text-white hover:bg-rose-700"
            >
              Yes, Clear All Progress
            </button>
            <button
              type="button"
              onClick={() => setConfirmReset(false)}
              className="rounded-xl border-2 border-slate-300 bg-white px-4 py-2 text-base font-bold text-slate-700"
            >
              Cancel
            </button>
          </div>
        )}

        {resetDoneMsg && (
          <p className="mt-3 rounded-xl bg-emerald-100 p-3 text-base font-bold text-emerald-950">
            {resetDoneMsg}
          </p>
        )}
      </section>
    </main>
  );
}

// ============================================================================
// 12. MAIN APPLICATION COMPONENT
// ============================================================================

const STORAGE_KEY = 'holiday_passport_adventure_v2';

export default function App() {
  const [view, setView] = useState('home'); // 'home' | 'lesson' | 'passport' | 'teacher'
  const [selectedId, setSelectedId] = useState('germany');
  const [activeStep, setActiveStep] = useState('explore');

  const [progress, setProgress] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      return saved ? JSON.parse(saved) : {};
    } catch {
      return {};
    }
  });

  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(progress));
    } catch {
      // Ignore storage quota issues on restricted devices
    }
  }, [progress]);

  // Human Read-Aloud Audio State
  const [readerVoice, setReaderVoice] = useState('Sulafat');
  const [speakingKey, setSpeakingKey] = useState(null);
  const [loadingAudioKey, setLoadingAudioKey] = useState(null);
  const [isPaused, setIsPaused] = useState(false);
  const audioRef = useRef(null);
  const audioCacheRef = useRef(new Map());
  const ttsRequestIdRef = useRef(0);

  const stopAudio = useCallback(() => {
    ttsRequestIdRef.current += 1;
    if (audioRef.current) {
      audioRef.current.pause();
      audioRef.current.currentTime = 0;
      audioRef.current = null;
    }
    if (typeof window !== 'undefined' && window.speechSynthesis) {
      window.speechSynthesis.cancel();
    }
    setSpeakingKey(null);
    setLoadingAudioKey(null);
    setIsPaused(false);
  }, []);

  useEffect(() => {
    return () => stopAudio();
  }, [stopAudio]);

  const speakWithBrowserFallback = (key, text) => {
    if (typeof window !== 'undefined' && 'speechSynthesis' in window) {
      const utterance = new SpeechSynthesisUtterance(text);
      const voices = window.speechSynthesis.getVoices();
      const preferred =
        voices.find((v) => /Natural|Aria|Jenny|Samantha|Ava|Google US English/i.test(v.name)) ||
        voices.find((v) => v.lang.startsWith('en'));
      if (preferred) utterance.voice = preferred;
      utterance.rate = 0.94;
      utterance.pitch = 1.02;
      utterance.onend = () => {
        setSpeakingKey(null);
        setIsPaused(false);
      };
      utterance.onerror = () => {
        setSpeakingKey(null);
        setIsPaused(false);
      };
      setSpeakingKey(key);
      setIsPaused(false);
      window.speechSynthesis.speak(utterance);
    }
  };

  const handleSpeak = async (key, text) => {
    if (speakingKey === key) {
      if (audioRef.current) {
        if (audioRef.current.paused) {
          audioRef.current.play().catch(() => {});
          setIsPaused(false);
        } else {
          audioRef.current.pause();
          setIsPaused(true);
        }
        return;
      }
      if (typeof window !== 'undefined' && window.speechSynthesis) {
        if (isPaused) {
          window.speechSynthesis.resume();
          setIsPaused(false);
        } else {
          window.speechSynthesis.pause();
          setIsPaused(true);
        }
        return;
      }
    }

    stopAudio();
    const requestId = ttsRequestIdRef.current;
    const cacheKey = `${readerVoice}::${text}`;

    const playWavUrl = async (wavUrl) => {
      if (ttsRequestIdRef.current !== requestId) return;
      const audio = new Audio(wavUrl);
      audioRef.current = audio;
      audio.onended = () => {
        if (audioRef.current === audio) {
          audioRef.current = null;
          setSpeakingKey(null);
          setIsPaused(false);
        }
      };
      audio.onerror = () => {
        if (audioRef.current === audio) {
          audioRef.current = null;
          setSpeakingKey(null);
          setIsPaused(false);
        }
      };
      setLoadingAudioKey(null);
      setSpeakingKey(key);
      setIsPaused(false);
      try {
        await audio.play();
      } catch {
        speakWithBrowserFallback(key, text);
      }
    };

    const cachedUrl = audioCacheRef.current.get(cacheKey);
    if (cachedUrl) {
      await playWavUrl(cachedUrl);
      return;
    }

    setLoadingAudioKey(key);
    const generatedUrl = await generateHumanReaderAudioUrl(text, readerVoice);
    if (ttsRequestIdRef.current !== requestId) return;

    if (generatedUrl) {
      audioCacheRef.current.set(cacheKey, generatedUrl);
      await playWavUrl(generatedUrl);
    } else {
      setLoadingAudioKey(null);
      speakWithBrowserFallback(key, text);
    }
  };

  const handleReplay = (key, text) => {
    if (speakingKey === key && audioRef.current) {
      audioRef.current.currentTime = 0;
      audioRef.current.play().catch(() => {});
      setIsPaused(false);
      return;
    }
    stopAudio();
    setTimeout(() => handleSpeak(key, text), 40);
  };

  const updateDestProgress = (destId, updater) => {
    setProgress((prev) => {
      const current = prev[destId] || {
        explored: false,
        readSections: [],
        watched: false,
        answers: {},
        matchingSolved: false,
        writing1: '',
        writing2: '',
        stamped: false,
        stampedDate: '',
        craftDone: false,
        cleanupDone: false,
      };
      return {
        ...prev,
        [destId]: updater(current),
      };
    });
  };

  const openDestination = (destId) => {
    stopAudio();
    setSelectedId(destId);
    setActiveStep('explore');
    updateDestProgress(destId, (c) => ({ ...c, explored: true }));
    setView('lesson');
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  const navigateView = (nextView) => {
    stopAudio();
    setView(nextView);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  const resetAllProgress = () => {
    setProgress({});
    try {
      localStorage.removeItem(STORAGE_KEY);
    } catch {
      // ignore
    }
  };

  const stampedCount = DESTINATIONS.filter((d) => progress[d.id]?.stamped).length;
  const activeDest = DESTINATIONS.find((d) => d.id === selectedId) || DESTINATIONS[0];
  const destProg = progress[activeDest.id] || {
    explored: false,
    readSections: [],
    watched: false,
    answers: {},
    matchingSolved: false,
    writing1: '',
    writing2: '',
    stamped: false,
    stampedDate: '',
    craftDone: false,
    cleanupDone: false,
  };

  const audioProps = {
    speakingKey,
    loadingAudioKey,
    isPaused,
    onSpeak: handleSpeak,
    onReplay: handleReplay,
  };

  return (
    <div className="min-h-screen bg-[#F8FAFC] font-sans text-slate-900 antialiased">
      <TopNavBar
        view={view}
        stampedCount={stampedCount}
        onNavigate={navigateView}
      />
      {view === 'home' && (
        <HomeView
          progress={progress}
          audioProps={audioProps}
          onOpenDestination={openDestination}
        />
      )}
      {view === 'lesson' && (
        <LessonView
          activeDest={activeDest}
          destProg={destProg}
          activeStep={activeStep}
          setActiveStep={setActiveStep}
          stopAudio={stopAudio}
          updateDestProgress={updateDestProgress}
          audioProps={audioProps}
          onNavigate={navigateView}
        />
      )}
      {view === 'passport' && (
        <PassportView
          progress={progress}
          stampedCount={stampedCount}
          onNavigate={navigateView}
          onOpenDestination={openDestination}
        />
      )}
      {view === 'teacher' && (
        <TeacherView
          readerVoice={readerVoice}
          setReaderVoice={setReaderVoice}
          stopAudio={stopAudio}
          audioProps={audioProps}
          onResetAllProgress={resetAllProgress}
          onNavigate={navigateView}
        />
      )}
    </div>
  );
}
