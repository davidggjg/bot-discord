# בוט הדיסקורד של ZOVEX

הקוד האמיתי שרץ בשרת ה-VPS (systemd), לא על Render ולא על אף אתר חיצוני.

- שפה: Python 3.10 + discord.py 2.7.1
- מזהה הבוט: 1538248718846001373
- שירות: `zovex-discord` · `ExecStart=/usr/bin/python3 /opt/zovex-discord/bot.py`

## מבנה המאגר
| תיקייה | מה בפנים |
|---|---|
| `bot/` | הקוד שרץ בשרת: `bot.py` (1013 שורות) ו-`rules.py` |
| `deploy/` | קובץ השירות של systemd + `requirements.txt` |
| `patches/` | סקריפטי הטלאים שהורצו בשרת (welcome, layout, hideverify) |
| `docs/` | רשימת הפקודות והאירועים של הבוט |
| `legacy-dashboard/` | הדשבורד הישן ב-Node.js שהיה מיועד ל-Render — **לא רץ בשום מקום** |

## התקנה / עדכון בשרת
הקבצים בשרת יושבים ב-`/opt/zovex-discord/`. הטוקן ב-`/opt/zovex-discord/.env` (ראה `.env.example`) ואינו במאגר.

עדכון קוד (פקודה אחת בשורה):

    cp /opt/zovex-discord/bot.py /opt/zovex-discord/bot.py.bak-$(date +%Y%m%d-%H%M%S)

    cp bot/bot.py bot/rules.py /opt/zovex-discord/

    systemctl restart zovex-discord

בדיקה:

    systemctl status zovex-discord

    journalctl -u zovex-discord -f

## דגשים
- שם ערוץ האימות הוא "✅-אימות" — חיפוש ערוצים לפי הכלה, לא לפי שוויון.
- `@everyone` חייב לראות את ערוץ האימות; מסתירים רק מהתפקיד "מאומת".
- `/setup` בונה מחדש את כל השרת — פקודה כבדה.
- השרת לא מושך מגיטהאב: אין git בתיקייה ואין cron. כל עדכון נעשה ידנית.
