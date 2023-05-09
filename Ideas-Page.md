Welcome to the DTO_ML_RevitAddin wiki!

# Ideas
* Use Revit Drafting View (assumed detail, when in the file that is the Detail Library) extracted text combined with an LLM like Chat GPT to parse the text for keywords to serve as search tags for the detail.
* Improve load time with a single Revit add-in that only loads another add-in post-startup. All code will be in the second add-in. The second add-in will only call a function from a .dll chaced in memory from a website repo allowing for better maintenance without files having to be replaced or updated locally. This would obfuscate the code as well. 
