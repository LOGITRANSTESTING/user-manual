# Progress log - ILISCyber - Global Data Maintenance - Global Restrictions Masters

Branch: `global-restrictions-masters`. Skill: `iliscyber-drexplain-manual` (all reference files read before starting).
Final output: `output/Global Data Maintenance - Global Restrictions Masters.gui` (only on "generate").

## Agreed so far
- Main module: Global Data Maintenance. Sub module: Global Restrictions Masters.
- Cover title: `ILISCyber - Global Data Maintenance - Global Restrictions Masters`.
- The last three screenshots are data screens, each placed under a bold + underlined heading naming the screen,
  e.g. "Rule Groups - Result Grid", "Rules - Result Grid", "Rule Criteria - Result Grid".
- Page tree (user's decision, 02/12/2026, FINAL): no Content Section, Query Parameters, Result Grid,
  Group/Single/Side Functions pages. The three screens are direct children of the overview:
  ```
  ILISCyber - Global Data Maintenance - Global Restrictions Masters   (cover)
  Global Restrictions Masters        (overview: blank description; main, sub, query screenshots; then
                                      bold+underlined "Rule Groups - Result Grid", "Rules - Result Grid",
                                      "Rule Criteria - Result Grid", each with its data screen)
    Rule Groups                      (data screen only, NO "Result Grid" heading)
    Rules                            (data screen only, NO "Result Grid" heading)
    Rule Criteria                    (data screen only, NO "Result Grid" heading)
  ```
  Page names and order follow the on-screen Global Restrictions Setup list (Rule Groups, Rules, Rule Criteria).
- Rule Groups / Rules / Rule Criteria are parent pages: each will get child How to pages for that screen's own
  functions (e.g. Add, Edit, Delete, Copy) - to be listed by the user.
- Template: built-in house template (as in the earlier manuals) unless the user says otherwise.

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
- [x] project.json and outline.txt with the final tree.
- [x] Images: work/global_restrictions_masters/img/ov_01..06.png (ov_01 main + ov_02 sub with 4 px red tile box,
      no number; ov_03 query; ov_04..06 data screens - all bordered, unmarked otherwise).
      Mapping copies (no border) in `mapping images/`.
- [x] Pages written: global_restrictions_masters.md, rule_groups.md, rules.md, rule_criteria.md (all Waiting).
- [x] Preview sheets: output/previews/grm_overview.png, grm_overview_mapping.png. Test build OK (5 topics).

## Next
- [ ] User to review the previews.
- [x] User listed the How to pages: Add, Edit, Delete, Copy for each screen (Update 09:30).
- [x] Rule Groups: Add, Edit, Copy, Delete - all confirmed by the user (locked).
- [ ] Rules: Add drafted (Updates 12:05 / 12:07 - waiting for the user's review); Edit drafted (Updates 03/12 03:27 / 03:31 - note
      moved to "## Notes" at the end; waiting for the user's review); Copy drafted (Update 03/12/2026 03:36, mark fixed 03/12/2026 03:41); Delete
      drafted (Update 03/12/2026 03:41). All four Rules pages waiting for the user's review.
- [ ] Rule Criteria: Add, Edit, Delete, Copy - see "Reusable pattern" at the end; screenshots to request.
- [ ] "generate" -> `gui build work/global_restrictions_masters --out "output/Global Data Maintenance - Global Restrictions Masters.gui"`.

## Open questions (waiting for the user)
1. Which How to pages under each screen (Add, Edit, Delete, Copy ...)?
2. Grid icons (edit, delete, copy): icon page wanted, or not required?

## Update 02/12/2026 09:30 - How to pages
- User: every screen (Rule Groups, Rules, Rule Criteria) gets Add, Edit, Delete, Copy. Draft Rule Groups first;
  Rules and Rule Criteria reuse the SAME wording, only screenshots (and the screen name) change.
- Inline crops from 04_rule_groups_grid.png (original): img/btn_add.png, icon_edit.png, icon_delete.png, icon_copy.png.
- DRAFT pages (not confirmed, not in a build yet): pages/how_to_{add,edit,delete,copy}_rule_group.md,
  added under rule_groups.md in outline.txt. Image names rg_nav_01, rg_<fn>_01..03 are placeholders.
- [Save] / [Yes] in the drafts are placeholders until the real buttons are cropped from the user's screenshots.
- Waiting for: answers to the draft questions + Rule Groups screenshots (see PR #32 conversation).

## Update 02/12/2026 09:45 - How to Add Rule Group
- Screenshots saved: screenshots/Global Restrictions Masters/rule_groups_add/01_menu .. 08_record_added.png
  (01 = user's image 8 nav list; 02 = image 1 grid/Add; 03 pop-up 4 fields; 04 condition builder; 05 View -> rule on right;
  06 Validation success; 07 back to pop-up, rule in Object Default Condition; 08 Record inserted successfully).
- PDC (user): code should be unique -> "The Rule Group Code should be unique."
- Draft wording in pages/how_to_add_rule_group.md (12 steps) - shown to user, NOT confirmed, images not marked yet.
- Planned marking: 01 Rule Groups item n1; 02 Add n3; 03 pair popup (4 fields / condition-edit icon) n5;
  04 pair popup (builder panel / View) n7; 05 right panel unnumbered + Validate n9; 06 success bar UNMARKED + Return n10;
  07 Object Default Condition unnumbered + Submit n12; 08 success bar UNMARKED + new record box.
- 08: TEST_GROUP is the last row (y~764), so box it with no number.
- Edit/Delete/Copy and Rules/Rule Criteria reuse this wording once confirmed.

## Update 02/12/2026 09:50 - Add Filter / Add Group sub-steps
- Saved 04a_builder_empty, 04b_filter_added, 04c_group_added (record YU985083, empty builder state).
- Proposed: split old Step 7 into Add Filter (04a mark btn -> 04b box new row) and Add Group (04a mark btn -> 04c box new group); steps renumber to 17. Awaiting user OK.

## Update 02/12/2026 09:55 - Add Filter / Add Group moved to Notes
- User: keep first-set images for the steps; Add Filter / Add Group go in a "## Notes" section at the end.
- Step 7 now: "Enter the conditions as given below and click on [View]." (image 04_condition_builder).
- Note images REBUILT to match the first set (base = 04_condition_builder, same grid/fields):
  build/rg_note_filter.png = base + builder panel [422,425..1115,759] from 04b (dy+1) + BN_REFERENCE field text back from base
  build/rg_note_group.png  = base + builder panel from 04c (dy+1). Checked: changes only inside the panel.
- Planned note marks (unnumbered): Add Filter + new filter row; Add Group + new group row. Awaiting user OK.

## Update 02/12/2026 10:00 - user confirmed
- User OK'd notes + unnumbered note marks. Main steps: NO Add Filter/Add Group steps; Step 7 = "Enter the details as given below and click on [View]." on 04_condition_builder.
- Next: inline crops, prep/mark rg_add_01..08 + rg_add_note_filter/group, mapping copies, preview.

## Update 02/12/2026 10:20 - Rule Groups Add images marked
- Inline crops (unmarked originals): icon_condition_edit (03), btn_view/btn_validate/btn_return/btn_add_filter/btn_add_group (04), btn_submit (03).
- Prepped build/rg_add_01..08 + rg_add_note_filter/group (+ map_* no-border copies). Specs kept in build/rg_add_specs.json (original coords).
- Marked img/rg_add_01..07 + notes; mapping copies (all unnumbered) in "mapping images/".
  01: menu item - bottom-left circle covered the green ticks, so rule d -> bottom-right corner (box x1=365, clears scroll arrow by 2px).
  03: one number where the fields box and the edit-icon box meet (icon left clear). 04: View beside the rows box, number in the gap.
  05: Validate has Return on its left -> number on the right edge (rule d). 06/08: success bars NOT marked.
- 08 is prepped only (img/rg_add_08.png has no marks) - see open question below.
- Previews: output/previews/grm_rg_add_1..3.png.

## Open questions (Rule Groups Add) - ANSWERED 02/12/2026 10:30
3. ANSWER: use 08 as it is, NO box (img/rg_add_08.png = prep only). Question was - Image 08: the visible TEST_GROUP row is the OLD record (30/11/2026, BDS_REFERENCE) - it is already in the grid behind
   the pop-up in 03/07. The new record (T_ID_CARGO_NOTES_CDA / BN_REFERENCE) is not visible (08 pager hidden by the success bar; likely on page 2).
   Options: user sends a screenshot showing the new record, OR keep 08 with no row box.
4. ANSWER: keep the PDC "The Rule Group Code should be unique." (asked because a TEST_GROUP code already existed and the insert still succeeded).
- Rule Groups Add page + images DONE. Next: Rule Groups Edit screenshots requested (grid + edit icon, edit pop-up + save button, condition builder if changed, success message), then Delete, then Copy.
- Step 1 menu image on Edit/Delete/Copy reuses img/rg_add_01.png (same screen, same number 1).

## Update 02/12/2026 10:39 - Rule Groups Edit page + images
- User: Step 1 = image 8 (menu, reuses img/rg_add_01.png), then the pencil icon, then same as Add, worded "The user can edit the data as shown below".
- User: side-window note right above the edit step -> "**Note** : ... Rule Expression panel ..." placed right above Step 7 (panel name chosen by me - offer to rename).
- Screenshots saved: screenshots/Global Restrictions Masters/rule_groups_edit/02..08. 05_view_raw keeps the app header bar (not cropped: "never modify screenshot content unless told") - asked the user.
- Offsets vs Add shots: 03 -2, 04 0, 05 +49 (header), 06 +1, 07 -5 -> Add box geometry reused. Specs: build/rg_edit_specs.json (original coords).
- 02 pencil: left-edge circle touched the vertical "G" (1 px) and the right edge would cover the delete icon -> rule e, top-left corner, box padded left [20,203,55,228].
- 08 prep only (no box) + unmarked mapping copy, same as Add 08.
- Add page fix: UI names now bold inside double quotes (Step 5 fields, Step 11 Object Default Condition, Notes AND / OR) per step-templates.md.
- Previews: grm_rg_edit_1/2, grm_rg_edit_mapping_1/2, grm_rg_add_mapping_1/2 (Add mapping copies had not been previewed before).
- Test build OK (Delete/Copy placeholder pages excluded - they still point at the missing rg_nav_01.png until their screenshots arrive).
- Open: (1) PDC "The Rule Group Code should be unique." on Edit too? (2) crop the header off image 05? (3) "Rule Expression panel" name OK?
- Next: Rule Groups Delete screenshots, then Copy.

## Update 02/12/2026 10:41 - Rule Groups Edit answers
- ANSWER (1): Edit gets the PDC "The Rule Group Code should be unique." (added to how_to_edit_rule_group.md).
- ANSWER (2): crop the app header off image 05. build/rg_edit_05_src.png = 05_view_raw.png rows 50-911 (crop --box 0,50,1918,911; identical to 04's geometry, no white strip). Original kept untouched in screenshots/.
  05 re-prepped + re-marked with coords -50: rule box [1135,387,1284,409] (unnumbered), Validate [1513,774,1597,811] n=9 right. Mapping copy re-made.
- Previews refreshed: grm_rg_edit_2, grm_rg_edit_mapping_1, plus grm_rg_edit_05_cropped (edited image).
- Open: (3) "Rule Expression panel" name - told the user, change if they want.
- Rule Groups Edit DONE. Next: ask for the Rule Groups Delete screenshots, then Copy.

## Update 02/12/2026 11:08 - Rule Groups Copy (draft, waiting for answers)
- User: Step 1 = image 8 (reuses img/rg_add_01.png); copy icon opens TEST_GROUP_1's pop-up; the user can edit anything but MUST change the code (duplicates not allowed); then Submit.
  Image 4's success message goes into image 5; only image 5 is used in the flow.
- Screenshots (screenshots/Global Restrictions Masters/rule_groups_copy/): 02_copy_icon = image 1, 03_popup_copied_raw = image 2 (has the 50 px app header),
  04_code_changed_submit = image 3, 05_record_added = image 5, 05a_success_bar_donor = image 4 (donor only, not in the flow).
- build/rg_copy_05_src.png = image 5 + image 4's success bar: recipe copy_from_neighbour_offset, region 31,831,1919,861 -> x 31, y 830 (checked pixel-exact).
- build/rg_copy_03_src.png = image 2 with the app header cropped (crop --box 0,50,1918,911, same as Edit 05) - WAITING for the user's OK.
- Marked: img/rg_copy_04.png = pair (entry area [417,318,1598,541] + Submit [1519,551,1597,589]) n=5, at (1558,546); mapping copy made. Specs: build/rg_copy_specs.json.
- Page draft: pages/how_to_copy_rule_group.md (PDC unique code; Steps 1-5 + closing line naming TEST_GROUP_2).
- Open questions (previews in output/previews/):
  (1) number 3 on the copy icon: every house spot is blocked (delete icon left, text right, icons of the row above), box padded down to [76,203,99,243];
      Option A bottom-left corner (recommended) / Option B bottom-right corner - grm_rg_copy_options_3.png
  (2) crop the app header off image 2? - grm_rg_copy_03_crop.png
  (3) unnumbered box on the new TEST_GROUP_2 row in the final image? - grm_rg_copy_05_options.png
  Success bar edit shown in grm_rg_copy_05_success_bar.png.
- Next after answers: mark img/rg_copy_02 (+ mapping), prep img/rg_copy_03 + img/rg_copy_05 (+ mapping copies), flow previews, test build, commit/push; then ask for the Delete screenshots.

## Update 02/12/2026 11:20 - Rule Groups Copy answers - DONE
- ANSWER (1): number 3 on the box's BOTTOM-RIGHT corner (Option B). img/rg_copy_02.png: box [76,203,99,243] n=3 pos bottomright.
- ANSWER (2): crop the app header off image 2. img/rg_copy_03.png = prep of build/rg_copy_03_src.png (no marks).
- ANSWER (3): unnumbered box on the new TEST_GROUP_2 row. img/rg_copy_05.png = build/rg_copy_05_src.png + box [31,202,1602,227] n=null (success bar NOT marked).
- Mapping copies: "mapping images/rg_copy_02..05.png" (03 unmarked). Specs: build/rg_copy_specs.json.
- Previews: grm_rg_copy_1 (flow), grm_rg_copy_mapping_1, plus the decision sheets grm_rg_copy_options_3 / _03_crop / _05_options / _05_success_bar.
- Test build OK (Delete placeholder excluded - still points at the missing rg_nav_01.png).
- Rule Groups Copy DONE. Next: ask for the Rule Groups Delete screenshots.

## Update 02/12/2026 11:28 - Rule Groups Delete - DONE (waiting for user review)
- User: Step 1 = image 8 (reuses img/rg_add_01.png); click the delete icon, then Ok; image 3's success message goes into image 4; only image 4 is used in the flow.
- Screenshots (screenshots/Global Restrictions Masters/rule_groups_delete/): 02_delete_icon = image 1, 03_alert_ok = image 2 (dimmed, no white edge strips),
  04_record_deleted = image 4 (grid page 2 after the delete), 04a_success_bar_donor = image 3 (donor only, not in the flow).
- build/rg_delete_04_src.png = image 4 + image 3's success bar: recipe copy_from_neighbour_offset, region 31,831,1919,861 -> x 31, y 831 (dy 0; checked pixel-exact).
- img/btn_ok.png = crop --box 764,440,940,476 of 03_alert_ok.png (177x37, same margin as the other button crops).
- img/rg_delete_02.png: box [54,201,77,241] n=3 pos bottomright - same geometry problem as Copy 02, so the user's Copy choice (bottom-right) is reused.
- img/rg_delete_03.png: prepped with --no-crop (prep wanted to cut 17 px on the right = the grid's scrollbar + a header icon = app content).
  Ok box [761,437,943,479] (border + 4 px) n=5 pos left (house spot a; the box is >160 px wide so mark would class it 'line' -> bottom-left).
- img/rg_delete_04.png = prep of build/rg_delete_04_src.png, NO marks (success bar never marked; the deleted record cannot be boxed).
- Mapping copies: "mapping images/rg_delete_02..04.png" (04 unmarked). Specs: build/rg_delete_specs.json.
- Page: pages/how_to_delete_rule_group.md rewritten - Steps 1-5 ("User will be shown an alert to confirm." + "Click on [Ok]." = house precedent
  billing_activity how_to_cancel_tax_invoice) + "If successfully deleted, ... "TEST_GROUP_2" record is removed from the list." (precedent how_to_cancel_debit_note). No PDC.
- Previews: grm_rg_delete_1 (flow), grm_rg_delete_mapping_1, grm_rg_delete_04_success_bar.
- Test build OK (9 topics, no exclusions needed any more).
- Rule Groups Add/Edit/Delete/Copy all drafted. Next: user review of Delete, then ask for the Rules screenshots (Add, Edit, Delete, Copy - same wording as Rule Groups).
- 02/12/2026 11:31: user CONFIRMED the Delete page (locked). Next: Rules - Add first; user is attaching the Rules Add screenshots.

## Update 02/12/2026 12:05 - Rules Add (draft, waiting for the Step 5 answer)
- User: "this is for add, same rules" - 11 screenshots, saved in screenshots/Global Restrictions Masters/rules_add/:
  01_menu (Rules selected in the list), 02_add (Rules grid), 03_popup_fields (Rules pop-up, Rule Expression empty), 04a_builder_empty (NOT used),
  04b_filter_added / 04c_group_added (Notes), 04_condition_builder (filled builder), 05_view (rule on the right), 06_validated (Validation success),
  07_return_submit (rule in Rule Expression), 08_record_added (Record inserted successfully + the new row).
- Record code is really "TEST_CODE_ RULE_1" (space after "CODE_" - checked in the pop-up field and the grid row).
- Notes images: 04b/04c show the SAME TEST_CODE_ RULE_1 pop-up as the main flow (pixel diff: only the builder panel differs, plus the
  window glow grey/blue) -> NO rebuild needed (Rule Groups needed one because its note shots came from record YU985083).
- No white edge strips. Dimmed shots: prep crop_left=8 = the uniform margin only (same as Rule Groups; the vertical "GLOBAL" label starts at x=8, kept).
- Inline crops cut fresh from the Rules shots: img/r_btn_add (02), r_btn_view / r_btn_validate / r_btn_return / r_btn_add_filter /
  r_btn_add_group (04), r_btn_submit (03). Tools icon = img/icon_condition_edit.png (pixel-identical, reused).
- Marked img/r_add_01..08 + r_add_note_filter/group; mapping copies (all unnumbered) in "mapping images/". Specs: build/r_add_specs.json
  (original coords, Rule Groups paddings): 01 Rules item n1 bottom-right; 02 Add n3; 03 fields + tools icon n5 where the boxes meet;
  04 builder + View n7 in the gap; 05 rule text unnumbered + Validate n9 right edge; 06 Return n10 (success bar NOT marked);
  07 Rule Expression area unnumbered + Submit n12; 08 new TEST_CODE_ RULE_1 row boxed, NO number, success bar NOT marked
  (user's Add instruction "mark and show the new record"; same as Rule Groups Copy 05 - Rule Groups Add 08 had no box only because the new row was not visible).
- Page: pages/how_to_add_rule.md = Rule Groups Add wording; PDC "The Rule Code should be unique."; Step 11 field "Rule Expression";
  closing line names "TEST_CODE_ RULE_1". Added to outline.txt under rules.md.
- Previews: grm_r_add_1..3 (flow + notes), grm_r_add_mapping_1/2. Test build OK (10 topics; page round-trip 10 shots + 12 icons, pixel-identical).
- ANSWER 12:07 (Step 5 field list): the user chose the house line -> Step 5 = "Enter the details as given below and click on [tools icon]."
  (no field names). Applied to pages/how_to_add_rule.md. Rule Groups Add (locked) keeps its 4 named fields.
- Rules Add DONE (waiting for the user's review). Next: ask for the Rules Edit screenshots, then Delete, then Copy.

## Update 03/12/2026 03:27 - Rules Edit (draft, waiting for the note-placement answer)
- User: remove the condition builder and my list items 3-5 (builder / View / validation); the user changes the rule directly in the
  "Rule Expression" field and clicks Submit -> record updated. Note: the user can also use the Edit Process icon to build the condition,
  shown with images 5 and 6.
- Screenshots (screenshots/Global Restrictions Masters/rules_edit/): 02_edit_icon = image 1 (grid, TEST_CODE_ RULE_1 row 2 selected),
  03_popup_opened = image 2, 04_rule_changed_submit = image 3 ('944'/'509' -> '2000'/'3000'), 05_record_updated = image 4
  (Record updated successfully), 06_note_edit_process = image 5, 07_note_builder = image 6. No white edge strips; dimmed crop_left 8
  (full-width lines + faint anti-alias px only, same as Rules Add).
- Same upload folder (2026-12-03-d0dc5a33) also holds 4 LATER uploads NOT in this message - they look like Rules COPY shots:
  upload-d3cfeb39 (grid, copy icon), upload-b5967a19 (copy pop-up WITH app header), upload-1bc26191 (code -> TEST_CODE_ RULE_2),
  upload-96db9e68 (Record inserted successfully, TEST_CODE_ RULE_2 row). Not saved/used yet - confirm when Copy comes up.
- Inline crops: img/r_icon_edit.png = crop --box 36,157,54,176 of 02 (white row 1; icon_edit.png differs: Rules underline 2 px longer;
  same margins as icon_edit). Reused (pixel-identical): img/r_btn_submit.png, img/icon_condition_edit.png.
- Marks (build/r_edit_specs.json, original coords): 02 pencil box [20,179,57,204] n3 LEFT edge (house spot a - row 2 is above the
  vertical "G" at y 230; Rule Groups Edit needed top-left only because its row touched the G); 03 unmarked (Step 4 image);
  04 pair = Rule Expression field [417,485,1598,583] + Submit [1519,593,1597,630] n5 between (Rules Add 07 boxes shifted -6,+132);
  05 unmarked (success bar never marked; updated row NOT boxed - Rule Groups Edit 08 left its visible TEST_GROUP_1 row unboxed);
  note_edit_process tight unnumbered icon box [1574,487,1597,509]; note_builder unnumbered box [413,334,1016,453] (Add 04 margins, 3 rows).
- Mapping copies: "mapping images/r_edit_02..05 + r_edit_note_edit_process/builder" (script-checked: red outlines only, 03/05 identical).
- Page: pages/how_to_edit_rule.md (PDC "The Rule Code should be unique."; Steps 1-5 + closing "... "TEST_CODE_ RULE_1" record is updated.";
  "**Note** : The user can also use the [tools](Edit Process icon) to build the condition as shown below." + 2 images, placed right
  above Step 5 = the Rule Groups Edit note position). Added to outline.txt under how_to_add_rule.md.
- Previews: grm_r_edit_1 (flow), grm_r_edit_2 (note), grm_r_edit_mapping_1/2. Test build OK (11 topics; How to Edit Rule 7 shots +
  4 icons; page round-trip text identical, 11 images pixel-identical).
- Open (asking the user): note right above Step 5 (Rule Groups Edit position, recommended) or a "## Notes" section at the end (Rules Add style)?
  -> ANSWERED 03/12/2026 03:31: "## Notes" section at the end (see next update).

## Update 03/12/2026 03:31 - Rules Edit note moved to "## Notes"
- User chose the Notes section at the end of the page (Rules Add style). pages/how_to_edit_rule.md: the "**Note** : ..." line + its
  2 images removed from above Step 5; added after the closing image: empty line, "## Notes", "The user can also use the
  [tools](Edit Process icon) to build the condition as shown below." (no "**Note** :" prefix, same as the Rules Add Notes) +
  r_edit_note_edit_process + r_edit_note_builder. Images, marks, mapping copies and previews unchanged (labels do not mention placement).
- Test build OK (11 topics; How to Edit Rule 7 shots + 4 icons; page round-trip: Notes last, 11 images pixel-identical in order).
- Rules Edit DONE (waiting for the user's review). Next: Rules Delete / Copy screenshots.

## Update 03/12/2026 03:36 - Rules Copy (draft, waiting for the user's review)
- User: tell the user to change the code; the rule can be changed partially or completely; unchanged + changed details are copied
  into the new rule under the code given. PDC: code must differ from the original record's code (no duplicates).
- Screenshots (screenshots/Global Restrictions Masters/rules_copy/): 02_copy_icon = upload-d3cfeb39 (sent twice, same file),
  03_popup_copied_raw = upload-b5967a19 (app header, cropped: build/r_copy_03_src.png = crop --box 0,49,1918,909; offset 49 verified),
  04_code_changed_submit = upload-1bc26191 (TEST_CODE_ RULE_2), 05_record_inserted = upload-96db9e68 (success bar already present - no donor).
- Inline crops reused (pixel-identical): img/icon_copy.png, img/r_btn_submit.png.
- Marks (build/r_copy_specs.json): 02 copy icon box [96,182,117,205] n3 LEFT edge (bottom-right/top-right/right hid the icon or row
  text - shown to the user as options, A chosen by me, offer to change); 03 unmarked; 04 pair big [417,288,1598,584] (whole entry area)
  + Submit [1519,594,1597,631] n5; 05 new TEST_CODE_ RULE_2 row [31,178,1902,203] unnumbered. Mapping copies unnumbered.
- Page pages/how_to_copy_rule.md (outline after how_to_edit_rule.md). Step 5: "Change the "**Rule Code**" and click on [Submit]. The user
  can also change the rule partially or completely as shown below. The unchanged details along with the changed details are copied
  into the new Rule under the "**Rule Code**" given by the user."
- Previews grm_r_copy_1, grm_r_copy_mapping_1. Test build 12 topics; round-trip 8 images pixel-identical.

## Update 03/12/2026 03:41 - Copy mark fix + Rules Delete (draft)
- User: copy-icon number on the BOTTOM side, box extended a little so it sits without hiding the icon. img/r_copy_02 re-marked:
  box [95,182,118,222] n3 "at" [106,222] (bottom centre); mapping copy re-made. SAME style used for the Delete icon (house rule now:
  row icons -> box extended down, number at bottom centre).
- Rules Delete screenshots (screenshots/Global Restrictions Masters/rules_delete/): 02_delete_icon = upload-68dba140 (sent twice),
  03_alert_ok = upload-719e2696 (sent twice), 04_record_deleted = upload-e091b6d3 (sent twice; success bar present - no donor).
- img/r_icon_delete.png = crop 68,157,84,176 (icon_delete.png not identical); btn_ok.png reused (pixel-identical at 764,440).
- Marks (build/r_delete_specs.json): 02 box [64,205,87,245] n3 at bottom centre; 03 prepped --no-crop, Ok box [761,437,943,479] n5 left;
  04 unmarked. Mapping copies unnumbered.
- Page pages/how_to_delete_rule.md (Rule Groups Delete wording, "TEST_CODE_ RULE_1" removed, no PDC); outline: Delete before Copy.
- Previews grm_r_copy_1 (re-made), grm_r_delete_1, mapping previews. Test build 13 topics; Delete 7 / Copy 8 images round-trip identical.

## Update 03/12/2026 03:45 - Row icon mark redone to the user's sample
- User sent a sample (upload-0f0663fb, sent twice): box WIDER and centred on the icon, extended down, number at bottom centre.
  r_copy_02 box [92,182,121,222] at [106,222]; r_delete_02 box [61,205,90,245] at [75,245] (+ mapping copies, previews).
  HOUSE RULE for row icons from now on: box ~29 px wide centred on the glyph, from the row top to ~40 px down, number at bottom centre.

## Update 03/12/2026 03:48 - Row icon box = circle width
- User: box too wide; left side must touch the circle edge like the right side. mark() auto-pads small 'button' boxes on the LEFT when
  pos is left/None -> pass "pos":"bottomright" together with "at" (at wins, no pad). Box = [cx-14, rowtop+1, cx+14, cy] (circle r=14).
  r_copy_02 [92,182,120,222] at [106,222]; r_delete_02 [61,205,89,245] at [75,245]. HOUSE RULE for row icons (supersedes previous).

## Update 03/12/2026 03:50 - Rules confirmed, Rule Criteria started
- User OK'd the row icon marks ("this works"). Rule Criteria next. Unique field = "Rule Code" (user, same as Rules).
- Builder question pending: user is sending the Rule Criteria images first. Start with Add.

## Reusable pattern for Rules / Rule Criteria (agreed on Rule Groups, 02/12/2026 11:31)
Same wording as the Rule Groups pages; swap only the screen name, record names and on-screen field labels.
Image names: r_<page>_0N (Rules), rc_<page>_0N (Rule Criteria); 01 = the screen's list image, reused on all four pages.
- All pages: Step 1 `Click on "**<Screen>**" from the "**Global Restrictions Setup**" list.` (list image, item n1, bottom-right corner -
  bottom-left covers the green ticks). Step 2 `Upon clicking "**<Screen>**", User will be shown the <Screen> screen.`
  Image 8 shows Rule Groups SELECTED -> need a list screenshot with Rules / Rule Criteria selected (one per screen).
- Add: PDC (unique code) -> [Add] n3 -> pop-up -> `Enter the details as given below and click on [next]` (user's choice on Rules Add, 12:07;
  Rule Groups Add kept its named fields) -> builder: `Enter the details
  as given below and click on [View]` -> rule auto populated on the right -> [Validate] -> success -> [Return] -> rule in the condition field ->
  [Submit] -> `If successfully submitted, a success message is shown as given below and the "**X**" record is added.` + Notes (AND / OR header
  = group, rows = filters; Add Filter / Add Group images rebuilt on the first-set builder image, unnumbered boxes).
- Edit: PDC -> edit icon `(edit icon) of the required <Screen> record` -> `The user can edit the data as shown below and click on ...` ->
  `**Note** : ... Rule Expression panel ...` right above the builder edit step -> same as Add -> `... record is updated.`
  RULES EDIT CHANGE (user, 03/12/2026): NO builder steps. Step 4 = opened pop-up shown unmarked (Copy wording) -> Step 5 `The user can
  directly change the rule in the "**Rule Expression**" field as shown below and click on [Submit].` (pair: field + Submit) ->
  `... record is updated.` (final grid unboxed, Rule Groups Edit 08 precedent) + "## Notes" at the END (user's choice 03:31):
  `The user can also use the [tools](Edit Process icon) to build the condition as shown below.` + pop-up (icon boxed) + builder (rows
  boxed), unnumbered. Ask before applying to Rule Criteria.
- Copy: PDC -> copy icon -> `the user is shown <Screen> pop up screen with the details of the selected <Screen> record as given below.` (unmarked)
  -> `The user can edit the data as shown below and click on [Submit]. It is mandatory to change the "**<code>**" so that ... duplicate ... not allowed.`
  (two-box / one-number: entry area + Submit) -> final grid with the donor shot's success message moved in, new row boxed unnumbered.
- Delete: no PDC -> delete icon -> `User will be shown an alert to confirm.` -> `Click on [Ok].` (Ok n5, left edge) -> `If successfully deleted,
  a success message is shown as given below and the "**X**" record is removed from the list.` (success message moved in, nothing boxed).
- Marking: numbers continue across images; success messages NEVER marked; row icons get a padded box with the number bottom-right (user's
  Copy choice) when the house spots are blocked; crop the app header off pop-up shots that carry it (user OK'd on Edit 05 / Copy 03);
  inline crops cut fresh from the new screenshots; every image gets a mapping copy + preview; test build; PROGRESS; commit/push.
- ASK per screen (never guess): the unique field for the PDC/Copy (Rules -> "Rule Code"? Rule Criteria -> unknown); whether the pop-up has
  the condition builder (if not, the builder steps/notes change - ask); any step that does not match the Rule Groups flow.

## Update 03/12/2026 04:30 - Rule Criteria Add (draft)
- User sent 4 shots (each twice), saved in screenshots/Global Restrictions Masters/rule_criteria_add/: 01_menu (Rule Criteria selected),
  02_add (grid), 03_popup_submit (filled pop-up), 04_record_added (Record inserted successfully + new row 3: DZ/Export/Country/Both/Yes).
- Pop-up has NO condition builder (Rule / Rule Group panels are read-only) -> Add = 5 steps: list -> Add -> pop-up -> enter details + Submit -> success.
- Marks (build/rc_add_specs.json): 01 item n1 bottom-right; 02 Add n3; 03 fields unnumbered + Submit n5; 04 new row boxed unnumbered.
  Inline crops: img/rc_btn_add, img/rc_btn_submit. Mapping copies unnumbered. Previews grm_rc_add_1, grm_rc_add_mapping_1.
- Page pages/how_to_add_rule_criteria.md (added to outline).
- ANSWER 04:31: Rule Code is NOT unique on Rule Criteria (duplicates in grid, duplicate saved OK) -> PDC REMOVED. Apply to Edit/Copy too (no uniqueness line; Copy needs no "mandatory to change" sentence - ask). Next: Edit / Delete / Copy screenshots.

## Update 03/12/2026 04:36 - Rule Criteria Edit (draft)
- Shots (screenshots/Global Restrictions Masters/rule_criteria_edit/): 02_edit_icon, 03_popup_submit (QC Level Booking -> Both), 04_record_updated.
- Marks build/rc_edit_specs.json: 02 row-1 edit icon n3 (row icon house rule); 03 QC Level field only, padded (user 04:35-04:36) unnumbered + Submit n5; 04 changed QC Level cell "Both" of row 1 boxed unnumbered (user 04:36).
  img/rc_icon_edit.png cut fresh; Submit = rc_btn_submit. No PDC (Rule Code not unique). No builder -> 5 steps; Step 4 has no image
  (only one pop-up shot, already edited). Previews grm_rc_edit_1, grm_rc_edit_mapping_1. Next: Delete / Copy shots.

## Update 03/12/2026 04:40 - Rule Criteria Copy (draft)
- Shots (screenshots/Global Restrictions Masters/rule_criteria_copy/): 02_copy_icon, 03_popup_submit (Value Type Country -> Port), 04_record_added (new row 5).
- Marks build/rc_copy_specs.json: 02 row-1 copy icon n3; 03 Value Type field padded (Edit QC Level style) + Submit n5; 04 new row boxed unnumbered.
  img/rc_icon_copy.png cut fresh. No PDC and NO "mandatory to change" sentence (Rule Code not unique) - uses Rules Copy "unchanged details
  along with the changed details are copied" line. Step 4 no image. Previews grm_rc_copy_1, grm_rc_copy_mapping_1. Next: Delete shots.

## Update 03/12/2026 04:42 - Rule Criteria Delete (draft) - all Rule Criteria pages drafted
- Shots (screenshots/Global Restrictions Masters/rule_criteria_delete/): 02_delete_icon, 03_alert_ok, 04_record_deleted.
- Marks build/rc_delete_specs.json: 02 row-1 delete icon n3 bottom centre; 03 --no-crop, Ok n5 left (btn_ok.png reused); 04 unmarked.
  img/rc_icon_delete.png cut fresh. Outline: Add, Edit, Delete, Copy (Rules order). Previews grm_rc_delete_1, grm_rc_delete_mapping_1.
- Next: user review of the Rule Criteria pages; test build; overview pages (rule_groups/rules/rule_criteria) still image-only.

## Update 03/12/2026 04:46 - Overview texts (from the SDS)
- Source: SDS - Global Restriction Phase II V1.1 (copied to BRS/). User: main page = purpose of the sub module; Rule Groups / Rules /
  Rule Criteria pages = purpose of each screen. Text placed ABOVE the images, "@11" paragraph style (Billing Activity content_section).
- Main: purpose + numbered list of the 3 screens (replaces the earlier "blank description" decision). Rule Criteria: Mode / Value Type /
  QC Level / Online QC values from the SDS; QC Level written "BL (Documentation), Booking or Both" (grid shows BL, SDS says Documentation);
  closing line "The same Rule can be linked to many Rule Criteria records" (matches the Rule Code decision).
- Test build OK (17 topics) -> /tmp only, no output .gui (only on "generate").
- 05:11 GENERATED: output/Global Data Maintenance - Global Restrictions Masters.gui (user asked).
