# ProjectBuilder

**`development-workflow`** הוא Skill לשימוש חוזר ב־Codex וב־Claude. הוא מגדיר איך לתכנן, לפתח, לבדוק ולתעד פרויקט תוכנה בשלבים. אפשר להשתמש בו כדי להתחיל פרויקט חדש, להוסיף פיצ'ר משמעותי או להמשיך פרויקט קיים מסשן קודם.

## איך ה־Skill עובד

- **לפני פיתוח** — מסכם את הדרישות, מציע תוכנית ומציג החלטות שדורשות אישור. הפיתוח מתחיל אחרי אישור התכולה הרלוונטית.
- **במהלך הפיתוח** — עובד במנות קטנות, מריץ בדיקות מתאימות, מתעד תקלות ומבקש אישור לפני מעבר לשלב הבא. תוצאות בדיקה משקפות את מה שהורץ בפועל.
- **בהמשך מסשן חדש** — קורא תחילה את מסמכי הסטטוס והמשימות, מזהה את הצעד המאושר הבא ופותח את קובצי הקוד הרלוונטיים.
- **לפי צורכי הפרויקט** — מוסיף הנחיות למידול נתונים, מיגרציות ושחזור, בדיקות ידניות ואוטומטיות, Android, נגישות, לוקליזציה ושחרור.

## קובצי הריפו

| קובץ או תיקייה | שימוש |
| --- | --- |
| [`development-workflow/`](development-workflow/) | תיקיית ההתקנה המקומית, ובה `SKILL.md` ותיקיית `references`. |
| [`development-workflow.zip`](development-workflow.zip) | חבילה מוכנה להעלאה ל־Claude. להורדה מ־GitHub, פתחו את הקובץ ובחרו באפשרות ההורדה שלו. |
| [`SKILL.md`](SKILL.md) | גרסת Markdown עצמאית שכוללת את כל ההנחיות וקובצי העזר במסמך אחד. |

## התקנה ב־Codex

1. העתיקו את כל תיקיית `development-workflow`, כולל `references`, לאחד הנתיבים הבאים. צרו את תיקיות היעד לפי הצורך.

   | היקף | הנתיב שבו צריך להופיע הקובץ |
   | --- | --- |
   | כל הפרויקטים של המשתמש | `~/.agents/skills/development-workflow/SKILL.md` |
   | פרויקט אחד | `<project-root>/.agents/skills/development-workflow/SKILL.md` |

2. פתחו סשן של Codex בפרויקט. הקלידו `$development-workflow` או בחרו את ה־Skill מרשימת ה־Skills.

ב־Windows, הסימן `~` מציין את תיקיית המשתמש, למשל `C:\Users\YourName`. אם ה־Skill לא מופיע, פתחו סשן חדש ובדקו שהתיקייה `development-workflow` נמצאת ישירות תחת `skills`. [תיעוד Skills של Codex](https://learn.chatgpt.com/docs/build-skills)

## התקנה ב־Claude Code

1. העתיקו את כל תיקיית `development-workflow`, כולל `references`, לאחד הנתיבים הבאים.

   | היקף | הנתיב שבו צריך להופיע הקובץ |
   | --- | --- |
   | כל הפרויקטים של המשתמש | `~/.claude/skills/development-workflow/SKILL.md` |
   | פרויקט אחד | `<project-root>/.claude/skills/development-workflow/SKILL.md` |

2. פתחו סשן של Claude Code בתיקיית הפרויקט והקלידו `/development-workflow`. אפשר לבדוק שהוא מופיע באמצעות `/skills`.

[תיעוד Skills של Claude Code](https://code.claude.com/docs/en/skills)

## התקנה ב־Claude בדפדפן או ב־Cowork

1. הורידו את [`development-workflow.zip`](development-workflow.zip) מתוך הריפו והשאירו אותו כקובץ ZIP.
2. פתחו ב־Claude את **Customize → Skills**. בחלק מהממשקים התפריט הצדדי נקרא **Plugins**.
3. בחרו **+ → Create skill → Upload a skill**, העלו את החבילה והפעילו את `development-workflow`.
4. בשיחה או בסשן חדש בקשו במפורש להשתמש ב־`development-workflow`.

אם לשונית Skills אינה מופיעה, בדקו אם **Code execution** מופעל בהגדרות. בחשבון ארגוני ייתכן שהזמינות תלויה בהגדרות הארגון. [מדריך התקנת Skills של Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## בקשה ראשונה לדוגמה

> השתמש ב־development-workflow. קרא את מסמכי הסטטוס והדרישות של הפרויקט, סכם מה כבר אומת ומה נשאר, והצע תוכנית לשלב הבא. חכה לאישור שלי לפני שתשנה קבצים.
