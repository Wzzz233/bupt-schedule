# BUPT Course Schedule → iPhone Calendar

Scrapes the BUPT 教务系统 (jwgl.bupt.edu.cn) semester theory schedule and generates an `.ics` calendar file for iPhone import.

## When to Use
- User is a BUPT student and wants their course schedule in iPhone Calendar
- User says things like "导出课表", "生成日历", "导入iPhone", "做课表skill"
- Any variation of "grab my BUPT schedule and make an ics file"

## Prerequisites
- User must be logged into jwgl.bupt.edu.cn in their Chrome browser
- The Chrome Relay connection must be active

## Workflow

### Step 1: Find or navigate to the schedule page

First check the user's open tabs:
```
ChromeRelayListTabs
```

If the user has a tab on `jwgl.bupt.edu.cn`, use it. Otherwise ask them to log in.

The schedule page URL is:
```
https://jwgl.bupt.edu.cn/jsxsd/xskb/xskb_list.do?method=xskbList
```

Navigate to it with:
```
ChromeRelayNavigate tabId=<id> url="https://jwgl.bupt.edu.cn/jsxsd/xskb/xskb_list.do?method=xskbList"
```

If the page redirects back to the main portal, try clicking through the menu:
1. Click "我的课表" to expand
2. Click "学期理论课表"

Or try navigating directly with `?method=xskbList` appended.

### Step 2: Extract the semester info (week number)

Before extracting the table, read the page to get the current week:
```
ChromeRelayRead tabId=<id>
```

Look for text like `2025-2026-2 第12周`. The semester and current week are needed to calculate the semester start date.

### Step 3: Extract the table data

Use ChromeRelayEval to get the full table structure:

```javascript
(() => {
  const rows = document.querySelectorAll('table tr');
  const result = [];
  rows.forEach((row, ri) => {
    const cells = row.querySelectorAll('td, th');
    const rowData = [];
    cells.forEach(cell => {
      rowData.push(cell.innerText.trim().replace(/\s+/g, ' '));
    });
    if (rowData.some(c => c)) {
      result.push({row: ri, cells: rowData});
    }
  });
  return JSON.stringify(result);
})()
```

**Table structure:**
- Row 0: Headers — `["", "星期一", "星期二", "星期三", "星期四", "星期五", "星期六", "星期日"]`
  - Column 0 = time slot label
  - Column 1 = Monday
  - Column 2 = Tuesday
  - Column 3 = Wednesday
  - Column 4 = Thursday
  - Column 5 = Friday
  - Column 6 = Saturday
  - Column 7 = Sunday
- Rows 1-14: Time slots 1-14
- Row 15: Notes (备注)
- Row 16+: Additional info tables (ignore)

**Time slot format:** `N HH:MM-HH:MM` (e.g., `"1 08:00-08:45"`)

**Course cell format (single line):**
```
课程名 教师名 N-N(周)[节段] 教室
```
Example: `ASIC设计原理及应用 林文亮 1-16(周)[03-04-05节] 4-302`

**Course cell variations to handle:**
- Multiple courses in same cell separated by `---------------------`
- Teacher change mid-semester: `王程 1-11(周) ... --------------------- 孙源 12-16(周) ...`
- Experimental courses with `P` suffix: `微机原理与接口技术 P`
- Complex week patterns: `1-8,10-16(周)` (skip week 9)
- Single week: `9(周)`

### Step 4: Parse the schedule

Parse each non-empty cell into courses. For each course:

1. **Extract segments:**
   - Name: everything before the teacher name
   - Teacher: single name before week range
   - Weeks: e.g., `1-16`, `1-8,10-16`, `9`
   - Periods: from `[XX-XX节]`, e.g., `[03-04-05节]` → periods 3-5
   - Location: after the period bracket

2. **Map periods to times** using the time slot table:
   | Period | Time |
   |--------|------|
   | 01-02 | 08:00-09:35 |
   | 03-04 | 09:50-11:25 |
   | 03-04-05 | 09:50-12:15 |
   | 06-07 | 13:00-14:35 |
   | 08-09 | 14:45-16:25 |
   | 09-10-11 | 15:40-18:10 |

