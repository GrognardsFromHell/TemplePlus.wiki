Making a new feat has two parts:

## 1. Create a formatted .txt entry under rules\feats
The format is
[code]
name: <feat name>
flags: <flags>
prereqs: <code> <value> <code> <value> ... <code> <value>
description: <description; must be one line; use vertical tab character if you need line breaks ( 0xB in hex, see the help.tab file for example) >
prereq descr: <short prerequisitive description>
[/code]