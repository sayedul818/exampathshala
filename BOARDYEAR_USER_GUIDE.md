# How to Use Board Year Feature

## For Teachers - Adding Board Year to Questions

### Method 1: Single Question Form
1. Go to **Create Question** page
2. Fill in all question details
3. In "Board Year (Optional)" field, enter:
   - `2024` for a specific year
   - `2024 S1` for specific session
   - `JSC 2024` for specific exam type and year
4. Click "Create Question"

### Method 2: CSV Upload
1. Prepare your CSV file with these columns (minimum):
   - `questionTextEn` - Question in English
   - `boardYear` - Year/session (e.g., "2024", "2024 S1")
   - `options` - Options separated by pipe `|`
   - `correctAnswer` - Correct answer text

Example CSV:
```
questionTextEn,boardYear,options,correctAnswer,difficulty
What is photosynthesis?,2024,Process of converting light to chemical|Breakdown of glucose|Building up of molecules,Process of converting light to chemical,medium
How does respiration work?,2024 S1,Breakdown of nutrients|Building molecules|Storing energy,Breakdown of nutrients,medium
```

2. Go to **Create Question** → **CSV mode**
3. Upload your CSV or paste it directly
4. The system will parse boardYear automatically
5. Click **Upload questions**

### Method 3: JSON Import
```json
{
  "questions": [
    {
      "questionTextEn": "What is...",
      "boardYear": "2024",
      "options": ["A", "B", "C"],
      "correctAnswer": "A",
      "subjectId": "...",
      "chapterId": "..."
    }
  ]
}
```

## For Students - Viewing Board Year

1. Go to **Question Bank**
2. Select **Class** → **Group** → **Subject** → **Chapter**
3. Questions will display with blue **Board Year** badges
4. Example view:
   - Question 1 [`2024`] - What is photosynthesis?
   - Question 2 [`2024 S1`] - How does respiration work?

The board year helps you:
- Know which exam year the question is from
- Practice year-specific question patterns
- Prepare for specific exam sessions

## For Admins - Managing Board Year

### View Questions with Board Year
1. Go to **Admin** → **Questions**
2. Select **Subject** → **Chapter**
3. All questions show blue **Board Year** badges
4. Metadata section displays the board year

### Edit Board Year
1. Click **Edit** on any question
2. Scroll to "Board Year" field
3. Modify as needed:
   - Leave blank for no year
   - Enter specific format: "2024", "2024 S1", etc.
4. Click **Save**

### Filter by Board Year
1. Go to **Admin** → **Create Exam**
2. Select filters and view board years on questions
3. Use this to build year-specific exams

## CSV Column Name Alternatives

The system accepts these board year column names:
- `boardYear` (recommended)
- `board_year`
- `board year`
- `year`

So this CSV will work:
```csv
questionTextEn,year,options,...
```

## Format Examples

Valid board year entries:
- `2024` - Simple year
- `2024 S1` - Year with session
- `2024 S2` - Year with session 2
- `JSC 2024` - Exam name with year  
- `SSC 2024 Science` - Full exam specification
- `Board 2024` - Board exam year
- `School 2023-24` - Academic year

All formats are accepted - use whatever makes sense for your institution.

## Tips

✅ **Do:**
- Use consistent formatting across the year (e.g., always "2024" not "24")
- Include season/session if applicable (e.g., "2024 S1")
- Leave blank for questions not tied to specific years

❌ **Don't:**
- Use overly complex format (e.g., "2024-05-15" - just use "2024")
- Leave spaces at start/end (system will trim automatically)
- Mix formats in the same batch

## Common Use Cases

**Case 1: Organize past exam questions**
- Upload previous year papers with boardYear
- Students can filter by year to practice old papers

**Case 2: Create year-specific exams**
- Admin can build uniform exams using questions from specific year
- Ensures consistency in exam selection

**Case 3: Track question currency**
- Identify outdated questions needing update
- See what year questions are from at a glance

---

**Need Help?**
- Check sample CSV files for format reference
- Contact admin for bulk uploads of existing questions with year data