3. **Map column index to weekday:**
   - 1 = Monday (MO), 2 = Tuesday (TU), 3 = Wednesday (WE), 4 = Thursday (TH), 5 = Friday (FR)

### Step 5: Calculate semester dates

From the current date and week number, calculate Week 1's Monday:

```
semesterStart = currentDate - (currentWeek - 1) * 7 days
```

Example: If today is 2026-05-18 (Monday) and it's week 12:
- Week 1 Monday = 2026-05-18 - 11*7 = 2026-03-02

Calculate the first occurrence of each course:
```
firstDate = semesterStart + weekdayOffset
```
Where weekdayOffset: Mon=0, Tue=1, Wed=2, Thu=3, Fri=4, Sat=5, Sun=6

### Step 6: Generate the .ics file

For each course, create a VEVENT block. Use the patterns below:

**Recurring course (most courses):**
```
BEGIN:VEVENT
DTSTART;TZID=Asia/Shanghai:{firstDate}T{startTime}00
DTEND;TZID=Asia/Shanghai:{firstDate}T{endTime}00
RRULE:FREQ=WEEKLY;COUNT={totalWeeks};BYDAY={weekdayCode}
SUMMARY:{courseName}
LOCATION:{location}
DESCRIPTION:{teacher} | {weekDesc} | {periodDesc}
END:VEVENT
```

**Course with skipped weeks (EXDATE):**
```
RRULE:FREQ=WEEKLY;COUNT=16;BYDAY=TH
EXDATE;TZID=Asia/Shanghai:{skipDate}T{startTime}00
```

Example: `EXDATE;TZID=Asia/Shanghai:20260430T095000` for week 9 Thursday

**Single-occurrence course (experiment, single week):**
No RRULE, just DTSTART/DTEND.

**Teacher change mid-semester:**
Note the teacher change in DESCRIPTION: `王程(1-11周) / 孙源(12-16周)`

### Step 7: ICS file boilerplate

Wrap all VEVENTs in:
```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Alma//BUPT Schedule//CN
CALSCALE:GREGORIAN
METHOD:PUBLISH
X-WR-CALNAME:北邮 {semester} 课表
X-WR-TIMEZONE:Asia/Shanghai

BEGIN:VTIMEZONE
TZID:Asia/Shanghai
BEGIN:STANDARD
TZOFFSETFROM:+0800
TZOFFSETTO:+0800
TZNAME:CST
END:STANDARD
END:VTIMEZONE

{...VEVENTs...}

END:VCALENDAR
```

### Step 8: Save and deliver

Save to workspace and send to user:
```bash
alma send file <path/to/schedule.ics> "北邮课表"
```

If `alma send file` isn't available (GUI thread limitation), tell the user the file path so they can access it from Finder/Explorer.

### Step 9: iPhone import instructions

Tell the user:
1. AirDrop the .ics file from computer to iPhone
2. iPhone will pop up "已发现X个新事件"
3. Tap "添加到日历"
4. Choose which calendar (建议新建一个"课表"日历方便管理)

Alternatively: send to self via WeChat/Email, then open on iPhone.

## Notes & Edge Cases

- **Notes section (备注):** Row 15 may contain courses not in the grid (e.g., "通信原理实验 赵一超 3-6周"). Mention these to the user — they may be arranged separately.
- **Time slot table:** This file contains the definitive BUPT time slot mapping. Update if BUPT changes their schedule.
- **Semester detection:** The academic calendar format is `YYYY-YYYY-N` where N is 1 (fall) or 2 (spring). Example: `2025-2026-2` = spring 2026.
- **Week 0 edge case:** Some BUPT pages count from week 0 (orientation week). If dates seem off by one week, adjust.
- **Split cells:** Some courses span multiple time slot rows (e.g., 3-5节 appears across rows 3, 4, 5). The same course text repeats — the parser should deduplicate by course name + weekday + time.
