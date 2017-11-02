Issue: Jenkins Pipelines not starting - Developers using a Chrome extension

Case: 

Contractors were using a chrome extension to auto complete and submit jenkins jobs through the browser. Developer renamed a few projects which caused them to recreate others, all with the same name, which caused name  collision. 
Cleanup of this in the end required to completely remove the pipelines and re-create them.

