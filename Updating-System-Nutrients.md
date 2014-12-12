``component-new`` and ``animal-new`` provide the user with a list of nutrients for which corresponding values have to be provided. The current list of nutrients is:

- Crude Protein
- Crude Fiber
- Calcium
- Phosphorus
- Sodium
- Selenium
- Zinc
- Lysine
- Methionine
- Threonine
- Tryptophan
- Valine
- Linoleic Acid C18 2

which are all encoded in ``data/nutrientMasterList.json``. Specifically, at initialization, the application consults the JSON file and generates form fields based on the entries in that file.

Adding a new entry is easy. To keep things clean, let's say ``nutrientMasterList.json`` currently contains only one nutrient: Zinc. The file is going to look like this:

```json
"zinc": {
  "name": "Zinc",
  "value": 0,
  "unit": "% DM" 
}
```

Now if one wishes to add Iron, with units "% DM" and starting value 0, one modifies the file such that:

```json
"zinc": {
  "name": "Zinc",
  "value": 0,
  "unit": "% DM" 
},
"iron": {
  "name": "Iron",
  "value": 0,
  "unit": "% DM" 
}
```
Note that a reference to iron appears twice in the new entry. The lowercase entry is an identifier which is used globally throughout the application. This must remain consistent in order for feed optimization to be successful. The "name" field is a human-readable field, and can be modified to display anything. The "value" field represents the initial value used to populate the form field associated with this nutrient. It should normally be kept at 0. The "unit" specifies the unit measure in which the user must provide the associated figures for the nutrient. It has no effect on the operation of the system other than to ensure that the user is informed to make the necessary conversions. 

Always validate your JSON files before committing changes. JSON files with bad syntax can cause catastrophic failure because they are loaded and read when the application initializes. Since they block the render path, a missing bracket or comma that renders the JSON file invalid will cause all subsequent files to not load and the application will crash.