I created this page as a crash course in bash for myself and other interns at my work.

## TOC
- [File naming conventions](#filenaming)
- [Create a script](#createascript)

## File naming conventions
I use a combination of lowerCamelCase, underscores, and sometimes dates to keep my files organized. I use the following format: thisIsTheCategory_thisIsTheSpecificName_YYYYMMDD.ext. Here are two examples:

schoolNotes_math464_probabiltyDistributions.docx
sfdAnalysis_knburke_20180425.pptx


## Create a script
Note: I use terminal on my mac, so you may need to adjust some commands to work properly for your personal environment.

To create a script, you will need to open a text editing environment. I like vim because it's simple:

`vi [name of file to be created]`

An editing window will open.
- To insert text, hit 'i'.
- To stop editing, hit 'esc'.
- To save, hit 'esc' followed by ':q'.
- To quit without saving, hit 'esc' followed by ':q!'.

First things first, we need to invoke bash (as opposed to shell or something else). Your first line should always be:

`#!/bin/bash`

Next, it's helpful to name your file, add a description, and keep track of changes if other people will use your work. I like to keep the name listed the same as my file name so I know how to path to it during other commands. You can create comments using '#'.
`'#########################'
'#' filename.sh
'#'
'#' This file does blah blah blah ....
'#'
'#' @author  2018-05-16 Keara Burke
'#'  updated 2018-05-18 Keara Burke
'##########################'`

Then you can add commands and comments.

