# International ASO & Localization

This reference covers strategies for optimizing app store listings across multiple markets.

## Why Localization Matters

- App Store available in 175+ countries
- Google Play available in 190+ countries
- 72% of users prefer apps in their language
- Localized apps see 128% more downloads on average
- Competition is often lower in non-English markets

## Localization vs. Translation

**Translation:** Converting text from one language to another.

**Localization:** Adapting the entire experience for a specific market, including:
- Language and terminology
- Cultural references
- Visual elements
- Keywords and search behavior
- Currency and pricing
- Date/time formats
- Legal requirements

## Market Prioritization

### Tier 1: High Priority Markets

**By App Store Revenue:**
1. United States
2. China (iOS only - requires special setup)
3. Japan
4. United Kingdom
5. Germany

**By Google Play Revenue:**
1. United States
2. Japan
3. South Korea
4. Germany
5. United Kingdom

### Market Evaluation Framework

Score each market:

| Factor | Weight | Score (1-5) |
|--------|--------|-------------|
| Market size | 25% | [Score] |
| Competition level | 20% | [Score] |
| Language accessibility | 20% | [Score] |
| Cultural fit | 15% | [Score] |
| Payment infrastructure | 10% | [Score] |
| Legal complexity | 10% | [Score] |

### Priority Matrix

```
                HIGH POTENTIAL
                     |
   Quick Wins        |      Major Opportunities
   (Low effort,      |      (High effort,
    Good return)     |       Great return)
                     |
LOW EFFORT ──────────┼─────────── HIGH EFFORT
                     |
   Avoid             |      Long-term Bets
   (Low effort,      |      (High effort,
    Low return)      |       Uncertain return)
                     |
                LOW POTENTIAL
```

## Keyword Localization

### The Challenge

Keywords don't translate directly. Consider:

| English | German (Direct) | German (Actual Search) |
|---------|-----------------|------------------------|
| "budget app" | "Budget-App" | "Haushaltsbuch" |
| "to-do list" | "Zu-Tun-Liste" | "Aufgabenliste" |
| "photo editor" | "Foto-Editor" | "Bildbearbeitung" |

### Localization Research Process

**Step 1: Market Research**
- What terms do locals actually use?
- Are there cultural alternatives?
- What do local competitors use?

**Step 2: Local Expert Review**
- Native speaker validation
- Cultural appropriateness check
- Competitor term comparison

**Step 3: Search Volume Validation**
- Use local app store suggestions
- Check local search trends
- Validate with ASO tools

### Keyword Research by Market

**Japan:**
- Mix of Kanji, Hiragana, Katakana, and English
- English loanwords common for tech terms
- Research both Japanese and Romanized versions

**Germany:**
- Long compound words (limit: 30 chars is tough)
- Formal vs. informal distinctions
- Strong preference for German terms

**France:**
- French alternatives often preferred over English
- Accented characters important
- Formal tone expected

**Brazil:**
- Portuguese (different from Portugal)
- Informal, friendly tone works
- Local slang can be effective

**China:**
- Simplified Chinese characters
- Pinyin considerations
- Cultural sensitivities critical

## Metadata Localization

### Title Localization Strategy

**Option 1: Localize Everything**
```
EN: Calm - Sleep & Meditation
DE: Calm - Schlaf & Meditation
JA: Calm - 睡眠＆瞑想
```

**Option 2: Keep Brand, Localize Descriptor**
```
EN: Spotify - Music and Podcasts
DE: Spotify - Musik und Podcasts
JA: Spotify - 音楽とポッドキャスト
```

**Option 3: Full Local Brand (rare)**
Only when brand doesn't translate or has negative connotations.

### Description Localization

**Don't Just Translate:**
1. Research local competitors' descriptions
2. Adapt value propositions to local priorities
3. Use culturally relevant examples
4. Adjust social proof (local press, local user counts)

**Description Adaptation Checklist:**
- [ ] Cultural references updated
- [ ] Units converted (miles → km)
- [ ] Currency localized
- [ ] Local social proof added
- [ ] Compliance text added (GDPR, etc.)
- [ ] Contact info localized

## Visual Asset Localization

### Screenshot Localization

**Text in Screenshots:**
- Must be translated
- May need font adjustments
- Text length varies (German is ~30% longer than English)

**Device Frames:**
- Use locally popular devices
- iPhone for iOS, Samsung for Android in most markets

**Content Considerations:**

