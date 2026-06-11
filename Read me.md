# משימה ל-Claude Code: הלבשת Design System של מגדל על פרוטוטייפ החיתום

## המטרה בשורה אחת
לקחת את `ui-lior-ariel.html` ולייצר ממנו **עותק חדש** באותה תיקייה, זהה לחלוטין בפונקציונליות וב-UX, שבו ה-UI הוויזואלי הוחלף ל-Design System של מגדל. אסור לשנות שום התנהגות, שום מיקום, שום אינטראקציה. רק ה-skin.

---

## מה יש בתיקייה הזו (הקלט שלך)

1. `ui-lior-ariel.html` — הפרוטוטייפ. קובץ עצמאי אחד שמכיל שלוש שכבות:
   - בלוק `<style>` (בערך שורות 7 עד 2049): כל ה-UI הוויזואלי, כולל `:root` עם משתני CSS.
   - ה-markup / DOM (בערך שורות 2050 עד 2593): מבנה האלמנטים וה-UX.
   - בלוק `<script>` (בערך שורות 2594 עד 4382): כל הפונקציונליות.
2. `Design system/` — תיקייה עם מספר קובצי ZIP של ה-Design System של מגדל. הקובץ המלא הוא `Migdal APEX.zip`. הלוגואים נמצאים ב-`Migdal APEX (1).zip`.

---

## מה צריך לייצר (הפלט)

קובץ חדש בשם `ui-lior-ariel-migdal.html` באותה תיקייה.

- **השאר את הקובץ המקורי `ui-lior-ariel.html` ללא שינוי.** עבוד על עותק.
- הפלט צריך להיות **קובץ עצמאי אחד** (single self-contained file), בדיוק כמו המקור. הטמע את הפונט ואת הלוגו של מגדל כ-base64 (data URI) בתוך ה-`<style>` / ה-`<img>`, כדי שהקובץ יהיה נייד ויפתח בכל מקום. אם base64 מנפח יתר על המידה, חלופה מותרת: צור תיקיית `assets/` ליד הקובץ עם הפונטים והלוגו, והפנה אליהם בנתיב יחסי.

---

## חוק הברזל (אסור לחרוג, זו הדרישה המרכזית)

1. **אל תיגע ב-DOM.** אסור להוסיף, להסיר, להזיז, או לשנות סדר של אלמנטים ב-markup.
2. **אל תיגע ב-JS.** אף שורה בבלוק ה-`<script>`.
3. **אל תשנה שמות `class` או `id`.** ה-JS תלוי בהם דרך `querySelector` / `getElementById` / event listeners. שינוי שם ישבור התנהגות בלי שתראה את זה מיד.
4. **שמור על `dir="rtl"` ועל מבנה ה-layout.** אל תשנה `display` / `flex` / `grid` / `position` / `width` / `height` / `gap` שמגדירים מיקום של אלמנטים. המיקומים נשארים זהים פיקסל-לפיקסל ככל האפשר.
5. **שמור על גדלי הפונט (font-size) הקיימים.** הפרוטוטייפ הוא data-dense UI בבסיס 13px. אל תייבא את ה-type scale השיווקי של מגדל (18px body). מחליפים משפחת פונט ומשקלים, לא גדלים.
6. **השינויים המותרים בלבד:** ערכים ויזואליים בתוך בלוק ה-`<style>` (צבע, רקע, גבול, radius, צל, פונט-family, משקל), `@font-face` חדש, והחלפת הלוגו.

> אם שינוי ויזואלי כלשהו מזיז אלמנט או משנה layout, אל תעשה אותו. שמירת ה-UX גוברת על דמיון מדויק לדיזיין סיסטם.

---

## שלב 1: פרוס וקרא את ה-Design System

פרוס את `Design system/Migdal APEX.zip` ואת `Design system/Migdal APEX (1).zip`. הקבצים הרלוונטיים נמצאים תחת `_ds/migdal-design-system-<hash>/`:

