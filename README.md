# Theory AI — מערכת הכנה למבחן התיאוריה

מערכת לימוד ותרגול למבחן התיאוריה בנהיגה, לתלמידים ולמורים. התלמיד לומד מחוברת הלימוד, מתרגל עם מנוע אדפטיבי שמתמקד בנושאים החלשים שלו ומקבל הסבר מ-AI על כל טעות. המורה פותח כיתות, מגדיר מבחנים ועוקב אחרי ההתקדמות של כל תלמיד.

**🌐 גרסה חיה:** https://frontend-psi-eight-59.vercel.app

<!-- הוסף כאן צילום מסך: ![Theory AI](docs/screenshot.png) -->

## יכולות עיקריות

**לתלמיד**
- **אקדמיה** – פרקי חוברת הלימוד הרשמית, מעובדים לטקסט ותמונות עם תמיכה מלאה בעברית (RTL)
- **תרגול אדפטיבי** – מנוע שמתעד כל תשובה, מזהה נושאים חלשים ומעדיף שאלות מהם
- **ציון מוכנות** – הערכה של מוכנות התלמיד למבחן לפי הביצועים שלו
- **הסבר AI לטעויות** – הסבר קצר בעברית: למה התשובה שגויה ומה ההיגיון בתשובה הנכונה (Gemini, דרך Supabase Edge Function)
- **מבחן מדומה** עם סקירה מפורטת בסיומו

**למורה (Dashboard)**
- פתיחת כיתות מבחן והגדרת מבחנים
- מעקב הישגים ותרגול לכל תלמיד
- ניהול מאגר השאלות ופרקי הלימוד (יצירה ועריכה)
- ניהול צוות המורים ואישורם

## טכנולוגיות

| שכבה | טכנולוגיה |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4, Framer Motion |
| Backend | Supabase (PostgreSQL, Auth, Storage, Edge Functions) |
| AI | Google Gemini (Edge Function `explain-error`) |
| עיבוד נתונים | Python: חילוץ טקסט, טבלאות ותמונות מ-PDF |
| פריסה | Vercel |

## מבנה הפרויקט

```
frontend/          אפליקציית React
  src/components/  מסכים: Academy, AdminDashboard, StudentLogin, Results
  src/utils/       מנוע אדפטיבי, פענוח שאלות, ניקוי טקסט ו-RTL
supabase/          Edge Function להסבר טעויות עם AI
data_pipeline/     סקריפטים שהמירו את חוברת הלימוד ומאגר השאלות (PDF) לנתונים
```

### Data pipeline

מאגר השאלות וחוברת הלימוד מתפרסמים כקובצי PDF. הסקריפטים ב-`data_pipeline/` הופכים אותם לנתונים שהאפליקציה משתמשת בהם:

1. **חילוץ** – טקסט, טבלאות ותמונות מה-PDF (`extract_*.py`, `pdf_extractor.py`)
2. **ניקוי** – תיקון RTL, שאריות OCR ומיקום תמונות (`fix_*.py`)
3. **טעינה** – העלאה ל-Supabase (`migrate_to_supabase.py`, `push_study_data.py`, `upload_to_supabase.py`)

יש להריץ את הסקריפטים מתוך התיקייה `data_pipeline/`. פרטי Supabase מוגדרים במשתני הסביבה `SUPABASE_URL` ו-`SUPABASE_KEY`.

## הרצה מקומית

```bash
cd frontend
cp .env.example .env.local   # מלא את פרטי פרויקט ה-Supabase
npm install
npm run dev
```

כדי להפעיל את הסבר ה-AI, הגדר את `GEMINI_API_KEY` כ-secret ב-Supabase ופרוס את הפונקציה:

```bash
supabase secrets set GEMINI_API_KEY=...
supabase functions deploy explain-error
```

## מקורות התוכן

מאגר השאלות וחוברת הלימוד הם פרסומים רשמיים של משרד התחבורה ונכללים כאן לצורכי לימוד בלבד.
