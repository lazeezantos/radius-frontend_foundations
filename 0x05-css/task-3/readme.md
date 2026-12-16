# Task 3: Positioning and Interactive States

- The card needs `position: relative` so that the absolutely positioned badge is placed against that card and not against an outer element.
- The `required` attribute is still needed because the `::after` asterisk is only visual, while `required` makes the browser validate the field and tells screen readers it is mandatory.
