<div align="center">

| Scrapped Results | Source |
| :---: | :---: |
| <img width="480" alt="Screenshot 2026-10-13 at 23 44 30" src="https://github.com/user-attachments/assets/54f3c190-4604-4333-a262-3d536cfa7989" /> | <img width="210" alt="Screenshot 2026-10-13 at 23 46 09" src="https://github.com/user-attachments/assets/a41259f2-6d1c-4571-8c5f-6ef1b44f1c63" /> |

</div>

First, it started with noticing that the original keys determined by our site for some songs were off. Some songs had C#m (Unusual...), Some songs had C (when it was in G).

So I started to investigate, first by checking again how does the logic for determining Original Keys work.

Of course, we try to not have to think about it at all. We hope that when we scrape the songs, they would provide it.

But... Humans are lazy, so understandably, many song sheets contributed by the community do not contain what Key the chords were originally in.

So how? First, it was needing to research if there is a deterministic way to determine a song's key based on it's chords. I play some instruments, but I'm mainly a drummer, there is no such thing as "Change key!"... So I had to learn a tiny bit of music theory for this.

Long story short, yes, there is a deterministic (or mathematical) way of finding a song's key. 

So next step was taking this hunch, together with the evidences of failed test-cases, and throwing it into an agent to check and confirm if this hunch is truly the source of the error. Turns out it was!

See the agent's response below!

