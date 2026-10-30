# Issues and Bugs

Descriptions of, reasons for, and solutions to commonly found issues or known bugs within the CAF files.

## truthOverlap values returning 0 through SRProxy

Identified by Alistair Carney on Wednesday 21st October. Investigation supported by Alexander Booth, Eva Sabater, and Luke Pickering.

### Description
When attempting to access the values of the truthOverlap vector at the particle/track/shower level it returns all values as 0. However, at the interaction level can access all values of truthOverlap, non-zero or otherwise.

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/03941775-4122-41ad-8df1-506f355a65cd" />
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/b181c03d-3e27-4315-ba0c-eb48fd04e839" />

### Cause
ROOTs TTreeFormula only supports 2 levels of nested collections; this is why interaction truthOverlap is accessible (lives at level 2) but particle/track/shower truthOverlap vectors are inaccessible (lives at level 3 of nesting). SRProxy's workaround to access this 3rd level is mishandled and returns 0 for all values of truthOverlap regardless of initial value. 

This issue is prevalent in the N5p3 CAF files, and it has been confirmed that the non-zero truthOverlap values do exist within the flat CAF files and the hierarchical CAF files by working through individual branches.

### Solution
Use of flat CAF files instead of hierarchical CAF files to entirely avoid the nesting problem, or accessing entire branch outside of SRProxy using StandardRecord and then working through nesting levels individually.

Long term solution still under discussion.