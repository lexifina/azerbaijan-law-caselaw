# Azerbaijan law: court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Azerbaijan's case law, which global-law reads at `azerbaijan/national/caselaw/`.

Decisions of Azerbaijan's higher courts, with the text each court publishes (in Azerbaijani):

- Constitutional Court (Azərbaycan Respublikasının Konstitusiya Məhkəməsi): every decision and ruling (Qərarlar, Qərardadlar) in the Court's register, constcourt.gov.az, 1998 onwards.
- Plenum of the Supreme Court (Ali Məhkəmənin Plenumu): its decisions on judicial practice, from the unified legal-acts database e-qanun.az and the Court's own list on supremecourt.gov.az, with the chambers' decisions that unify practice.
- Supreme Court (Azərbaycan Respublikasının Ali Məhkəməsi): cassation decisions of its chambers from its decision database, sc.supremecourt.gov.az. That database does not answer from here, so the texts are the copies of its decision pages and decision PDFs kept by the Internet Archive (each file names the archive copy).

One file per decision and one commit per decision, dated the day the decision was made. The Supreme Court anonymises private parties before publication. Protected matters (minors, family, sexual offences, health, asylum) are left out. Layout: `<court>/<year>/<number>.md` (Constitutional Court and Plenum files are named by date and number), each with YAML front matter (court, date, number, url, source).

Currently: 5,796 decisions published, made up to 2026-11-23 (5.33% of 108,735: Constitutional Court register 656, Supreme Court Plenum and unifying decisions 164, Supreme Court cassation cases 107,915); 670 held back as protected. The Supreme Court figure is the Court's own case numbering (the highest case number seen for each register and year, 2008 onwards), because its database shows no total; it is a lower bound.