- **`colors_and_type.css`** — זה הקובץ הכי חשוב. כל ה-tokens: צבעי מותג וסמנטיקה, type families, spacing, radii, shadows, ו-`@font-face` של Migdal RagSans. **ייבא ממנו את כל ה-`:root` tokens לקובץ החדש.**
- **`ui_kits/website/styles.css`** — דפוסי הקומפוננטות האמיתיים (`.btn`, `.btn-primary`, `.btn-dark`, `.btn-ghost`, `.field input`, `.pcard`, `.hdr-nav`, `.subnav`, `.modal`). השתמש בהם כרפרנס לאיך כפתור / input / card של מגדל נראה ומתנהג ב-hover/focus/active.
- **`README.md`** — פילוסופיית המותג (navy = יציבות, mint = action, indigo = קישורים, צללים רכים בגוון navy, פינות מעוגלות). קרא כדי להבין את הרוח.
- **`assets/`** (מתוך `Migdal APEX (1).zip`) — `migdal-logo.png` (wordmark navy + מגדל), `migdal-logo-white.png` (לרקע כהה), `migdal-tower.png` (אייקון המגדל).
- **`fonts/`** — Migdal RagSans ב-4 משקלים (ExtraLight, Light, Bold, Black) כ-OTF.

**התעלם מ-`apex/deck.css` ומ-`apex/components.css`.** הם שייכים למצגת (cover, agenda, kpi, radar), לא ל-UI של הכלי.

---

## שלב 2: מיפוי ה-tokens (לב המשימה)

החלף את בלוק ה-`:root` של הפרוטוטייפ. מפה כל משתנה קיים לערך של מגדל. הוסף את כל ה-tokens של מגדל ל-`:root` כך שיהיו זמינים, ואז הצבע את המשתנים הישנים על הערכים החדשים:

| משתנה בפרוטוטייפ | ערך נוכחי | token של מגדל | ערך מגדל |
|---|---|---|---|
| `--text` | `#222` | `--mig-ink` / `--fg-1` | `#020140` |
| `--text-muted` | `#777` | `--mig-slate-600` / `--fg-2` | `#5b658a` |
| `--text-light` | `#aaa` | `--mig-slate-400` / `--fg-3` | `#9aa3bd` |
| `--bg` | `#fff` | `--mig-white` / `--bg-1` | `#ffffff` |
| `--bg-subtle` | `#f7f7f7` | `--mig-mist` / `--bg-2` | `#f3f6fb` |
| `--bg-hover` | `#f0f0f0` | `--mig-line-soft` | `#e2e9f3` |
| `--border` | `#ccc` | `--mig-line` | `#d4ddec` |
| `--border-light` | `#e0e0e0` | `--mig-line-soft` | `#e2e9f3` |
| `--radius` | `4px` | `--r-sm` | `8px` (אם זה לא מזיז layout, אחרת השאר `4px` / `--r-xs`) |
| `--green` | `#2e7d32` | `--success` | `#3f8568` |
| `--orange` | `#e65100` | `--warning` | `#8f7636` |
| `--red` | `#c62828` | `--error` | `#b65058` |
| `--dot-green` | `#4caf50` | (status dot) | `#46a173` |
| `--dot-orange` | `#ff9800` | (status dot) | `#d2a534` |
| `--dot-red` | `#f44336` | (status dot) | `#cf6b73` |

**צבע מותג חדש שצריך להוסיף ולהשתמש בו:** navy `--mig-ink #020140` הוא צבע ה-UI הראשי (header, nav, כותרות, טקסט ראשי). indigo `--mig-blue #3d65e3` הוא לקישורים ול-focus. mint `--mig-green #a2eb9a` הוא צבע ה-action הראשי (כפתור primary, עם **טקסט navy** עליו).

---

## שלב 3: פונט ולוגו

**פונט:** הפרוטוטייפ טוען `Heebo` דרך Google Fonts `@import`. החלף את ה-stack כך ש-`"Migdal RagSans"` תהיה ראשית, עם `Heebo` כ-fallback. הוסף `@font-face` ל-4 המשקלים של RagSans (מוטמע base64, או נתיב יחסי ל-`assets/fonts/`). שמור משקלים: גוף טקסט ב-Light, כותרות ב-Bold/Black. **אל תשנה גדלים.**

