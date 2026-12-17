![Nitin Madanala · Backend engineering and open source](./profile.svg)

I’m Nitin. I work on Java and Python backends, and I like bugs that make you question a passing test suite. Two of my favorites so far involve a date that moved by a day and a test that never ran.

## Open source

### cBioPortal · How can the same study have two import dates?

Near midnight, the same timestamp can fall on different calendar days depending on the server’s time zone. I traced the difference to how the study API formatted `importDate` and proposed using UTC explicitly. I added regression tests for time zone changes, day boundaries, null values and SQL date types.

[Read the bug report](https://github.com/cBioPortal/cbioportal/issues/12601) · [Review my patch and tests](https://github.com/cBioPortal/cbioportal/pull/12602/files)

### VulnerableCode · When does a passing test suite miss a test?

Two Python test methods had the same name. The second definition replaced the first before pytest could discover it. I fixed the duplicate in my local branch and ran the four focused tests to check the empty-version cases.

[Follow the issue](https://github.com/aboutcode-org/vulnerablecode/issues/2580) · [Explore my fork](https://github.com/nitinane/vulnerablecode)

## What I’m exploring

I’m interested in software supply chain security, especially how tools decide which package versions a vulnerability affects. One question I’m working through is how to handle a malformed version without losing valid matches.

**Java** · Spring Boot, MapStruct, Maven  
**Python** · Django, pytest  
**Development** · Docker, Git, GitHub Actions

[My pull requests](https://github.com/search?q=author%3Anitinane+is%3Apr&type=pullrequests) · [My repositories](https://github.com/nitinane?tab=repositories)
