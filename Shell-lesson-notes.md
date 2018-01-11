* When discussing paths, using "home/Users" to indicate alternative namings can be confusing.
* It is natural to speak that way - especially when you're thinking fast under pressure, it it's better not to pre-load concepts (e.g. "…but we'll talk about this later"). 
* Polling students about pace during the course worked well
* We need to keep an eye on teabreak timings! First teabreak ran rather long!
* `man` pages can be cryptic - probably better to give a 'natural language' description than read from the `man` page
* explanation of `sort -n` needs practice: sorting is, by default, column by column using ASCII value, treating everything as plain text, so numbers are not read or compared as numbers; with the `-n` option, `sort` looks to split numbers out as objects in their own right, and compares them against each other to sort.
* With the `cut` command, there's a complexity of using space delimiters in that multiple spaces are treated as multiple delimiters, so they need to be run together first with, for instance: `tr -s ' ' | cut -d ' ' -f 2`
* The treatment of `for` loops would have benefited from more time. There are several new concepts being introduced in the very first example, and they could have done with more room to breathe:
    * variables (`file` and `$file`)
    * `for` loops as a concept
    * code blocks
    * `do`/`done` syntax


