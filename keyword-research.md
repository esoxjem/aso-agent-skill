# Keyword Research Deep Dive

This reference provides detailed keyword research strategies for App Store Optimization.

## Keyword Research Framework

### Phase 1: Discovery

#### Brainstorming Sources

1. **Core Functionality**
   - What does your app do?
   - What problems does it solve?
   - What actions can users take?

2. **User Language**
   - How do users describe the problem?
   - What terms do they use in reviews?
   - What questions do they ask in support?

3. **Category Terms**
   - Standard category terminology
   - Industry-specific jargon
   - Trending phrases in your space

4. **Competitor Analysis**
   - Competitor app names
   - Terms in competitor titles/subtitles
   - Keywords from competitor reviews

#### Discovery Exercise

For a fitness app, brainstorm across these dimensions:

```
ACTIONS: workout, exercise, train, stretch, run
GOALS: lose weight, build muscle, get fit, stay healthy
SPECIFICS: HIIT, yoga, pilates, strength training, cardio
CONTEXTS: home workout, gym workout, no equipment, 7 minutes
AUDIENCES: beginners, women, seniors, busy professionals
```

### Phase 2: Expansion

#### Long-Tail Keyword Strategy

Long-tail keywords are longer, more specific phrases with:
- Lower search volume
- Lower competition
- Higher conversion rates

**Expansion Techniques:**

1. **Add Modifiers**
   ```
   Base: workout
   + Audience: workout for beginners
   + Duration: 10 minute workout
   + Location: home workout
   + Equipment: no equipment workout
   ```

2. **Question Format**
   ```
   Base: budget app
   Question: how to track expenses
   Question: how to save money
   Question: how to make a budget
   ```

3. **Problem-Solution**
   ```
   Problem: can't sleep
   Solution: sleep sounds, white noise, meditation for sleep
   ```

### Phase 3: Validation

#### Keyword Scoring Matrix

Rate each keyword 1-5 on these dimensions:

| Keyword | Relevance | Volume | Competition | Intent Match | Total |
|---------|-----------|--------|-------------|--------------|-------|
| Example | 5 | 3 | 4 | 5 | 17 |

**Scoring Guide:**

- **Relevance (1-5)**: How accurately does this describe your app?
- **Volume (1-5)**: How many people search for this? (requires tools)
- **Competition (1-5)**: How easy to rank? 5 = easy, 1 = very hard
- **Intent Match (1-5)**: Will searchers want YOUR app specifically?

#### Volume Estimation Without Tools

If you don't have ASO tools, estimate volume by:

1. **App Store Suggest**: Type keyword, see suggestions
2. **Competitor Rankings**: Popular apps rank for high-volume terms
3. **Google Trends**: General interest indicator
4. **Common Sense**: Generic terms > specific terms

### Phase 4: Organization

#### Keyword Tiers

Organize keywords into tiers:

**Tier 1: Must-Have (Primary)**
- Highest relevance
- Core app functionality
- Used in title

**Tier 2: Important (Secondary)**
- High relevance
- Key features
- Used in subtitle/short description

**Tier 3: Supporting (Tertiary)**
- Moderate relevance
- Related terms
- Used in keyword field/description

**Tier 4: Experimental**
- Lower volume or higher competition
- Worth testing
- Rotate in/out

#### Example Tier Organization

For a meditation app:

```
TIER 1 (Title): meditation, mindfulness
TIER 2 (Subtitle): sleep, calm, relax, stress
TIER 3 (Keywords): anxiety, breathing, guided, daily, peace
TIER 4 (Test): mental health, wellness, focus, concentration
```

## Platform-Specific Strategies

### Apple App Store Keywords

**The 100-Character Challenge**

You have exactly 100 characters. Every character counts.

**Optimization Rules:**

1. **No spaces after commas**: `sleep,calm,relax` not `sleep, calm, relax`
2. **No duplicates**: Words in title/subtitle are auto-indexed
3. **Singular only**: Apple indexes both singular and plural
4. **No app or your brand**: Already indexed from app name
5. **No category name**: Already associated with your app

**Keyword Field Template:**

```
[feature1],[feature2],[long phrase],[synonym1],[related term],[competitor alt]
```

**Character Counting Strategy:**

```
Target Keywords:
- meditation (10)
- sleep (5)
- calm (4)
- relax (5)
- anxiety (7)
- breathing (9)
- mindfulness (11)
- stress relief (13)
- guided meditation (17)
- daily (5)

Total with commas: 10+5+4+5+7+9+11+13+17+5 + 9 commas = 95 characters

Final: meditation,sleep,calm,relax,anxiety,breathing,mindfulness,stress relief,guided meditation,daily
```

### Google Play Keywords

**Keyword Density Guidelines:**

Google Play indexes your full description, but keyword stuffing hurts rankings.

**Recommended Density:**
- Primary keyword: 3-5 times in full description
- Secondary keywords: 2-3 times each
- Total keyword mentions: ~1 per 250 characters

**Natural Integration Example:**

```
BAD (Stuffing):
"The best meditation app for meditation. Our meditation features include guided meditation, sleep meditation, and morning meditation. Download our meditation app today!"

GOOD (Natural):
"Find peace with guided sessions designed for real life. Whether you need help falling asleep, managing stress at work, or starting your morning mindfully, we have you covered. Join millions who've made meditation a daily habit."
```

## Keyword Research Tools

### Free Options

1. **App Store Search Suggest**
   - Type partial keywords
   - Note autocomplete suggestions
   - These represent actual search volume

2. **Google Trends**
   - Compare relative interest
   - Identify seasonal patterns
   - Discover rising terms

3. **Competitor App Reviews**
   - Mine language users actually use
   - Find feature requests (unmet keywords)
   - Identify pain points

### Paid Tools

1. **AppTweak** - Comprehensive ASO suite
2. **Sensor Tower** - Market intelligence + ASO
3. **App Annie (data.ai)** - Market data + keywords
4. **Mobile Action** - ASO + competitor analysis
5. **ASOdesk** - Keyword tracking + optimization

## Keyword Maintenance

### Weekly Tasks
- Monitor ranking changes for tracked keywords
- Check competitor keyword changes
- Review new app reviews for language patterns

### Monthly Tasks
- Analyze keyword performance data
- Identify underperforming keywords to replace
- Research trending terms in your category

### Quarterly Tasks
- Full keyword audit
- Competitive landscape review
- Localization keyword research
- Strategic keyword tier reorganization

## Keyword Research Output Template

Use this template to document keyword research:

```markdown
# Keyword Research: [App Name]

## Date: [Date]
## Platform: [iOS/Android/Both]

### Primary Keywords (Title)
1. [keyword] - Rationale: [why]
2. [keyword] - Rationale: [why]

### Secondary Keywords (Subtitle/Short Desc)
1. [keyword]
2. [keyword]
3. [keyword]

### Tertiary Keywords (Keyword Field/Description)
[Full comma-separated list]

### Keywords to Test
1. [keyword] - Hypothesis: [expected outcome]
2. [keyword] - Hypothesis: [expected outcome]

### Rejected Keywords
1. [keyword] - Reason: [why excluded]

### Competitive Gaps
[Keywords competitors miss that you can target]

### Next Review Date: [Date]
```
