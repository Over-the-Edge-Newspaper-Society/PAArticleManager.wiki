## Overview
Copies the finalized main.docx article and approved multimedia (QR codes, photos, graphics) to *Newspaper Articles* directory. 

## Trigger

The flow runs only **if all** of the following is true:
- `Internal Status` is `Accepted`
- `Volume` and `Issue` fields are **NOT** empty
- `Workflow Status` is `Drafted`

## Logic

- The expectation of the flow running is that the article is **fully documented and edited**. Before triggering ensure `main.docx` is edited and complete. All relevant multimedia files have filled out captions.

- The flow checks to see if the multimedia is either jpg, png, gif. This is to avoid multimedia that cannot be in print from being included (video).

- Flow copies the photos and `main.docx` to *Content > Newspaper Articles >  Volume `VolumeValue` > Issue `IssueValue` > `Article File Name`*

- If there are photos provided they will be saved under:  
  - *[Article Name] > [Photos] > [Photo #]* ('#' being their order number).

## Error Handling 

- The main portion of the flow is captured in the Try block, this is to check if anything within the block has failed. If something were to fail the flow will send an error email to [OTE@unbc.ca](mailto:OTE@unbc.ca).


## Outputs

-  Create or updates the following directory structure:
   -  *Content > Newspaper Articles >  Volume `VolumeValue` > Issue `IssueValue` > `Article File Name`*
-  Copies the following to that directory:
   -  `main.docx`
   -  `Photos` directory
- Update `Workflow Status` to `Filed for Publication`

## Notes

- When creating the captions the flow assumes the author of the photo is the submitter but **this can be wrong** (AI Images, historical artwork, ect.).

