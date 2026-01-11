# Prompt for Creating the 2026 Matrix Review

## Instructions for LLM

You are tasked with creating a "2025 Matrix Review" visualization - a personal year-end reflection tool that plots life activities on a scatter chart with two dimensions:

1. **X-Axis: "2025 Outcome"** (-10 to +10) - How well did this activity go in 2025?
   - Negative values = challenging/disappointing outcomes
   - Positive values = successful/positive outcomes

2. **Y-Axis: "Change in Focus for 2026"** (-10 to +10) - How much focus will change?
   - Negative values = reducing focus on this activity
   - Positive values = increasing focus on this activity

### Quadrant Meanings

| Quadrant | X | Y | Color | Meaning |
|----------|---|---|-------|---------|
| Top Right | x >= 0 | y > 0 | Green `rgba(76, 175, 80, 0.6)` | Successful activities getting MORE focus |
| Top Left | x < 0 | y > 0 | Blue `rgba(33, 150, 243, 0.6)` | Challenging activities worth improving |
| Bottom Left | x < 0 | y <= 0 | Red `rgba(229, 115, 115, 0.6)` | Challenging activities to REDUCE |
| Bottom Right | x >= 0 | y <= 0 | Orange `rgba(255, 167, 38, 0.6)` | Successful activities naturally decreasing |

### What You Need From the User

Ask the user to provide:
1. A list of 15-30 activities/areas of their life they want to reflect on
2. For each activity:
   - How it went in 2025 (score from -10 to +10)
   - Whether they want to increase or decrease focus in 2026 (score from -10 to +10)

### Technical Requirements

Create a single self-contained HTML file using:
- **Chart.js** (from CDN: `https://cdn.jsdelivr.net/npm/chart.js`)
- **Scatter plot** chart type
- **Custom labels plugin** to display activity names near points
- **Legend** explaining the four quadrants
- Axis range: -10.5 to 10.5 (to provide padding)
- Point radius: 8px
- Responsive design with max-width 1000px

### Label Offset System

Some labels need custom positioning to avoid overlap. Use `labelOffset: { x: pixels, y: pixels }` where:
- Default offset is `{ x: 0, y: -15 }` (centered above the point)
- Adjust x/y values to move labels away from crowded areas
- Typical adjustments: -50 to +70 for x, -25 to +15 for y

---

## Reference: 2024 Matrix Review Data (for 2025)

Here is the complete data from the previous year's review for reference:

### Full Activity Table

| Activity | X (2024 Outcome) | Y (Change for 2025) | Quadrant | Label Offset |
|----------|------------------|---------------------|----------|--------------|
| Running | 6.00 | 9.00 | Top Right (Green) | x: -50, y: -15 |
| Coding with LLMs | 9.00 | 9.00 | Top Right (Green) | x: 40, y: 15 |
| Protein | 8.00 | 10.00 | Top Right (Green) | x: 0, y: -25 |
| Date Nights | 7.50 | 8.00 | Top Right (Green) | x: -30, y: 15 |
| Listening to Lauren Daigle | 9.00 | 3.20 | Top Right (Green) | x: 70, y: 0 |
| Going to the Movies | 5.00 | 2.80 | Top Right (Green) | x: 30, y: 15 |
| Prop Trading | 3.75 | 8.00 | Top Right (Green) | x: -30, y: 0 |
| Reading The Bible | 10.00 | 0.00 | Top Right (Green) | x: 70, y: 0 |
| Reading David Whyte | 1.50 | 4.00 | Top Right (Green) | x: 30, y: -15 |
| Reading Fiction | -1.00 | 8.00 | Top Left (Blue) | x: -50, y: -15 |
| Hiking | -4.00 | 7.00 | Top Left (Blue) | x: 30, y: 0 |
| Patience | -6.00 | 5.00 | Top Left (Blue) | x: -40, y: -15 |
| Writing | -8.50 | 5.00 | Top Left (Blue) | x: -40, y: 0 |
| Sleeping | -2.00 | 1.80 | Top Left (Blue) | default |
| The NY Jets | -10.00 | -8.00 | Bottom Left (Red) | default |
| Meetings | -2.50 | -8.00 | Bottom Left (Red) | default |
| Commuting | -2.00 | -5.00 | Bottom Left (Red) | default |
| Watching TV | -0.50 | -6.00 | Bottom Left (Red) | default |
| Drinking Alcohol | -4.00 | -3.60 | Bottom Left (Red) | default |
| Market Making | -2.00 | -4.00 | Bottom Left (Red) | x: 30, y: -15 |
| Lifting | 7.00 | -2.00 | Bottom Right (Orange) | default |
| Scrolling Twitter | 4.00 | -4.00 | Bottom Right (Orange) | x: -30, y: -15 |
| Listening to Creed | 7.00 | -8.00 | Bottom Right (Orange) | x: 30, y: 0 |
| Having a Baby | 10.00 | -7.00 | Bottom Right (Orange) | x: 70, y: 0 |

### Summary by Quadrant

**Top Right (Green) - Successful & Increasing Focus:**
- Running, Coding with LLMs, Protein, Date Nights, Lauren Daigle, Movies, Prop Trading, Reading The Bible, Reading David Whyte

**Top Left (Blue) - Challenging but Worth Improving:**
- Reading Fiction, Hiking, Patience, Writing, Sleeping

**Bottom Left (Red) - Challenging & Reducing:**
- The NY Jets, Meetings, Commuting, Watching TV, Drinking Alcohol, Market Making

**Bottom Right (Orange) - Successful but Naturally Decreasing:**
- Lifting, Scrolling Twitter, Listening to Creed, Having a Baby

---

## Template Code Structure

```javascript
const activities = [
    // TOP RIGHT - Successful, increasing focus (Green)
    { label: "Activity Name", x: 6, y: 9, labelOffset: { x: -50, y: -15 } },

    // TOP LEFT - Challenging, worth improving (Blue)
    { label: "Activity Name", x: -4, y: 7, labelOffset: { x: 30, y: 0 } },

    // BOTTOM LEFT - Challenging, reducing (Red)
    { label: "Activity Name", x: -10, y: -8 },

    // BOTTOM RIGHT - Successful, naturally decreasing (Orange)
    { label: "Activity Name", x: 7, y: -2 },
];
```

---

## Conversation Starter for 2026 Review

Use this to begin the conversation:

> "I'd like to create your 2025 Matrix Review! This visualization will help you reflect on the past year and plan for 2026.
>
> Please share the activities, habits, or areas of your life you want to reflect on. For each one, I'll need:
> 1. How it went in 2025 (-10 = terrible, +10 = amazing)
> 2. How much you want to change your focus for 2026 (-10 = much less focus, +10 = much more focus)
>
> Some categories to consider:
> - **Health**: Exercise, sleep, diet, specific sports/activities
> - **Relationships**: Family time, date nights, friendships
> - **Work**: Projects, skills, meetings, commute
> - **Personal Growth**: Reading, writing, learning, patience
> - **Entertainment**: Hobbies, media consumption, sports fandom
> - **Habits**: Good habits to maintain, bad habits to reduce
>
> What activities would you like to include?"

---

## Notes for Implementation

1. **Update the title** to "2025 Matrix Review"
2. **Update axis labels** to "2025 Outcome" and "Change in Focus for 2026"
3. **Adjust labelOffset** values as needed based on where points cluster
4. **Test for overlapping labels** and adjust offsets accordingly
5. **Keep the same color scheme** for consistency year-over-year
6. **Include the footer** linking back to the homepage