**לוגו:** כיום הלוגו הוא טקסט `APEX` באלמנט `.landing-logo` (מופיע פעמיים ב-markup). מאחר שאסור לגעת ב-DOM, הצג את לוגו מגדל כ-`background-image` על `.landing-logo` (עם `migdal-logo.png` או `migdal-tower.png`), והסתר את הטקסט עם טכניקת CSS (למשל `font-size:0` או `text-indent`). שמור על הממדים כדי לא להזיז את ה-header. השם "APEX" הוא שם המוצר, אז שילוב של מגדל-טאוור לצד APEX הוא לגיטימי אם זה לא דורש שינוי DOM.

---

## שלב 4: קומפוננטות

עבור על מחלקות הקומפוננטות בבלוק ה-`<style>` והתאם את הטיפול הוויזואלי שלהן לרוח של מגדל (לפי `ui_kits/website/styles.css`). המחלקות העיקריות בפרוטוטייפ:

- **כפתורים:** `submit-btn`, `btn-secondary`, `doc-action-btn`, `tl-mini-btn`, `feedback-btns`. הכפתור הראשי (`submit-btn`) מקבל סגנון primary של מגדל: רקע mint `--mig-green`, טקסט navy `--mig-ink`, `hover` ל-`--mig-green-600`, `active` ל-`--mig-green-700`. כפתור משני: ghost עם גבול `--mig-line` וטקסט indigo, או כפתור navy כהה.
- **טפסים:** `form-field`, `form-label`, `form-input`, `form-select`, `hd-field`, `hd-label`, `hd-value`. `focus` על input מקבל גבול indigo `--mig-blue` ו-`box-shadow: var(--sh-focus)`.
- **Popups / modals:** `popup-overlay`, `popup-box`, `popup-header`, `popup-title`, `popup-body`, `popup-close`. רקע לבן, פינות מעוגלות (`--r-lg`), צל רך `--sh-card`.
- **סטטוסים ותגים:** `status-dot`, `dx-tag`, `doc-highlight`, `approval-action-*`. צבעי הסטטוס מהטבלה למעלה.
- **כותרות וחלוקות:** `section-title`, `section-head`, `divider-v`.

מצבי `hover` / `focus` / `active` רכים: העמקת צבע עדינה, tint כחלחל בשורות, בלי אנימציה דרמטית. שנה `padding` / `spacing` רק אם זה מתחייב ולא מזיז את ה-layout.

---

## שלב 5: אימות לפני שמסיימים

1. **diff מבני:** השווה את הקובץ החדש למקור. ודא שכל מה שמחוץ לבלוק `<style>` (כל ה-markup וכל ה-`<script>`) **זהה byte-for-byte** למקור, פרט להחלפת הלוגו אם נדרשה שם. אם משהו מחוץ ל-`<style>` השתנה, החזר אותו.
2. **ויזואלי:** פתח את שני הקבצים, צלם before/after של אותם מסכים, והצג השוואה.
3. **פונקציונלי:** עבור על האינטראקציות בקובץ החדש (לחיצות, טאבים, פתיחת/סגירת popups, מעבר בין subtabs). ודא שאין שגיאות ב-console ושכל ה-handlers עובדים בדיוק כמו במקור.

עבוד באיטרציות: קודם שכבת ה-tokens ב-`:root`, צלם, ואז קומפוננטה-קומפוננטה. אל תנסה הכל במכה אחת.

---

## אחרי שהקובץ הזה מאושר (להמשך, לא עכשיו)

בלוק ה-`<style>` שאושר כאן הוא ה-theme. שאר קובצי ה-UI בפרויקט חולקים את אותו דיזיין, אז אפשר להחיל עליהם את אותו theme תחת אותו חוק ברזל בלי לעבור קובץ-קובץ ידנית.
