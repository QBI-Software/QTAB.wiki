# Setup a questionnaire

All the following information is for staff/admin users only with access to the "Admin" interface of the application.

1. Click on "Questionnaires"
1. Click on "Create a questionnaire"
1. Fill in the following Fields:
 2. **Title**: Provide a short but descriptive title.
 2. **Active**: Show this questionnaire in lists if checked (hidden if not).
 2. **Description**: Provide a description for staff/admin users ONLY.
 2. **Introduction**: First page of questionnaire to explain to Subjects what it is about and what to do.  This is a full                            WYSIWYG editor.
 2. **Code**: A reference code for the questionnaire. This must be UNIQUE and if type is "CUSTOM", it is used to load custom questionnaires SO SHOULD NOT BE CHANGED without also changing the code (`urls.py` for developers).
 2. **Type**: Choose whether every question is on a separate page (multi-page) or all on one page (single                            page).  "Custom" is for questionnaires which require heavy customization which doesn't fit with the basic model.  They must be coded by a developer. 
 2. **Category**: Which wave/visit group this belongs to (one or more).
 2. **Group**: One or more groups corresponding to the Subject groups to ensure questionnaire is only given to the correct group. Select all if needed.