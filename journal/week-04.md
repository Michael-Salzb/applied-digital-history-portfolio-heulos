### Report one result you independently validated and explain how you validated it.
in part 7 step 2 i checked the "date-certainty" table counts by running a "count-if" function in excel on the original csv.
### Identify one missing-data pattern in the book dataset.
"n.d." in the original book csv tells us that no date is known to us.
### Describe one way you improved a prompt after seeing code or output.
It wasn't necessary to sharpen the prompts to be honest, everything worked quite well the first time around. How I would do it though: probably copy back the result I got from the first prompt and then explain the aspects that did not work the intended way.
### Describe one error or questionable assumption and how you diagnosed it.
The searchable csv browser did not have any option to upload the csv, so I was unable to actually work with data; found it by looking at an empty interface.
### What does it mean to supervise generated code rather than merely accept it?
supervising is especially neccessary when using LLM-generated code for sciences; its basically fact-checking the LLM and understanding to some degree what the code is supposed to produce and how it produced it (or atleast checking certain aspects) 
### What parts of this workflow should remain the historian's responsibility even if the code executes correctly?
Interpretation 100%. Historical data, even if quantified should not be interpreted by LLMs.
