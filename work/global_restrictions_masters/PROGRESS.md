# Progress log - ILISCyber - Global Data Maintenance - Global Restrictions Masters

Branch: `global-restrictions-masters`. Skill: `iliscyber-drexplain-manual` (all reference files read before starting).
Final output: `output/Global Data Maintenance - Global Restrictions Masters.gui` (only on "generate").

## Agreed so far
- Main module: Global Data Maintenance. Sub module: Global Restrictions Masters.
- Cover title: `ILISCyber - Global Data Maintenance - Global Restrictions Masters`.
- The last three screenshots are data screens, each placed under a bold + underlined heading naming the screen,
  e.g. "Rule Groups - Result Grid", "Rules - Result Grid", "Rule Criteria - Result Grid".
- Page tree (user's decision, 02/12/2026): NO Query Parameters, Result Grid, Group Functions, Single Functions
  or Side Functions pages. The three data screens are pages at the level where Query Parameters would be:
  ```
  ILISCyber - Global Data Maintenance - Global Restrictions Masters   (cover)
  Global Restrictions Masters                                          (overview)
    Content Section
      Rule Groups
      Rules
      Rule Criteria
  ```
  Page names follow the on-screen labels (Rule Groups / Rules / Rule Criteria).
- Rule Groups / Rules / Rule Criteria are parent pages: each will get child How to pages for that screen's own
  functions (e.g. Add, Edit, Delete, Copy) - to be listed by the user.

## Screenshots (`screenshots/Global Restrictions Masters/`)
| File | Content |
|---|---|
| 01_main.png | Main module screen, Global Data Maintenance tile selected (not marked red) |
| 02_sub.png | Sub module screen, Global Restrictions Masters tile selected (not marked red) |
| 03_query.png | Query screen: Master Search (Master Name + Go), Global Restrictions Setup list |
| 04_rule_groups_grid.png | Rule Groups data screen (result grid) |
| 05_rules_grid.png | Rules data screen (result grid) |
| 06_rule_criteria_grid.png | Rule Criteria data screen (result grid) |

## Done
- [x] Screenshots saved and committed.
- [x] project.json and outline.txt created with the agreed tree.

## Next
- [ ] Main/sub images: 4 px red tile box (no number) + blue border; mapping copies.
- [ ] Query and three data screens: grey side crop + blue border, unmarked; mapping copies.
- [ ] Preview sheet in output/previews/.
- [ ] Write page files.
- [ ] "generate" -> gui build.

## Open questions (waiting for the user)
1. Template: use `template/ILISCyber_Template.gui` or the built-in house template?
2. Body of the Rule Groups / Rules / Rule Criteria pages: data screen under the bold-underlined
   "<Screen> - Result Grid" heading (proposed). Do the data screens also go on the overview page?
3. Content Section page text: the default says "divided into two sections: Query Parameters, Result Grid" -
   what should it say now?
4. Query screen has Master Name + Go (no Search/Reset): where does the query screenshot go and what line for Go?
5. Grid icons (edit, delete, copy): icon page wanted, or already created / not required?
6. Which How to pages are needed (none yet)?
