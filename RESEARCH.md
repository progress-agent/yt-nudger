# YouTube Algorithm Nudger — Research Document

## Concept

Automation to log into Mum's YouTube account overnight (with consent) and watch quality content — concerts, music documentaries, spiritual lectures, 60s/70s material — to shift her TV algorithm away from clickbait political content and AI-narrated slop.

## Research Questions

### 1. Feasibility — Can YouTube watch history be programmatically influenced?

**Options:**
- **YouTube Data API v3**: Limited scope. Provides read access to subscriptions, playlists, history (with OAuth). No direct "watch video" endpoint.
- **YouTube Player API**: Embeddable player with JS events, but doesn't count as "watch" for algorithm without user interaction.
- **Headless browser automation** (Puppeteer/Playwright): Most viable. Can navigate YouTube, click videos, simulate watch time.

**Preliminary finding:** Browser automation is the only realistic path. API alone cannot influence watch history.

### 2. Detection risk — Does YouTube detect/penalise automated viewing?

**Concerns:**
- YouTube has sophisticated bot detection (rate limiting, behavioral analysis, CAPTCHA)
- Unusual patterns (watching 8 hours overnight, no pauses, precise timestamps) are flags
- Account suspension risk for Terms of Service violations

**Mitigation strategies to research:**
- Human-like watch patterns (variable watch duration, pauses, scroll behavior)
- Residential proxy/VPN to avoid IP blocks
- Gradual ramp-up (don't go from 0 to 8 hours overnight)
- Randomized schedules (not exactly midnight every night)

### 3. Effectiveness — How much watch time shifts recommendations?

**Unknowns:**
- What percentage of recommendations come from watch history vs. trending/subscriptions?
- How quickly does the algorithm adapt? (hours? days? weeks?)
- Does watch time weight vary by content type?

**Hypothesis:** Consistent overnight watching (4-6 hours) of targeted content for 2-4 weeks should noticeably shift recommendations, but this needs testing.

### 4. Implementation approaches

| Approach | Pros | Cons |
|----------|------|------|
| Headless Chrome (Puppeteer) | Full control, can simulate human behavior | Resource intensive, detection risk |
| Playwright | Better stealth, cross-browser | Still resource intensive |
| Android emulator + automation | Mimics TV environment exactly | Complex setup, hardware requirements |
| YouTube TV API (if exists) | Official channel | Likely doesn't exist for this use case |

### 5. Content curation

**Challenge:** Building a "quality" playlist that will actually shift the algorithm.

**Approach:**
- Curate specific channels/playlists: BBC concerts, Classic Albums documentaries, 60s/70s music uploads
- Spiritual/philosophy content: Ram Dass, Alan Watts, Thich Nhat Hanh (if that's the vibe)
- Avoid: Anything with inflammatory titles, AI-narrated content, political commentary

**Tools needed:**
- Playlist builder
- Content rating/tagging system
- Rotation to avoid repetition

## Initial Recommendation

**Status: RESEARCH PHASE — Do not build yet**

**Blockers before building:**
1. Test headless browser approach on a dummy account for 1 week to verify:
   - Can we watch videos without triggering CAPTCHA?
   - Does watch history actually record?
   - Do recommendations shift?
2. Assess Mum's comfort level with account automation (legal/ethical consent)
3. Evaluate risk tolerance (account suspension is possible)

**Alternative approaches to consider:**
1. **Manual playlist curation**: Create playlists for Mum to watch, encourage her to use them
2. **YouTube Premium + supervised account**: Less relevant for adult accounts
3. **Third-party YouTube clients**: NewPipe, etc. (but these don't affect main account algorithm)
4. **Smart TV app replacement**: Custom launcher that filters recommendations (complex)

## Next Steps

- [ ] Create test account and run 1-week Puppeteer experiment
- [ ] Document detection triggers and evasion techniques
- [ ] Build recommendation-shift measurement tool
- [ ] Discuss with Jordan: risk tolerance and Mum's consent

## Resources

- YouTube Terms of Service: https://www.youtube.com/t/terms
- Puppeteer stealth plugins: puppeteer-extra-plugin-stealth
- Playwright vs Puppeteer for automation: https://playwright.dev/
- Academic paper: "Understanding YouTube's Recommendation Algorithm" (if available)
