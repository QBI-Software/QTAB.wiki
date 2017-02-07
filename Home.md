# Welcome to the QTAB wiki!

This application developed for the QTAB project is a dynamic questionnaire application allowing researchers to manage questionnaires for different user groups.

## Basic model

The basic model allows Questionnaires to be created with:

1. An introductory page (multi-media capable)
1. Multi-page per question
1. Single page for all questions

where each Question can be designed:

1. Text and/or Image
1. Choices as radio or checkbox with list or grid layouts (variable columns)
1. Text input option
1. Date input option (with calendar)

## User specific questions

The application provides users with their own login and information regarding the category of their visit.  This also allows for users to be related such as parents answering questionnaires for their children.  Users are assigned to specific groups which can be added to Questionnaires, Questions and Choices to filter displays accordingly with increasing granularity.

## Advanced model

Further functionality, allows for conditional display of questions in the Multi-page version. This can be quite complex and should be used with careful logic in mind.  The following options are available:

1. Show next if value is [option-val]
1. Skip next [skip] questions if is/more/less than [option-val] 
1. Show only checked options (requires corresponding questions to options)

In addition, this study gathers responses about twins and functionality is provided for parent questionnaires to:

1. Duplicate a question to allow responses for both on the one page
1. Replace any text 'Twin1', 'Twin2', '[MALE Twin]', '[FEMALE Twin]' with twins' first names and duplicate questions accordingly (also allowing conditionals)

## Custom code

Customized questionnaires are also provided as per requirements - these are specific to the QTAB study.

## Results

Results can be viewed/searched by administrators or downloaded as CSV reports.

### Contact

This application was developed in Django (Python 3) by Liz Cooper-Williams, QBI (2016-2017). 
 
_(c)Copyright 2017 QBI Software, The University of Queensland_
_This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation. This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details. _
