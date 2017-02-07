# Groups

Groups are used to show only certain questionnaires to users.  

1. Groups are added under "Users" in the "Admin" interface.  They can also be added elsewhere but they must then be added to Users to make any sense.
1. Assign required groups to a Questionnaire (or **all** if not specific)
1. Assign required groups to each Question (or **none** if not specific) - only those matching the groups of the logged in user will be displayed.
1. Assign required groups to each Choice (or **none** if not specific) - only those matching the groups of the logged in user will be displayed.

### For example:

Mary is a user - she is set up with "Parent-Female" and "Parent" groups.

Questionnaire A is created and assigned with "Parent" group as it is for both female and male parents.

Questionnaire B is created and assigned with "Child" group as it is just for children.

Questionnaire A contains questions which are only for Female parents - these can be directly assigned with "Parent-Female".

Questionnaire B contains choices for some questions which are only relevant for kids of a certain age group, so these can be assigned as "10-15years" so they don't appear for younger children.

## Warning

Using a large number of groups can be problematic so keep it simple.