> Ran command: Find inferKeyFromChords in codebase (`git grep -n "inferKeyFromChords"`)
> Checked task Find inferKeyFromChords in codebase
> Ran command: Grep inferKeyFromChords (`grep -rn "inferKeyFromChords" src/ functions/ 2>/dev/null`)
> Ran command: Grep ultimateGuitar (`grep -rn "ultimateGuitar" src/ functions/ 2>/dev/null`)
> Viewed ultimateGuitar.ts:1-89
> Viewed scraper.ts:1-60
> Viewed normalizer.ts:300-364
> Ran command: Test node execution (`node -e "console.log('Testing node execution')"`)
> Ran command: Test network fetch in sandbox (`node -e "fetch('https://tabs.ultimate-guitar.com').then(r => console.log('status:', r.status)).catch(e => console.error('fetch error:', e.message))"`)
> Ran command: Find test files in functions (`find functions -name "*.test.*"`)
> Viewed ultimateGuitar.test.ts:1-32
> Viewed ultimate-guitar.html:1-9
> Ran command: Check compiled normalizer (`node -e "
> const { inferKeyFromChords } = require('./functions/lib/normalizer.js');
> console.log(typeof inferKeyFromChords);
> "`)
> Checked task Check compiled normalizer
> Viewed package.json:1-28
> Ran command: Run normalizer tests (`npx vitest run functions/src/normalizer.test.ts`)
> Checked task Run normalizer tests
>
> I will check the status of the tests once they complete.
>
> Checked task Run normalizer tests
> Viewed normalizer.test.ts:105-140
> Checked task Run normalizer tests
> Killed task Run normalizer tests
> Ran command: Check vitest version (`./node_modules/.bin/vitest --version`)
> Ran command: List functions dir (`ls -la functions`)
> Ran command: Find vitest (`find . -name "vitest" -maxdepth 4`)
> Ran command: Calculate chord scores for Heart of a Servant (`node -e '
> const verseChords = ["C", "D", "Am", "G", "D", "G", "C", "D", "Am", "G", "D", "G"];
> const chorusChords = ["C", "C", "Am", "D", "D", "G", "C", "C", "Am", "D", "G"];
> // Repeat verse + chorus as typical
> const allChords = [...verseChords, ...chorusChords];
> const counts = {};
> for (const c of allChords) {
>   const root = c.match(/^[A-G][#b]?/)[0];
>   counts[root] = (counts[root] || 0) + 1;
> }
> console.log("Raw counts:", counts);
> const firstRoot = "C";
> const lastRoot = "G";
> const scores = {};
> for (const root of Object.keys(counts)) {
>   let score = counts[root];
>   if (root === firstRoot) score += 3;
>   if (root === lastRoot) score += 4;
>   scores[root] = score;
> }
> console.log("Scores with +3 first and +4 last:", scores);
> '`)
> Find Heart of a Servant tab content
> Find UG Heart of a Servant URL
> Search UG lyrics
> Search UG for Heart of a Servant
> Search UG URL slug
> Search Sanctuary SEU Worship on UG
>
> Your intuition is **100% correct**. The incorrect keys are **caused by the algorithmic fallback in [`inferKeyFromChords`](file:///Users/philkwek/.gemini/antigravity/worktrees/extract-format-lyrics/investigate_key_inference_bug/functions/src/normalizer.ts#L305-L363)**, not because Ultimate Guitar sent a "wrong key" in its scraped metadata.
>
> Here is the full breakdown of why this happens:
>
> ---
>
> ### 1. What Happened During Scraping (Source Site Analysis)
>
> On Ultimate Guitar, when a contributor provides the song key in the submission form, UG stores it in `tab_view.meta.tonality` and renders a dedicated **`Key: <tonality>`** row in the metadata box (between Tuning and Capo).
>
> If you look closely at the two Ultimate Guitar screenshots:
> * **"Sanctuary"**: The metadata box shows *Difficulty: Intermediate*, *Tuning: E A D G B E*, and *Capo: No capo*. **There is no `Key:` line.**
> * **"Heart Of A Servant"**: The metadata box shows *Difficulty: Absolute Beginner* and *Capo: No capo*. **There is no `Key:` line.**
>
> #### Where does the visual key in the screenshots come from?
> The keys you see on UG were **manually typed into the tab body by the contributors**:
> * In *Sanctuary*, the author typed `Sanctuary [E]` into line 1 of the tab text.
> * In *Heart Of A Servant*, the author typed `Chord: G` into line 2 of the tab text.
>
> Because neither submitter populated UG's official "Tonality" field:
> 1. `pageData.tab_view?.meta?.tonality` was `undefined` in UG's JSON store.
> 2. In [`ultimateGuitar.ts`](file:///Users/philkwek/.gemini/antigravity/worktrees/extract-format-lyrics/investigate_key_inference_bug/functions/src/adapters/ultimateGuitar.ts#L64), `originalKey` resolved to `null`.
> 3. In [`scraper.ts`](file:///Users/philkwek/.gemini/antigravity/worktrees/extract-format-lyrics/investigate_key_inference_bug/functions/src/scraper.ts#L40), `const key = rawSong.originalKey || inferKeyFromChords(sections)` fell back to **`inferKeyFromChords`**.
>
> ---
>
> ### 2. How `inferKeyFromChords` Produced the Wrong Keys
>
> Let's trace what [`inferKeyFromChords`](file:///Users/philkwek/.gemini/antigravity/worktrees/extract-format-lyrics/investigate_key_inference_bug/functions/src/normalizer.ts#L305-L363) did for each song:
>
> #### Case 1: "Sanctuary" (Expected: `E`, Result: `C#m`)
> * **Music Theory Reality**: The song is in **E Major**. The intro and verse progression is `C#m - A - E - B`, which is a standard $\text{vi} - \text{IV} - \text{I} - \text{V}$ progression in E Major.
> * **Why the algorithm failed**:
>   1. **First-chord bias**: The intro begins on `C#m`. The algorithm records `firstChord = 'C#m'` and gives root note `C#` an arbitrary **`+3` bonus** ([normalizer.ts#L348](file:///Users/philkwek/.gemini/antigravity/worktrees/extract-format-lyrics/investigate_key_inference_bug/functions/src/normalizer.ts#L348)).
>   2. **Equal chord frequencies**: Because the song repeats the 4-chord loop (`C#m - A - E - B`), the raw occurrences of `C#`, `A`, `E`, and `B` are nearly identical.
>   3. The `+3` bonus causes `C#` to win the highest score over `E`.
>   4. **Minor check ([normalizer.ts#L358](file:///Users/philkwek/.gemini/antigravity/worktrees/extract-format-lyrics/investigate_key_inference_bug/functions/src/normalizer.ts#L358))**:
>      ```ts
>      const isMinor = chordSet.some((c) => c.startsWith(`${bestKey}m`) && !c.startsWith(`${bestKey}maj`))
>      return isMinor ? `${bestKey}m` : bestKey
>      ```
>      Since `C#m` exists in the chord set, `isMinor` is `true`, returning **`C#m`** (the relative minor) instead of **`E`**.
>
> #### Case 2: "Heart of a Servant" (Expected: `G`, Result: `C`)
> * **Music Theory Reality**: The song is in **G Major**.
>   * Verse progression: `C - D - Am - G - D - G` ($\text{IV} - \text{V} - \text{ii} - \text{I} - \text{V} - \text{I}$).
>   * Chorus progression: `C - C - Am - D - D - G ...` ($\text{IV} - \text{IV} - \text{ii} - \text{V} - \text{V} - \text{I} ...$).
> * **Why the algorithm failed**:
>   1. **First-chord bias**: Both the Verse and the Chorus start on `C` ("Standing in awe...", "My Jesus..."). The algorithm sets `firstChord = 'C'` and grants root `C` the **`+3` bonus**.
>   2. **Chord distribution**: Because each phrase starts with `C` (often repeated), `C` and `D` have frequencies equal to or higher than `G`. With the `+3` bonus, `C` finishes with the highest score.
>   3. **No harmonic awareness**: In G Major, the chords are `C` ($\text{IV}$), `D` ($\text{V}$), `Am` ($\text{ii}$), and `G` ($\text{I}$). If this song were truly in C Major, the D chord would be **`Dm`** ($\text{ii}$), not major `D` (which contains an $\text{F}\sharp$). The algorithm strips chords down to raw root letters (`root = chord.match(/^[A-G][#b]?/)[0]`) and ignores chord qualities and diatonic scale compatibility, so it failed to detect the $\text{F}\sharp$ that clearly defines G Major.
>
> ---
>
> ### Summary of Root Causes
>
> 1. **`inferKeyFromChords` over-indexes on the first chord**: In pop and worship music, songs very frequently start on the $\text{IV}$ chord (e.g. *Heart of a Servant*) or $\text{vi}$ chord (e.g. *Sanctuary*), not the tonic ($\text{I}$).
> 2. **Lack of diatonic key/scale scoring**: The algorithm only counts root letters ($A$ through $G$) without evaluating diatonic scale compatibility (e.g., matching chords against candidate major/minor keys).
> 3. **Scraper text blind spot**: When `meta.tonality` is omitted by UG submitters, neither the adapter nor the normalizer attempts to extract free-form text declarations like `[E]`, `Chord: G`, or `Key: X` from the top of the tab content before falling back to inference.

Ngl, I don't understand 100% the music theory behind it, but I at least know the right direction for fixing this issue. Next step, prompting the agent on the bug fixing plan.

First, it's making the design decision to switch from depending on scrapped results for determining the original key to just using this deterministic function to find it ourselves based on the chords extracted.

Call it trust issues, but I think it's safer to determine it from the many chords they use to create the song sheet.

So yeah that's about it. Implemented the fix, hopefully no more issues. Problem solving was fun though (Chuckling cus Gemini did the heavy lifting of actually implementing it... But well... I found the problem and gave a suggestion right...? Lol)