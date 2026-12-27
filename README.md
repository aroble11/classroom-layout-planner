# Classroom Layout Planner

A to-scale, drag-and-drop floor plan for arranging classroom furniture.

Open it here: https://aroble11.github.io/classroom-layout-planner/

- The planner is the single file `index.html`. It has no build step.
- `help.html` is the How to use page. Its picture is `help-smart-suggestions.png`.
- Layouts are saved in each person's own browser. They are never sent to a server.
- `SPEC.md` is the plan the planner was built from. A list at the top says what is different today.

## The furniture chart

`furniture.csv` is the place to add furniture for everyone. When the planner opens, each layout gets every piece in the file that it doesn't have yet (matched by name). A new piece appears in its furniture list below the others of the same color.

- Each name is added to a layout only once. If someone removes it from their list, it doesn't come back.
- Changing a size, color or number of chairs in the file changes what people get the first time they open the planner. Layouts that already have that piece keep their own. Change those with the **Edit** button in the planner.

| Column | What to put in it |
|---|---|
| `name` | The name shown in the planner, for example `Filing cabinet` |
| `shape` | `rectangle`, `round` or `kidney`. Any other word, such as `square`, counts as `rectangle`. |
| `width_in` | Width in inches. For a round piece, the distance across. |
| `depth_in` | Depth in inches. Ignored for round pieces. |
| `color` | `table` (teal), `chair` (gray) or `other` (purple) |
| `with_chair` | How many chairs adding one brings, as a number. Leave it as `yes` or `no` for student tables (color `table`) to get one chair per 2½ feet of width. For other furniture, `yes` means one chair. |

To edit it on GitHub:

1. Open `furniture.csv` in the repository and click the pencil icon.
2. Add a line or change a number. Keep the commas, one line per piece of furniture.
3. Click **Commit changes**.

The site picks up the change within about ten minutes, the next time each person opens or refreshes the planner.

Each layout keeps its own furniture list, which people change with **+ New furniture** and with the **Edit** button next to a selected piece.

If a name contains a comma, put the name in double quotes.
