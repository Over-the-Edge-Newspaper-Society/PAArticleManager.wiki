# OTE Email Draft
William Ramsay  
Over The Edge  
2025-05-06


## Overview
This flow makes an email draft that can be sent from OTE@unbc.ca. It customizes the email body and subject depending on the internal status, role, and bonus value.


## Trigger
Will trigger if either point is true:
- `Internal Status` is `Completed` **AND** `Automation Status` is `Calculated` **OR** `Backlog`
- `Internal Status` is `Rejected` **AND** `Automation Status` is **NOT** `Drafted`
  - (drafted check is to avoid a circular loop)


## Logic
- Depending on the internal status, there will be a different email body and subject line. The flow will check for either `Completed`, `Backlog` or `Rejected` and use the body and subject associated with that.  


- There should only be three responses possible so if any other internal status is triggered it will throw an error.  

- Since there are slight changes depending on the amount paid, bonus amount and if they have an auto-deposit or not, there are multiple different checks for the `Completed` email type.  

## Output
- Email draft is created in OTE@unbc.ca.
- `Automation Status` is changed to `Drafted`

## Notes
The resulting email is a **draft** and should **not be automatically sent without review**. This is especially true in the rejected email, as in the draft there is a reasons section that needs to be filled out to give a proper response to the sender. Additionally, there may be differences or changes that the flow does not account for or that happened after internal status was changed.  


Since **non students cannot be remunerated** for an article, any sender who chooses staff or organization will not receive payment.