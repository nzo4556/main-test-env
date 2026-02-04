# Webex Transcript Ingestion

## Sources
- Webex transcript export files (text, VTT, or JSON)
- User-provided transcript documents
- Pasted transcript excerpts

## Normalization guidance
- Preserve meeting metadata: title, date, participants
- Standardize speaker labels (e.g., "Speaker 1" -> name if provided)
- Remove system messages and filler artifacts

## Redaction and privacy
- Ask for sensitive data to redact (client names, project codenames)
- Offer to replace sensitive terms with placeholders
- Avoid storing or echoing confidential content unnecessarily

## Limitations
- Summary-only inputs reduce confidence
- Missing speaker attribution limits behavioral inference

