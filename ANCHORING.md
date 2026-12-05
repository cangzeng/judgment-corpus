# ANCHORING.md — how a future row points at a volume

Two anchor forms, in increasing strength:

```text
judgment-corpus/QUESTIONS.md@<40-hex-commit-sha>:"<quote-prefix>"
judgment-corpus/attachments/AI判词N.pdf@<40-hex-commit-sha>:"<quote-prefix>"
```

Rules:

1. **The sha is a commit, not a branch.** `main` moves; a citation must not.
2. **Quote-prefix, not line number.** A short verbatim prefix survives edits; a line number does not.
3. **Name the volume and the section.** `V0:4.3`, `V0:6`, `V3:§2`. A bare `Q1` is ambiguous as
   soon as a second volume contributes a question.
4. **The MANIFEST is the integrity floor.** It holds the sha256 of each attached PDF computed
   from the bytes in this repo. A row that cites a theorem may add the PDF's sha256 next to the
   commit sha; a mismatch is a repository defect, reported once at repo level, not a row defect.
5. **Never replace an anchor silently.** Adding the stronger PDF form is allowed; replacing the
   document form with it is allowed and recorded; dropping an anchor is not.
6. **V0 anchors require V0-EN.** Until the English PDF debt `V0-EN` is discharged, an English
   `statement_en` anchored into V0 carries `translation_debt` and the Chinese PDF is authoritative.

## What an anchor does not prove

An anchor into `attachments/` proves the bytes are here and the quote is in them. It does **not**
prove that a mined open item is the volume's own registration, nor that `statement_en` is a
faithful rendering. That claim rests on the mining pass and on each row's `translation_debt`.
Where they disagree, the volume is authoritative.

## Do not cite this skeleton as a source

`QUESTIONS.md` currently contains empty slots marked `待采矿批`. Anchoring a row into an empty
slot would be a citation of nothing.