| Region | Visual Preferences |
|--------|-------------------|
| Western | Individual users, direct eye contact |
| Asian | Groups, indirect presentation |
| Middle East | Modest dress, no alcohol |
| LATAM | Family-oriented, warm colors |

**UI Screenshots:**
- Show localized UI
- Use local formats (dates, numbers)
- Display local currency in premium features

### Icon Localization

Usually NOT recommended unless:
- Current icon has cultural issues
- Text in icon needs translation
- Local regulations require changes

## App Store Localization Setup

### Apple App Store

**Available Localizations:** 40 languages

**Primary Language:** Default shown if no localization exists

**Localization Coverage:**
- App name
- Subtitle
- Description
- Keywords (100 chars per locale)
- What's New
- Promotional text
- Screenshots
- App preview videos

**Setup in App Store Connect:**
1. Go to App Information
2. Select "Localizable Information"
3. Add languages
4. Input localized metadata

### Google Play Store

**Available Languages:** 75+ languages

**Default Language:** Fallback when no localization exists

**Localization Coverage:**
- Title
- Short description
- Full description
- Screenshots
- Video (YouTube links)
- Feature graphic

**Custom Store Listings:**
- Country-specific listings
- Can show different content per country
- Useful for regional promotions

**Setup in Play Console:**
1. Go to Store Presence > Store Listing
2. Click "Manage Translation"
3. Add languages
4. Input localized metadata

## Localization Workflow

### Phase 1: Preparation

1. **Choose target markets** using prioritization framework
2. **Extract all text** to be localized
3. **Provide context** for translators (screenshots, explanations)
4. **Create glossary** of key terms with preferred translations

### Phase 2: Translation

**Option A: Professional Translation**
- Highest quality
- Most expensive
- Use for top markets

**Option B: Crowdsourced Translation**
- Good for broad coverage
- Variable quality
- Needs review

**Option C: Machine Translation + Review**
- Fastest
- Lowest initial cost
- ALWAYS needs human review

### Phase 3: Review

1. **Native speaker review** for fluency
2. **ASO expert review** for keyword effectiveness
3. **Cultural review** for appropriateness
4. **Technical review** for character limits

### Phase 4: Implementation

1. **Upload to stores**
2. **QA check** all fields
3. **Screenshot verification**
4. **Submit for review**

### Phase 5: Optimization

1. **Monitor performance** by locale
2. **A/B test** localized variants
3. **Iterate based on data**

## Localization Quality Checklist

```
METADATA
- [ ] Title within character limit
- [ ] Keywords researched locally (not just translated)
- [ ] Description sounds natural to native speakers
- [ ] No machine translation artifacts
- [ ] Cultural references appropriate

VISUAL ASSETS
- [ ] Screenshot text translated
- [ ] Text fits within design
- [ ] Font supports local characters
- [ ] UI shows local formats
- [ ] No culturally inappropriate images

TECHNICAL
- [ ] Character encoding correct (UTF-8)
- [ ] RTL layout for Arabic/Hebrew
- [ ] Dates in local format
- [ ] Currency symbols correct
- [ ] Special characters display properly

COMPLIANCE
- [ ] Privacy policy in local language
- [ ] GDPR compliance (EU)
- [ ] Age rating appropriate
- [ ] Local regulations met
```

## Common Localization Mistakes

1. **Direct Translation of Keywords**
   Keywords don't translate—research local search behavior.

2. **Ignoring Character Limits**
   German, Finnish, and other languages are longer than English.

3. **Using Generic Translation Services**
   App store metadata needs ASO expertise, not just language skills.

4. **One Screenshot Set for All**
   Localized screenshots significantly boost conversion.

5. **Forgetting Legal Requirements**
   GDPR, CCPA, local privacy laws vary by region.

6. **Neglecting Cultural Context**
   Colors, imagery, and tone have different meanings globally.

## Market-Specific Notes

### Japan
- Quality expectations extremely high
- Detailed feature descriptions valued
- Cute mascots work well
- Payment via carrier billing common

### Germany
- Privacy very important
- Detailed, professional tone
- Skeptical of hype
- GDPR compliance essential

### Brazil
- Informal, friendly tone
- Strong Android market
- Price sensitivity high
- Local payment methods important

### China (iOS)
- Requires ICP license
- Different app review standards
- No Google services reference
- Local social proof critical

### South Korea
- Highly competitive market
- Design aesthetic important
- Local partnerships valuable
- Samsung device optimization
