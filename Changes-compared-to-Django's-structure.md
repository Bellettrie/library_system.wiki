*Important: this is not yet applied to the website, but will be the _new standard_. See merge request about refactoring lendings for an example on how it should be*

# Models in a separate folder.
Django says: make a models.py and put all the models of an app in there. We noticed that this does not work well for Bellettrie, and are instead opting for an approach with a folder for models, and one model per file in there.

# Views in a separate folder.
Django says: make a views.py. Just like with models, separate folder and one view per file

# Procedures in separate folder, and separate from classes.
We have quite some pieces of business logic that are neither a good fit for the model, nor for the views. They too bulky, growing the model files to be even more enormous, especially for models such as 'item' and 'lending'. Thus they don' fit with the model. Putting the logic in the views means the logic cannot be properly tested by unit tests.

For this reason, units of logic are put separately in a procedures subfolder in an app, which contains files hat contain functions that handle a specific task. Files should thematically align, but feel free to add functions to the same folder if they really fit together.